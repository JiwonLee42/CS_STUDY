---
date: 2026-05-27
---
# 9주차 핵심 개념 간단 정리

---

## 1. LaunchedEffect vs rememberCoroutineScope

한 줄 요약: **자동으로 실행** → `LaunchedEffect` / **클릭 같은 이벤트에 반응** → `rememberCoroutineScope`

### LaunchedEffect
컴포저블이 화면에 나타날 때, 또는 key가 바뀔 때 자동으로 코루틴 실행.

```kotlin
LaunchedEffect(userId) {
    // userId 바뀔 때마다 자동 실행
    profile = fetchUserProfile(userId)
}
```

### rememberCoroutineScope
버튼 클릭처럼 내가 원하는 타이밍에 직접 코루틴 실행.

```kotlin
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch { listState.animateScrollToItem(0) }
}) {
    Text("맨 위로")
}
```

| | LaunchedEffect | rememberCoroutineScope |
|---|---|---|
| 실행 시점 | 자동 (진입/key 변경) | 수동 (이벤트) |
| 주 용도 | 데이터 로딩, 애니메이션 | 버튼 클릭, 스크롤 |

---

## 2. SideEffect 계열 3총사

### LaunchedEffect — 비동기 작업
key가 바뀌면 코루틴 재실행. suspend 함수 사용 가능.
```kotlin
LaunchedEffect(Unit) { fetchData() }
```

### DisposableEffect — 등록/해제 쌍이 필요할 때
리스너 등록하고 화면 나갈 때 반드시 해제해야 할 때.
```kotlin
DisposableEffect(lifecycleOwner) {
    lifecycle.addObserver(observer)
    onDispose { lifecycle.removeObserver(observer) } // 필수!
}
```

### SideEffect — 외부 객체에 상태 동기화
리컴포지션 성공할 때마다 실행. Analytics 같은 외부 SDK 동기화에 사용.
```kotlin
SideEffect {
    analytics.setCurrentScreen(screenName) // 매 리컴포지션마다
}
```

| | 실행 시점 | 주 용도 |
|---|---|---|
| `LaunchedEffect` | 진입 시 / key 변경 시 | 데이터 로드, 타이머 |
| `DisposableEffect` | 진입 시 + 나갈 때 정리 | 리스너 등록·해제 |
| `SideEffect` | 리컴포지션 성공마다 | Analytics, 외부 SDK |

---

## 3. HorizontalPager / VerticalPager

스와이프로 페이지 넘기는 UI. `rememberPagerState`로 상태 관리.

```kotlin
val pagerState = rememberPagerState(pageCount = { images.size })

HorizontalPager(state = pagerState) { page ->
    AsyncImage(model = images[page], contentDescription = null)
}
```

- **현재 페이지 읽기** → `pagerState.currentPage`
- **코드로 이동** → `pagerState.animateScrollToPage(index)`
- `VerticalPager`는 세로 방향만 다르고 사용법 동일

---

## 4. TabRow + Pager 연동

탭 클릭 → 페이지 이동, 스와이프 → 탭 인디케이터 자동 이동.
핵심은 `PagerState` 하나를 **TabRow와 Pager 양쪽에 공유**하는 것.

```kotlin
val pagerState = rememberPagerState(pageCount = { tabs.size })
val scope = rememberCoroutineScope()

// 탭
TabRow(selectedTabIndex = pagerState.currentPage) {
    tabs.forEachIndexed { index, title ->
        Tab(
            selected = pagerState.currentPage == index,
            onClick = { scope.launch { pagerState.animateScrollToPage(index) } },
            text = { Text(title) }
        )
    }
}

// 페이지
HorizontalPager(state = pagerState) { page ->
    when (page) {
        0 -> HomeScreen()
        1 -> SearchScreen()
        else -> ProfileScreen()
    }
}
```

---

## 5. ModalBottomSheet / Dialog

### ModalBottomSheet
하단에서 올라오는 시트. `showSheet` 상태로 표시 여부 제어.

```kotlin
var showSheet by remember { mutableStateOf(false) }
val sheetState = rememberModalBottomSheetState()
val scope = rememberCoroutineScope()

Button(onClick = { showSheet = true }) { Text("열기") }

if (showSheet) {
    ModalBottomSheet(
        onDismissRequest = { showSheet = false },
        sheetState = sheetState
    ) {
        Button(onClick = {
            scope.launch { sheetState.hide() }
                .invokeOnCompletion { showSheet = false }
        }) { Text("닫기") }
    }
}
```

### AlertDialog
확인/취소 선택이 필요한 팝업.

```kotlin
var openDialog by remember { mutableStateOf(false) }

if (openDialog) {
    AlertDialog(
        onDismissRequest = { openDialog = false },
        title = { Text("삭제하시겠어요?") },
        confirmButton = {
            TextButton(onClick = { delete(); openDialog = false }) { Text("확인") }
        },
        dismissButton = {
            TextButton(onClick = { openDialog = false }) { Text("취소") }
        }
    )
}
```

---

## 6. Glide / Picasso vs Coil

| | Glide | Picasso | **Coil** |
|---|---|---|---|
| 언어 | Java | Java | **Kotlin** |
| 비동기 | 자체 스레드풀 | 자체 스레드풀 | **코루틴** |
| Compose 지원 | 별도 라이브러리 필요 | 미지원 | **공식 지원** |

Compose에서는 **Coil**을 쓰면 됩니다.

```kotlin
// 기본
AsyncImage(
    model = "https://example.com/image.jpg",
    contentDescription = null
)

// placeholder / error 처리 포함
AsyncImage(
    model = imageUrl,
    contentDescription = null,
    placeholder = painterResource(R.drawable.placeholder),
    error = painterResource(R.drawable.error),
    contentScale = ContentScale.Crop,
    modifier = Modifier.size(150.dp).clip(RoundedCornerShape(8.dp))
)
```
