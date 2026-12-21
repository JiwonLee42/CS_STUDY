# 백엔드 목차

백엔드 분야는 실무 적용 관점이 강한 주제를 정리합니다.

## 하위 주제

- `infra/`
- `spring/`
- `jpa/`
- `redis/`
- `kafka/`
- `msa/`
- `kubernetes/`
- `reference/`

## Infra

- [backend infra index](infra/README.md)
- [Spring Boot - Micrometer OTLP 메트릭 수집 파이프라인](<infra/Spring Boot - Micrometer OTLP 메트릭 수집 파이프라인.md>)
- [Testcontainers - PostgreSQL 통합 테스트 환경 도입](<infra/Testcontainers - PostgreSQL 통합 테스트 환경 도입.md>)
- [Backend - 운영 가능한 인프라 구조로 개선하기](<infra/Backend - 운영 가능한 인프라 구조로 개선하기.md>)

## 스프링

- [Spring Data - Page, Slice, Cursor Pagination 선택 기준](<spring/Spring Data - Page, Slice, Cursor Pagination 선택 기준.md>)
- [Spring - 알림 구조 연구와 이벤트 기반 발송 분리](<spring/Spring - 알림 구조 연구와 이벤트 기반 발송 분리.md>)
- [Spring - 도메인 중심 패키지 구조화와 이벤트, 캐시, 알림 분리](<spring/Spring - 도메인 중심 패키지 구조화와 이벤트, 캐시, 알림 분리.md>)
- [Spring - Async , 스프링 비동기 처리](<spring/Spring - Async , 스프링 비동기 처리.md>)
- [Spring Batch - 대량 데이터 처리와 Report 생성 배치 도입](<spring/Spring Batch - 대량 데이터 처리와 Report 생성 배치 도입.md>)

## JPA

- [JPA - 영속성 컨텍스트의 작동 원리](<jpa/JPA - 영속성 컨텍스트의 작동 원리.md>)
- [JPA - @EmbeddedId와 @MapsId는 언제 쓰는가](<jpa/JPA - @EmbeddedId와 @MapsId는 언제 쓰는가.md>)

## Reference

- [Backend - 개발 환경 표준화와 CI 게이트, AI 협업 가드레일 레퍼런스](<reference/Backend - 개발 환경 표준화와 CI 게이트, AI 협업 가드레일 레퍼런스.md>)
- [Spring Security - depromeet Auth, Token, OAuth 로그인 레퍼런스](<reference/Spring Security - depromeet Auth, Token, OAuth 로그인 레퍼런스.md>)

## 문서 작성 포인트

- 왜 이 기술을 도입하는지 먼저 적는다.
- 성능, 확장성, 운영 복잡도 장단점을 함께 적는다.
- "실무에서는", "주의할 점", "자주 하는 실수"를 빠뜨리지 않는다.
