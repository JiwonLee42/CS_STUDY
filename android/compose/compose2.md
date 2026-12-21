---
date: 2026-05-12
---
# Jetpack Compose 화면 구성 요소 정리

---

## 1. Scaffold — 화면 뼈대

> 앱 바, FAB, 콘텐츠 영역을 한 번에 배치할 수 있는 기본 화면 구조

```kotlin
@Composable
fun MyScreen() {
    var presses by remember { mutableIntStateOf(0) }

    Scaffold(
        topBar = { /* 상단 앱 바 */ },
        bottomBar = { /* 하단 앱 바 */ },
        floatingActionButton = {
            FloatingActionButton(onClick = { presses++ }) {
                Icon(Icons.Default.Add, contentDescription = "추가")
            }
        }
    ) { innerPadding ->
        // innerPadding을 반드시 콘텐츠에 적용해야 앱 바에 가려지지 않음
        Column(modifier = Modifier.padding(innerPadding)) {
            Text("버튼을 $presses 번 눌렀습니다.")
        }
    }
}
```

### ⚠️ innerPadding 필수 적용

`Scaffold`는 `content` 람다에 `PaddingValues`를 넘겨줌.  
이걸 `Modifier.padding(innerPadding)`으로 적용하지 않으면 **콘텐츠가 앱 바 뒤로 숨어버림**.

| 파라미터 | 역할 |
|---------|------|
| `topBar` | 상단 앱 바 슬롯 |
| `bottomBar` | 하단 앱 바 슬롯 |
| `floatingActionButton` | FAB 슬롯 (기본 오른쪽 하단) |
| `snackbarHost` | 스낵바 표시 위치 |
| `content` | 실제 화면 콘텐츠. `innerPadding` 을 받음 |

---

## 2. TopAppBar — 상단 앱 바

### 4가지 종류

| 종류 | 컴포저블 | 사용 시점 |
|------|---------|---------|
| **소형** | `TopAppBar` | 탐색/작업이 적은 화면 |
| **가운데 정렬** | `CenterAlignedTopAppBar` | 주요 작업이 하나인 화면 |
| **중간** | `MediumTopAppBar` | 탐색/작업이 적당히 필요한 화면 |
| **대형** | `LargeTopAppBar` | 탐색/작업이 많은 화면 |

### 기본 구조

```kotlin
TopAppBar(
    title = { Text("화면 제목") },
    navigationIcon = {
        IconButton(onClick = { /* 뒤로가기 */ }) {
            Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "뒤로가기")
        }
    },
    actions = {
        IconButton(onClick = { /* 메뉴 */ }) {
            Icon(Icons.Filled.Menu, contentDescription = "메뉴")
        }
    },
    colors = TopAppBarDefaults.topAppBarColors(
        containerColor = MaterialTheme.colorScheme.primaryContainer,
        titleContentColor = MaterialTheme.colorScheme.primary
    )
)
```

### 스크롤 연동 (ScrollBehavior)

스크롤할 때 앱 바가 접히거나 고정되는 동작 설정.  
`Modifier.nestedScroll`로 스크롤과 연결해야 함.

```kotlin
val scrollBehavior = TopAppBarDefaults.enterAlwaysScrollBehavior(rememberTopAppBarState())

Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = {
        MediumTopAppBar(
            title = { Text("제목") },
            scrollBehavior = scrollBehavior
        )
    }
) { innerPadding -> }
```

| ScrollBehavior | 동작 |
|---------------|------|
| `enterAlwaysScrollBehavior` | 위로 스크롤 시 앱 바 접힘, 아래로 당기면 펼침 |
| `exitUntilCollapsedScrollBehavior` | 끝까지 아래로 당길 때만 펼침 |
| `pinnedScrollBehavior` | 스크롤해도 항상 고정 |

---

## 3. BottomAppBar — 하단 앱 바

```kotlin
BottomAppBar(
    actions = {
        // 왼쪽에 아이콘 버튼들 배치
        IconButton(onClick = { }) {
            Icon(Icons.Filled.Check, contentDescription = "확인")
        }
        IconButton(onClick = { }) {
            Icon(Icons.Filled.Edit, contentDescription = "편집")
        }
    },
    floatingActionButton = {
        // 오른쪽에 FAB 배치
        FloatingActionButton(
            onClick = { },
            containerColor = BottomAppBarDefaults.bottomAppBarFabColor,
            elevation = FloatingActionButtonDefaults.bottomAppBarFabElevation()
        ) {
            Icon(Icons.Filled.Add, contentDescription = "추가")
        }
    }
)
```

---

## 4. FloatingActionButton (FAB)

> 화면의 주요 작업 하나를 강조할 때 사용

```kotlin
// 기본 FAB
FloatingActionButton(onClick = { }) {
    Icon(Icons.Default.Add, contentDescription = "추가")
}

// 텍스트 포함 FAB
ExtendedFloatingActionButton(
    text = { Text("새 항목") },
    icon = { Icon(Icons.Filled.Add, contentDescription = "") },
    onClick = { }
)
```

---

## 5. ModalBottomSheet — 하단 시트

> 화면 하단에서 올라오는 보조 콘텐츠 패널

### 기본 사용

```kotlin
var showBottomSheet by remember { mutableStateOf(false) }

if (showBottomSheet) {
    ModalBottomSheet(
        onDismissRequest = { showBottomSheet = false }
    ) {
        // 시트 안 콘텐츠
        Text("하단 시트 내용")
    }
}

Button(onClick = { showBottomSheet = true }) {
    Text("시트 열기")
}
```

### 프로그래밍 방식으로 시트 제어

```kotlin
val sheetState = rememberModalBottomSheetState()
val scope = rememberCoroutineScope()
var showBottomSheet by remember { mutableStateOf(false) }

Scaffold(
    floatingActionButton = {
        ExtendedFloatingActionButton(
            text = { Text("시트 열기") },
            icon = { Icon(Icons.Filled.Add, contentDescription = "") },
            onClick = { showBottomSheet = true }
        )
    }
) { innerPadding ->
    if (showBottomSheet) {
        ModalBottomSheet(
            onDismissRequest = { showBottomSheet = false },
            sheetState = sheetState
        ) {
            Button(onClick = {
                // 애니메이션으로 숨긴 뒤 상태 업데이트
                scope.launch { sheetState.hide() }.invokeOnCompletion {
                    if (!sheetState.isVisible) showBottomSheet = false
                }
            }) {
                Text("닫기")
            }
        }
    }
}
```

> ⚠️ 시트를 닫을 때 `sheetState.hide()`만 하면 부족함.  
> 애니메이션 완료 후 `showBottomSheet = false`로 컴포지션에서 제거해야 함.

---

## 6. 주요 Material 컴포넌트 요약

### 버튼 종류

```kotlin
Button(onClick = { }) { Text("채워진 버튼") }           // 주요 작업
OutlinedButton(onClick = { }) { Text("외곽선 버튼") }    // 보조 작업
TextButton(onClick = { }) { Text("텍스트 버튼") }        // 덜 강조
ElevatedButton(onClick = { }) { Text("높이 버튼") }      // 약간 강조
FilledTonalButton(onClick = { }) { Text("톤 버튼") }     // 중간 강조
```

### 입력 필드

```kotlin
// 기본 TextField
var text by remember { mutableStateOf("") }
TextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("이름") },
    placeholder = { Text("이름을 입력하세요") }
)

// 외곽선 스타일
OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("이름") }
)
```

### 카드

```kotlin
Card(
    modifier = Modifier.fillMaxWidth(),
    onClick = { }
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("카드 제목", style = MaterialTheme.typography.titleMedium)
        Text("카드 내용", style = MaterialTheme.typography.bodyMedium)
    }
}

// 외곽선 카드
OutlinedCard { }

// 높이 카드
ElevatedCard { }
```

### 다이얼로그

```kotlin
var showDialog by remember { mutableStateOf(false) }

if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        title = { Text("제목") },
        text = { Text("내용 메시지") },
        confirmButton = {
            TextButton(onClick = { showDialog = false }) { Text("확인") }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) { Text("취소") }
        }
    )
}
```

### 스낵바

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { innerPadding ->
    Button(onClick = {
        scope.launch {
            snackbarHostState.showSnackbar(
                message = "저장되었습니다",
                actionLabel = "실행 취소",
                duration = SnackbarDuration.Short
            )
        }
    }) {
        Text("스낵바 표시")
    }
}
```

### 진행 상태 표시기

```kotlin
// 무한 로딩 (작업 시간 불명확)
CircularProgressIndicator()
LinearProgressIndicator()

// 진행률 표시 (작업 시간 명확)
CircularProgressIndicator(progress = { 0.7f })  // 70%
LinearProgressIndicator(progress = { 0.7f })
```

---

## 7. 핵심 체크리스트

- [ ] `Scaffold`의 `innerPadding`을 content에 반드시 적용
- [ ] `TopAppBar` 4가지 종류와 언제 쓰는지 구분
- [ ] `scrollBehavior` + `nestedScroll` 연동 구조 이해
- [ ] `ModalBottomSheet` 닫을 때 `hide()` + 컴포지션 제거 두 단계 처리
- [ ] 버튼 5종류 (`Button`, `OutlinedButton`, `TextButton`, `ElevatedButton`, `FilledTonalButton`)
- [ ] `AlertDialog` 기본 구조 작성 가능
- [ ] `SnackbarHost` + `showSnackbar` 코루틴 연동

---

> 참고: [Compose 컴포넌트 목록](https://developer.android.com/develop/ui/compose/components?hl=ko) · [Scaffold](https://developer.android.com/develop/ui/compose/components/scaffold?hl=ko) · [앱 바](https://developer.android.com/develop/ui/compose/components/app-bars?hl=ko) · [하단 시트](https://developer.android.com/develop/ui/compose/components/bottom-sheets?hl=ko)
