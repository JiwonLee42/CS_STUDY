---
publish: false
date: 2026-05-18
---
# Lazy 레이아웃 (LazyColumn / LazyRow / LazyGrid)

> 참고: [Lists and grids | Android Developers](https://developer.android.com/develop/ui/compose/lists) · [Migrate RecyclerView to Lazy list](https://developer.android.com/develop/ui/compose/migrate/migration-scenarios/recycler-view)

---

## 1. RecyclerView vs Lazy 레이아웃의 차이 이해

### RecyclerView (기존 View 방식)

| 구성 요소 | 역할 |
|---|---|
| `RecyclerView` | 스크롤 가능한 컨테이너 |
| `Adapter` | 데이터 ↔ View 연결 |
| `ViewHolder` | View 재사용 단위 |
| 아이템 XML | 각 항목의 레이아웃 |

- `onCreateViewHolder`, `onBindViewHolder`, `getItemCount` 등 보일러플레이트 코드가 필수
- XML 파일과 Kotlin 코드를 분리해서 관리해야 함

### Lazy 레이아웃 (Compose 방식)

(워크북) Adapter도, ViewHolder도 필요 없습니다. `LazyColumn` / `LazyRow` 하나로 전부 대체됩니다.

(공식문서) Compose는 **뷰포트(화면에 보이는 영역)에 보이는 아이템만** 컴포즈하고 배치합니다. 스크롤로 화면 밖을 벗어난 아이템은 컴포지션에서 제거됩니다.

```kotlin
// RecyclerView 방식 → Compose 방식으로 마이그레이션
// Before: Adapter + ViewHolder + XML
// After: LazyColumn + Composable 함수 하나로 끝
LazyColumn {
    items(messages) { message ->
        MessageRow(message)
    }
}
```

---

## 2. LazyColumn / LazyRow의 기본 사용법 숙지

### LazyColumn — 수직 스크롤 리스트

(워크북) 아이템을 수직으로 배치하며 세로 스크롤을 지원합니다.

```kotlin
LazyColumn {
    item { Text("헤더") }
    items(5) { index -> Text("Item $index") }
    item { Text("푸터") }
}
```

### LazyRow — 수평 스크롤 리스트

(워크북) 아이템을 수평으로 배치하며 가로 스크롤을 지원합니다.

```kotlin
LazyRow {
    items(photos) { photo -> PhotoCard(photo) }
}
```

### 대부분의 레이아웃과 다른 점

(공식문서) 대부분의 Compose 레이아웃은 `@Composable` 콘텐츠 블록을 직접 받지만, Lazy 컴포넌트는 `LazyListScope.()` **DSL 블록**을 받습니다. 레이아웃과 스크롤 위치에 따라 필요한 아이템을 알아서 추가합니다.

### Content Padding — 콘텐츠 가장자리 여백

(워크북) `LazyColumn` 자체가 아닌 **콘텐츠(아이템들)** 에 패딩이 적용됩니다.

```kotlin
LazyColumn(
    contentPadding = PaddingValues(horizontal = 16.dp, vertical = 8.dp),
) { /* ... */ }
```

> `Modifier.padding()`을 LazyColumn에 직접 붙이면 컴포저블 자체에 여백이 생깁니다. `contentPadding`은 스크롤 가능한 콘텐츠 영역에 여백을 추가하는 것이므로 용도가 다릅니다.

### Content Spacing — 아이템 간격

(워크북) `Arrangement.spacedBy()`를 사용합니다.

```kotlin
LazyColumn(verticalArrangement = Arrangement.spacedBy(4.dp)) { /* ... */ }
LazyRow(horizontalArrangement = Arrangement.spacedBy(4.dp)) { /* ... */ }
```

---

## 3. LazyListScope DSL의 다양한 함수 활용

(공식문서) `LazyListScope` DSL은 레이아웃 내에 아이템을 설명하는 다양한 함수를 제공합니다.

### `item()` — 단일 아이템

```kotlin
LazyColumn {
    item { Text("첫 번째 아이템") }
    item { Text("마지막 아이템") }
}
```

### `items(count)` — 개수로 아이템 추가

```kotlin
LazyColumn {
    items(5) { index ->
        Text("Item: $index")
    }
}
```

### `items(list)` — 컬렉션으로 아이템 추가

(워크북) 기존 `Column` 코드를 아래처럼 쉽게 마이그레이션할 수 있습니다.

```kotlin
LazyColumn {
    items(messages) { message ->
        MessageRow(message)
    }
}
```

### `itemsIndexed()` — 인덱스와 함께 아이템 추가

(워크북) 아이템의 순서(index)가 필요할 때 사용합니다.

```kotlin
LazyColumn {
    itemsIndexed(messages) { index, message ->
        Text("$index 번째: ${message.content}")
    }
}
```

### `contentType` — 성능 최적화

(워크북) 다양한 타입의 아이템이 혼재하는 리스트에서 `contentType`을 지정하면 Compose가 동일 타입끼리만 컴포지션을 재사용하여 성능을 높일 수 있습니다.

```kotlin
LazyColumn {
    items(elements, contentType = { it.type }) {
        // ...
    }
}
```

---

## 4. LazyVerticalGrid / LazyHorizontalGrid 그리드 레이아웃 이해

(워크북) 아이템을 격자(Grid) 형태로 표시할 때 사용합니다. 리스트와 동일하게 강력한 DSL API를 지원합니다.

### `GridCells.Adaptive` — 최소 너비로 열 수 자동 결정

(공식문서) 화면 너비에 따라 열 수가 자동으로 결정됩니다. 다양한 화면 크기에 유용합니다.

```kotlin
LazyVerticalGrid(
    columns = GridCells.Adaptive(minSize = 128.dp)
) {
    items(photos) { photo -> PhotoItem(photo) }
}
```

### `GridCells.Fixed` — 고정 열 수

```kotlin
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    verticalArrangement = Arrangement.spacedBy(16.dp),
    horizontalArrangement = Arrangement.spacedBy(16.dp)
) {
    items(photos) { item -> PhotoItem(item) }
}
```

### 특정 아이템에 커스텀 span 적용

(워크북) 특정 아이템이 여러 열을 차지하게 할 때 `span` 파라미터를 활용합니다.

```kotlin
LazyVerticalGrid(columns = GridCells.Adaptive(minSize = 30.dp)) {
    item(span = { GridItemSpan(maxLineSpan) }) {
        CategoryCard("Fruits")  // 전체 행을 차지
    }
    items(items) { item -> ItemCard(item) }
}
```

### LazyVerticalStaggeredGrid — Pinterest 스타일 엇갈린 그리드

(워크북) 각 아이템의 높이(또는 너비)가 다를 수 있는 그리드입니다.

```kotlin
LazyVerticalStaggeredGrid(
    columns = StaggeredGridCells.Adaptive(200.dp),
    verticalItemSpacing = 4.dp,
    horizontalArrangement = Arrangement.spacedBy(4.dp),
) {
    items(randomSizedPhotos) { photo ->
        AsyncImage(
            model = photo,
            contentScale = ContentScale.Crop,
            contentDescription = null,
            modifier = Modifier.fillMaxWidth().wrapContentHeight()
        )
    }
}
```

---

## 5. 아이템 Key, 애니메이션, Sticky Header 등 심화 기능 활용

### 아이템 Key

(워크북) 기본적으로 각 아이템의 상태는 리스트에서 아이템의 **위치(position)** 를 키로 사용합니다. 데이터셋이 변경되면(순서 변경, 추가, 삭제) 위치가 바뀐 아이템은 기억하던 상태를 잃을 수 있습니다.

(공식문서) 안정적이고 고유한 Key를 제공하면 아이템 위치가 변경되더라도 Compose가 상태(`remember`한 값 등)를 아이템과 함께 올바르게 이동시킵니다.

```kotlin
LazyColumn {
    items(
        items = messages,
        key = { message -> message.id }  // 안정적이고 고유한 key
    ) { message ->
        MessageRow(message)
    }
}
```

### 아이템 변경 애니메이션

(공식문서) `animateItem()` modifier를 사용하면 아이템 추가·삭제·이동 시 애니메이션을 자동으로 적용할 수 있습니다. Key와 함께 사용해야 효과적입니다.

```kotlin
LazyColumn {
    items(messages, key = { it.id }) { message ->
        MessageRow(
            message,
            modifier = Modifier.animateItem()
        )
    }
}
```

### Sticky Header — 고정 헤더

(워크북) 연락처 목록처럼 그룹화된 데이터를 표시할 때 유용합니다. 실험적(experimental) API인 `stickyHeader()`를 사용합니다.

단일 헤더:

```kotlin
@Composable
fun ListWithHeader(items: List<Item>) {
    LazyColumn {
        stickyHeader { Header() }
        items(items) { item -> ItemRow(item) }
    }
}
```

여러 헤더 (이름 첫 글자별 그룹):

```kotlin
// 그룹핑은 ViewModel에서 처리하는 것을 권장
val grouped = contacts.groupBy { it.firstName[0] }

@Composable
fun ContactsList(grouped: Map<Char, List<Contact>>) {
    LazyColumn {
        grouped.forEach { (initial, contactsForInitial) ->
            stickyHeader { CharacterHeader(initial) }
            items(contactsForInitial) { contact -> ContactListItem(contact) }
        }
    }
}
```

### 주의사항 — 같은 방향 스크롤 중첩 금지

(워크북) 크기가 정해지지 않은 `LazyColumn`을 세로 스크롤 `Column` 안에 중첩하면 `IllegalStateException`이 발생합니다.

```kotlin
// ❌ 크래시 발생
Column(modifier = Modifier.verticalScroll(state)) {
    LazyColumn { /* ... */ }
}

// ✅ LazyColumn 하나에서 DSL로 전부 구성
LazyColumn {
    item { Header() }
    items(data) { item -> PhotoItem(item) }
    item { Footer() }
}
```

단, **방향이 다른 경우**는 허용됩니다.

```kotlin
// ✅ 가로 스크롤 Row 안에 세로 LazyColumn은 가능
Row(modifier = Modifier.horizontalScroll(scrollState)) {
    LazyColumn { /* ... */ }
}
```

### 주의사항 — 하나의 item 블록에 여러 요소 넣지 않기

(워크북) 하나의 `item { }` 블록에 여러 컴포저블을 넣으면 그것들이 하나의 단위로 취급되어 성능에 악영향을 줍니다.

```kotlin
// ❌ 하나의 item에 2개의 아이템
item {
    Item(1)
    Item(2)
}

// ✅ 각각 별도의 item으로 분리
item { Item(1) }
item { Item(2) }

// ✅ Divider는 이전 아이템과 같은 블록에 넣어도 OK
item {
    Item(1)
    Divider()
}
```

---

## 6. 스크롤 상태 제어 (LazyListState) 이해

> 참고: [LazyListState | API reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListState)

(워크북) 리스트의 스크롤 상태를 읽거나 제어하고 싶을 때 `LazyListState`를 사용합니다.

### 기본 사용법

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    LazyColumn(state = listState) { /* ... */ }

    ScrollToTopButton(
        onClick = {
            coroutineScope.launch {
                listState.animateScrollToItem(index = 0)  // 부드럽게 상단으로
            }
        }
    )
}
```

### 주요 API

| API                            | 설명                                |
| ------------------------------ | --------------------------------- |
| `firstVisibleItemIndex`        | 현재 화면에 보이는 첫 번째 아이템의 인덱스          |
| `firstVisibleItemScrollOffset` | 첫 번째 아이템의 스크롤 오프셋                 |
| `scrollToItem(index)`          | 즉시 해당 위치로 이동                      |
| `animateScrollToItem(index)`   | 애니메이션과 함께 부드럽게 이동 (smooth scroll) |

(워크북) `scrollToItem()`과 `animateScrollToItem()` 모두 **suspend 함수**이므로 반드시 코루틴 내에서 호출해야 합니다.

### '맨 위로' 버튼 구현 예시

(공식문서) `firstVisibleItemIndex`를 읽어 버튼 표시 여부를 제어합니다.

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    // derivedStateOf로 감싸 불필요한 Recomposition 방지
    val showScrollToTop by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }

    Box {
        LazyColumn(state = listState) {
            items(messages, key = { it.id }) { message ->
                MessageRow(message)
            }
        }

        if (showScrollToTop) {
            FloatingActionButton(
                onClick = {
                    coroutineScope.launch {
                        listState.animateScrollToItem(0)
                    }
                },
                modifier = Modifier.align(Alignment.BottomEnd).padding(16.dp)
            ) {
                Icon(Icons.Default.KeyboardArrowUp, contentDescription = "맨 위로")
            }
        }
    }
}
```

### `derivedStateOf` 최적화

(워크북) 스크롤 이벤트는 매우 빈번하게 발생하므로, `firstVisibleItemIndex`를 읽을 때는 `derivedStateOf`로 감싸 결과값이 실제로 변경될 때만 Recomposition이 발생하도록 최적화하는 것을 권장합니다.

```kotlin
// ❌ 스크롤할 때마다 Recomposition 발생
val showButton = listState.firstVisibleItemIndex > 0

// ✅ 값이 실제로 바뀔 때만 Recomposition
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

---

## 관련 개념

- `rememberLazyListState()` — LazyListState를 컴포지션에 기억
- `rememberCoroutineScope()` — 컴포저블 수명에 묶인 코루틴 스코프
- `derivedStateOf` — 다른 State에서 파생된 State, 변화 감지 최적화
- `Arrangement` — 아이템 배치 전략 (`spacedBy`, `Center`, `SpaceBetween` 등)
- `PaddingValues` — contentPadding에 사용하는 패딩 값 래퍼

## 참고 링크

- [Lists and grids | Jetpack Compose | Android Developers](https://developer.android.com/develop/ui/compose/lists)
- [Migrate RecyclerView to Lazy list | Android Developers](https://developer.android.com/develop/ui/compose/migrate/migration-scenarios/recycler-view)
- [LazyColumn | API reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyColumn.composable)
- [LazyListScope | API reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListScope)
- [LazyListState | API reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListState)
