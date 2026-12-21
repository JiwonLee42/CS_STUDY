---
date: 2026-05-11
---
# 🚀 Jetpack Compose 7주차 핵심 정리

---

## 1. 선언형 UI vs 명령형 UI

| 구분   | 명령형 (XML)                                    | 선언형 (Compose)             |
| ---- | -------------------------------------------- | ------------------------- |
| 방식   | 뷰를 찾고 직접 변경 (`setText()`, `setVisibility()`) | 상태에 따라 UI가 어떻게 보일지 **선언** |
| 업데이트 | 개발자가 수동으로 View 조작                            | 상태 변경 시 프레임워크가 자동으로 재구성   |
| 파일   | XML + Kotlin 분리                              | Kotlin 단일 파일              |
| 진입점  | `setContentView(R.layout.activity_main)`     | `setContent { }`          |

---

## 2. @Composable 어노테이션

```kotlin
@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(text = "Hello $name!", modifier = modifier)
}
```

| 규칙 | 설명 |
|------|------|
| **네이밍** | `Unit` 반환 컴포저블은 반드시 **PascalCase** (대문자 시작) |
| **호출 위치** | `@Composable` 함수 **내부에서만** 다른 컴포저블 호출 가능 |
| **@Preview** | 미리보기를 보려면 반드시 `@Preview` 어노테이션 필요 |
| **반환값** | UI를 그리는 컴포저블은 `Unit` 반환. 위젯 객체를 반환하지 않음 |

### 컴포저블 함수가 반드시 지켜야 할 3가지 속성

| 속성 | 설명 |
|------|------|
| **빠름** | 애니메이션 매 프레임마다 실행될 수 있으므로 빠르게 실행돼야 함 |
| **멱등원** | 동일한 인수로 여러 번 호출해도 항상 같은 결과를 냄 |
| **부작용 없음** | 전역 변수 수정, `random()` 호출 등 외부 상태를 변경하지 않음 |

```kotlin
// ❌ 부작용 있는 컴포저블 — items++가 재구성마다 실행되어 잘못된 값 표시
@Composable
fun ListWithBug(myList: List<String>) {
    var items = 0
    Column {
        for (item in myList) {
            Text("Item: $item")
            items++  // ❌ 재구성될 때마다 실행됨
        }
    }
    Text("Count: $items")  // 항상 틀린 값
}

// ✅ 부작용 없는 컴포저블
@Composable
fun ListComposable(myList: List<String>) {
    Row {
        Column {
            for (item in myList) { Text("Item: $item") }
        }
        Text("Count: ${myList.size}")  // 외부 상태 없이 직접 계산
    }
}
```

> DB 읽기, 네트워크 호출 등 무거운 작업은 컴포저블 안에서 직접 하지 말고 **백그라운드 코루틴에서 처리 후 상태로 전달**

---

## 3. 자주 쓰는 위젯 (Composable) 비교표

| Compose | XML 대응 | 핵심 파라미터 |
|---------|---------|-------------|
| `Text` | `TextView` | `text`, `color`, `fontSize`, `fontWeight` |
| `TextField` | `EditText` | `value`, `onValueChange`, `label`, `placeholder` |
| `Button` | `Button` | `onClick`, 내부 람다로 콘텐츠 구성 |
| `Image` | `ImageView` | `painter`, `contentDescription` (null 가능하나 비추) |

### 주요 위젯 코드 예시

```kotlin
// Text
Text(text = "안녕!", color = Color.Blue, fontSize = 20.sp, fontWeight = FontWeight.Bold)

// TextField (상태 필요)
var text by remember { mutableStateOf("") }
TextField(value = text, onValueChange = { text = it }, label = { Text("아이디") })

// Button
Button(onClick = { /* 클릭 로직 */ }) { Text("클릭") }

// Image
Image(
    painter = painterResource(id = R.drawable.my_image),
    contentDescription = "프로필 사진",
    modifier = Modifier.size(100.dp)
)
```

---

## 4. 레이아웃 비교표

| Compose | XML 대응 | 정렬 방향 | 주요 속성 |
|---------|---------|---------|---------|
| `Column` | `LinearLayout (vertical)` | 수직 (위→아래) | `horizontalAlignment`, `verticalArrangement` |
| `Row` | `LinearLayout (horizontal)` | 수평 (좌→우) | `verticalAlignment`, `horizontalArrangement` |
| `Box` | `FrameLayout` | Z축 (겹치기) | `contentAlignment` |

```kotlin
// Column
Column(horizontalAlignment = Alignment.CenterHorizontally) {
    Text("첫 번째")
    Text("두 번째")
}

// Row
Row(verticalAlignment = Alignment.CenterVertically) {
    Image(...)
    Column { Text("이름"); Text("상태") }
}

// Box (겹치기)
Box(contentAlignment = Alignment.BottomEnd) {
    Image(...)   // 배경
    Icon(...)    // 오른쪽 하단에 겹침
}
```

---

## 5. Modifier

> 컴포저블의 크기, 레이아웃, 동작, 외관을 변경하는 핵심 도구

| Modifier 함수                          | 역할            |
| ------------------------------------ | ------------- |
| `.fillMaxSize()` / `.fillMaxWidth()` | 부모 크기에 맞게 채우기 |
| `.size(100.dp)`                      | 고정 크기 지정      |
| `.padding(16.dp)`                    | 내부/외부 여백      |
| `.background(Color.Blue)`            | 배경색           |
| `.clickable { }`                     | 클릭 이벤트        |
| `.clip(RoundedCornerShape(8.dp))`    | 모서리 둥글게       |

### ⚠️ Modifier 순서 주의

```kotlin
// 패딩 먼저 → 배경: 패딩 영역에 배경 없음
Modifier.padding(24.dp).background(Color.Green)

// 배경 먼저 → 패딩: 패딩 포함 전체에 배경 적용
Modifier.background(Color.Green).padding(24.dp)
```

---

## 6. Compose 생명주기

```
[Composition 시작] → [Recomposition (반복)] → [Composition 종료]
      탄생                   변화                      소멸
```

| 단계 | 설명 |
|------|------|
| **Enter** | 컴포저블 함수가 처음 실행되어 화면에 나타남 |
| **Recomposition** | 상태(State)가 바뀌어 함수를 다시 실행 |
| **Leave** | 컴포저블이 화면에서 사라짐 |

> 컴포지션은 **초기 컴포지션**으로만 생성되고, **리컴포지션**으로만 업데이트된다. 다른 방법 없음.

### Recomposition 특징 5가지

| 특징 | 설명 |
|------|------|
| **지능적 재구성** | 값이 바뀐 컴포저블만 골라서 다시 실행 (전체 X) |
| **순서 미보장** | 성능 최적화를 위해 실행 순서를 임의로 변경 가능 |
| **병렬 실행** | 여러 스레드에서 동시에 함수 실행 가능 → 전역 변수 수정 주의 |
| **낙관적 실행** | 매개변수가 변경됐다고 판단하면 즉시 재구성 시작. 완료 전에 다시 변경되면 **취소하고 재시작** |
| **매우 자주 실행** | 애니메이션 매 프레임마다 실행될 수 있음 → 컴포저블 안에서 무거운 작업 금지 |

#### 낙관적 실행 주의점

재구성이 취소되더라도 부작용(Side Effect)은 이미 실행됐을 수 있음 → 일관되지 않은 상태 발생 가능.
그래서 컴포저블은 반드시 **멱등원 + 부작용 없음** 을 지켜야 한다.

```kotlin
// ❌ 재구성이 취소돼도 이미 실행된 부작용은 되돌릴 수 없음
@Composable
fun BadExample() {
    globalCounter++  // 재구성 취소돼도 이미 증가됨
    Text("$globalCounter")
}
```

---

### 호출 사이트 (Call Site)

> 컴포저블 인스턴스는 **소스 코드 내 호출 위치(call site)** 로 식별된다

```kotlin
@Composable
fun LoginScreen(showError: Boolean) {
    if (showError) {
        LoginError()   // 조건부 호출
    }
    LoginInput()       // 항상 호출
}
```

- `showError`가 false → true로 바뀌면 `LoginError`만 추가되고, `LoginInput`은 **재구성 안 됨**
- 같은 호출 사이트에서 같은 컴포저블을 여러 번 호출하면 **실행 순서**로 인스턴스 구분

---

### key() — 인스턴스 식별자 지정

리스트 중간에 아이템이 추가/삭제/재정렬되면, key 없이는 **위치가 바뀐 모든 아이템이 재구성**된다.

```kotlin
// ❌ key 없음: 목록 앞에 추가 시 모든 아이템 재구성
@Composable
fun MoviesScreen(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            MovieOverview(movie)  // 위치 기반으로만 구분
        }
    }
}

// ✅ key 있음: 위치가 바뀌어도 동일 인스턴스 재사용
@Composable
fun MoviesScreen(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            key(movie.id) {        // id로 인스턴스 식별
                MovieOverview(movie)
            }
        }
    }
}

// LazyColumn은 items DSL에서 바로 지정
LazyColumn {
    items(movies, key = { it.id }) { movie ->
        MovieOverview(movie)
    }
}
```

> Side Effect가 있는 컴포저블(이미지 로딩 등)에서 key를 빠뜨리면, 재정렬 시 Effect가 취소되고 재시작된다.

---

### 스마트 리컴포지션 — 건너뛰기 조건

입력이 변경되지 않으면 Compose는 컴포저블 실행을 **완전히 건너뜀**.  
단, 아래 조건 중 하나라도 해당되면 건너뛸 수 없다:

| 건너뛸 수 없는 경우 | 설명 |
|------------------|------|
| 반환 타입이 `Unit`이 아님 | 값을 반환하는 컴포저블 |
| `@NonRestartableComposable` / `@NonSkippableComposable` | 명시적으로 건너뛰기 비허용 |
| 파라미터 타입이 **불안정(Unstable)** | Compose가 변경 감지를 보장할 수 없음 |

---

### 안정성 (Stability)

Compose가 **안정적(Stable)** 이라고 판단하는 타입만 스마트 리컴포지션의 대상이 된다.

**자동으로 안정적으로 간주되는 타입:**

| 타입 | 이유 |
|------|------|
| `Boolean`, `Int`, `Long`, `Float`, `Char` 등 기본형 | 불변 |
| `String` | 불변 |
| 람다 (함수 타입) | 불변 |
| `MutableState<T>` | 값 변경 시 Compose에 자동 알림 |

**불안정으로 간주되는 타입:**

```kotlin
// 인터페이스 → 구현이 가변일 수 있어서 불안정으로 간주
interface UserRepository { ... }

// 변경 가능한 공개 속성이 있는 클래스
class User(var name: String)  // var → 불안정
```

**`@Stable` / `@Immutable` 어노테이션으로 명시:**

```kotlin
// Compose가 안정성을 추론 못할 때 직접 알려줌
@Stable
interface UiState<T : Result<T>> {
    val value: T?
    val exception: Throwable?
}

// 완전히 불변인 경우 (모든 프로퍼티 val + 불변 타입)
@Immutable
data class UserUiState(val name: String, val age: Int)
```

> `@Immutable`은 `@Stable`보다 강한 보장. 모든 공개 프로퍼티가 절대 변경되지 않음을 의미.

---

## 7. State (상태)

### 일반 변수 vs Compose 상태

| 구분 | 일반 변수 | Compose 상태 |
|------|----------|-------------|
| 선언 | `var count = 0` | `var count by remember { mutableStateOf(0) }` |
| Recomposition 감지 | ❌ 변경 감지 불가 | ✅ 변경 시 자동 재구성 |
| 값 유지 | ❌ 재구성 시 초기화 | ✅ `remember`가 값 보존 |

```kotlin
// ❌ 잘못된 방식
@Composable
fun BadCounter() {
    var count = 0  // 버튼 눌러도 화면 안 바뀜
    Button(onClick = { count++ }) { Text("$count") }
}

// ✅ 올바른 방식
@Composable
fun GoodCounter() {
    var count by remember { mutableStateOf(0) }  // 상태 + 기억
    Button(onClick = { count++ }) { Text("$count") }
}
```

| 키워드 | 역할 |
|--------|------|
| `mutableStateOf(value)` | Compose가 관찰할 수 있는 상태 박스 생성 |
| `remember { }` | Recomposition 시에도 값을 메모리에 유지 |
| `by` 키워드 | `.value` 없이 일반 변수처럼 사용 가능 |

---

## 8. State Hoisting (상태 호이스팅) ⭐

> 상태를 컴포저블 내부에서 부모로 **끌어올리는** 패턴

### Stateful vs Stateless

| 구분 | Stateful | Stateless |
|------|---------|-----------|
| 상태 위치 | 컴포저블 내부 | 없음 (외부에서 주입) |
| 재사용성 | 낮음 | 높음 |
| 테스트 | 어려움 | 쉬움 |
| 역할 | 상태 관리 (부모) | 순수한 UI 부품 (자식) |

### 데이터 흐름 원칙

```
부모 → 자식 : 값(State) 전달         Data Flows Down ⬇️
자식 → 부모 : 이벤트(Lambda) 전달    Events Flow Up  ⬆️
```

```kotlin
// ❌ Stateful (재사용 어려움)
@Composable
fun MyInput() {
    var text by remember { mutableStateOf("") }
    TextField(value = text, onValueChange = { text = it })
}

// ✅ State Hoisting 적용
@Composable
fun MyScreen() {
    var nameState by remember { mutableStateOf("") }
    Text(text = "입력된 이름: $nameState")
    MyInput(name = nameState, onNameChange = { nameState = it })
}

@Composable
fun MyInput(
    name: String,                    // ⬇️ 값 (부모 → 자식)
    onNameChange: (String) -> Unit   // ⬆️ 이벤트 (자식 → 부모)
) {
    TextField(value = name, onValueChange = onNameChange)
}
```

### State Hoisting 장점

| 장점 | 설명 |
|------|------|
| 결합도 감소 | 자식은 데이터 출처를 몰라도 됨 |
| 상태 공유 | 부모의 상태를 여러 자식에게 동시 배포 |
| 로직 가로채기 | 부모에서 필터링/유효성 검사 추가 가능 |
| 유지보수 용이 | 비즈니스 로직 변경 시 부모만 수정 |

---

## 9. Navigation

### 핵심 구성요소

| 구성요소 | XML 대응 | 역할 |
|---------|---------|------|
| `NavController` | `findNavController()` | 화면 이동, 뒤로가기, 백스택 관리 |
| `NavHost` | `NavHostFragment` | 화면이 교체되는 컨테이너 |
| `NavGraph` | `nav_graph.xml` | 이동 경로 지도 (NavHost 내부 람다) |

> 같은 `NavHost`에 등록된 Route끼리는 자유롭게 이동 가능

---

### Route 정의

```kotlin
sealed interface AppDestination {
    @Serializable
    data object Home : AppDestination        // 인자 없는 화면 → data object

    @Serializable
    data class Profile(val id: Int) : AppDestination  // 인자 있는 화면 → data class
}
```

---

### NavHost 기본 구조

State Hoisting 패턴 적용 — 화면 이동 로직은 NavHost에서, 컴포저블은 람다만 받음

```kotlin
val navController = rememberNavController()

NavHost(navController = navController, startDestination = AppDestination.Home) {

    composable<AppDestination.Home> {
        HomeScreen(
            onNavigateToProfile = { id ->
                navController.navigate(AppDestination.Profile(id))
            }
        )
    }

    composable<AppDestination.Profile> {
        ProfileScreen()  // 인수는 ViewModel에서 꺼내는 것을 권장
    }
}

// HomeScreen: NavController 모름, 람다만 받음
@Composable
fun HomeScreen(
    onNavigateToProfile: (Int) -> Unit  // 디폴트값 권장하지 않음 (필수 동작이므로)
) {
    Button(onClick = { onNavigateToProfile(1) }) {
        Text("프로필 보기")
    }
}
```

---

### 화면 간 값 꺼내는 방법 2가지

#### 방법 1. Composable에서 직접 꺼내기

```kotlin
composable<AppDestination.Profile> { backStackEntry ->
    val profile: AppDestination.Profile = backStackEntry.toRoute()
    ProfileScreen(userId = profile.id)
}
```

#### 방법 2. ViewModel에서 꺼내기 (권장)

> 인수로 받은 데이터를 가공하거나 API 호출이 필요한 경우 ViewModel에서 처리

```kotlin
class ProfileViewModel(
    savedStateHandle: SavedStateHandle
) : ViewModel() {
    val profileArgs = savedStateHandle.toRoute<AppDestination.Profile>()
    val userId = profileArgs.id
}
```

| 방법 | 사용 시점 |
|------|---------|
| `backStackEntry.toRoute()` | 단순히 값을 다음 컴포저블에 넘길 때 |
| `SavedStateHandle.toRoute()` | 그 값으로 데이터 로딩 등 처리가 필요할 때 (권장) |

---

### 백스택 (Back Stack)

> **후입선출(LIFO)** 구조. `navigate()` 시 스택에 쌓이고, 뒤로가기 시 최상단을 꺼냄

```
앱 시작          → [Home]
Home → Profile  → [Home | Profile]
뒤로가기          → [Home]
```

#### popBackStack() — 뒤로가기

```kotlin
navController.popBackStack()

// 스택이 비어있으면 false 반환 → 앱 종료 처리
if (!navController.popBackStack()) {
    finish()
}
```

#### popUpTo() — 특정 화면까지 스택 날리기

A → B → C → D 상황에서 D → A로 이동하면서 중간 스택을 제거할 때 사용 (로그아웃, 회원탈퇴 등)

```kotlin
navController.navigate(AppDestination.A) {
    popUpTo(AppDestination.B) {
        inclusive = true   // true: B까지 포함해서 전부 제거 → 뒤로가기 시 앱 종료
                           // false: B는 남기고 그 위만 제거 → 뒤로가기 시 B로 이동
    }
    launchSingleTop = true  // 스택 최상단에 A가 이미 있으면 중복 생성 안 함
}
```

| 옵션                       | 설명                  |
| ------------------------ | ------------------- |
| `inclusive = true`       | 지정한 대상도 함께 제거       |
| `inclusive = false`      | 지정한 대상은 남기고 그 위만 제거 |
| `launchSingleTop = true` | 최상단에 이미 같은 화면이면 재사용 |
| `saveState = true`       | 팝된 대상들의 상태 저장       |
| `restoreState = true`    | 이전에 저장된 상태 복원       |

---

### 중첩 네비게이션

앱 규모가 커질수록 관련된 화면들을 **서브 그래프(Sub-graph)** 로 묶어서 관리

```kotlin
// Route 정의
@Serializable object LoginGraph  // 그래프 이름 (폴더 역할)
@Serializable object HomeGraph

@Serializable object ScreenA    // 로그인 메인
@Serializable object ScreenB    // 아이디 찾기
```

```kotlin
NavHost(navController = navController, startDestination = LoginGraph) {

    // 로그인 관련 화면 묶음
    navigation<LoginGraph>(startDestination = ScreenA) {
        composable<ScreenA> {
            AScreen(onNavigateToB = { navController.navigate(ScreenB) })
        }
        composable<ScreenB> { BScreen() }
    }

    // 홈 관련 화면 묶음
    navigation<HomeGraph>(startDestination = Home) {
        composable<Home> { HomeScreen() }
    }
}
```

> 실전에서는 각 `navigation` 블록을 **파일로 분리**해서 관리하는 것을 권장

### 딥 링크 (Deep Link)

```kotlin
composable<AppDestination.Profile>(
    deepLinks = listOf(
        navDeepLink<AppDestination.Profile>(basePath = "https://www.example.com/profile")
    )
) { backStackEntry ->
    ProfileScreen(id = backStackEntry.toRoute<AppDestination.Profile>().id)
}
```

AndroidManifest.xml:

```xml
<activity ...>
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="www.example.com" />
    </intent-filter>
</activity>
```

---

## 10. 의존성 설정 (libs.versions.toml)

```toml
[versions]
navigationCompose = "2.9.8"
kotlinxSerializationJson = "1.7.0"

[libraries]
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "kotlinxSerializationJson" }

[plugins]
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

---

## 11. 상태 심화

### rememberSaveable vs remember

| 구분 | `remember` | `rememberSaveable` |
|------|-----------|-------------------|
| 리컴포지션 유지 | ✅ | ✅ |
| 화면 회전 / 프로세스 재시작 | ❌ 초기화 | ✅ 유지 |
| 저장 방식 | 메모리 | Bundle (직렬화) |

```kotlin
// 화면 회전해도 값 유지
var name by rememberSaveable { mutableStateOf("") }
```

### 리스트 상태

```kotlin
// ❌ 내부 아이템 변경 감지 못함
val list by remember { mutableStateOf(mutableListOf("A", "B")) }

// ✅ 아이템 추가/삭제/변경 감지
val list = remember { mutableStateListOf("A", "B", "C") }
list.add("D")  // 자동으로 리컴포지션 트리거
```

### derivedStateOf — 파생 상태 최적화

```kotlin
// inputText가 바뀔 때마다 버튼이 리컴포지션되는 문제 방지
// isEnabled는 length >= 3 결과가 바뀔 때만 리컴포지션
val isEnabled by remember {
    derivedStateOf { inputText.length >= 3 }
}
Button(enabled = isEnabled, onClick = { }) { Text("확인") }
```

---

## 12. ViewModel + StateFlow 연동

```kotlin
data class MyUiState(val message: String = "", val isLoading: Boolean = false)

class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(MyUiState())
    val uiState: StateFlow<MyUiState> = _uiState.asStateFlow()

    fun load() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            // ... 데이터 로드
            _uiState.update { it.copy(message = "완료", isLoading = false) }
        }
    }
}

@Composable
fun MyScreen(viewModel: MyViewModel = viewModel()) {
    // collectAsState: Flow → Compose State 변환
    val uiState by viewModel.uiState.collectAsState()

    if (uiState.isLoading) CircularProgressIndicator()
    else Text(uiState.message)
}
```

---

## 13. Side Effect

> 컴포저블 바깥 세계(네트워크, DB, 로그 등)와 상호작용할 때 사용

| 함수 | 실행 시점 | 취소 여부 | 주요 용도 |
|------|---------|---------|---------|
| `LaunchedEffect(key)` | key 변경 시 (코루틴) | ✅ key 바뀌면 이전 취소 | API 호출, 딜레이 후 이동 |
| `DisposableEffect(key)` | key 변경 + 컴포저블 소멸 시 | `onDispose { }` 정리 | 리스너 등록/해제 |
| `SideEffect` | 매 리컴포지션 후 | ❌ | Compose 외부 시스템 동기화 |
| `rememberCoroutineScope` | 이벤트 핸들러 안에서 | 수동 | 버튼 클릭 시 코루틴 |

```kotlin
// LaunchedEffect: userId 바뀔 때마다 데이터 새로 로드
LaunchedEffect(userId) {
    viewModel.loadUser(userId)
}

// LaunchedEffect(Unit): 최초 1회만 실행
LaunchedEffect(Unit) {
    delay(2000)
    navController.navigate("home")
}

// DisposableEffect: 라이프사이클 옵저버 등록/해제
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event ->
        if (event == Lifecycle.Event.ON_RESUME) viewModel.refresh()
    }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose {
        lifecycleOwner.lifecycle.removeObserver(observer)  // 반드시 정리
    }
}

// rememberCoroutineScope: 클릭 이벤트에서 코루틴 실행
val scope = rememberCoroutineScope()
Button(onClick = {
    scope.launch { viewModel.save() }
}) { Text("저장") }
```

---

## 14. Lazy 레이아웃 (목록)

```kotlin
// LazyColumn: RecyclerView 대체, 화면에 보이는 것만 렌더링
LazyColumn(
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    item { Header() }                        // 단일 아이템

    items(itemList) { item ->               // 리스트
        ItemCard(item)
    }

    itemsIndexed(itemList) { index, item -> // 인덱스 필요할 때
        Text("$index: ${item.name}")
    }
}

// LazyRow: 가로 스크롤
LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
    items(itemList) { ItemCard(it) }
}
```

### ⚠️ key 지정 — 성능 최적화 필수

```kotlin
// key 없으면 아이템 추가/삭제 시 전체 재구성
// key 있으면 변경된 아이템만 재구성
LazyColumn {
    items(items, key = { it.id }) { item ->
        ItemCard(item)
    }
}
```

---

## 15. Modifier 심화

### 커스텀 Modifier 만들기

```kotlin
fun Modifier.coloredBorder(color: Color, width: Dp = 2.dp): Modifier = this
    .border(width, color, RoundedCornerShape(4.dp))
    .padding(width)

// 사용
Text("Hello", modifier = Modifier.coloredBorder(Color.Blue))
```

### drawBehind — 직접 캔버스에 그리기

```kotlin
Box(
    modifier = Modifier
        .size(100.dp)
        .drawBehind {
            drawCircle(color = Color.Blue, radius = size.minDimension / 2)
        }
)
```

---

## 16. 애니메이션 기초

```kotlin
// animate*AsState: 단순 값 변화에 애니메이션 적용
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    animationSpec = tween(durationMillis = 300)
)
Box(modifier = Modifier.alpha(alpha)) { Content() }

// AnimatedVisibility: 나타나고 사라지는 전환 효과
AnimatedVisibility(
    visible = visible,
    enter = fadeIn() + slideInVertically { -it },
    exit = fadeOut() + slideOutVertically { -it }
) {
    MyContent()
}

// Crossfade: 화면/컴포넌트 전환
Crossfade(targetState = currentTab) { tab ->
    when (tab) {
        Tab.Home -> HomeScreen()
        Tab.Profile -> ProfileScreen()
    }
}
```

---
## 일반 화면 (General Screen)

---

### 스크롤 가능한 일반 화면

```kotlin
@Composable
fun ProfileScreen(
    onNavigateBack: () -> Unit,
    viewModel: ProfileViewModel = viewModel()
) {
    val uiState by viewModel.uiState.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("프로필") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "뒤로가기")
                    }
                },
                actions = {
                    IconButton(onClick = { /* 설정 */ }) {
                        Icon(Icons.Default.Settings, contentDescription = "설정")
                    }
                }
            )
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .verticalScroll(rememberScrollState())  // 스크롤 가능
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            ProfileHeader(uiState.user)
            HorizontalDivider()
            ProfileInfoSection(uiState.user)
        }
    }
}

@Composable
fun ProfileHeader(user: User?) {
    Column(
        modifier = Modifier.fillMaxWidth(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Box(
            modifier = Modifier
                .size(80.dp)
                .clip(CircleShape)
                .background(MaterialTheme.colorScheme.primaryContainer),
            contentAlignment = Alignment.Center
        ) {
            Text(
                text = user?.name?.first()?.toString() ?: "",
                style = MaterialTheme.typography.headlineMedium
            )
        }
        Text(user?.name ?: "", style = MaterialTheme.typography.titleLarge)
        Text(
            user?.email ?: "",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Composable
fun ProfileInfoSection(user: User?) {
    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Text("기본 정보", style = MaterialTheme.typography.titleMedium)
        InfoRow(label = "이름", value = user?.name ?: "-")
        InfoRow(label = "이메일", value = user?.email ?: "-")
        InfoRow(label = "가입일", value = user?.joinDate ?: "-")
    }
}

@Composable
fun InfoRow(label: String, value: String) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.SpaceBetween
    ) {
        Text(label, color = MaterialTheme.colorScheme.onSurfaceVariant)
        Text(value)
    }
}
```

---

### 탭 화면 (Tab + Pager)

```kotlin
@Composable
fun TabbedScreen() {
    val tabs = listOf("전체", "진행중", "완료")
    var selectedTabIndex by remember { mutableIntStateOf(0) }

    Scaffold(
        topBar = {
            TopAppBar(title = { Text("작업 목록") })
        }
    ) { innerPadding ->
        Column(modifier = Modifier.padding(innerPadding)) {
            TabRow(selectedTabIndex = selectedTabIndex) {
                tabs.forEachIndexed { index, title ->
                    Tab(
                        selected = selectedTabIndex == index,
                        onClick = { selectedTabIndex = index },
                        text = { Text(title) }
                    )
                }
            }

            // 탭에 따라 콘텐츠 전환
            when (selectedTabIndex) {
                0 -> AllTasksContent()
                1 -> InProgressTasksContent()
                2 -> CompletedTasksContent()
            }
        }
    }
}
```

---

### 바텀 네비게이션 화면 (루트 화면)

실무에서 루트 화면은 대부분 이 구조

```kotlin
// 탭 정의
enum class BottomNavTab(
    val label: String,
    val icon: ImageVector,
    val route: Any
) {
    HOME("홈", Icons.Default.Home, HomeRoute),
    SEARCH("검색", Icons.Default.Search, SearchRoute),
    MYPAGE("마이페이지", Icons.Default.Person, MyPageRoute)
}

@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val currentBackStack by navController.currentBackStackEntryAsState()
    val currentDestination = currentBackStack?.destination

    Scaffold(
        bottomBar = {
            NavigationBar {
                BottomNavTab.entries.forEach { tab ->
                    NavigationBarItem(
                        selected = currentDestination?.hasRoute(tab.route::class) == true,
                        onClick = {
                            navController.navigate(tab.route) {
                                popUpTo(navController.graph.startDestinationId) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        },
                        icon = { Icon(tab.icon, contentDescription = tab.label) },
                        label = { Text(tab.label) }
                    )
                }
            }
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = HomeRoute,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable<HomeRoute> { HomeScreen() }
            composable<SearchRoute> { SearchScreen() }
            composable<MyPageRoute> { MyPageScreen() }
        }
    }
}
```

---

### 패턴 요약

|화면 유형|핵심 구조|
|---|---|
|일반 스크롤 화면|`Column` + `verticalScroll(rememberScrollState())`|
|탭 화면|`TabRow` + `when(selectedIndex)`|
|바텀 네비게이션|`Scaffold(bottomBar)` + `NavigationBar` + `NavHost`|
|공통|`Scaffold` + `innerPadding` 적용|

## 17. 주차별 핵심 체크리스트

- [ ] `@Composable` 어노테이션의 의미와 호출 규칙 이해
- [ ] `Column`, `Row`, `Box` 차이점 설명 가능
- [ ] `Modifier` 체이닝 순서에 따른 차이 이해
- [ ] `remember` + `mutableStateOf` 역할 구분
- [ ] `remember` vs `rememberSaveable` 차이
- [ ] Recomposition 3가지 특징 암기 (지능적/순서미보장/병렬)
- [ ] State Hoisting 패턴 코드로 작성 가능
- [ ] `derivedStateOf` 언제 쓰는지 설명 가능
- [ ] ViewModel + StateFlow → `collectAsState()` 연동
- [ ] `LaunchedEffect` / `DisposableEffect` / `rememberCoroutineScope` 차이
- [ ] `LazyColumn` + `key` 최적화 이해
- [ ] `NavController` / `NavHost` / `NavGraph` 역할 구분
- [ ] Type-Safe Route 정의 (`data object` vs `data class`)
- [ ] 인수 전달 Best Practice — ID만 넘기고 ViewModel `SavedStateHandle.toRoute()` 로 수신
- [ ] NavController를 람다로 분리하는 패턴 (테스트 용이성)
- [ ] `popBackStack()` 반환값 false 처리 (`finish()`)
- [ ] `popUpTo` + `inclusive` / `saveState` / `restoreState` 차이 이해
- [ ] 딥 링크 설정 (`navDeepLink` + AndroidManifest intent-filter)

---

> 참고: [Compose 이해](https://developer.android.com/develop/ui/compose/mental-model?hl=ko) · [컴포저블 수명 주기](https://developer.android.com/develop/ui/compose/lifecycle?hl=ko) · [상태 및 Jetpack Compose](https://developer.android.com/develop/ui/compose/state?hl=ko) · [부수 효과](https://developer.android.com/develop/ui/compose/side-effects?hl=ko) · [Compose Navigation](https://developer.android.com/develop/ui/compose/navigation?hl=ko)
  