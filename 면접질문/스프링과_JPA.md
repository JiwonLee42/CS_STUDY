# 스프링과 JPA

## Spring 기본

<details>
<summary>Spring과 Spring Boot의 차이는?</summary>

<hr>

Spring은 IoC/DI, AOP, 트랜잭션 추상화를 제공하는 프레임워크이고, Spring Boot는 그 위에서 설정 부담을 줄여 바로 실행할 수 있게 만든 도구

- **자동 설정**: 클래스패스의 라이브러리와 설정 값을 보고 필요한 빈(EntityManagerFactory, 트랜잭션 매니저 등)을 만듦. 같은 빈을 직접 등록하면 자동 설정은 물러남
- **스타터 의존성**: 함께 쓰는 라이브러리를 묶어 제공
- **내장 서버**: 톰캣이 포함되어 `main` 메서드 실행만으로 서버가 뜸. 순수 Spring 웹 애플리케이션은 서버를 따로 준비
- `@Transactional`은 Spring Framework의 기능. Boot 없이 쓰려면 트랜잭션 매니저 등을 직접 설정
- `@SpringBootApplication` = `@ComponentScan` + `@Configuration` + `@EnableAutoConfiguration`

<hr>
</details>

## JPA

<details>
<summary>N+1 문제란 무엇이고 어떻게 해결하나요?</summary>

<hr>

목록을 1번 조회한 뒤, 각 행의 연관관계에 접근할 때마다 쿼리가 N번 더 나가는 문제다.

예: 팀 10개를 조회(1번)한 뒤 반복문에서 각 팀의 멤버에 접근하면 10번이 더 나가 총 11번이 된다. 중복 데이터가 있어서 생기는 문제가 아니다.

- 즉시 로딩(EAGER)은 해결책이 아니다. 쿼리가 나가는 시점만 앞당겨진다
- fetch join, `@EntityGraph`: 연관 데이터를 함께 조회
- batch size: 연관 데이터를 `IN` 절로 묶어 조회
- DTO 프로젝션: 필요한 컬럼만 조회. JPQL 문자열 오류는 실행 시점에 드러날 수 있음

<hr>
</details>

<details>
<summary>N+1 해결 방법(fetch join, @EntityGraph, batch size, DTO 프로젝션)을 비교해주세요.</summary>

<hr>

네 가지 모두 쿼리 수를 줄이지만, 컬렉션 페이징 가능 여부와 엔티티 조회 여부가 달라 상황에 맞게 골라 씀

- **fetch join**: 연관 엔티티와 컬렉션을 한 번의 쿼리로 즉시 로딩함. 추가 쿼리가 없는 대신 컬렉션(`OneToMany`)에 페이징을 적용하면 메모리에서 페이징하게 되고, 컬렉션을 여러 개 동시에 fetch join하면 예외가 발생할 수 있으며, 데이터 중복도 처리해야 함
- **`@EntityGraph`**: 선언적으로 left outer join으로 함께 조회함. 복잡한 조건 제어와 페이징에 한계가 있고, 컬렉션에 페이징하면 마찬가지로 메모리에서 처리해 OOM 위험이 있음. 외부 조인으로 고정이라 내부 조인으로 바꿀 수 없음
- **batch size** (`default_batch_fetch_size`): 지연 로딩을 유지하면서 `IN` 절로 묶어 조회해 쿼리 수를 N번에서 N/batch_size번으로 줄임. 컬렉션 페이징과 함께 쓸 수 있음
- **DTO 프로젝션**: 필요한 컬럼만 조회해 성능과 메모리 효율이 높음. 엔티티가 아니라서 더티 체킹은 불가능하므로 조회 전용 API에 적합함

<hr>
</details>

## Spring MVC

<details>
<summary>Spring MVC의 요청 처리 흐름(DispatcherServlet)을 설명해주세요.</summary>

<hr>

- 전체 순서: Filter 체인 → DispatcherServlet(프런트 컨트롤러) → HandlerMapping → Interceptor `preHandle` → HandlerAdapter → 컨트롤러 → 반환 처리 → `postHandle`(→ `afterCompletion`)
- HandlerMapping이 요청 URL에 맞는 핸들러(컨트롤러 메서드)를 찾고, HandlerAdapter가 ArgumentResolver로 파라미터를 바인딩해 핸들러를 실행
- 컨트롤러는 비즈니스 로직을 호출해 결과를 받고, 모델에 뷰에 쓸 데이터를 담음
- 반환 처리: `@ResponseBody`·`@RestController`면 HttpMessageConverter가 JSON으로 직렬화해 응답 본문에 씀(뷰 없음). 뷰 이름을 반환하면 ViewResolver가 뷰를 찾아 렌더링
- Filter는 서블릿 컨테이너 레벨이라 스프링 빈 접근이 어렵고, Interceptor는 스프링 컨텍스트 안이라 빈 접근이 가능

<hr>
</details>

<details>
<summary>@Controller와 @RestController의 차이는?</summary>

<hr>

- `@Controller`: 문자열을 반환하면 뷰 이름으로 보고 `ViewResolver`가 화면을 찾음. JSON을 내려주려면 `@ResponseBody`가 필요
- `@RestController`: `@Controller` + `@ResponseBody`. 반환 객체를 `HttpMessageConverter`가 JSON 등으로 변환하며 REST API에 사용

<hr>
</details>
