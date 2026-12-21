---
publish: false
---
# Testcontainers - PostgreSQL 통합 테스트 환경 도입

## 개념

Testcontainers는 테스트 실행 시 Docker 컨테이너로 실제 외부 의존성을 띄워 테스트할 수 있게 해주는 도구다. 데이터베이스 테스트에서는 H2 같은 인메모리 DB 대신 운영과 같은 PostgreSQL, MySQL 등을 컨테이너로 실행해 테스트할 수 있다.

이번 도입의 핵심은 테스트 DB를 H2 PostgreSQL mode에서 `postgres:16` 기반 Testcontainers로 바꾼 것이다.

```yaml
spring:
  datasource:
    url: jdbc:tc:postgresql:16:///testdb
    username: test
    password: test
  test:
    database:
      replace: none
```

`jdbc:tc:` URL 방식은 별도 컨테이너 클래스를 직접 만들지 않아도 JDBC URL을 보고 Testcontainers가 DB 컨테이너를 띄우는 방식이다.

## 왜 사용하는가

운영은 PostgreSQL인데 테스트는 H2 PostgreSQL mode로 돌고 있었다. H2의 PostgreSQL mode는 PostgreSQL을 완전히 재현하는 것이 아니라 일부 문법과 동작을 흉내 내는 수준이다.

그래서 다음 영역에서 "테스트는 통과했는데 운영에서 깨지는" 위험이 남는다.

- `@SQLRestriction` 기반 소프트 삭제 필터
- 네이티브 쿼리
- PostgreSQL 문법과 함수
- `@MapsId` 공유 PK 매핑
- FK, unique, not null 같은 제약 조건
- 컬렉션 cascade와 orphan removal 동작

특히 네이티브 쿼리는 H2에서 우연히 통과해도 PostgreSQL에서는 문법, 타입, 식별자 처리 방식 차이로 실패할 수 있다.

```sql
SELECT COUNT(*)
FROM users
WHERE user_id = ?
```

테스트의 목적이 "대충 Repository가 호출된다"가 아니라 "운영 DB에서도 같은 쿼리와 제약이 동작한다"라면 H2보다 Testcontainers가 더 적합하다.

## 문제 상황

H2 기반 테스트의 가장 큰 문제는 위양성이다.

```text
테스트 DB: H2 PostgreSQL mode
운영 DB: PostgreSQL 16

테스트 결과: green
운영 결과: SQL 문법, 타입, 제약 조건 차이로 실패 가능
```

이 구조에서는 테스트가 통과해도 실제 운영 안정성을 충분히 보장하지 못한다. DB별 차이가 중요한 기능일수록 위험이 커진다.

예를 들어 다음 기능은 DB 구현 차이의 영향을 크게 받는다.

- 식별자 대소문자와 예약어 처리
- enum, json, timestamp 등 타입 매핑
- FK 제약과 cascade 타이밍
- native query 문법
- Hibernate가 생성하는 DDL과 실제 DB 제약

## 해결 방식

### 의존성 변경

테스트에서 H2를 제거하고 PostgreSQL Testcontainers 모듈을 추가한다.

```kotlin
dependencies {
    testImplementation("org.testcontainers:junit-jupiter")
    testImplementation("org.testcontainers:postgresql")
}
```

Spring Boot의 dependency management를 쓰면 보통 버전은 Boot BOM에 맡긴다.

### test profile datasource 변경

`application-test.yml`의 datasource를 `jdbc:tc:` URL로 바꾼다.

```yaml
spring:
  datasource:
    url: jdbc:tc:postgresql:16:///testdb
    username: test
    password: test
  jpa:
    hibernate:
      ddl-auto: create-drop
  test:
    database:
      replace: none
```

`spring.test.database.replace: none`은 `@DataJpaTest` 같은 slice test가 datasource를 임베디드 DB로 바꿔치기하지 않게 하기 위한 설정이다.

### test profile 활성화

테스트 클래스가 `application-test.yml`을 읽도록 `@ActiveProfiles("test")`를 붙인다.

```kotlin
@DataJpaTest
@ActiveProfiles("test")
class UserRepositoryTest {
    // ...
}
```

전체 통합 테스트도 마찬가지다.

```kotlin
@SpringBootTest
@ActiveProfiles("test")
class HealthControllerTests {
    // ...
}
```

## 선택한 방식: JDBC URL

이번에는 `jdbc:tc:postgresql:16:///testdb` 방식을 선택했다.

이유는 단순하다.

- 컨테이너가 PostgreSQL 하나뿐이다.
- Java/Kotlin 테스트 설정 코드가 필요 없다.
- 기존 datasource 설정만 바꾸면 된다.
- Repository 테스트, slice test에 적용하기 쉽다.

즉 지금 단계에서는 가장 가볍다.

## 대안: @ServiceConnection

Spring Boot에서는 Testcontainers 컨테이너 객체에 `@ServiceConnection`을 붙여 datasource 연결 정보를 자동 등록할 수 있다.

```kotlin
@TestConfiguration(proxyBeanMethods = false)
class TestcontainersConfig {

    @Bean
    @ServiceConnection
    fun postgresContainer(): PostgreSQLContainer<*> =
        PostgreSQLContainer("postgres:16")
}
```

이 방식은 컨테이너가 여러 개가 되거나, 컨테이너 옵션을 코드로 제어해야 할 때 더 낫다.

예를 들어 다음 상황에서는 JDBC URL보다 `@ServiceConnection` 또는 `@DynamicPropertySource`가 더 적절하다.

- PostgreSQL 외에 Redis, Kafka 같은 컨테이너가 추가된다.
- 컨테이너 네트워크, exposed port, init script를 코드로 제어해야 한다.
- 테스트마다 컨테이너 생명주기를 더 명확하게 관리해야 한다.
- datasource 외 연결 정보도 함께 등록해야 한다.

Spring Boot 버전이나 환경 때문에 `@ServiceConnection`을 쓰기 어렵다면 `@DynamicPropertySource`로 직접 property를 등록할 수 있다.

```kotlin
@Testcontainers
@SpringBootTest
class UserIntegrationTest {

    companion object {
        @Container
        val postgres = PostgreSQLContainer("postgres:16")

        @JvmStatic
        @DynamicPropertySource
        fun properties(registry: DynamicPropertyRegistry) {
            registry.add("spring.datasource.url", postgres::getJdbcUrl)
            registry.add("spring.datasource.username", postgres::getUsername)
            registry.add("spring.datasource.password", postgres::getPassword)
        }
    }
}
```

## sidecar/service container와 비교

여기서 말하는 sidecar는 보통 "테스트 실행 환경 옆에 DB 컨테이너를 미리 띄워두는 방식"으로 이해하면 된다. GitHub Actions의 `services`, Docker Compose의 `db` 서비스, Kubernetes Pod의 sidecar container가 비슷한 계열의 생각이다.

GitHub Actions service container 예시는 다음처럼 생긴다.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
```

애플리케이션 테스트는 이미 떠 있는 DB에 붙는다.

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/testdb
    username: test
    password: test
```

반면 Testcontainers는 테스트 코드 또는 `jdbc:tc:` URL이 컨테이너 생명주기를 직접 관리한다.

```yaml
spring:
  datasource:
    url: jdbc:tc:postgresql:16:///testdb
```

두 방식의 가장 큰 차이는 컨테이너를 누가 소유하느냐다.

| 항목 | Testcontainers | sidecar/service container |
| --- | --- | --- |
| 컨테이너 소유 | 테스트 코드 또는 테스트 datasource | CI, Docker Compose, Kubernetes 같은 외부 환경 |
| 로컬 재현성 | 테스트 실행만으로 컨테이너까지 재현 | 로컬에서도 별도 Compose/스크립트 필요 |
| 테스트 격리 | 테스트/JVM 단위로 격리하기 쉬움 | 공유 DB가 되면 테스트 간 간섭 가능 |
| 설정 위치 | 테스트 코드 또는 test profile | CI YAML, Compose, K8s manifest |
| 동적 포트 | Testcontainers가 할당/주입 가능 | 직접 포트 매핑과 datasource 관리 필요 |
| 디버깅 | 테스트 로그와 컨테이너 로그를 함께 보기 쉬움 | CI/런타임 로그를 따로 봐야 할 수 있음 |
| 운영 유사성 | 필요한 의존성만 테스트 전용으로 실행 | 실제 배포 구조와 비슷한 토폴로지를 만들기 쉬움 |

Repository 통합 테스트처럼 "테스트가 필요한 DB를 직접 띄우고 검증"하는 목적이면 Testcontainers가 더 잘 맞는다. 테스트를 실행하는 사람이 로컬이든 CI든 같은 방식으로 DB가 올라오기 때문이다.

반대로 여러 서비스가 함께 떠야 하고, 실제 배포 토폴로지와 유사한 환경을 검증해야 한다면 sidecar/service container 방식이 더 자연스럽다. 예를 들어 애플리케이션 컨테이너, PostgreSQL, Redis, LocalStack을 Compose나 CI services로 묶어 end-to-end 테스트를 돌리는 경우다.

주의할 점은 Kubernetes의 엄밀한 sidecar는 "같은 Pod 안에서 주 컨테이너를 보조하는 컨테이너"라는 점이다. DB를 애플리케이션 Pod 안에 sidecar로 붙이는 것은 일반적인 운영 PostgreSQL 패턴은 아니다. 테스트 문맥에서는 "옆에서 같이 떠 있는 의존성 컨테이너" 정도로 넓게 쓰는 경우가 많다.

## 선택 기준

| 상황 | 추천 |
| --- | --- |
| Repository/JPA 통합 테스트를 운영 DB와 맞추고 싶음 | Testcontainers |
| 로컬과 CI에서 같은 테스트 실행 명령을 유지하고 싶음 | Testcontainers |
| DB 하나만 필요하고 설정을 최소화하고 싶음 | `jdbc:tc:` URL |
| Redis, Kafka 등 여러 컨테이너를 코드에서 제어하고 싶음 | `@ServiceConnection` 또는 `@DynamicPropertySource` |
| CI workflow에서 애플리케이션 옆에 DB를 고정으로 띄우고 싶음 | GitHub Actions service container |
| 실제 서비스 토폴로지와 비슷한 형태로 E2E를 돌리고 싶음 | Docker Compose 또는 service container |

## 장단점

| 항목 | 얻은 것 | 감수한 것 |
| --- | --- | --- |
| 정합성 | 운영과 같은 PostgreSQL에서 테스트 | H2보다 무거움 |
| 속도 | JVM 내 컨테이너 공유로 비용 분산 가능 | 첫 컨테이너 기동 수 초, 이미지 pull 1회 |
| 환경 | CI와 로컬에서 같은 DB 조건 | Docker 필수 |
| 설정 | JDBC URL 방식은 코드 0줄 | DB 단독일 때 가장 적합 |
| 확장성 | 단일 DB 테스트에는 충분 | Redis 등 추가 시 구조 전환 필요 |

## 트레이드오프

Testcontainers를 쓰면 테스트 속도는 H2보다 느려진다. 특히 첫 실행에서는 Docker 이미지 pull과 컨테이너 기동 시간이 추가된다.

하지만 Repository나 DB 통합 테스트의 목적이 운영 DB와의 정합성 검증이라면 이 비용은 충분히 낼 만하다.

반대로 모든 단위 테스트를 Testcontainers로 돌릴 필요는 없다.

- 순수 비즈니스 로직: mock 또는 fake
- Repository/DB 제약 검증: Testcontainers
- API 통합 흐름: 필요한 범위에서 Testcontainers

이렇게 테스트 레벨을 나누는 것이 좋다.

## 실무에서의 사용

Testcontainers 도입 시 가장 먼저 볼 것은 "이 테스트가 DB 차이를 검증해야 하는가"다.

다음 조건이라면 H2보다 Testcontainers가 낫다.

- 운영 DB 전용 문법을 쓴다.
- native query가 있다.
- FK, unique, cascade, orphan removal 검증이 중요하다.
- Hibernate mapping과 실제 DDL 차이를 잡아야 한다.
- 테스트가 운영 장애를 막는 회귀 테스트 역할을 해야 한다.

CI에서는 Docker가 필요하다. GitHub Actions의 `ubuntu-latest` runner는 Docker를 사용할 수 있어 일반적인 Testcontainers 테스트를 별도 서비스 설정 없이 실행할 수 있다.

## 주의할 점

- `@ActiveProfiles("test")`가 없으면 `application-test.yml`이 적용되지 않는다.
- `@DataJpaTest`에서는 datasource replacement 때문에 `spring.test.database.replace: none`을 확인해야 한다.
- `jdbc:tc:` URL 방식은 단일 DB 컨테이너에는 편하지만, 여러 컨테이너로 확장되면 설정이 흩어질 수 있다.
- Docker가 없는 로컬 환경에서는 테스트가 실패한다.
- 테스트 속도가 느려졌다면 모든 테스트에 붙이지 말고 DB 통합 테스트 범위를 분리해야 한다.
- H2를 제거하면 기존 H2 전용 테스트 데이터나 SQL이 PostgreSQL에서 깨질 수 있다. 이 실패는 보통 고쳐야 할 신호다.

## 자주 하는 실수

- H2 PostgreSQL mode를 PostgreSQL과 같다고 생각한다.
- `@ActiveProfiles("test")`를 빼먹고 기본 datasource로 테스트한다.
- `@DataJpaTest`가 임베디드 DB로 바꿔치기하는 것을 놓친다.
- 단위 테스트까지 전부 Testcontainers에 의존하게 만든다.
- Redis, Kafka가 추가됐는데도 JDBC URL 방식만 계속 밀어붙인다.

## 관련 개념

- Testcontainers
- PostgreSQL
- H2 PostgreSQL mode
- `@DataJpaTest`
- `@ActiveProfiles`
- `@ServiceConnection`
- `@DynamicPropertySource`
- `@MapsId`
- `@SQLRestriction`
- sidecar container
- GitHub Actions service container

## 참고 링크

- [Testcontainers JDBC support](https://java.testcontainers.org/modules/databases/jdbc/)
- [Testcontainers Postgres Module](https://java.testcontainers.org/modules/databases/postgres/)
- [Spring Boot Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Spring Boot AutoConfigureTestDatabase.Replace](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/test/autoconfigure/jdbc/AutoConfigureTestDatabase.Replace.html)
- [GitHub Actions - Docker service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/use-docker-service-containers)
- [Kubernetes - Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
