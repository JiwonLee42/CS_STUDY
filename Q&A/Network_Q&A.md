# Network

## TCP / UDP

<details>
<summary>TCP와 UDP는 무엇이 다르고, 각각 어디에 쓰나요?</summary>

<hr>

- **TCP**: 연결 지향. 순서 보장, 재전송, 흐름 제어, 혼잡 제어를 제공하는 바이트 스트림
- **UDP**: 비연결. 데이터그램 단위로 보내며 도착과 순서를 보장하지 않음. 헤더가 8바이트로 작음
- TCP는 신뢰성이 중요한 HTTP/1.1·HTTP/2, DB 연결, 파일 전송에 사용
- UDP는 지연이 더 중요한 DNS 조회, 실시간 음성·영상, 게임에 사용
- UDP 위에서 신뢰성을 직접 구현할 수도 있음 (HTTP/3의 QUIC)

<hr>
</details>

<details>
<summary>TCP 연결에 3-way handshake가 필요한 이유는? 흐름 제어와 혼잡 제어는 무엇을 막나요?</summary>

<hr>

**3-way handshake** (`SYN → SYN+ACK → ACK`): 양쪽이 서로의 초기 순서 번호를 받았는지 확인한다. 2번으로 끝내면 서버는 클라이언트가 자신의 응답을 받았는지 알 수 없고, 뒤늦게 도착한 옛 SYN도 구분하기 어렵다.

| 구분 | 막는 것 | 방법 |
|---|---|---|
| 흐름 제어 | 받는 쪽 버퍼 넘침 | 받는 쪽이 버퍼 빈자리(rwnd)를 알려주고 그만큼만 보냄 |
| 혼잡 제어 | 중간 네트워크(라우터) 혼잡 | 보내는 쪽이 혼잡 윈도우(cwnd)를 늘리거나 줄임 |

- 실제 전송량은 `min(rwnd, cwnd)`
- cwnd는 처음에 지수적으로(slow start), 임계값 이후에는 선형으로 늘어난다
- 중복 ACK로 유실을 알면 절반으로, 타임아웃이면 1부터 다시 시작한다

<hr>
</details>

## HTTP

<details>
<summary>HTTP 메서드의 안전성과 멱등성을 설명해주세요.</summary>

<hr>

- **안전성**: 요청을 보내도 서버의 리소스 상태가 바뀌지 않음
- **멱등성**: 같은 요청을 여러 번 보내도 서버 상태가 한 번 보낸 것과 같음 (응답 코드까지 같다는 뜻은 아님)

| 메서드 | 안전 | 멱등 |
|---|---|---|
| GET, HEAD, OPTIONS | O | O |
| PUT, DELETE | X | O |
| POST | X | X |
| PATCH | X | 구현에 따라 다름 (값 지정은 멱등, 값 증가는 아님) |

결제·알림처럼 중복 처리가 위험한 `POST`에는 멱등키와 DB 유니크 제약을 함께 쓴다.

<hr>
</details>

## DNS / 프록시 / 로드밸런싱

<details>
<summary>DNS 조회 과정과, TTL이 배포에 중요한 이유는?</summary>

<hr>

1. 브라우저·OS의 로컬 캐시 확인
2. 리졸버(대신 찾아주는 서버)에 질의
3. 리졸버가 루트 → TLD(`.com` 등) → authoritative(실제 기록을 가진 서버) 순으로 질의

**TTL**은 조회 결과를 캐시에서 믿고 쓰는 시간이다. 서버 IP를 바꿔도 TTL이 남은 곳은 옛 IP로 계속 접속하므로, 전환 전에 TTL을 미리 낮춰 둔다.

<hr>
</details>

<details>
<summary>Nginx를 앞단에 두는 이유는?</summary>

<hr>

- 리버스 프록시 겸 로드밸런서 역할
- TLS 종료 (HTTPS 암호를 앞단에서 복호화)
- 정적 파일 서빙, gzip 압축
- 이벤트 기반 non-blocking I/O라 적은 자원으로 많은 동시 연결 처리
- 애플리케이션 서버는 비즈니스 로직에 집중

<hr>
</details>

<details>
<summary>Nginx의 upstream과 로드밸런싱 알고리즘을 설명해주세요.</summary>

<hr>

`upstream`은 프록시가 요청을 넘길 수 있는 뒤쪽 서버 그룹이다.

| 알고리즘 | 분배 방식 |
|---|---|
| Round Robin (기본) | 차례대로 |
| weight | 지정한 비중대로 (카나리 배포에 활용) |
| least_conn | 연결이 가장 적은 서버 먼저 |
| ip_hash | 같은 IP는 같은 서버로 |

<hr>
</details>
