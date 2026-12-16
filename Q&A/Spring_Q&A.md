# Spring & JPA

## JPA

<details>
<summary>N+1 문제란 무엇이고 어떻게 해결하나요?</summary>

<hr>

목록을 1번 조회한 뒤, 각 행의 연관관계에 접근할 때마다 쿼리가 N번 더 나가는 문제다.

- 즉시 로딩(EAGER)은 해결책이 아니다. 쿼리가 나가는 시점만 앞당겨진다
- fetch join, `@EntityGraph`: 연관 데이터를 함께 조회
- batch size: 연관 데이터를 `IN` 절로 묶어 조회
- DTO 프로젝션: 필요한 컬럼만 조회. JPQL 문자열 오류는 실행 시점에 드러날 수 있음

<hr>
</details>
