---
date: 2026-05-21
---
## 1. 배치작업
배치작업, 스케줄러 도입 
- 매일 스케줄러를 돌려서 사용 안되는 FCM 토큰 삭제
- 매일 스케줄러 돌려서 사용자의 3개월 지난 알림 삭제

토큰 정책 - 새로 발급되는 경우
- 장기간 앱 미사용
- 앱 데이터 초기화(설정,앱,데이터 삭제)
- 기기 변경
- 장기간 앱 미사용(보통 270일)

기술 선택
- 스케줄러, 스프링 배치 선택
검증 방법
- 사용자 생성
- 새벽 1-2시에 실행되도록 하는 스케줄러를 돌려서 성능 테스트

## 2. 테스트코드 작성

- 현재 브로드캐스트 알림은 여러 사용자에게 실제로 발송 요청이 나가는지에 대한 테스트가 안됨
- 알림 서비스들 테스트 필요, 리스너 테스트 필요 
- 관리자 알림 등록 통합 테스트 
## 3. 리팩토링
- 알림 서비스 분리

## 4. 추가 투두
- 알림을 다른 도메인과 연결
- 관리자 알림 등록의 경우 어드민 권한일때만 되도록 수정


### 배치작업 종류에 대한 결정

| 대상                      | 추천 방식      | 이유                                                    |
| ----------------------- | ---------- | ----------------------------------------------------- |
| User 생명주기 배치            | Chunk      | 유저별 상태 판단, 단계 전환, 후처리 가능성이 큼                          |
| Alarm/UserAlarm 정리 배치   | Tasklet    | bulk delete 성격이고 set-based SQL로 표현 가능                 |
| UsersFcmToken 정리 배치     | Tasklet    | 장기 미사용 토큰 정리라 DB 기준 일괄 삭제가 자연스러움                      |
| 관리자 브로드캐스트 UserAlarm 생성 | 우선 Tasklet | 대상 유저 조건이 SQL로 걸리면 INSERT ... SELECT로 한 번에 fan-out 가능 |
| 큐레이션                    | Chunk      |                                                       |

### Chunk 기반 배치 Reader 선택 

|Reader|실제 조회 방식|삭제 배치 적합성|DB 연결 점유|QueryDSL 활용|구현 난이도|비고|
|---|---|---|---|---|---|---|
|RepositoryItemReader|OFFSET 기반 페이지 조회|낮음|길게 점유하지 않음|직접 활용 어려움|가장 낮음|repository 메서드 재사용용, 단순 배치에 적합|
|JpaPagingItemReader|OFFSET 기반 페이지 조회|낮음|길게 점유하지 않음|직접 JPQL 작성, QueryDSL 직접 사용은 어려움|낮음|JPA 엔티티 기반 paging|
|JdbcPagingItemReader|OFFSET 기반 페이지 조회|낮음|길게 점유하지 않음|없음|낮음|SQL 직접 제어 가능|
|JpaCursorItemReader|DB cursor/result set streaming|중간|오래 점유함|없음|낮음|JPA 엔티티 스트리밍, 영속성 컨텍스트 관리 필요|
|JdbcCursorItemReader|DB cursor/result set streaming|중간|오래 점유함|없음|중간|JDBC 직접 매핑, JPA보다 가벼움|
|Custom QueryDSL NoOffset Reader|lastId 기반 keyset/no-offset 조회|높음|길게 점유하지 않음|가능|중간|삭제/상태변경 배치에 가장 적합|
- 초기에 RepositoryItemReader가 삭제 작업에 구현이 간단하고, 단순 배치에 적잡하다고 생각하여 선택
- OFFSET 기반이라 뒤로 갈수록 수가 커지기 때문에 속도가 느려짐
- 삭제 작업에 있어서는 QueryDSL을 사용한 lastId 기반 keyset, no-offset 조회가 제일 적합하다고 판단
- OFFSET 기반의 단점
	- OFFSET 기반은 삭제하면서 읽을 때 기준이 흔틀릴 수 있음, 단순 조회용으로는 페이지 번호로 조회를 하는 것이라 적합한데, 앞 페이지를 읽고 삭제한 뒤에 2페이지를 읽으면 앞 데이터가 줄어서 일부 대상을 건너뛸 수 있음
	- 위와 같은 이유로 RepositoryItemReader, JpaPagingItemReader, JdbcPagingItemReader 방식 모두 OFFSET 기반이므로 삭제 배치에 약할 수 있음
- CURSOR 기반의 단점
	- 한 번 쿼리한 결과 집합을 순차적으로 읽으므로, OFFSET을 계산해서 밀리는 단점은 없음
	- DB 커넥션을 오래 유지하므로 여러 작업이 섞이는 상황에서는 좋지 않음
	- offset 기반은 한번 실행하고, 다시 실행하고 하는 식으로 매번 짧게 짧게 조회하는데,  cursor 기반은 쿼리 한번 실행하고 나서 결과 집합을 열어 둔 다음에, reader가 끝날 때까지 조회 컨텍스트가 살아있음
	- 즉 조회만 하는 것에는 괜찮을 수 있는데 커넥션이 열려있는 상태에서 삭제까지 해야하니까 좋지 않음
- lastId 방식
	- 이전에 조회했던 id, OFFSET을 기준으로 삭제 수행
	- 이전에 삭제가 일어나더라도 다른 페이징 방식처럼 현재 번호가 기준이 아니라 이전 삭제 id 기준으로 다음 것을 가지고 오는 것이므로 결과에 변함이 없음
	- 예를 들어 1,2,3,4,5 를 삭제했다고 치면 다음에는 lastId,limit을 5,5로 요청하면 이전의 데이터들이 삭제되었다고 해도 6,7,8,9,10을 읽으면 됨
	- 삭제를 하면서 조회하는 방식에는 가장 적합


RepositoryItemReader vs QueryDSL lastId 방식

테스트 돌린 결과 6초 차이 ,!!
![[Pasted image 20260525173517.png]]

출처
https://velog.io/@gnoesnooj/Spring-Batch-FCM-%EC%9C%BC%EB%A1%9C-PWA-%EA%B8%B0%EB%B0%98-%EC%95%B1-%EC%9B%B9-%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%9E%8C-%EB%B3%B4%EB%82%B4%EA%B8%B0
https://velog.io/@gnoesnooj/chunk-%EB%8B%A8%EC%9C%84-Spring-Batch-%EC%97%90%EC%84%9C%EC%9D%98-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC
https://mak-ing.tistory.com/entry/Spring-Batch-ItemReader-%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0-%EA%B7%BC%EB%8D%B0-%EC%9D%B4%EC%A0%9C-Querydsl%EB%A5%BC-%EA%B3%81%EB%93%A4%EC%9D%B8
https://techblog.woowahan.com/2662/