---
date: 2026-05-23
---
# Spring - 도메인 중심 패키지 구조화와 이벤트, 캐시, 알림 분리

`Mople-Backend`를 보면서 느낀 핵심은 `diary`만 잘 나눈 게 아니라, 앱 전체를 거의 같은 규칙으로 정리하고 있다는 점이다.

기본 흐름은 대체로 아래와 같다.

```text
controller -> usecase -> service -> repository -> model/dto
```

여기에 더해 인프라는 `global`, 스키마 이력은 `Flyway`, 로컬 실행은 `docker-compose`, 도메인 보조 객체는 최대한 해당 도메인 아래에 붙인다.

이 문서는 그 구조를 그대로 복제하자는 게 아니라, 현재 스프링 백엔드에 가져오면 효과가 큰 포인트를 정리한다.

## 왜 이 구조가 괜찮아 보였는가

- 요청 단위 orchestration과 도메인 로직이 섞이지 않는다.
- 도메인마다 패키지 모양이 비슷해서 새 기능 추가 시 위치 판단이 쉽다.
- `global`이 무한정 커지지 않고, 도메인 책임이 자기 아래에 남는다.
- 캐시 무효화, 이벤트 리스너, 알림 발송 같은 횡단 관심사도 코드 표면에서 의도가 드러난다.

## 바로 가져올 만한 구조화 포인트

### 1. `usecase` 계층 도입

현재 서비스가 "요청 흐름 제어 + 도메인 계산 + 저장"을 한 번에 들고 있으면 파일이 금방 무거워진다.

- `UseCase`: 요청 단위 흐름 조합, 트랜잭션 경계, 여러 서비스 호출 orchestration
- `Service`: 도메인 규칙, 상태 변경, 계산, 검증
- `Repository`: 저장소 접근

예를 들면 인증 도메인에서:

- `AuthUseCase`: 로그인, 재발급, 로그아웃 플로우 조합
- `AuthService`: 사용자 조회, 비밀번호 검증, 토큰 발급/검증

중요한 건 `usecase`를 만들었다고 해서 무조건 계층을 늘리는 게 아니라, "한 요청 안에서 여러 동작을 엮는 책임"이 분명할 때만 분리하는 것이다.

### 2. 도메인 패키지 템플릿 통일

도메인마다 구조가 달라지면 시간이 갈수록 탐색 비용이 커진다.

권장 템플릿:

- `controller`
- `usecase`
- `service`
- `repository`
- `dto`
- `model` 또는 `entity`
- 필요 시 `exception`, `config`, `reader`, `validator`

`reader` 같은 보조 객체도 전역 util로 빼기보다, 해당 도메인 맥락이 강하면 도메인 아래에 두는 편이 낫다.

### 3. `entity`와 API 응답 모델 분리

JPA 엔티티가 곧 API 응답 모델이 되기 시작하면 조회 스펙이 늘어날수록 엔티티가 점점 오염된다.

- `entity/model`: 저장과 상태 변화 중심
- `dto/response`: API 응답 형태 중심

초기에는 중복처럼 보여도, 나중에 필드 조합이 다양해질수록 분리 효과가 커진다.

### 4. 조회 전용 `repository` 분리 준비

`repository/table` 구조를 그대로 가져오는 건 현재 JPA + Querydsl 스택에서는 과하다.
대신 아래 정도가 실용적이다.

- `UserRepository`: Spring Data 기반 CRUD
- `UserQueryRepository`: Querydsl 기반 복잡 조회

즉 "저장소 추상화를 더 쪼개는 것"보다 "복잡 조회를 별도 타입으로 분리하는 것"만 가져오는 게 맞다.

### 5. 인증/보안 객체를 `auth` 도메인 안으로 더 모으기

`JwtTokenProvider`, refresh token 처리, 인증 필터처럼 인증 비즈니스에 가까운 것들은 공통 인프라보다 `auth` 도메인에 가깝다.

`global`에 남길 것:

- 공통 예외 처리
- 공통 응답 포맷
- 웹 설정
- 범용 애너테이션

도메인 귀속이 가능한 보안 객체는 `domain/auth`로 내리는 편이 구조를 읽기 쉽다.

### 6. `ddl-auto: update` 제거하고 Flyway 도입

이건 구조보다도 운영 품질 문제에 가깝다.

- 스키마 변경 이력이 명시적으로 남는다.
- 팀 개발에서 "누가 언제 어떤 DDL을 반영했는지" 추적 가능하다.
- 로컬, QA, 운영 DB를 같은 절차로 맞추기 쉽다.

실무 기준으로는 우선순위가 높다.

### 7. 로컬 실행 세팅 분리

추천 구성:

- `.env.example`
- `docker-compose-local.yml`
- `application-local.yml`
- `application-prod.yml`
- README에 로컬 실행 순서

실행 절차가 설정 파일 속 암묵지로 남아 있으면, 프로젝트가 커질수록 온보딩 비용이 커진다.

## 구조를 받쳐주는 애너테이션 설계

단순 패키지 분리만으로는 구조가 오래 유지되지 않는다.
코드에 "이 메서드/클래스의 의도"를 남겨 주는 얇은 애너테이션도 꽤 유용하다.

### `@InvalidateCache`

레퍼런스 코드:

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface InvalidateCache {
    String cacheName();
    String[] keys();
}
```

이 애너테이션 자체는 단순하다.
핵심은 "캐시 무효화가 필요한 쓰기 메서드"라는 의도를 서비스 메서드 선언부에 올려둘 수 있다는 점이다.

예를 들면:

- 유저 프로필 수정 후 `userProfile:{userId}` 캐시 삭제
- 알림 읽음 처리 후 `notificationBadge:{userId}` 캐시 삭제
- 구독 토픽 변경 후 `notifyTopic:{userId}` 캐시 삭제

장점:

- 캐시 삭제 로직이 서비스 본문에 흩어지지 않는다.
- AOP와 조합하면 일관된 후처리 규칙을 만들 수 있다.
- "어떤 write가 어떤 read 캐시를 깨는가"가 선언적으로 보인다.

주의할 점:

- `keys()`를 문자열로만 두면 오타에 취약하다.
- 키 규칙이 복잡하면 상수/키 팩토리와 같이 써야 한다.
- 캐시 무효화 타이밍은 트랜잭션 커밋 이후인지 반드시 정해야 한다.

즉, 이런 애너테이션은 "프레임워크를 멋있게 만드는 장식"이 아니라, 쓰기 로직과 캐시 후처리를 분리하는 문서화 장치로 보는 게 맞다.

### `@ApplicationEventListener`

레퍼런스 코드:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface ApplicationEventListener {
    @AliasFor(annotation = Component.class)
    String value() default "";
}
```

이것도 기능적으로는 `@Component`의 메타 애너테이션이다.
그런데 이름이 다르기 때문에 얻는 이점이 있다.

- 이 클래스가 일반 컴포넌트가 아니라 "애플리케이션 이벤트 리스너"라는 의도가 바로 드러난다.
- 코드 검색 시 이벤트 리스너를 한 번에 찾기 쉽다.
- 이벤트 처리기를 별도 패키지/정책으로 관리하기 좋다.

권장 사용 위치:

- 도메인 이벤트 후처리 리스너
- 캐시 후처리 리스너
- 알림 발송 리스너
- 외부 연동 트리거 리스너

특히 `@TransactionalEventListener`와 같이 쓰면, "언제 발행되고 언제 소비되는가"를 더 분명하게 만들 수 있다.

## 알림 구조는 별도 문서로 분리

알림 도메인은 조회, 토큰, 외부 발송, 이벤트 후처리까지 얽혀 있어서 구조화 일반론과 분리해서 보는 편이 낫다.

별도 정리:

- [Spring - 알림 구조 연구와 이벤트 기반 발송 분리](<Spring - 알림 구조 연구와 이벤트 기반 발송 분리.md>)

## 모범 구조 예시

현재 스프링 백엔드에서 비교적 무리 없이 가져갈 수 있는 예시는 이런 형태다.

```text
com.project
├─ global
│  ├─ config
│  ├─ response
│  ├─ exception
│  ├─ annotation
│  └─ utils
├─ domain
│  ├─ auth
│  │  ├─ controller
│  │  ├─ usecase
│  │  ├─ service
│  │  ├─ repository
│  │  ├─ dto
│  │  │  ├─ request
│  │  │  └─ response
│  │  ├─ entity
│  │  ├─ security
│  │  ├─ exception
│  │  └─ event
│  ├─ user
│  │  ├─ controller
│  │  ├─ usecase
│  │  ├─ service
│  │  ├─ repository
│  │  ├─ dto
│  │  ├─ entity
│  │  └─ exception
│  ├─ notification
│  │  ├─ controller
│  │  ├─ usecase
│  │  ├─ service
│  │  ├─ repository
│  │  ├─ dto
│  │  ├─ entity
│  │  ├─ event
│  │  ├─ listener
│  │  ├─ reader
│  │  └─ exception
│  └─ common
│     ├─ outbox
│     └─ cache
└─ infrastructure
   ├─ persistence
   ├─ redis
   ├─ messaging
   └─ external
```

핵심은 세 가지다.

- 공통 인프라는 `global`에 최소한만 둔다.
- 비즈니스는 `domain/<도메인명>` 아래로 몰아넣는다.
- 외부 시스템 연동 구현체는 `infrastructure`에서 관리한다.

### `global`

여기는 정말 공통인 것만 둔다.

- `config`: 웹, 시큐리티, Jackson, Swagger 설정
- `response`: `ApiResponse`, 공통 응답 래퍼
- `exception`: 전역 예외 처리, 공통 예외 코드
- `annotation`: 범용 메타 애너테이션
- `utils`: 도메인에 귀속되지 않는 순수 유틸

주의할 점은 `global`이 편하다고 해서 도메인 로직까지 넣기 시작하면 결국 다시 거대 패키지가 된다는 점이다.

### `domain/<name>`

도메인마다 같은 템플릿을 유지하는 게 중요하다.

예를 들어 `auth`는 이렇게 본다.

- `controller`: HTTP 입구
- `usecase`: 로그인, 재발급 같은 요청 단위 흐름 조합
- `service`: 토큰 발급, 비밀번호 검증 같은 도메인 규칙
- `repository`: 저장소 접근
- `dto`: 요청/응답 스펙
- `entity`: JPA 엔티티
- `security`: 인증 도메인에 귀속되는 필터, provider, principal
- `event`: 인증 관련 도메인 이벤트

이렇게 두면 예전처럼 `global/security`, `global/filter`에 퍼뜨리는 것보다 책임이 훨씬 선명해진다.

### `notification` 도메인 예시

알림은 보통 금방 커지기 때문에 처음부터 조금 분리해 두는 게 낫다.

```text
notification
├─ controller
├─ usecase
├─ service
│  ├─ NotificationService
│  ├─ NotificationSendService
│  └─ TokenService
├─ repository
├─ dto
├─ entity
├─ event
├─ listener
├─ reader
└─ exception
```

역할은 보통 이렇게 나뉜다.

- `NotificationUseCase`: 알림 생성 요청과 발송 흐름 orchestration
- `NotificationService`: 알림 엔티티 생성, 읽음 처리, 상태 전이
- `NotificationSendService`: FCM/APNs 등 외부 발송
- `TokenService`: 디바이스 토큰 저장/갱신
- `listener`: `@TransactionalEventListener` 기반 후처리
- `reader`: 조회 조합, 검증 보조 객체

### `infrastructure`

이 레이어는 "기술 구현 세부사항"을 담는 곳이다.

- `persistence`: Querydsl 설정, JPA 설정, 커스텀 구현체
- `redis`: RedisTemplate, 캐시 키 전략, 분산락
- `messaging`: Kafka, SQS, 이벤트 발행기
- `external`: FCM, OAuth, 외부 API 클라이언트

중요한 건 도메인 서비스가 외부 SDK에 바로 강하게 묶이지 않게 하는 것이다.
예를 들어 FCM 연동이 있다면 도메인에서는 "알림 발송 포트"를 보고, 실제 Firebase 구현은 `infrastructure/external`에 두는 방식이 더 오래 버틴다.

## 패키지 배치 기준

헷갈릴 때는 아래 기준으로 판단하면 된다.

- 요청 하나를 끝내기 위한 흐름 조합이면 `usecase`
- 도메인 규칙과 상태 변화면 `service`
- 저장 쿼리면 `repository`
- 외부 시스템 SDK/클라이언트면 `infrastructure`
- 여러 도메인에서 공통으로 쓰는 범용 설정이면 `global`

이 기준이 있으면 "이 클래스 어디 둬야 하지?"에서 덜 흔들린다.

## 처음부터 다 옮기지 않는 방법

리팩터링은 한 번에 끝내려 하면 보통 실패한다.

추천 순서는 이렇다.

1. 새 도메인부터 `controller/usecase/service/repository/dto/entity` 템플릿 적용
2. `auth`처럼 자주 바뀌는 도메인부터 `global` 의존을 줄이기
3. 알림/인증처럼 비즈니스와 인프라가 섞인 영역부터 `event`, `listener`, `external` 분리
4. 마지막에 공통 애너테이션, 캐시, outbox 같은 횡단 관심사 정리

즉 기존 코드를 전부 뜯어고치기보다, 변경이 많은 곳부터 새 구조로 유도하는 편이 현실적이다.

## 가져오되 그대로 복제하지는 말아야 할 것

- `repository/table` 구조 자체
- 너무 얇은 서비스 남발
- 현재 스택과 맞지 않는 jOOQ 중심 설계

구조는 항상 현재 스택과 팀 크기에 맞춰서 번역해서 가져와야 한다.

## 우선순위 정리

실제 적용 우선순위는 이 정도가 적당해 보인다.

1. `usecase` 계층 추가
2. 도메인 패키지 템플릿 통일
3. 인증 관련 클래스의 `domain/auth` 재배치
4. Flyway 도입
5. Querydsl 조회 전용 repository 분리
6. 알림/이벤트/토큰 책임 분리
7. `@InvalidateCache` 같은 선언적 후처리 애너테이션 검토

## 참고 링크

- [InvalidateCache.java](https://github.com/MopleTeam/Mople-Backend/blob/main/src/main/java/com/mople/core/annotation/cache/InvalidateCache.java)
- [ApplicationEventListener.java](https://github.com/MopleTeam/Mople-Backend/blob/main/src/main/java/com/mople/core/annotation/event/ApplicationEventListener.java)
- [notification/service](https://github.com/MopleTeam/Mople-Backend/tree/main/src/main/java/com/mople/notification/service)
