---
date: 2026-05-11
---
# Jetpack Compose Modifier 완전 정리

---

## 1. Modifier란?

> 컴포저블의 **크기, 위치, 모양, 동작, 그리기** 를 변경하는 체이닝 가능한 객체

```kotlin
Text(
    text = "Hello",
    modifier = Modifier          // 빈 Modifier에서 시작
        .padding(16.dp)
        .background(Color.Blue)
        .fillMaxWidth()
)
```

- 컴포저블 자체를 건드리지 않고 외형/동작을 변경
- 체이닝 순서가 결과에 직접 영향을 줌 (핵심!)
- 함수 파라미터로 전달해서 재사용

---

## 2. ⚠️ 순서가 결과를 바꾼다

```kotlin
// 패딩 → 배경: 패딩 영역은 배경색 없음
Box(modifier = Modifier
    .padding(24.dp)
    .background(Color.Red)
    .size(100.dp)
)

// 배경 → 패딩: 패딩 포함 전체에 배경색 적용
Box(modifier = Modifier
    .background(Color.Red)
    .padding(24.dp)
    .size(100.dp)
)
```

```
패딩 → 배경          배경 → 패딩
┌──────────────┐     ┌──────────────┐
│              │     │██████████████│
│  ┌────────┐  │     │██┌────────┐██│
│  │  RED   │  │     │██│        │██│
│  └────────┘  │     │██└────────┘██│
│              │     │██████████████│
└──────────────┘     └──────────────┘
  (패딩 흰색)           (패딩도 빨강)
```

> 각 Modifier는 이전 Modifier가 만든 결과물 위에 적용된다.

---

## 3. 크기 관련 Modifier

```kotlin
// 고정 크기
Modifier.size(100.dp)               // 가로 세로 동일
Modifier.size(width = 200.dp, height = 50.dp)
Modifier.width(200.dp)
Modifier.height(50.dp)

// 부모에 맞게 채우기
Modifier.fillMaxSize()              // 가로 세로 전부
Modifier.fillMaxWidth()             // 가로만
Modifier.fillMaxHeight()            // 세로만
Modifier.fillMaxWidth(fraction = 0.5f)  // 부모의 50%

// 최소/최대 크기 제한
Modifier.widthIn(min = 100.dp, max = 300.dp)
Modifier.heightIn(min = 50.dp)
Modifier.sizeIn(minWidth = 100.dp, maxWidth = 200.dp)

// 비율 유지 (wrapContentSize)
Modifier.wrapContentSize()          // 콘텐츠 크기에 맞춤
Modifier.wrapContentWidth()
Modifier.wrapContentHeight()

// 종횡비
Modifier.aspectRatio(16f / 9f)      // 가로:세로 = 16:9
```

---

## 4. 여백 (Padding)

```kotlin
// 모든 방향
Modifier.padding(16.dp)

// 가로/세로
Modifier.padding(horizontal = 16.dp, vertical = 8.dp)

// 개별 방향
Modifier.padding(start = 16.dp, top = 8.dp, end = 16.dp, bottom = 8.dp)

// PaddingValues (LazyColumn contentPadding 등에서 사용)
Modifier.padding(PaddingValues(horizontal = 16.dp, vertical = 8.dp))
```

> **Compose에는 margin이 없다.** 바깥 여백도 padding으로 처리 (Modifier 순서로 구분)

```kotlin
// "margin" 효과: 배경 밖에 여백
Box(modifier = Modifier
    .padding(16.dp)         // 바깥 여백 (margin처럼)
    .background(Color.Red)
    .padding(8.dp)          // 안쪽 여백 (padding)
)
```

---

## 5. 정렬과 배치

```kotlin
// Box 자식 요소 정렬
Box(modifier = Modifier.fillMaxSize()) {
    Text("왼쪽 상단", modifier = Modifier.align(Alignment.TopStart))
    Text("가운데", modifier = Modifier.align(Alignment.Center))
    Text("오른쪽 하단", modifier = Modifier.align(Alignment.BottomEnd))
}

// Column/Row에서 가중치 (weight)
Row(modifier = Modifier.fillMaxWidth()) {
    Box(modifier = Modifier.weight(1f).background(Color.Red))   // 1/3
    Box(modifier = Modifier.weight(2f).background(Color.Blue))  // 2/3
}

// offset: 위치를 상대적으로 이동 (레이아웃 흐름 영향 없음)
Text("이동된 텍스트", modifier = Modifier.offset(x = 16.dp, y = 8.dp))
```

---

## 6. 배경과 모양

```kotlin
// 단색 배경
Modifier.background(Color.Blue)

// 그라디언트 배경
Modifier.background(
    brush = Brush.linearGradient(
        colors = listOf(Color.Red, Color.Blue)
    )
)

// 모서리 둥글게 (clip은 background 이후에 적용해야 효과 있음)
Modifier
    .background(Color.Blue)
    .clip(RoundedCornerShape(16.dp))

// 정확한 순서: clip → background (배경이 clip 모양대로 잘림)
Modifier
    .clip(RoundedCornerShape(16.dp))
    .background(Color.Blue)

// 원형
Modifier.clip(CircleShape)

// 테두리
Modifier.border(
    width = 2.dp,
    color = Color.Black,
    shape = RoundedCornerShape(8.dp)
)

// shadow
Modifier.shadow(
    elevation = 8.dp,
    shape = RoundedCornerShape(8.dp)
)
```

---

## 7. 클릭과 인터랙션

```kotlin
// 기본 클릭 (리플 효과 포함)
Modifier.clickable { onClick() }

// 리플 없는 클릭
Modifier.clickable(
    indication = null,
    interactionSource = remember { MutableInteractionSource() }
) { onClick() }

// 롱클릭 / 더블클릭
Modifier.combinedClickable(
    onClick = { },
    onLongClick = { },
    onDoubleClick = { }
)

// 포인터 입력 (드래그, 제스처 등 저수준 처리)
Modifier.pointerInput(Unit) {
    detectTapGestures(
        onTap = { offset -> },
        onLongPress = { offset -> },
        onDoubleTap = { offset -> }
    )
}

// 드래그
Modifier.draggable(
    state = rememberDraggableState { delta -> },
    orientation = Orientation.Horizontal
)

// 스크롤 가능하게 (단일 방향)
Modifier.verticalScroll(rememberScrollState())
Modifier.horizontalScroll(rememberScrollState())
```

---

## 8. 투명도와 가시성

```kotlin
// 투명도 (0f = 완전 투명, 1f = 완전 불투명)
Modifier.alpha(0.5f)

// 완전히 숨기기 (공간은 유지)
// alpha(0f)와 동일하지만 의미가 더 명확
Modifier.alpha(if (visible) 1f else 0f)
```

> `alpha(0f)` vs `AnimatedVisibility`: alpha는 공간을 유지, AnimatedVisibility는 공간도 제거

---

## 9. 그리기 (Drawing)

```kotlin
// 컴포저블 뒤에 직접 그리기
Modifier.drawBehind {
    // this = DrawScope
    drawCircle(color = Color.Blue, radius = size.minDimension / 2)
    drawRect(color = Color.Red, size = this.size)
    drawLine(
        color = Color.Black,
        start = Offset(0f, size.height),
        end = Offset(size.width, 0f),
        strokeWidth = 4f
    )
}

// 컴포저블 위에 그리기 (콘텐츠 위에 오버레이)
Modifier.drawWithContent {
    drawContent()          // 원래 콘텐츠 먼저 그리기
    drawRect(             // 그 위에 오버레이
        color = Color.Black.copy(alpha = 0.3f),
        size = this.size
    )
}
```

---

## 10. 스크롤과 네스티드 스크롤

```kotlin
val scrollState = rememberScrollState()

// 단순 스크롤
Column(modifier = Modifier.verticalScroll(scrollState)) {
    repeat(50) { Text("아이템 $it") }
}

// 스크롤 위치 프로그래밍적으로 제어
val scope = rememberCoroutineScope()
Button(onClick = {
    scope.launch { scrollState.animateScrollTo(0) }  // 상단으로 이동
}) { Text("맨 위로") }
```

---

## 11. 시맨틱 (접근성)

```kotlin
// 접근성 정보 제공
Modifier.semantics {
    contentDescription = "프로필 이미지"
    role = Role.Image
}

// 클릭 가능한 요소에 레이블
Modifier
    .semantics { contentDescription = "좋아요 버튼, 현재 123개" }
    .clickable { }

// 테스트에서 찾기 위한 태그
Modifier.testTag("login_button")
```

---

## 12. 커스텀 Modifier 만들기

```kotlin
// 간단한 커스텀 Modifier (함수 체이닝)
fun Modifier.card(
    elevation: Dp = 4.dp,
    cornerRadius: Dp = 8.dp
): Modifier = this
    .shadow(elevation, RoundedCornerShape(cornerRadius))
    .background(Color.White, RoundedCornerShape(cornerRadius))
    .padding(16.dp)

// 사용
Box(modifier = Modifier.card()) {
    Text("카드 내용")
}

// 상태 기반 커스텀 Modifier
fun Modifier.shimmer(isLoading: Boolean): Modifier = if (isLoading) {
    this.background(Color.LightGray).alpha(0.6f)
} else {
    this
}
```

---

## 13. Modifier 파라미터 관례

> 공식 Compose 가이드라인: Modifier는 항상 첫 번째 선택적 파라미터

```kotlin
// ✅ 올바른 관례
@Composable
fun MyButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,  // 마지막에, 기본값은 Modifier
    enabled: Boolean = true
) {
    Button(
        onClick = onClick,
        modifier = modifier,         // 내부 컴포저블에 그대로 전달
        enabled = enabled
    ) {
        Text(text)
    }
}

// ❌ 잘못된 관례
@Composable
fun MyButton(modifier: Modifier = Modifier, text: String) { }  // modifier가 먼저면 안 됨
```

**이유:** 호출하는 쪽에서 크기, 위치, 패딩 등을 자유롭게 제어할 수 있어야 하기 때문.

---

## 14. 자주 쓰는 Modifier 조합 패턴

```kotlin
// 카드형 컴포넌트
Modifier
    .fillMaxWidth()
    .padding(horizontal = 16.dp, vertical = 8.dp)
    .clip(RoundedCornerShape(12.dp))
    .background(Color.White)
    .clickable { }
    .padding(16.dp)  // 내부 패딩

// 원형 이미지
Modifier
    .size(48.dp)
    .clip(CircleShape)

// 전체 화면 가운데 정렬
Modifier
    .fillMaxSize()
    .wrapContentSize(Alignment.Center)

// 버튼 스타일
Modifier
    .height(48.dp)
    .fillMaxWidth()
    .clip(RoundedCornerShape(24.dp))
    .background(Color.Blue)
    .clickable { }
```

---

## 15. 핵심 체크리스트

- [ ] Modifier 순서가 결과에 영향을 준다는 것 이해
- [ ] `padding` → `background` vs `background` → `padding` 차이 설명 가능
- [ ] `clip` + `background` 올바른 순서 (`clip` 먼저)
- [ ] margin 없이 padding 순서로 바깥/안쪽 여백 구분
- [ ] `fillMaxWidth()` / `weight()` 로 비율 레이아웃 구성
- [ ] `clickable` 리플 제거 방법
- [ ] `drawBehind` / `drawWithContent` 차이
- [ ] 커스텀 Modifier 작성 가능
- [ ] 컴포저블 파라미터에서 Modifier 관례 (`= Modifier` 기본값)

---

> 참고: [Compose Modifier 공식 문서](https://developer.android.com/develop/ui/compose/modifiers) · [Modifier 목록](https://developer.android.com/develop/ui/compose/modifiers-list)
