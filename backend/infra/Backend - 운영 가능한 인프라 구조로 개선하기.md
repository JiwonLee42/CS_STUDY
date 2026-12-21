---
date: 2026-05-23
---
# Backend - 운영 가능한 인프라 구조로 개선하기

참고 레포들을 보면서 느낀 공통점은 단순 CRUD 구현보다 한 단계 더 나아가, "운영 가능한 백엔드"를 만드는 데 필요한 구성까지 같이 챙긴다는 점이다.

좋았던 축은 대체로 이렇다.

- 배포 구조
- 관측성
- 성능 테스트
- IaC
- 문서화

즉 기능 개발만이 아니라, 장애를 보고, 부하를 재현하고, 환경을 반복 가능하게 만들고, 팀이 같이 운영할 수 있게 만드는 방향이다.

## 특히 참고 가치가 컸던 레포

### `chat-storage-benchmark`

좋았던 점:

- Docker 운영 최적화
- JVM/JFR 로그 수집
- `k6` + Grafana + Prometheus 기반 성능 측정 흐름
- Grafana Dashboard로 `p95`, GC pause, heap usage 시각화

배울 포인트:

- "API가 느리다"를 감으로 보지 않고 지표로 보는 습관
- 부하 테스트와 모니터링을 따로 두지 않고 한 흐름으로 묶는 방식
- JVM 메모리/GC 문제를 재현하고 관찰하는 운영 감각

### `Credito`

좋았던 점:

- 금융 서비스 스타일의 구조화
- 공통 응답/예외 처리 정리
- Terraform, Docker, 환경 분리

배울 포인트:

- 서비스가 커졌을 때 도메인/공통/인프라를 어떻게 분리하는지
- `BaseResponse`, `ErrorCode` 같은 공통 규약을 어떻게 일관되게 가져가는지
- 인프라를 수동 설정이 아니라 코드로 관리하는 감각

### `depromeet 18th-team1-BE`

좋았던 점:

- 실무형 협업 구조
- `docs` 기반 Architecture/API 문서화
- Terraform의 `dev`/`prod`, `modules` 분리
- ECS/ALB 중심 인프라 구성
- GitHub Actions 기반 배포 자동화

배울 포인트:

- 혼자 이해하는 구조가 아니라 팀이 같이 보는 구조
- 환경 분리와 재사용 가능한 모듈화를 같이 가져가는 방식
- 문서와 운영 자동화가 코드 바깥 부속물이 아니라는 점

## 우선순위가 높은 개선 항목

### 1. `k6 + Grafana + Prometheus`

이건 가장 먼저 붙여볼 만하다.

왜 중요하냐면:

- 로컬에서 "느린 것 같다"를 수치로 바꿀 수 있다.
- API 변경 전후 성능 비교가 가능하다.
- `p95`, 에러율, 처리량을 같이 보게 된다.

적용 방향:

- 로그인 API 부하 테스트
- 조회 API 부하 테스트
- `Prometheus` 메트릭 수집
- Grafana Dashboard 구성

실무에서는 평균 응답 시간보다 `p95`, `p99`가 더 중요하다.
사용자 불만은 평균이 아니라 tail latency에서 많이 나온다.

### 2. Docker 운영 최적화

도커는 "그냥 컨테이너로 띄운다"에서 끝내면 아쉽다.

개선 포인트:

- `.dockerignore` 정리
- 빌드 컨텍스트 최소화
- 비밀 값 제외
- 덤프/프로파일링 산출물 제외

특히 제외할 만한 것:

- `.env`
- `.jfr`
- `.hprof`
- `build/` 중 불필요 산출물

이건 보안뿐 아니라 빌드 속도와 이미지 크기에도 직결된다.

### 3. Terraform 구조화

Terraform은 지금 단계에서 미리 익혀두면 나중에 인프라 복잡도가 커질 때 차이가 크다.

우선 가져올 구조:

- `terraform/dev`
- `terraform/prod`
- `terraform/modules`

배울 포인트:

- 환경별 변수 분리
- 반복되는 리소스 모듈화
- 재현 가능한 인프라 구성

처음부터 모든 리소스를 Terraform으로 옮길 필요는 없지만, 적어도 VPC, RDS, ECS처럼 핵심 리소스는 코드로 관리하는 습관이 좋다.

### 4. ECS + ALB + Target Group 이해

운영형 백엔드에서는 결국 "앱을 어디에 어떻게 붙여서 트래픽을 받을지"를 이해해야 한다.

핵심 흐름:

```text
Client -> ALB -> Target Group -> ECS Service -> ECS Task
```

이 구조를 이해하면 아래가 같이 보인다.

- health check가 왜 중요한지
- rolling update/blue-green이 어디에서 제어되는지
- 무중단 배포가 왜 LB 설정과 연결되는지

이미 `Blue-Green + nginx`에 관심이 있다면, 다음 단계로 ALB와 Target Group 관점의 배포 구조를 같이 보는 게 좋다.

### 5. JVM/GC 모니터링

스프링 백엔드에서 성능 문제는 결국 JVM 상태를 모르면 절반만 보는 셈이다.

특히 보고 싶은 것:

- heap usage
- GC pause
- thread count
- CPU usage
- allocation rate

추가하면 좋은 것:

- JFR 로그 수집
- OOM 대비 heap dump 전략
- Grafana JVM Dashboard

이건 장애가 나기 전에 기준선을 아는 데 의미가 있다.

### 6. 문서화 구조

문서화는 나중 문제가 아니라, 구조가 커지기 시작할 때 같이 가야 한다.

추천 문서:

- `Architecture.md`
- `Deploy.md`
- `Local-Setup.md`
- `Monitoring.md`
- `Troubleshooting.md`

특히 `Architecture.md`는 "지금 구조를 나중의 내가 이해하기 위한 문서"에 가깝다.

## 네 프로젝트에 바로 적용해볼 만한 것

현재 관심사와 잘 맞는 항목은 이쪽이다.

### 운영/배포

- Blue-Green + `nginx` 구조를 문서화
- 이후 ECS + ALB + Target Group 구조까지 확장 학습
- GitHub Actions로 배포 자동화 정리

### 관측성

- Grafana/Loki 관심사를 실제 Dashboard로 연결
- `Prometheus` 메트릭 수집
- JVM/GC Dashboard 추가

### 성능 테스트

- `k6`로 로그인/조회 API 시나리오 작성
- 응답 시간, 에러율, 처리량을 Dashboard에서 같이 확인

### IaC

- Terraform `dev`/`prod` 디렉터리 분리
- `modules`로 VPC/RDS/ECS 공통화

### 공통 규약

- `ApiResponse` / `ErrorCode` 설계 재점검
- 예외 응답 구조를 README나 docs에도 명시

## 추천 적용 순서

1. Docker 운영 최적화
2. `k6 + Grafana + Prometheus`
3. JVM/GC Dashboard 추가
4. Terraform `dev/modules/prod` 구조 학습 및 도입
5. ECS + ALB + Target Group 구조 정리
6. `Architecture.md`와 배포 문서 작성

## 왜 이 순서가 좋나

- Docker 최적화는 바로 효과가 난다.
- `k6 + Grafana`는 운영 감각을 가장 빨리 키운다.
- JVM/GC 모니터링은 스프링 성능 문제를 보는 기본 시야를 만든다.
- Terraform과 ECS는 개념 난도가 조금 더 높아서, 앞단 감각이 생긴 뒤 들어가는 편이 효율적이다.

## 실무 관점 메모

- 관측성 없는 성능 개선은 체감에 기대는 경우가 많다.
- IaC 없는 인프라는 재현성이 낮아서 사람 의존도가 커진다.
- 문서 없는 운영 구조는 시간이 지나면 팀 지식이 아니라 개인 기억에 남는다.
- 배포 자동화는 편의 기능이 아니라 사고 방지 장치에 가깝다.

## 지금 기준 한 줄 정리

현재 스택과 관심사 기준으로는 `k6 + Grafana`, Docker 운영 최적화, Terraform 구조화 이 세 개가 가장 투자 대비 효과가 크다.
