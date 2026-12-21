---
publish: false
---
# Spring Security - depromeet Auth, Token, OAuth 로그인 레퍼런스

기준 코드: `depromeet/18th-team1-BE` `dev` 브랜치, 확인일 `2026-05-28`

## 개념

이 구현은 `OAuth2/OIDC 로그인 + JWT Access Token + DB 저장형 Refresh Token` 조합이다.

- 소셜 로그인 성공 시 서버가 자체 `refresh token`을 발급한다.
- `refresh token`은 `HttpOnly` 쿠키로 내려준다.
- `access token`은 `/auth/refresh` 응답 body로 내려준다.
- 보호 API는 `Authorization: Bearer {accessToken}`으로 인증한다.
- 서버는 `users`, `refresh_tokens` 테이블을 직접 다루고, JPA 엔티티 대신 `jOOQ + immutable data class`를 사용한다.

## 왜 이 구성이 괜찮은가

이 구조는 브라우저/앱 로그인 흐름과 API 인증 흐름을 분리한다.

- 소셜 로그인은 Spring Security의 OAuth2 로그인 기능에 맡긴다.
- 실제 서비스 인증은 서버가 발급한 자체 JWT로 통일한다.
- `refresh token`을 쿠키에 넣어 브라우저 저장 부담을 줄이고, `access token`은 짧게 가져가서 노출 리스크를 줄인다.
- `refresh token` 원문을 DB에 저장하지 않고 해시만 저장해서 탈취 피해를 줄인다.

## 전체 흐름

1. 클라이언트가 `/oauth2/authorization/{provider}`로 로그인 시작
2. Spring Security가 공급자 인증 완료
3. `CustomOAuth2UserService` 또는 `CustomOidcUserService`가 provider 응답을 `OAuthUserProfile`로 정규화
4. `UserRepository.upsertOAuthUser()`가 `(provider, provider_id)` 기준으로 유저를 생성 또는 복구
5. `JwtIssueSuccessHandler`가 `refresh token`을 발급하고 쿠키로 저장한 뒤 프론트 callback URL로 redirect
6. 프론트는 필요 시 `/auth/refresh`를 호출해 `access token`을 발급받음
7. 보호 API 호출 시 `JwtAuthenticationFilter`가 `access token`을 검증하고 `AuthenticatedUser(id)`를 principal로 세팅

## Auth에서 바로 참고할 점

### 1. API 인증과 소셜 로그인 책임을 분리했다

`SecurityConfig`를 보면 인증 방식이 두 층으로 나뉜다.

- 로그인 진입과 callback은 Spring Security OAuth2 login이 담당
- 이후 API 인증은 `JwtAuthenticationFilter`가 담당

이 패턴은 실무에서 꽤 유용하다. 소셜 공급자별 access token이나 user info를 서비스 전체에 끌고 다니지 않고, 내부 인증 포맷을 JWT 하나로 고정할 수 있기 때문이다.

## Token에서 참고할 점

### 1. Access / Refresh의 역할을 아주 명확히 나눴다

`JwtTokenProvider`는 claim을 최소화했다.

- `sub`: 사용자 ID
- `jti`: 토큰 고유 ID
- `type`: `access` 또는 `refresh`

토큰에 닉네임, 권한, provider 정보 같은 변동 가능 필드를 넣지 않았다. 이러면 토큰 발급은 단순해지고, 사용자 상태 검증은 항상 서버 현재값을 기준으로 할 수 있다.

특히 `JwtAuthenticator`가 토큰 검증 뒤 `userService.validateAuthenticatableUser()`를 다시 호출하는 점이 좋다. 토큰이 아직 살아 있어도 탈퇴/차단 사용자는 막을 수 있다.

### 2. Refresh Token 원문 대신 해시를 저장한다

`RefreshTokenService.issue()`와 `rotate()`는 DB에 `token_hash`만 저장한다. 이건 다른 프로젝트에서도 바로 가져갈 만하다.

- DB 유출 시 refresh token 원문 노출을 막을 수 있다.
- 조회는 `sha-256(token)`으로 수행하면 된다.

JWT 자체는 서명 검증으로 진위를 확인하고, DB는 "이 토큰이 현재도 서버가 인정하는 토큰인가"를 확인하는 용도로 쓴다.

### 3. Refresh Token rotation을 적용했다

`/auth/refresh`가 호출되면:

- 기존 refresh token 검증
- DB 저장 토큰 조회
- 새 refresh token 재발급
- 기존 row의 `token_hash`를 새 값으로 교체

즉, refresh token을 계속 재사용하지 않는다. 재사용 가능한 장기 토큰보다 훨씬 안전하다.

### 4. DB에 없는 refresh token이 들어오면 전부 로그아웃시킨다

`findStoredTokenOrDeleteAll()`가 인상적이다.

- JWT 형식은 맞는데 DB에 없으면
- 해당 사용자 refresh token을 전부 삭제하고
- `INVALID_REFRESH_TOKEN`을 던진다

이건 "탈취된 예전 refresh token 재사용" 상황을 보수적으로 대응하는 방식이다. UX는 조금 손해지만 보안 우선 서비스에는 괜찮다.

주의할 점도 있다.

- 정상적인 다중 기기 환경에서는 한 기기 문제로 전체 세션이 끊길 수 있다.
- 그래서 서비스 성격에 따라 `현재 디바이스만 revoke`로 바꿀지 판단해야 한다.

## 소셜 로그인에서 참고할 점

### 1. Provider 응답을 바로 User로 만들지 않고 중간 프로필로 정규화한다

`CustomOAuth2UserService`, `CustomOidcUserService`는 바로 DB를 만지지 않고 먼저 `OAuthUserProfile`로 변환한다.

- Kakao, Google 응답 차이를 Auth 계층에서 흡수
- User 도메인은 통일된 입력만 받음

이 방식이 좋다. 공급자별 JSON 구조 파싱 책임과 사용자 저장 책임이 분리되기 때문이다.

### 2. nickname 정규화 정책이 실전적이다

닉네임은:

- 공백 제거
- 최대 길이 15자
- 없으면 `google123456`, `kakao123456` 형태 fallback

DB 제약(`nickname` 길이, 공백 금지)과 애플리케이션 정규화 정책이 맞물려 있다. 이런 규칙은 꼭 한쪽에만 두지 말고, "애플리케이션에서 먼저 정리 + DB에서 최종 방어" 구조로 가는 게 낫다.

### 3. Google은 OIDC, Kakao는 일반 OAuth2로 처리한다

Google은 `CustomOidcUserService`, Kakao는 `CustomOAuth2UserService`를 사용한다. 공급자 성격에 맞춰 진입점을 나눈 점이 깔끔하다.

- OIDC 지원 공급자: `sub`, `email`, `fullName` 같은 표준 claim 활용
- 비표준 공급자: attributes map에서 직접 파싱

소셜 로그인 확장 시에도 이 패턴을 그대로 복제하면 된다.

## 엔티티 생성 방식에서 참고할 점

### 1. JPA 엔티티 생성 패턴이 아니라, Repository Upsert 패턴이다

이 프로젝트는 `User`를 JPA 엔티티로 두지 않는다. `data class User`는 읽기 모델에 가깝고, 생성/수정은 `UserRepository` SQL이 책임진다.

- 생성 입력은 `OAuthUserProfile`
- 생성/복구는 `upsertOAuthUser()`
- 상태 초기화(`ACTIVE`), `deleted_at = null`, `last_login_at` 갱신까지 한 번에 처리

즉, "엔티티 생성 메서드"보다 "저장 시나리오 중심 SQL"에 가깝다.

이 방식이 맞는 경우:

- 도메인 상태가 단순함
- 생성 경로가 명확함
- JPA 영속성 컨텍스트보다 SQL 통제가 더 중요함

이 방식이 아쉬운 경우:

- 도메인 규칙이 많아져서 Repository가 비대해질 때
- 상태 전이 규칙을 모델 메서드로 묶고 싶을 때

### 2. 회원가입과 재가입 복구를 같은 upsert에 묶었다

`onConflict(provider, provider_id)` 이후:

- `status = ACTIVE`
- `deleted_at = null`
- `last_login_at`, `updated_at` 갱신

즉, 같은 소셜 계정으로 다시 로그인하면 "신규 생성"이 아니라 "기존 계정 복구 + 재로그인 처리"가 된다. 재가입/복구 정책이 명확한 서비스면 이 패턴이 꽤 좋다.

다만 실무에서는 먼저 정해야 한다.

- 탈퇴 후 재가입을 허용할 것인지
- 이전 데이터 복구 범위는 어디까지인지
- 법적/운영 정책상 soft delete 복구가 가능한지

## 다른 도메인에서도 참고할 점

### 1. Principal을 최소 객체로 유지한다

`AuthenticatedUser(id)`만 principal에 넣고, 컨트롤러에서 `@AuthenticationPrincipal`로 받는다.

- 컨트롤러는 인증 객체 구조를 단순하게 유지할 수 있다.
- 실제 사용자 상세 조회는 UseCase/Service에서 다시 한다.

다른 도메인도 이 패턴을 쓰면 인증 정보와 조회 모델이 덜 결합된다.

### 2. UseCase는 트랜잭션 경계, Service는 실제 도메인 처리

`RefreshTokenUseCase`, `OAuthUserUseCase`, `UserUseCase`는 트랜잭션 경계를 잡고, 실제 로직은 `Service`에 둔다.

완전히 복잡한 CQRS는 아니지만, Controller에서 Service를 직접 두드리는 것보다 흐름이 정돈된다.

### 3. DB 마이그레이션 제약을 적극적으로 건다

`users`, `refresh_tokens` 테이블에:

- provider enum check
- nickname check
- `(provider, provider_id)` unique
- `token_hash` unique
- `(user_id, device_id)` unique

같은 제약을 애플리케이션 코드에서만 처리하지 않고 DB에 박아 둔 점이 좋다.

## 트레이드오프

### 장점

- 인증 흐름이 단순하고 프론트 연동이 쉽다
- 소셜 로그인 공급자 의존성이 서비스 내부로 번지지 않는다
- refresh token 탈취 대응이 보수적이다
- JPA 없이도 인증/회원 도메인을 빠르게 구현할 수 있다

### 단점

- `device_id`를 서버에서 랜덤 생성만 하고 클라이언트와 연결하지 않아 "실제 디바이스 세션 관리"로 확장되진 않는다
- 권한/역할 모델이 생기면 현재 `AuthenticatedUser(id)`만으로는 부족할 수 있다
- User 상태 변경 규칙이 많아지면 Repository upsert가 비대해질 수 있다
- refresh token 쿠키 path가 `/api/auth`라서 BFF/게이트웨이 구조가 바뀌면 재조정이 필요하다

## 실무에서 가져갈 만한 포인트 요약

- 소셜 로그인 성공 후 내부 JWT를 다시 발급하는 2단 구조
- refresh token 원문 미저장, 해시 저장
- refresh token rotation
- 사용자 상태 재검증
- provider 응답 정규화 DTO 도입
- DB constraint와 애플리케이션 정규화 정책 동시 적용
- Repository upsert로 가입/복구 정책 일관화

## 주의할 점

- 모바일 앱까지 포함하면 cookie 기반 refresh 전략을 그대로 쓸지 먼저 정해야 한다.
- 다중 기기 세션 관리가 필요하면 `device_id`를 클라이언트 식별자와 연결하고, 디바이스별 revoke API가 추가되어야 한다.
- 현재 JWT claim이 최소 구성이라 권한/테넌트 정보가 필요해지는 순간 인증 모델을 다시 설계해야 한다.
- `SessionCreationPolicy.IF_REQUIRED`는 OAuth 로그인에는 편하지만, 완전한 stateless API를 원하면 왜 필요한지 팀 합의가 있어야 한다.

## 자주 하는 실수

- provider 응답 파싱과 user 저장 로직을 한 클래스에 섞기
- refresh token 원문을 그대로 DB에 저장하기
- access token만 검증하고 사용자 상태를 다시 보지 않기
- provider별 nickname/이메일 null 가능성을 무시하기
- 재로그인 시 soft delete 계정을 어떻게 처리할지 정책 없이 upsert만 넣기

## 관련 개념

- Spring Security OAuth2 Login
- OIDC UserService
- JWT rotation
- token revocation
- jOOQ upsert
- soft delete 복구 정책

## 참고 링크

- [auth 폴더](https://github.com/depromeet/18th-team1-BE/tree/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth)
- [SecurityConfig](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth/config/SecurityConfig.kt)
- [JwtTokenProvider](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth/token/JwtTokenProvider.kt)
- [RefreshTokenService](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth/service/RefreshTokenService.kt)
- [CustomOAuth2UserService](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth/oauth/CustomOAuth2UserService.kt)
- [CustomOidcUserService](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/auth/oauth/CustomOidcUserService.kt)
- [UserRepository](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/kotlin/com/firstpenguin/app/domain/user/repository/UserRepository.kt)
- [V1__create_users_table.sql](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/resources/db/migration/V1__create_users_table.sql)
- [V2__create_refresh_tokens_table.sql](https://github.com/depromeet/18th-team1-BE/blob/dev/app/src/main/resources/db/migration/V2__create_refresh_tokens_table.sql)
