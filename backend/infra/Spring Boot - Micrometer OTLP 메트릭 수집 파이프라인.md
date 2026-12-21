---
date: 2026-07-06
---
# Spring Boot - Micrometer OTLP 메트릭 수집 파이프라인

## 개념

Spring Boot 애플리케이션의 JVM 메트릭 수집 흐름은 크게 네 단계로 볼 수 있다.

```text
JVM 내부 상태
-> Micrometer 계측/집계
-> OTLP registry가 주기적으로 전송
-> Grafana, Better Stack 같은 백엔드에서 저장/조회
```

핵심은 로그처럼 매 이벤트를 외부로 보내는 구조가 아니라는 점이다. 애플리케이션 메모리 안에서 숫자를 계속 누적하거나 갱신하다가, 정해진 주기마다 현재 스냅샷을 한 번에 전송한다.

그래서 요청 트래픽이 많아져도 메트릭 전송량은 요청 수에 정비례하지 않는다. 전송량은 주로 메트릭 개수, 라벨 조합 수, 전송 주기(step)에 의해 결정된다.

## 왜 사용하는가

운영 중인 백엔드는 단순히 "요청이 성공했는가"만으로 상태를 판단하기 어렵다.

보고 싶은 값은 보통 이런 것들이다.

- 힙 메모리가 계속 증가하는가
- GC pause가 길어지는가
- CPU 사용률이 특정 시점부터 높아지는가
- 스레드 수가 비정상적으로 늘어나는가
- 로그 레벨별 이벤트가 갑자기 증가하는가

이런 값은 개별 요청 로그보다 시계열 메트릭으로 보는 편이 적합하다. 시간 흐름에 따라 추세를 보고, 배포 전후를 비교하고, 특정 임계치를 넘었을 때 알림을 걸 수 있기 때문이다.

## 문제 상황

메트릭 수집을 처음 보면 "요청이 들어올 때마다 Grafana로 데이터를 보내나?"라고 오해하기 쉽다.

실제 흐름은 다르다.

- JVM은 자기 상태를 MXBean/JMX로 노출한다.
- Spring Boot Actuator가 기동 시 MeterBinder를 자동 등록한다.
- MeterBinder가 MXBean 값을 Micrometer Meter로 연결한다.
- MeterRegistry는 앱 메모리 안에서 Meter 값을 관리한다.
- OTLP registry 같은 PushMeterRegistry가 주기적으로 현재 값을 스냅샷으로 전송한다.

즉, 요청마다 외부 네트워크 호출이 생기는 구조가 아니다.

## 해결 방식

### 1. JVM 상태는 MXBean/JMX로 노출된다

JVM은 내부 상태를 MXBean으로 노출한다.

- `MemoryMXBean`: 힙/논힙 메모리 사용량
- `GarbageCollectorMXBean`: GC 횟수, 누적 시간
- `OperatingSystemMXBean`: CPU 사용률
- `ThreadMXBean`: 스레드 수

Spring Boot Actuator는 이런 값을 직접 매번 구현하지 않아도 되도록 기본 MeterBinder를 제공한다.

- `JvmMemoryMetrics`
- `JvmGcMetrics`
- `ProcessorMetrics`
- `JvmThreadMetrics`

이 Binder들이 JVM의 MXBean 값을 읽어서 Micrometer의 Meter로 연결한다. 그 결과 `jvm.memory.used`, `jvm.gc.pause`, `process.cpu.usage` 같은 메트릭을 사용할 수 있다.

### 2. Micrometer는 앱 메모리에서 Meter를 관리한다

Micrometer의 중심에는 `MeterRegistry`가 있다. 이 Registry 안에 여러 종류의 Meter가 등록된다.

- `Gauge`: 순간 값. 예: 힙 사용량, 스레드 수
- `Counter`: 단조 증가 누적값. 예: 이벤트 발생 횟수, 누적 바이트
- `Timer`: 호출 수, 총 시간, 최대값, 히스토그램. 예: HTTP 지연 시간, GC pause

중요한 점은 이 집계가 애플리케이션 안에서 일어난다는 것이다. 개별 요청이 발생할 때마다 외부 관측성 백엔드로 바로 전송하지 않는다.

### 3. OTLP registry는 step마다 스냅샷을 보낸다

OTLP 방식에서 `OtlpMeterRegistry`는 `PushMeterRegistry` 계열로 동작한다.

기동 시 백그라운드 스레드가 시작되고, 설정된 step마다 `publish()`를 호출한다. 예를 들어 step이 30초라면 30초마다 한 번씩 현재 메트릭 스냅샷을 전송한다.

전송 흐름은 대략 이렇다.

1. Registry에 등록된 모든 Meter를 훑는다.
2. Gauge는 현재 값을 읽고, Counter/Timer는 누적값과 히스토그램 상태를 읽는다.
3. OTLP protobuf 포맷으로 직렬화한다.
4. `management.otlp.metrics.export.url`로 HTTP POST를 보낸다.
5. 필요한 경우 `Authorization` 헤더에 토큰을 붙인다.

## Prometheus pull과 OTLP push

### Prometheus 방식

Prometheus 방식은 pull 모델이다.

- 앱이 `/actuator/prometheus`로 현재 값을 노출한다.
- Prometheus 서버가 주기적으로 앱의 엔드포인트를 scrape한다.
- 수집기가 앱 주소에 접근할 수 있어야 한다.

이 방식은 Docker Compose나 Kubernetes처럼 내부 네트워크와 서비스 디스커버리가 잘 잡힌 환경에서는 자연스럽다. 반대로 Railway처럼 외부 수집기가 앱 내부 주소로 접근하기 애매한 환경에서는 설정이 번거로울 수 있다.

### OTLP 방식

OTLP 방식은 push 모델로 운영하기 쉽다.

- 앱이 외부 endpoint로 능동적으로 HTTP POST를 보낸다.
- 외부 수집기가 앱 주소를 찾아 들어올 필요가 없다.
- 방화벽, 서비스 디스커버리, scrape target 관리 부담이 줄어든다.

Railway 같은 배포 환경에서는 앱에서 Grafana Cloud나 Better Stack endpoint로 바로 보내는 구성이 더 단순할 수 있다.

## 백엔드에서 저장·조회되는 방식

수집 백엔드는 받은 숫자를 시계열로 저장한다.

시계열의 정체성은 보통 다음 조합으로 결정된다.

```text
메트릭 이름 + 라벨 조합
```

예를 들어 `jvm.memory.used`라도 라벨이 다르면 별도 시계열이다.

- `area=heap`
- `area=nonheap`
- `id=G1 Eden Space`
- `application=gerd`

`management.metrics.tags.application=gerd`처럼 공통 라벨을 붙여두면 Grafana에서 `application="gerd"` 조건으로 특정 애플리케이션만 필터링하기 좋다.

## Grafana Cloud로 보낼 때

Grafana Cloud는 OTLP 수신 endpoint를 제공한다. 기존 push 파이프라인을 유지하면서 아래 값만 교체하면 된다.

- OTLP endpoint zone
- instance ID
- access token

즉 애플리케이션 입장에서는 "Micrometer가 step마다 OTLP protobuf를 HTTP POST로 보낸다"는 구조가 그대로 유지된다. 바뀌는 것은 목적지 URL과 인증 헤더다.

Grafana에서는 PromQL 기반 대시보드를 만들 수 있다.

예시:

```promql
rate(jvm_gc_pause_seconds_sum[5m])
```

```promql
process_cpu_usage
```

미리 만들어진 JVM 대시보드를 import하면 heap, non-heap, GC pause, CPU, thread 같은 기본 패널을 빠르게 구성할 수 있다.

## Better Stack을 쓸 때의 포인트

Better Stack은 로그 수집, 업타임 모니터링, 온콜까지 한 번에 엮기 좋다. Loki나 별도 알림 시스템을 따로 붙이지 않아도 시작하기 쉽다는 장점이 있다.

다만 메트릭 대시보드는 Grafana의 PromQL 기반 JVM 대시보드를 그대로 가져오기보다, Better Stack의 SQL 방언에 맞춰 직접 패널을 구성해야 할 수 있다.

예를 들어 확인할 만한 패널은 다음과 같다.

- Heap used vs max
- Live threads
- GC pause p50/p95/p99
- CPU usage
- Disk free
- Logback events by level

Better Stack 쿼리에서는 게이지 값에 `avgMerge(value_avg)`를 쓰고, 라벨은 `label('...')` 형태로 접근하는 식의 방언 차이가 있다. 히스토그램 quantile은 `histogramQuantile(q)` 계열을 사용한다.

주의할 점은 메트릭 이름이 백엔드마다 다르게 보일 수 있다는 것이다. 예를 들어 Micrometer 내부 이름, Prometheus export 이름, OTLP 저장소의 이름이 완전히 같은 문자열이 아닐 수 있다. 실제 쿼리는 저장된 메트릭 이름을 먼저 확인하고 맞추는 편이 안전하다.

## 장단점

### OTLP push의 장점

- 앱이 외부 endpoint로 직접 보내므로 배포 환경 제약이 적다.
- Railway 같은 환경에서 scrape target 구성 부담이 작다.
- Grafana Cloud 같은 관리형 백엔드와 연결하기 쉽다.

### OTLP push의 단점

- 앱에서 외부 endpoint와 인증 토큰을 관리해야 한다.
- 잘못 설정하면 메트릭 전송 실패를 앱 로그에서 따로 확인해야 한다.
- 라벨 조합이 과도하면 외부 저장소 비용이 증가할 수 있다.

### Prometheus pull의 장점

- Kubernetes, Docker Compose 내부망에서는 scrape 구조가 명확하다.
- Prometheus 생태계와 대시보드, 알림 규칙을 그대로 활용하기 좋다.
- 수집 주체가 외부에 있어 앱은 endpoint만 열면 된다.

### Prometheus pull의 단점

- 수집기가 앱에 접근할 수 있어야 한다.
- 동적 배포 환경에서는 service discovery 설정이 필요하다.
- 외부에 `/actuator/prometheus`를 노출할 때 보안 설정을 신경 써야 한다.

## 트레이드오프

가장 큰 선택 기준은 "수집기가 앱을 찾아갈 수 있는가"다.

- 내부망과 service discovery가 안정적이면 Prometheus pull이 자연스럽다.
- 관리형 PaaS나 외부 접근이 까다로운 환경이면 OTLP push가 단순하다.
- 로그, 업타임, 온콜까지 같이 묶고 싶으면 Better Stack이 편할 수 있다.
- JVM 메트릭 대시보드와 PromQL 생태계를 강하게 쓰고 싶으면 Grafana Cloud가 편하다.

## 실무에서의 사용

운영 초기에 최소로 보면 좋은 JVM 지표는 다음이다.

- `jvm.memory.used`
- `jvm.memory.max`
- `jvm.gc.pause`
- `process.cpu.usage`
- `system.cpu.usage`
- `jvm.threads.live`
- `logback.events`
- `disk.free`

처음부터 복잡한 대시보드를 만들기보다, 배포 전후 비교와 장애 징후 감지를 목표로 삼는 편이 좋다.

예를 들면 다음 질문에 답할 수 있으면 충분히 가치가 있다.

- 배포 후 heap 사용량 기준선이 올라갔는가
- 특정 API 부하 후 GC pause가 길어졌는가
- CPU가 앱 내부 문제인지 호스트 전체 문제인지 구분되는가
- error 로그 이벤트가 특정 시점부터 증가했는가

## 주의할 점

### 라벨 카디널리티를 늘리지 않는다

메트릭 라벨에 userId, requestId, email 같은 고유값을 넣으면 시계열 수가 폭증한다. 메트릭 라벨은 낮은 카디널리티를 유지해야 한다.

좋은 라벨 예:

- `application`
- `method`
- `status`
- `uri` 템플릿
- `area`
- `id`

위험한 라벨 예:

- `userId`
- `requestId`
- `email`
- 원본 URL 전체

### step과 대시보드 interval을 맞춘다

앱이 30초마다 전송한다면 대시보드 쿼리도 30초 또는 그보다 큰 간격으로 보는 편이 자연스럽다. 너무 촘촘하게 보면 데이터가 비어 보이거나 흔들려 보일 수 있다.

### 메트릭 이름을 실제 저장소에서 확인한다

Micrometer 문서에서 본 이름과 저장소에서 조회되는 이름이 다를 수 있다. 특히 OTLP, Prometheus, Better Stack SQL 방언을 오갈 때는 실제 들어온 metric name을 먼저 확인해야 한다.

## 자주 하는 실수

- 메트릭을 로그처럼 매 요청마다 외부 전송한다고 이해한다.
- `/actuator/prometheus`만 열면 모든 환경에서 수집이 끝난다고 생각한다.
- OTLP를 `OLTP`로 잘못 적는다. 메트릭 전송 프로토콜은 OpenTelemetry Protocol, 즉 `OTLP`다.
- 라벨에 고유 식별자를 넣어 시계열 수를 폭증시킨다.
- 대시보드 패널을 만들기 전에 실제 수집된 metric name과 label을 확인하지 않는다.

## 관련 개념

- Spring Boot Actuator
- Micrometer
- MeterRegistry
- MeterBinder
- JMX / MXBean
- OpenTelemetry Protocol, OTLP
- Prometheus scrape
- Grafana Cloud
- Better Stack
- PromQL
- 시계열 데이터베이스

## 참고 링크

- [[Backend - 운영 가능한 인프라 구조로 개선하기]]
