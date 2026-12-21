---
publish: false
---
# yappu-world-android 코드 분석

> 레포: https://github.com/YAPP-admin/yappu-world-android (develop 브랜치)  
> 분석일: 2026-05-18  
> YAPP 동아리 공식 앱 — Kotlin + Jetpack Compose + Clean Architecture + MVI

---

## 전체 구조 한눈에 보기

```
YappOfficial (root)
├── app/                   # 진입점, DI 바인딩, NavHost
├── build-logic/           # Convention Gradle Plugins
├── detekt/                # 커스텀 정적분석 룰
│
├── core/
│   ├── model/             # 순수 도메인 모델 (Kotlin only, Android 의존 없음)
│   ├── data-api/          # Repository 인터페이스
│   ├── data/              # Repository 구현체 + 네트워크 + 로컬 DB
│   ├── domain/            # UseCase
│   ├── designsystem/      # Compose 테마 + 공통 컴포넌트
│   ├── ui/                # MVI 인프라, 공통 UI 유틸
│   ├── common-android/    # Crashlytics 연동 등 Android 공통 유틸
│   └── testing/           # 테스트 유틸
│
└── feature/
    ├── home/  login/  signup/  notice/
    ├── schedule/  profile/  history/
    ├── setting/  session/
```

**모듈 의존성 방향 (단방향)**

```
app → feature:* → core:ui / core:domain / core:data-api / core:model
                        ↑
              core:data (구현체, app에서만 알고 있음)
```

feature는 `data` 구현체를 직접 모름 → **인터페이스 격리(DIP)**

---

## 주니어용 — 이것만 봐도 배울 게 많다

### 1. Contract 패턴으로 화면 상태 정리하기

모든 feature 모듈이 `XxxContract.kt` 파일 하나에 State / Intent / SideEffect를 몰아서 정의합니다.

```kotlin
// feature/home/HomeContract.kt
data class HomeState(
    val isLoading: Boolean = true,
    val sessions: List<Session> = emptyList(),
)

sealed interface HomeIntent {
    data object ClickRequestAttendCode : HomeIntent
    data class ClickSessionItem(val sessionId: String) : HomeIntent
}

sealed interface HomeSideEffect {
    data object NavigateToLogin : HomeSideEffect
    data class ShowToast(val message: String) : HomeSideEffect
}
```

**왜 좋은가?**  
화면 하나의 상태, 사용자 행동, 부수효과가 파일 하나에 있어서 어떤 동작이 가능한지 한눈에 파악됩니다. 새 기능 추가 시 여기에 타입 하나 추가하면 끝.

---

### 2. Route / Screen 분리 패턴

```kotlin
// HomeRoute.kt — ViewModel 연결 담당
@Composable
fun HomeRoute(viewModel: HomeViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    HomeScreen(state = state, onIntent = viewModel::onIntent)
}

// HomeScreen.kt — 순수 UI, 상태와 콜백만 받음
@Composable
fun HomeScreen(
    state: HomeState,
    onIntent: (HomeIntent) -> Unit,
) { ... }
```

**왜 좋은가?**  
`HomeScreen`은 ViewModel을 몰라서 Preview나 테스트 시 더미 데이터만 넣으면 바로 확인 가능합니다.

---

### 3. MVI IntentStore — 직접 만든 경량 MVI

외부 라이브러리(Orbit, MVI Kotlin) 없이 약 50줄로 MVI 인프라를 구현했습니다.

```kotlin
// core:ui/mvi/MviIntentStore.kt
interface MviIntentStore<STATE, INTENT, EFFECT> {
    val uiState: StateFlow<STATE>          // 화면 상태 (중복 소비 OK)
    val sideEffects: Flow<EFFECT>          // 일회성 이벤트 (토스트, 네비게이션)
    fun onIntent(intent: INTENT)
}
```

- **StateFlow** → 화면 상태: 새로 구독해도 마지막 값 바로 받음
- **Channel(BUFFERED)** → SideEffect: 한 번만 소비됨 (토스트가 두 번 뜨지 않음)

---

### 4. yappClickable — 클릭 디바운스 Modifier

```kotlin
// 300ms 내 중복 클릭 무시, 리플 커스터마이징
Modifier.yappClickable(isSingleClick = true) { /* 한 번만 호출됨 */ }
```

버튼을 빠르게 두 번 탭해도 API 호출이 한 번만 됩니다. 실무에서 자주 필요한 패턴인데 간결하게 구현했습니다.

---

### 5. Throwable.record() — Crashlytics 1줄 통합

```kotlin
// core:common-android
fun Throwable.record() {
    Timber.e(this)
    Firebase.crashlytics.recordException(this)
}

// 사용
} catch (e: Exception) {
    e.record()
}
```

로깅과 크래시 리포팅을 한 줄로 처리. 확장 함수를 어떻게 활용하는지 좋은 예시입니다.

---

### 6. runCatchingIgnoreCancelled

```kotlin
// 코루틴 취소는 다시 던지고, 나머지 예외만 Result로 감쌈
suspend fun <T> runCatchingIgnoreCancelled(block: suspend () -> T): Result<T> {
    return try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e  // 취소는 무시하면 안 됨!
    } catch (e: Throwable) {
        Result.failure(e)
    }
}
```

**왜 중요한가?**  
일반 `runCatching`은 `CancellationException`도 잡아버려서 코루틴 취소가 제대로 안 됩니다. UseCase에서 이걸 일관되게 쓰면 코루틴 생명주기 버그를 방지할 수 있습니다.

---

## 시니어용 — 설계 의사결정 분석

### 1. build-logic Convention Plugin 체계

새 feature 모듈 `build.gradle.kts`:

```kotlin
plugins {
    alias(libs.plugins.yapp.android.feature)  // 이 한 줄로 끝
}

android { namespace = "com.yapp.feature.home" }
```

`yapp.android.feature` 플러그인 내부에서 자동 처리되는 것들:
- `configureKotlinAndroid()` — compileSdk 35, minSdk 28, JVM 17
- `configureCompose()` — BOM, Material3, Navigation, Preview, Strong Skipping Mode
- `configureHiltAndroid()` — Hilt 플러그인 + KSP
- `core:ui`, `core:designsystem`, `core:model`, `core:domain`, `core:data-api`, `core:common-android` 의존성

**트레이드오프:**  
플러그인 하나에 모든 게 묶여 있어서 새 모듈 추가가 빠르지만, feature 간 의존성 차이를 세밀하게 조정하기 어렵습니다. 이 정도 규모 프로젝트에서는 합리적인 선택.

```kotlin
// Extension.kt — Library/Application 익스텐션 통합 처리
internal fun Project.androidExtension() =
    runCatching { extensions.getByType<LibraryExtension>() }
        .getOrElse { extensions.getByType<ApplicationExtension>() }
```

---

### 2. data-api / data 분리 — 인터페이스 격리

```
core:data-api/
  AuthRepository.kt (interface)
  ScheduleRepository.kt (interface)

core:data/
  AuthRepositoryImpl.kt  ← Retrofit, DataStore 의존
  ScheduleRepositoryImpl.kt
```

`feature` 모듈의 의존성:

```
feature:home → core:data-api (O)
feature:home → core:data (X, 컴파일 오류)
```

**효과:**
- feature 단위 테스트 시 `FakeAuthRepository` 교체 가능
- data 레이어 변경(Retrofit → Ktor 등)이 feature에 영향 없음
- 모듈 간 경계가 컴파일 타임에 강제됨

---

### 3. 네트워크 레이어 설계

```
Retrofit 호출
    ↓
ResultCallAdapterFactory
    ↓
ApiResultCallAdapter
    ↓
YappResponse<T> 언래핑 → data 추출
    ↓ (에러 시)
YappErrorResponse 파싱 → YappServerError 예외 변환
    ↓
Repository에서 Result<T> 수신
```

API 선언 예시:

```kotlin
// 에러 처리 코드가 전혀 없음 — 어댑터가 다 처리
@GET("/api/sessions")
suspend fun getSessions(): YappResponse<List<SessionDto>>

// 빈 바디 응답은 Optional로 구분
@POST("/api/attend")
suspend fun postAttend(@Body body: AttendBody): Optional<Unit>
```

**`TokenAuthenticator`** — OkHttp 레벨에서 401 자동 갱신:

```kotlin
override fun authenticate(route: Route?, response: Response): Request? {
    val newToken = runBlocking { tokenRepository.refreshToken() }  // ← 알려진 트레이드오프
    return response.request.newBuilder()
        .header("Authorization", "Bearer $newToken")
        .build()
}
```

`runBlocking` 사용은 OkHttp 스레드를 블록하지만, Authenticator 인터페이스가 suspend를 지원하지 않아 불가피한 선택. 프로덕션에서 흔히 채택되는 패턴.

---

### 4. Proto DataStore 활용

```protobuf
// position_config.proto
message PositionConfig {
  repeated string positions = 1;
  int64 last_updated = 2;
}
```

```kotlin
// 타입 안전한 로컬 캐시
dataStore.updateData { current ->
    current.toBuilder()
        .addAllPositions(newPositions)
        .setLastUpdated(System.currentTimeMillis())
        .build()
}
```

**JSON SharedPreferences 대비 장점:**
- 스키마가 `.proto` 파일로 명시적으로 관리됨
- 필드 추가/삭제 시 하위 호환성 규칙 있음
- 타입 안전 (문자열 파싱 오류 없음)

---

### 5. Compose 디자인 시스템

```kotlin
// CompositionLocal 기반 커스텀 테마
@Composable
fun YappTheme(content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalColorScheme provides YappColorScheme(...),
        LocalTypography provides YappTypography(...),
    ) {
        content()
    }
}

// 사용
val color = YappTheme.colorScheme.primaryNormal
val style = YappTheme.typography.titleBold
```

**`@Immutable` 적용으로 Recomposition 최적화:**

```kotlin
@Immutable
data class YappColorScheme(
    val primaryNormal: Color,
    val labelNormal: Color,
    // ...
)
```

`@Immutable`이 없으면 Compose 컴파일러가 data class를 안정적(stable)으로 인식 못 해서 불필요한 리컴포지션 발생.

---

### 6. Detekt + Reviewdog CI 파이프라인

```yaml
# PR마다 자동 실행
- run: ./gradlew detekt --continue
- run: ./gradlew mergeDetektReports
- run: cat build/reports/detekt/detekt.xml | reviewdog -f=checkstyle -reporter=github-pr-review
```

정적 분석 결과가 PR 인라인 코멘트로 달림 → 별도 대시보드 확인 불필요. `--continue` 옵션으로 한 모듈 실패해도 전체 분석 완료.

---

## 잘 된 점 요약

| 항목                | 내용                                                    |
| ----------------- | ----------------------------------------------------- |
| 모듈 구조             | feature / core 계층 분리, data-api 격리로 DIP 실현             |
| Convention Plugin | build.gradle 중복 제거, 신규 모듈 추가 비용 최소화                   |
| MVI 구현            | 외부 라이브러리 없이 경량으로 직접 구현, SideEffect Channel 처리         |
| 네트워크 레이어          | CallAdapter 체인으로 응답 변환 자동화, Optional 지원               |
| 보안                | EncryptedDataStore + KSP 어노테이션으로 토큰 암호화 저장            |
| 디자인 시스템           | @Immutable 컬러 + CompositionLocal 테마, 실무 수준 컴포넌트       |
| CI                | Detekt + Reviewdog PR 인라인 리뷰, CodeRabbit AI 코드리뷰 통합   |
| 코루틴 안전성           | runCatchingIgnoreCancelled로 CancellationException 재전파 |

## 참고할 점 (내 프로젝트에 적용해볼 것)

- [ ] `XxxContract.kt`로 State / Intent / SideEffect 한 파일에 모으기
- [ ] Route / Screen Composable 분리 (ViewModel 없는 순수 UI)
- [ ] `runCatchingIgnoreCancelled` 유틸 추가
- [ ] 클릭 디바운스 Modifier 적용
- [ ] `Throwable.record()` 확장 함수로 로깅 일원화
- [ ] build-logic Convention Plugin 도입 (모듈 많아질 때)
- [ ] data-api / data 분리 (테스트 용이성)

---

## 참고 링크

- [레포지토리](https://github.com/YAPP-admin/yappu-world-android)
- [Now in Android — Convention Plugin 레퍼런스](https://github.com/android/nowinandroid)
- [Detekt 공식 문서](https://detekt.dev)
- [Reviewdog](https://github.com/reviewdog/reviewdog)
