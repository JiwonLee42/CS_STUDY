# Database

## 인덱스와 성능

<details>
<summary>클러스터형 인덱스와 보조 인덱스는 무엇이 다른가요? 보조 인덱스 조회는 왜 한 번 더 찾아가나요?</summary>

<hr>

InnoDB 기준.

- **클러스터형**: 리프 노드에 행 데이터 자체가 있고 PK 순서로 저장. 테이블당 1개
- **보조**: 리프 노드에 인덱스 키와 PK 값이 있음. 여러 개 생성 가능

보조 인덱스에서 PK를 얻은 뒤 클러스터형 인덱스를 다시 탐색해야 나머지 컬럼을 읽는다(트리를 두 번 탄다). 필요한 컬럼이 인덱스에 모두 있으면(커버링 인덱스) 재탐색이 없다.

<hr>
</details>

<details>
<summary>인덱스가 있는데도 옵티마이저가 풀스캔을 선택하는 경우는?</summary>

<hr>

- 조건에 걸리는 행이 너무 많을 때: 행마다 테이블을 다시 찾는 랜덤 I/O보다 순차 풀스캔이 저렴
- 인덱스 컬럼에 함수·연산·암묵적 형변환이 걸렸을 때
- 통계가 낡아 행 수를 잘못 추정할 때 → `ANALYZE TABLE`로 갱신

카디널리티는 서로 다른 값의 개수다. `EXPLAIN ANALYZE`로 예상 행 수와 실제 행 수를 비교해 원인을 확인한다.

<hr>
</details>

<details>
<summary>배포 없이 빠르던 쿼리가 갑자기 느려지면 어떻게 원인을 좁히나요?</summary>

<hr>

1. 그 쿼리만 느린지, DB 전체가 느린지 확인 (CPU, I/O, 커넥션)
2. 락 대기와 긴 트랜잭션 확인 (`SHOW PROCESSLIST`, `sys.innodb_lock_waits`)
3. `EXPLAIN ANALYZE`로 실행계획 확인
4. 데이터 증가·분포 변화로 통계가 낡았는지 확인

커넥션 풀이 고갈되면 쿼리를 보내기 전 연결을 기다리는 것이므로 구분해야 한다. 대응은 임시 조치(문제 세션 종료)와 근본 조치(인덱스·쿼리 수정)로 나눈다.

<hr>
</details>

<details>
<summary>오타를 허용하는 한글 검색에 자모 분해 + pg_trgm GIN 인덱스를 쓰는 이유는?</summary>

<hr>

- `pg_trgm`은 문자열을 3글자 조각으로 나눠 겹치는 정도로 유사도를 계산
- 한글은 음절 그대로면 오타 하나에 조각이 크게 달라지므로, NFD로 자모 분해해 겹치는 부분을 늘림
- B-tree는 정렬 순서 기반이라 중간이 틀린 문자열은 좁히지 못함. GIN은 조각마다 그 조각이 든 행을 기록하는 역인덱스
- 표현식 인덱스는 쿼리도 같은 식을 써야 적용됨
- 한계: 짧은 단어는 오타 하나에 유사도가 크게 떨어지고, 의미가 같은 다른 단어(계란·달걀)는 못 찾음. Elasticsearch보다 형태소 분석과 랭킹이 약한 대신 별도 인프라와 동기화가 필요 없음

<hr>
</details>

## 트랜잭션

<details>
<summary>트랜잭션 격리 수준 4단계와 이상 현상을 설명해주세요.</summary>

<hr>

| 격리 수준 | 발생 가능한 대표 현상 |
|---|---|
| READ UNCOMMITTED | Dirty Read: 커밋 전 데이터를 읽음 |
| READ COMMITTED | Non-repeatable Read: 같은 행을 다시 읽으면 값이 다름 |
| REPEATABLE READ | Phantom Read: 다시 조회하면 행이 늘거나 줄어듦 |
| SERIALIZABLE | 없음. 대신 동시성이 크게 떨어짐 |

MySQL InnoDB의 REPEATABLE READ는 MVCC와 Gap Lock으로 Phantom Read를 상당 부분 막는다(전부는 아님).

<hr>
</details>

<details>
<summary>MVCC란?</summary>

<hr>

MVCC(Multi-Version Concurrency Control)는 데이터의 이전 버전을 남겨 읽는 쪽에는 스냅샷을 보여줘서, **읽기와 쓰기가 서로 막지 않게** 하는 동시성 제어 방식이다. InnoDB는 undo log로 이전 버전을 만든다.

- READ COMMITTED: SELECT마다 새 스냅샷
- REPEATABLE READ: 트랜잭션의 첫 읽기 때 만든 스냅샷을 유지
- READ UNCOMMITTED: 스냅샷 없이 최신 값을 읽음
- 쓰기끼리는 여전히 행 락으로 막음
- 오래된 버전은 정리(purge)가 필요해서, 긴 트랜잭션은 undo log를 쌓이게 함

**관련 개념**
- 비관적 락: 충돌이 잦다고 보고 `SELECT ... FOR UPDATE`로 잠금. `NOWAIT`는 이미 잠겨 있으면 바로 에러
- 낙관적 락: 충돌이 드물다고 보고 수정 시점에 버전을 검사. 충돌은 애플리케이션이 처리

<hr>
</details>

## 설계와 저장소 선택

<details>
<summary>RDBMS와 NoSQL의 차이를 설명해주세요.</summary>

<hr>

| 구분 | RDBMS | NoSQL |
|---|---|---|
| 모델 | 테이블과 관계(기본키·외래키) | key-value, document, graph 등 |
| 스키마 | 고정 | 유연 |
| 강점 | ACID, 정합성, 정규화로 중복 감소 | 수평 확장, 단순 조회의 빠른 응답 |
| 비용 | 수평 확장이 어려움 | 중복 저장, 복잡한 관계 처리가 어려움 |

조회 방식은 NoSQL 제품마다 다르다. 둘은 대체재가 아니라 함께 쓰기도 한다.

<hr>
</details>

<details>
<summary>쿼리 튜닝 효과가 작을 때 캐시를 도입하는 판단과, 로컬 캐시 대신 Redis를 쓰는 이유는?</summary>

<hr>

- 쿼리 한 건이 이미 밀리초 단위라면, 문제는 속도가 아니라 **같은 집계를 요청마다 반복하는 것**. cache-aside로 반복 집계를 DB에서 분리
- 블루그린 배포는 컨테이너가 새로 떠서 로컬 캐시가 비는 cold start가 생김. Redis는 배포와 무관하게 유지
- 대가: 네트워크 왕복 비용, Redis 장애 시 DB로 폴백하는 설계 필요

<hr>
</details>
