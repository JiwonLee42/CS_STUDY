---
date: 2026-05-27
---
# Compose 실전 — 비동기 처리와 다양한 UI 요소들

> 참고: [Side-effects | Android Developers](https://developer.android.com/develop/ui/compose/side-effects) · [Pager | Android Developers](https://developer.android.com/develop/ui/compose/layouts/pager) · [Dialog | Android Developers](https://developer.android.com/develop/ui/compose/components/dialog) · [Bottom sheets | Android Developers](https://developer.android.com/develop/ui/compose/components/bottom-sheets) · [Coil Compose](https://coil-kt.github.io/coil/compose/)

---

## 1. Side Effect란?

(워크북) Composable 함수는 기본적으로 순수(pure)해야 합니다. 동일한 입력에 항상 동일한 출력을 내야 하며, 네트워크 요청·타이머·외부 상태 변경 같은 부수 효과(Side Effect)를 컴포지션 내부에 직접 포함해서는 안 됩니다.

(공식문서) Side-effect는 composable 함수 범위 밖에서 발생하는 앱 상태 변경입니다. Compose는 이런 Side Effect를 안전하게 처리하기 위해 전용 Effect API를 제공합니다.

### 왜 컴포저블 본문에 직접 넣으면 안 될까?

Compose의 리컴포지션은 세 가지 이유로 예측이 불가능합니다.

1. **몇 번 실행될지 모른다** — 상태가 바뀔 때마다 언제든 재실행될 수 있고, 같은 컴포저블이 한 번의 화면 업데이트 전에 여러 번 호출될 수도 있습니다.
2. **중간에 버려질 수 있다** — 리컴포지션이 시작됐다가 완료되기 전에 폐기(discard)될 수 있습니다. 본문에 직접 쓴 사이드 이펙트는 절반만 실행될 수 있습니다.
3. **실행 순서가 보장되지 않는다** — 여러 컴포저블이 병렬로 실행되거나 다른 스레드에서 실행될 수 있습니다.

```kotlin
// ❌ 잘못된 예 — DB 저장이 리컴포지션마다 중복 실행됨
@Composable
fun BadExample(userId: String) {
    Database.saveUser(userId)  // 리컴포지션마다 실행! 데이터 오염 위험
    Text("Hello")
}

// ✅ 올바른 예 — Effect API로 안전하게 격리
@Composable
fun GoodExample(userId: String) {
    LaunchedEffect(userId) {
        Database.saveUser(userId)  // userId가 바뀔 때만 1회 실행
    }
    Text("Hello")
}
```

---

## 2. LaunchedEffect — 코루틴 기반 비동기 작업

(워크북) 컴포저블이 컴포지션에 **진입할 때** 코루틴을 실행하고, 지정된 `key`가 변경되면 기존 코루틴을 **취소 후 재실행**합니다. 컴포저블이 컴포지션에서 나가면 코루틴도 자동으로 취소됩니다.

```kotlin
@Composable
fun UserProfile(userId: String) {
    var profile by remember { mutableStateOf<Profile?>(null) }

    LaunchedEffect(userId) {           // key = userId
        profile = fetchUserProfile(userId)   // suspend 함수 직접 호출 가능
    }

    profile?.let { ProfileCard(it) }
}
```

(공식문서) 애니메이션 루프처럼 상태 기반으로 코루틴을 반복 실행하는 패턴에도 활용합니다.

```kotlin
var pulseRateMs by remember { mutableLongStateOf(3000L) }
val alpha = remember { Animatable(1f) }

LaunchedEffect(pulseRateMs) {
    while (isActive) {          // 취소 신호 감지
        delay(pulseRateMs)
        alpha.animateTo(0f)
        alpha.animateTo(1f)
    }
}
```

### 코루틴 컨텍스트

(공식문서) LaunchedEffect는 기본적으로 **`Dispatchers.Main.immediate`** 에서 실행됩니다. UI 관련 작업에 적합하며, 백그라운드 작업이 필요하면 명시적으로 컨텍스트를 전환해야 합니다.

```kotlin
LaunchedEffect(Unit) {
    // 기본: Dispatchers.Main.immediate (UI 스레드)

    withContext(Dispatchers.IO) {
        // IO 작업은 명시적으로 전환
        val data = repository.loadFromDisk()
    }
}
```

### key가 바뀔 때 정확히 무슨 일이 일어나나

```kotlin
LaunchedEffect(userId, postId) {
    // userId 또는 postId 중 하나라도 바뀌면:
    // 1. 현재 실행 중인 코루틴에 취소 신호 전달 (CancellationException)
    // 2. while(isActive) 루프나 delay() 같은 취소 포인트에서 중단
    // 3. 새 코루틴이 블록 처음부터 재실행
    loadPost(userId, postId)
}
```

### 에러 처리

```kotlin
LaunchedEffect(Unit) {
    try {
        val data = fetchData()
        updateState(data)
    } catch (e: IOException) {
        // 예외를 잡지 않으면 컴포지션이 크래시됨
        showError(e.message)
    }
    // CancellationException은 잡으면 안 됨 — 취소를 방해함
}
```

### LaunchedEffect Key 전략

| 패턴 | 동작 | 사용 시점 |
|---|---|---|
| `key = Unit` | 최초 1회만 실행 | 화면 진입 시 초기 데이터 로딩 |
| `key = true` | `Unit`과 동일 (상수이므로 재실행 없음) | `Unit`과 동일, 취향 차이 |
| `key = someState` | `someState`가 바뀔 때마다 재실행 | 검색어 입력, ID 변경 |
| `key = a, b` (vararg) | a 또는 b 중 하나라도 바뀌면 재실행 | 복합 조건 |

> ⚠️ **`LaunchedEffect(true)`는 의심스러운 패턴입니다.** 공식문서는 `while(true)`처럼 정말 필요한 상황인지 항상 다시 확인하라고 경고합니다. 한 번만 실행할 거라면 `Unit`이 의도를 더 명확히 드러냅니다.

---

## 3. rememberCoroutineScope — 이벤트 기반 코루틴 실행

(워크북) `LaunchedEffect`는 컴포지션 생명주기에 맞춰 자동으로 실행되지만, **버튼 클릭처럼 사용자 이벤트에 응답해서 코루틴을 실행**하고 싶을 때는 `rememberCoroutineScope`를 사용합니다.

```kotlin
@Composable
fun ScrollToTopButton(listState: LazyListState) {
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            listState.animateScrollToItem(0)
        }
    }) {
        Text("맨 위로 ↑")
    }
}
```

(공식문서) Snackbar처럼 사용자 이벤트에 반응하는 일시적인 UI 작업에도 자주 씁니다.

```kotlin
@Composable
fun MoviesScreen(snackbarHostState: SnackbarHostState) {
    val scope = rememberCoroutineScope()

    Scaffold(snackbarHost = { SnackbarHost(hostState = snackbarHostState) }) {
        Button(
            onClick = {
                scope.launch {
                    snackbarHostState.showSnackbar("Something happened!")
                }
            }
        ) { Text("Press me") }
    }
}
```

### 생명주기 바인딩과 취소

`rememberCoroutineScope`가 반환하는 스코프는 **해당 컴포저블의 생명주기에 바인딩**됩니다.

```kotlin
@Composable
fun MyScreen() {
    val scope = rememberCoroutineScope()

    // MyScreen이 컴포지션에서 제거될 때:
    // → scope가 자동으로 취소됨
    // → scope.launch로 실행 중이던 모든 코루틴도 자동 취소

    Button(onClick = {
        scope.launch { longRunningTask() }  // 화면 나가면 자동 취소
    }) { Text("실행") }
}
```

### LaunchedEffect vs rememberCoroutineScope

| | LaunchedEffect | rememberCoroutineScope |
|---|---|---|
| **실행 시점** | 자동 (컴포지션 진입 / key 변경) | 수동 (이벤트 발생 시 직접 호출) |
| **주 용도** | 데이터 로딩, 애니메이션, 타이머 | 버튼 클릭, 스크롤, Snackbar |
| **동시 코루틴** | key당 1개 (변경 시 이전 것 취소) | 제한 없이 여러 개 동시 실행 가능 |
| **취소 시점** | key 변경 시 또는 컴포저블 제거 시 | 컴포저블 제거 시 |
| **suspend 사용** | ✅ | ✅ (`scope.launch { }` 내부) |

---

## 4. DisposableEffect — 정리(cleanup)가 필요한 부수 효과

(워크북) 리소스를 등록(구독)하고 컴포저블이 사라질 때 **반드시 해제해야 하는 경우**에 사용합니다. `onDispose` 블록에 정리 코드를 작성합니다.

```kotlin
@Composable
fun LifecycleObserverEffect(lifecycleOwner: LifecycleOwner) {
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_RESUME) doSomething()
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)  // 반드시 해제!
        }
    }
}
```

### onDispose는 선택이 아니라 필수

`DisposableEffect`는 반드시 `onDispose { }` 블록으로 끝나야 합니다. 없으면 **컴파일 에러**가 발생합니다. 이는 의도적인 설계로, 리소스 해제를 강제합니다.

```kotlin
// ❌ 컴파일 에러 — onDispose 없음
DisposableEffect(Unit) {
    sensor.register(listener)
    // 빌드 실패!
}

// ✅ onDispose 필수
DisposableEffect(Unit) {
    sensor.register(listener)
    onDispose {
        sensor.unregister(listener)
    }
}
```

### key 변경 시 실행 순서

key가 바뀌면 **이전 onDispose 먼저 실행 → 그다음 블록 재실행** 순서가 보장됩니다.

```kotlin
DisposableEffect(lifecycleOwner) {
    println("① 새 lifecycleOwner로 옵저버 등록")
    lifecycleOwner.lifecycle.addObserver(observer)

    onDispose {
        // key가 바뀌면 이 블록이 먼저 실행됨
        println("② 이전 lifecycleOwner 옵저버 제거")
        lifecycleOwner.lifecycle.removeObserver(observer)
        // 그다음 블록이 새 key로 재실행됨
    }
}
```

### rememberUpdatedState와의 조합

콜백 파라미터가 바뀌어도 Effect를 재시작하고 싶지 않을 때 `rememberUpdatedState`와 함께 씁니다.

```kotlin
@Composable
fun HomeScreen(
    lifecycleOwner: LifecycleOwner = LocalLifecycleOwner.current,
    onStart: () -> Unit,
    onStop: () -> Unit
) {
    // onStart / onStop이 recompose로 새 람다가 와도 Effect는 재시작 안 함
    // 하지만 observer 내부에서는 항상 최신 람다를 호출
    val currentOnStart by rememberUpdatedState(onStart)
    val currentOnStop by rememberUpdatedState(onStop)

    DisposableEffect(lifecycleOwner) {  // key = lifecycleOwner만
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_START) currentOnStart()
            else if (event == Lifecycle.Event.ON_STOP) currentOnStop()
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
    }
}
```

### 실전 사용 사례

```kotlin
// 카메라 리소스 관리
DisposableEffect(cameraId) {
    val camera = Camera.open(cameraId)
    camera.startPreview()
    onDispose {
        camera.stopPreview()
        camera.release()
    }
}

// 센서 리스너
DisposableEffect(sensorManager) {
    sensorManager.registerListener(listener, sensor, SENSOR_DELAY_UI)
    onDispose {
        sensorManager.unregisterListener(listener)
    }
}
```

---

## 5. SideEffect — 컴포지션 성공 후 실행

(워크북) Compose 상태를 Compose가 관리하지 않는 **외부 객체**(예: Analytics, 비Compose SDK)와 동기화할 때 씁니다. Recomposition이 **성공할 때마다** 실행됩니다.

```kotlin
@Composable
fun rememberFirebaseAnalytics(user: User): FirebaseAnalytics {
    val analytics: FirebaseAnalytics = remember { FirebaseAnalytics() }

    SideEffect {
        analytics.setUserProperty("userType", user.userType)
    }

    return analytics
}
```

### "성공한 리컴포지션"의 의미

Compose는 리컴포지션이 중간에 폐기될 수 있습니다. `SideEffect`는 **리컴포지션이 완전히 끝난 후**에만 실행되므로, 외부 상태가 "확정된" Compose 상태와만 동기화됩니다.

```
리컴포지션 시작
      ↓
컴포저블 본문 실행 (← 여기서 폐기될 수 있음)
      ↓
SideEffect 블록 등록
      ↓
리컴포지션 성공적으로 완료
      ↓
SideEffect 블록 실행 ← 이 시점에서만 실행
```

### suspend 함수 사용 불가

`SideEffect`는 일반 함수이므로 suspend 함수를 호출할 수 없습니다.

```kotlin
SideEffect {
    analytics.setCurrentScreen(screenName)  // ✅ 일반 함수
    // delay(1000)                          // ❌ 컴파일 에러
    // repository.save()                   // ❌ suspend 함수면 에러
}

// suspend가 필요하면 LaunchedEffect를 사용
LaunchedEffect(screenName) {
    delay(1000)
    repository.logScreen(screenName)
}
```

---

## 6. rememberUpdatedState — Effect 재시작 없이 최신 값 참조

(공식문서) Effect의 key로 전달하고 싶지 않지만 항상 최신 값을 사용해야 하는 경우에 씁니다.

### 왜 필요한가 — 람다 캡처 문제

```kotlin
// 문제 상황
@Composable
fun LandingScreen(onTimeout: () -> Unit) {

    // ❌ 문제: delay 3초 동안 부모가 리컴포지션되어
    //    새 onTimeout 람다를 전달해도 여기선 처음 캡처된 람다만 호출됨
    LaunchedEffect(Unit) {
        delay(3000L)
        onTimeout()  // 오래된 람다 호출 가능성
    }
}
```

```kotlin
// 해결
@Composable
fun LandingScreen(onTimeout: () -> Unit) {

    // recompose되어 새 람다가 와도 currentOnTimeout은 항상 최신을 참조
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {  // 타이머는 재시작하지 않음
        delay(3000L)
        currentOnTimeout()  // 항상 최신 람다 호출
    }
}
```

### 내부 동작 원리

내부적으로 `remember { mutableStateOf() }` + `SideEffect`의 조합으로 구현되어 있습니다.

```kotlin
// rememberUpdatedState 내부 구현 (단순화)
@Composable
fun <T> rememberUpdatedState(newValue: T): State<T> {
    val state = remember { mutableStateOf(newValue) }

    // 리컴포지션 성공마다 최신 값으로 업데이트
    SideEffect {
        state.value = newValue
    }

    // 반환되는 건 State 객체 자체이므로
    // LaunchedEffect의 key가 바뀌지 않음 → 재시작 없음
    return state
}
```

---

## 7. produceState — 외부 상태를 Compose State로 변환

(공식문서) Flow, LiveData, RxJava 등 Compose 외부의 비동기 데이터 소스를 `State<T>`로 변환합니다. `initialValue`를 반드시 지정해야 하며, 같은 값을 연속으로 설정하면 recomposition을 건너뜁니다.

```kotlin
@Composable
fun loadNetworkImage(
    url: String,
    imageRepository: ImageRepository = ImageRepository()
): State<Result<Image>> {
    return produceState<Result<Image>>(initialValue = Result.Loading, url, imageRepository) {
        try {
            val image = imageRepository.load(url)
            value = if (image == null) Result.Error else Result.Success(image)
        } catch (e: Exception) {
            value = Result.Error
        }
    }
}
```

### awaitDispose — 구독 해제가 필요할 때

콜백 기반 API처럼 cleanup이 필요한 경우 `awaitDispose`를 사용합니다.

```kotlin
@Composable
fun observeLocationUpdates(context: Context): State<Location?> {
    return produceState<Location?>(initialValue = null, context) {
        val client = LocationServices.getFusedLocationProviderClient(context)
        val callback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                value = result.lastLocation  // 새 위치로 State 업데이트
            }
        }

        client.requestLocationUpdates(locationRequest, callback, Looper.getMainLooper())

        // produceState가 컴포지션을 벗어나거나 key가 바뀌면 호출
        awaitDispose {
            client.removeLocationUpdates(callback)
        }
    }
}
```

### Flow와 함께 쓰기

```kotlin
@Composable
fun <T> Flow<T>.collectAsStateWithProduceState(initial: T): State<T> {
    return produceState(initial) {
        collect { value = it }  // Flow에서 값이 올 때마다 State 업데이트
    }
}
```

### 내부 구현 구조

> 공식문서: `produceState`는 내부적으로 `remember { mutableStateOf(initialValue) }` + `LaunchedEffect`의 조합으로 구현되어 있습니다.

```
produceState(initialValue = Loading, url) { ... }
    ↕ 내부 구현
remember { mutableStateOf(Loading) }
+
LaunchedEffect(url) { producer 블록 실행 }
```

---

## 8. derivedStateOf — 불필요한 Recomposition 방지

(공식문서) **입력 상태가 바뀌는 빈도 > UI 업데이트가 필요한 빈도**인 경우에 사용합니다. 결과값이 실제로 바뀔 때만 recomposition이 일어납니다.

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    val listState = rememberLazyListState()

    // firstVisibleItemIndex: 스크롤마다 0, 1, 2, 3... 계속 바뀜
    // showButton: 0 초과냐 아니냐 — true/false만 필요
    val showButton by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }

    Box {
        LazyColumn(state = listState) { /* ... */ }
        AnimatedVisibility(visible = showButton) { ScrollToTopButton() }
    }
}
```

### 왜 반드시 `remember`로 감싸야 하나

`derivedStateOf`는 이전 결과값을 기억하는 **State 객체**를 생성합니다. `remember` 없이 쓰면 리컴포지션마다 새 객체가 만들어져서 이전 값과 비교 자체가 불가능해집니다.

```kotlin
// ❌ remember 없음 — 리컴포지션마다 새 State 객체 생성, 비교 불가
val badButton by derivedStateOf {
    listState.firstVisibleItemIndex > 0
}

// ✅ remember로 감싸야 이전 값과 비교해서 변경 시에만 recompose
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

### 잘못된 사용 — 오버헤드만 추가되는 경우

```kotlin
var firstName by remember { mutableStateOf("") }
var lastName by remember { mutableStateOf("") }

// ❌ 잘못된 사용 — firstName이나 lastName이 바뀌면 fullName도 항상 바뀜
//    derivedStateOf가 막아줄 recompose가 없음 → 오버헤드만 추가
val fullName by remember { derivedStateOf { "$firstName $lastName" } }

// ✅ 그냥 합치면 됨
val fullName = "$firstName $lastName"
```

**사용 기준:** 입력 상태가 바뀌어도 **결과가 바뀌지 않는 경우**가 자주 있을 때만 씁니다.

---

## 9. snapshotFlow — Compose State를 Flow로 변환

(공식문서) Compose State를 Cold Flow로 변환하여 Flow 연산자를 활용하고 싶을 때 씁니다.

```kotlin
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .map { index -> index > 0 }
        .distinctUntilChanged()
        .filter { it }
        .collect {
            MyAnalyticsService.sendScrolledPastFirstItemEvent()
        }
}
```

### Cold Flow의 특성

`snapshotFlow`는 **Cold Flow**를 반환합니다. collect를 시작하는 순간부터 값을 받기 시작하고, 각 collector는 독립적인 스트림을 가집니다.

```kotlin
val flow = snapshotFlow { state.value }

// collector 1 — 독립적인 스트림
LaunchedEffect(Unit) {
    flow.collect { println("A: $it") }
}

// collector 2 — A와 별개, 공유되지 않음
LaunchedEffect(Unit) {
    flow.collect { println("B: $it") }
}
```

### 기본 내장된 distinctUntilChanged

같은 값이 연속으로 나오면 emit하지 않습니다. Flow의 `distinctUntilChanged()`와 동일한 동작이 기본 포함되어 있습니다.

```kotlin
// state가 1 → 1 → 2 → 2 → 3 으로 바뀌면
snapshotFlow { state.value }
// emit: 1, 2, 3 (중복 제거됨)
```

### Compose 스냅샷 시스템과의 관계

람다 안에서 읽는 **모든 Compose State**가 감시 대상이 됩니다. 그 중 하나라도 바뀌면 람다가 재평가되고 결과가 바뀌면 emit합니다.

```kotlin
LaunchedEffect(Unit) {
    snapshotFlow {
        // user와 posts 둘 다 감시
        Pair(user.value.name, posts.value.size)
    }
    .distinctUntilChanged()
    .collect { (name, count) ->
        updateHeader(name, count)
    }
}
```

### derivedStateOf vs snapshotFlow 선택

| | derivedStateOf | snapshotFlow |
|---|---|---|
| **반환 타입** | `State<T>` | `Flow<T>` |
| **사용 위치** | 컴포저블 본문 | `LaunchedEffect` 내부 |
| **적합한 상황** | UI 표시용 파생 상태 | Flow 연산자 활용, 분석 이벤트 |
| **예시** | 스크롤 버튼 표시 여부 | 분석 이벤트 전송, 로깅 |

---

## 10. Side Effect API 한눈에 비교

| API | 실행 시점 | 정리 필요 | 주 사용처 |
|---|---|---|---|
| `LaunchedEffect` | 진입 시, key 변경 시 | 자동 | 비동기 데이터 로드, 타이머 |
| `rememberCoroutineScope` | 이벤트(클릭 등) 발생 시 | 자동 | 버튼 클릭 → 스크롤, Snackbar |
| `DisposableEffect` | 진입 시 + 종료 시(`onDispose`) | **필수** | 리스너/옵저버 등록·해제 |
| `SideEffect` | Recomposition 성공마다 | 불필요 | Analytics, 외부 SDK 동기화 |
| `rememberUpdatedState` | — | — | Effect 내 최신 콜백 참조 |
| `produceState` | 진입 시, key 변경 시 | `awaitDispose` | 외부 데이터 소스 → State 변환 |
| `derivedStateOf` | — | 자동 | 상태 파생·Recomposition 최소화 |
| `snapshotFlow` | State 변경 시 | 자동 | State → Flow 변환, 분석 이벤트 |

### Effect 선택 흐름

```
코루틴이 필요한가?
├─ YES → 이벤트(클릭 등)에 반응? → YES → rememberCoroutineScope
│        자동으로 실행?           → YES → LaunchedEffect
│
├─ NO → 리소스 해제가 필요한가?   → YES → DisposableEffect
│       외부 객체 동기화?          → YES → SideEffect
│
└─ 상태 파생/변환?
   ├─ 컴포저블 본문에서 쓸 State  → derivedStateOf
   ├─ Flow 연산자가 필요한 State  → snapshotFlow
   └─ 외부 소스 → Compose State  → produceState
```

---

## 11. HorizontalPager / VerticalPager — 스와이프 UI

(워크북) Accompanist에서 Compose Foundation으로 공식 편입된 스와이프 페이지 컴포넌트입니다. 이미지 갤러리, 온보딩 화면, 탭 콘텐츠 등에 널리 활용됩니다.

### 기본 사용법

```kotlin
import androidx.compose.foundation.pager.HorizontalPager
import androidx.compose.foundation.pager.rememberPagerState

@Composable
fun ImageGallery(images: List<String>) {
    val pagerState = rememberPagerState(pageCount = { images.size })
    HorizontalPager(
        state = pagerState,
        modifier = Modifier.fillMaxSize()
    ) { page ->
        AsyncImage(
            model = images[page],
            contentDescription = "이미지 $page",
            contentScale = ContentScale.Crop,
            modifier = Modifier.fillMaxSize()
        )
    }
}
```

> `VerticalPager`는 `HorizontalPager`와 API가 동일하며, 스와이프 방향만 세로입니다.

### PagerState 주요 속성

(공식문서) `rememberPagerState()`로 얻은 `PagerState`를 통해 다양한 정보를 읽을 수 있습니다.

| 속성 | 설명 |
|---|---|
| `currentPage` | 스냅 위치에 가장 가까운 페이지 (즉시 업데이트) |
| `settledPage` | 애니메이션/스크롤이 멈춘 후의 페이지 |
| `targetPage` | 스크롤이 끝날 예상 위치 |
| `currentPageOffsetFraction` | 현재 페이지에서의 거리 — 스크롤 효과 구현에 활용 |

### 프로그래밍 방식 페이지 이동

```kotlin
val pagerState = rememberPagerState(pageCount = { items.size })
val scope = rememberCoroutineScope()

// 현재 페이지 표시
Text("현재: ${pagerState.currentPage + 1} / ${items.size}")

// 즉시 이동 (애니메이션 없음)
Button(onClick = { scope.launch { pagerState.scrollToPage(5) } }) {
    Text("5페이지로 이동")
}

// 애니메이션 포함 이동
Button(onClick = {
    scope.launch { pagerState.animateScrollToPage(pagerState.currentPage + 1) }
}) { Text("다음 →") }
```

### 페이지 변경 감지 (snapshotFlow 활용)

(공식문서) `snapshotFlow`로 페이지 변경에 반응하면 Analytics 전송, 탭 연동 등에 활용할 수 있습니다.

```kotlin
LaunchedEffect(pagerState) {
    snapshotFlow { pagerState.currentPage }.collect { page ->
        Log.d("Pager", "Page changed to $page")
    }
}
```

### 페이지 인디케이터 (Dot Indicator)

(워크북) 현재 페이지를 시각적으로 표시하는 점 인디케이터를 직접 구현합니다.

```kotlin
@Composable
fun PagerDotIndicator(pagerState: PagerState, pageCount: Int) {
    Row(
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        modifier = Modifier.padding(16.dp)
    ) {
        repeat(pageCount) { index ->
            val isSelected = pagerState.currentPage == index
            Box(
                modifier = Modifier
                    .size(if (isSelected) 10.dp else 8.dp)
                    .clip(CircleShape)
                    .background(if (isSelected) Color.Black else Color.Gray)
            )
        }
    }
}
```

### 스크롤 기반 시각 효과

(공식문서) `currentPageOffsetFraction`을 활용하면 페이지 전환 시 투명도·크기 변화 같은 시각 효과를 만들 수 있습니다.

```kotlin
HorizontalPager(state = pagerState) { page ->
    Card(
        Modifier
            .size(200.dp)
            .graphicsLayer {
                val pageOffset = (
                    (pagerState.currentPage - page) + pagerState.currentPageOffsetFraction
                ).absoluteValue

                // 현재 페이지는 100%, 나머지는 50%
                alpha = lerp(start = 0.5f, stop = 1f,
                    fraction = 1f - pageOffset.coerceIn(0f, 1f))
            }
    ) { /* 카드 내용 */ }
}
```

### 페이지 크기 커스터마이징

(공식문서) 기본값은 전체 화면 크기이지만, 고정 크기나 커스텀 크기로 한 화면에 여러 페이지를 노출할 수도 있습니다.

```kotlin
// 고정 크기
HorizontalPager(state = pagerState, pageSize = PageSize.Fixed(200.dp)) { /* ... */ }

// 한 화면에 3페이지 표시
private val threePagesPerViewport = object : PageSize {
    override fun Density.calculateMainAxisPageSize(availableSpace: Int, pageSpacing: Int) =
        (availableSpace - 2 * pageSpacing) / 3
}
```

### Auto-Advance Pager

(공식문서) 사용자가 드래그·터치 중일 때는 자동 전환을 멈추는 패턴입니다.

```kotlin
@Composable
fun AutoAdvancePager(pageItems: List<Color>) {
    val pagerState = rememberPagerState(pageCount = { pageItems.size })
    val pagerIsDragged by pagerState.interactionSource.collectIsDraggedAsState()

    if (!pagerIsDragged) {
        LaunchedEffect(pagerState) {
            while (true) {
                delay(2000)
                val next = (pagerState.currentPage + 1) % pageItems.size
                pagerState.animateScrollToPage(next)
            }
        }
    }

    HorizontalPager(state = pagerState) { page ->
        Box(Modifier.fillMaxSize().background(pageItems[page]))
    }
}
```

---

## 12. TabRow + HorizontalPager 연동

(워크북) `PagerState`와 `TabRow`를 연결하면 탭 클릭 시 페이지가 전환되고, 스와이프로 페이지를 넘기면 탭 인디케이터도 자동으로 따라 이동합니다.

```kotlin
val tabs = listOf("전체", "Tops & T-Shirts", "Sale")
val pagerState = rememberPagerState(pageCount = { tabs.size })
val scope = rememberCoroutineScope()

// 탭과 페이지를 PagerState 하나로 연결
TabRow(selectedTabIndex = pagerState.currentPage) {
    tabs.forEachIndexed { index, title ->
        Tab(
            selected = pagerState.currentPage == index,
            onClick = {
                scope.launch { pagerState.animateScrollToPage(index) }
            },
            text = { Text(title) }
        )
    }
}

HorizontalPager(state = pagerState) { page ->
    when (page) {
        0 -> AllProductsScreen()
        1 -> TopsScreen()
        2 -> SaleScreen()
    }
}
```

---

## 13. ModalBottomSheet

(워크북) 화면 하단에서 올라오는 시트(Sheet) UI입니다. `SheetState`로 노출/숨김을 제어합니다.

```kotlin
@Composable
fun ProductDetailSheet(product: Product) {
    var showSheet by remember { mutableStateOf(false) }
    val sheetState = rememberModalBottomSheetState()
    val scope = rememberCoroutineScope()

    Button(onClick = { showSheet = true }) { Text("사이즈 선택") }

    if (showSheet) {
        ModalBottomSheet(
            onDismissRequest = { showSheet = false },
            sheetState = sheetState
        ) {
            SizePickerContent(
                onConfirm = {
                    scope.launch { sheetState.hide() }
                        .invokeOnCompletion { showSheet = false }
                }
            )
        }
    }
}
```

(공식문서) `SheetState`의 주요 함수와 속성입니다.

| 항목 | 설명 |
|---|---|
| `show()` | 시트를 펼침 (suspend) |
| `hide()` | 시트를 접음 (suspend) |
| `isVisible` | 현재 표시 여부 |

> `hide()`는 suspend 함수이므로 반드시 코루틴 스코프에서 호출해야 합니다. 숨긴 후에는 `invokeOnCompletion`으로 composition에서 제거해야 합니다.

---

## 14. Dialog — AlertDialog & Dialog

### AlertDialog

(워크북) 사용자에게 중요한 결정을 요구할 때 쓰는 모달 다이얼로그입니다.

```kotlin
var openDialog by remember { mutableStateOf(false) }

if (openDialog) {
    AlertDialog(
        onDismissRequest = { openDialog = false },
        title = { Text("위시리스트에 추가") },
        text  = { Text("이 상품을 위시리스트에 추가하시겠습니까?") },
        confirmButton = {
            TextButton(onClick = { addToWishlist(); openDialog = false }) {
                Text("추가")
            }
        },
        dismissButton = {
            TextButton(onClick = { openDialog = false }) { Text("취소") }
        }
    )
}
```

(공식문서) `icon` 파라미터로 다이얼로그 상단에 아이콘을 추가할 수 있습니다.

```kotlin
AlertDialog(
    icon = { Icon(Icons.Default.Info, contentDescription = null) },
    title = { Text("Alert dialog example") },
    text  = { Text("This is an example of an alert dialog with buttons.") },
    onDismissRequest = { openAlertDialog = false },
    confirmButton = {
        TextButton(onClick = { onConfirmation(); openAlertDialog = false }) {
            Text("Confirm")
        }
    },
    dismissButton = {
        TextButton(onClick = { openAlertDialog = false }) { Text("Dismiss") }
    }
)
```

### Dialog (커스텀 다이얼로그)

(공식문서) `AlertDialog`와 달리 레이아웃을 완전히 커스터마이징할 수 있습니다. `Card` 같은 컨테이너로 반드시 감싸야 합니다.

```kotlin
Dialog(onDismissRequest = { onDismissRequest() }) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .height(375.dp)
            .padding(16.dp),
        shape = RoundedCornerShape(16.dp),
    ) {
        Column(
            modifier = Modifier.fillMaxSize(),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Image(painter = painter, contentDescription = imageDescription,
                contentScale = ContentScale.Fit,
                modifier = Modifier.height(160.dp))
            Text(text = "Dialog with image", modifier = Modifier.padding(16.dp))
            Row(modifier = Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.Center) {
                TextButton(onClick = { onDismissRequest() }, modifier = Modifier.padding(8.dp)) {
                    Text("Dismiss")
                }
                TextButton(onClick = { onConfirmation() }, modifier = Modifier.padding(8.dp)) {
                    Text("Confirm")
                }
            }
        }
    }
}
```

### AlertDialog vs Dialog 선택 기준

| 상황 | 사용할 컴포넌트 |
|---|---|
| 표준 확인/취소 버튼 2개 | `AlertDialog` |
| 이미지, 폼, 복잡한 레이아웃 | `Dialog` |

---

## 15. Coil — Compose 이미지 로딩

(워크북) 기존 View 기반 Android 개발에서는 Glide 또는 Picasso를 주로 사용했습니다. 하지만 이 라이브러리들은 `ImageView`를 직접 참조하는 방식으로 설계되어 있어서 Composable 함수 안에서 자연스럽게 쓰기 어렵습니다.

|  | Glide | Picasso | Coil |
|---|---|---|---|
| 언어 | Java | Java | Kotlin |
| 비동기 처리 | 자체 스레드풀 | 자체 스레드풀 | Coroutines |
| Compose 지원 | 별도 extension 필요 | 미지원 | 공식 지원 |
| 용량 | 큼 | 중간 | 작음 |

### 의존성 추가

```kotlin
// build.gradle.kts (app)
dependencies {
    implementation("io.coil-kt.coil3:coil-compose:3.x.x")  // 최신 버전 확인
    implementation("io.coil-kt.coil3:coil-network-okhttp:3.x.x")
}
```

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />
```

### AsyncImage — 기본 사용법

(워크북) `AsyncImage`는 Coil이 제공하는 핵심 컴포저블입니다. URL 문자열을 `model`에 넘기면 비동기로 이미지를 불러와 화면에 표시합니다.

```kotlin
AsyncImage(
    model = "https://example.com/image.jpg",
    contentDescription = "상품 이미지",
    modifier = Modifier
        .fillMaxWidth()
        .height(200.dp)
)
```

(공식문서) `AsyncImage`는 Compose의 레이아웃 제약(constraints)을 기반으로 **로드할 이미지 크기를 자동으로 결정**합니다. 대부분의 경우 `AsyncImage`를 우선 사용하세요.

> `contentDescription`은 접근성(Accessibility)을 위한 필수 파라미터입니다. 순수 장식용 이미지라면 `null`을 전달하고, 의미 있는 이미지라면 반드시 설명 문자열을 넣어주세요.

### placeholder / error / fallback 처리

(워크북) 네트워크 이미지는 로딩 시간이 존재하고 실패할 수도 있습니다.

| 파라미터 | 표시 시점 |
|---|---|
| `placeholder` | 이미지를 불러오는 **동안** |
| `error` | 이미지 로딩에 **실패**했을 때 |
| `fallback` | `model`이 **null**일 때 (미지정 시 `error`와 동일) |

```kotlin
AsyncImage(
    model = product.imageUrl,
    contentDescription = product.name,
    placeholder = painterResource(R.drawable.ic_placeholder),
    error = painterResource(R.drawable.ic_error),
    fallback = painterResource(R.drawable.ic_fallback),
    modifier = Modifier.fillMaxWidth()
)
```

### ContentScale — 이미지를 어떻게 채울까?

(워크북) `contentScale` 파라미터로 이미지가 주어진 공간을 어떻게 채울지 결정합니다.

| ContentScale | 동작 |
|---|---|
| `Crop` | 비율 유지하며 공간을 꽉 채움. 넘치는 부분은 잘림 |
| `Fit` | 비율 유지하며 공간 안에 전체가 보이도록 축소. 여백 생길 수 있음 |
| `FillBounds` | 비율 무시하고 공간을 완전히 채움. 이미지가 늘어날 수 있음 |
| `FillWidth` | 너비에 맞춰 채우고, 높이는 비율에 따라 결정 |
| `FillHeight` | 높이에 맞춰 채우고, 너비는 비율에 따라 결정 |
| `Inside` | 이미지가 공간보다 클 때만 `Fit`처럼 축소. 작으면 원본 크기 유지 |
| `None` | 크기 조정 없이 원본 크기 그대로 표시 |

> 상품 목록에는 `Crop`이 가장 무난합니다. 이미지 크기가 제각각이어도 그리드 레이아웃에서 일관된 크기를 유지하기 때문입니다.

```kotlin
AsyncImage(
    model = product.imageUrl,
    contentDescription = product.name,
    contentScale = ContentScale.Crop,
    modifier = Modifier
        .size(150.dp)
        .clip(RoundedCornerShape(8.dp))
)
```

### SubcomposeAsyncImage — 상태별 슬롯 UI

(공식문서) 로딩/성공/실패 상태에 따라 서로 다른 컴포저블을 표시하고 싶을 때 사용합니다. 단, subcomposition은 일반 composition보다 느리므로 성능이 중요한 부분에는 주의가 필요합니다.

```kotlin
SubcomposeAsyncImage(
    model = "https://example.com/image.jpg",
    loading = { CircularProgressIndicator() },
    contentDescription = stringResource(R.string.description),
)
```

### ImageRequest — 세부 설정

(워크북) 단순 URL 이상의 설정이 필요할 때는 `ImageRequest`를 직접 만들어 `model`에 전달합니다.

```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data("https://example.com/image.jpg")
        .crossfade(true)                         // 로딩 완료 시 페이드인 효과
        .memoryCachePolicy(CachePolicy.ENABLED)  // 메모리 캐시 사용
        .diskCachePolicy(CachePolicy.ENABLED)    // 디스크 캐시 사용
        .transformations(
            RoundedCornersTransformation(16f)    // 둥근 모서리 변환
            // BlurTransformation(context, 10f) // 블러 효과
        )
        .build(),
    contentDescription = "상품 이미지"
)
```

> `CircleCropTransformation`처럼 Transformation으로 모양을 자르는 방식보다, Compose의 `Modifier.clip(CircleShape)`을 사용하는 것이 더 권장됩니다. Modifier 방식이 Compose의 렌더링 파이프라인과 더 잘 통합되기 때문입니다.

### Coil 컴포저블 선택 기준

(공식문서) 세 가지 방식 중 상황에 맞는 것을 선택합니다.

| 방식 | 사용 시점 |
|---|---|
| `AsyncImage` | 대부분의 경우 — 크기 자동 결정, 사용 간단 |
| `SubcomposeAsyncImage` | 상태별 슬롯 UI가 필요하고 초기 `Empty` 상태 허용 불가 |
| `rememberAsyncImagePainter` | `Painter` 객체가 필요하거나 상태를 직접 관찰해야 할 때 |
