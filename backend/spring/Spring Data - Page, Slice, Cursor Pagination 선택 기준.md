---
publish: false
---
# Spring Data - Page, Slice, Cursor Pagination 선택 기준

## 개념

Spring Data에서 페이징을 다룰 때 자주 만나는 선택지는 `Page`, `Slice`, `List + Limit`, cursor 기반 조회다.

- `PageRequest`: `Pageable`의 대표 구현체다. page number, page size, sort를 들고 있고 offset은 `page * size`로 계산한다.
- `Page`: 현재 페이지 데이터뿐 아니라 전체 개수와 전체 페이지 수를 함께 표현한다.
- `Slice`: 전체 개수는 모르고, 다음 slice가 있는지만 표현한다.
- cursor pagination: `offset` 대신 마지막으로 본 기준값을 조건으로 넘겨 다음 묶음을 조회한다.

## PageRequest 구조

`PageRequest`는 `AbstractPageRequest`를 상속한다.

```text
AbstractPageRequest
  - int page
  - int size

PageRequest
  - Sort sort
```

offset은 저장된 필드가 아니라 `getOffset()` 호출 시 계산되는 파생값이다.

```kotlin
val request = PageRequest.of(2, 500)

request.pageNumber // 2
request.pageSize   // 500
request.offset     // 1000
```

결과 SQL은 대략 다음처럼 해석된다.

```sql
limit 500 offset 1000
```

`PageRequest.ofSize(500)`은 첫 페이지, 즉 `PageRequest.of(0, 500)`과 같은 의도로 사용할 수 있다.

## PageRequest와 Limit의 차이

`PageRequest.of(0, size)`와 `Limit.of(size)`는 단순히 "최대 size개만 가져온다"는 관점에서는 비슷하게 보일 수 있다. 하지만 의미는 다르다.

```kotlin
PageRequest.of(0, size, Sort.by("id").ascending())
Limit.of(size)
```

`PageRequest`는 다음 정보를 함께 가진다.

- page number
- page size
- offset
- sort
- 다음/이전 페이지 요청 생성 메서드

반면 `Limit`은 "몇 개까지 가져올지"만 표현한다. offset이나 sort를 표현하지 않는다.

Spring Data repository 메서드에서도 `Pageable`과 `Limit`은 둘 다 제한 조건을 만들기 때문에 같은 메서드 파라미터에 함께 쓰면 안 된다. 정렬이 필요하면 `Sort`를 별도로 받거나 쿼리 자체에 정렬을 명시해야 한다.

## Page와 Slice 차이

`Page`는 `Slice`를 상속한다. 그래서 `Page`에도 `hasNext()`가 있다.

```kotlin
val page: Page<User> = userRepository.findAll(PageRequest.of(0, 20))

page.hasNext()
page.totalElements
page.totalPages
```

다만 `Page`가 `hasNext()`를 알 수 있는 이유는 보통 전체 개수 정보를 함께 알기 때문이다. Spring Data repository에서 `Page<T>`를 반환하면 전체 데이터 수와 전체 페이지 수를 계산하기 위해 count query가 추가로 실행될 수 있다.

`Slice`는 전체 개수와 전체 페이지 수를 제공하지 않는다.

```kotlin
val slice: Slice<User> = userRepository.findByActiveTrue(PageRequest.of(0, 20))

slice.hasNext()
slice.number
slice.size
slice.content
```

`Slice`는 "다음 묶음이 있는가" 정도만 필요할 때 적합하다. 전체 페이지 수가 필요 없는 무한 스크롤, 더보기 UI, 단순 순회에서는 `Page`보다 부담이 작다.

## Slice는 cursor pagination인가

`Slice` 자체는 cursor pagination이 아니다.

`Slice`는 반환 타입이고, `PageRequest`를 함께 쓰면 여전히 limit/offset 기반으로 조회한다.

```kotlin
fun findByActiveTrue(pageable: Pageable): Slice<User>

val first = repository.findByActiveTrue(PageRequest.of(0, 100))
val second = repository.findByActiveTrue(first.nextPageable())
```

위 방식은 다음 요청에서 `page = 1`이 되고, offset은 `1 * 100`이 된다. 즉 offset 기반이다.

cursor pagination은 다음처럼 "마지막으로 본 값"을 조건으로 넘겨야 한다.

```kotlin
fun findNextUsers(lastUserId: Long?, size: Int): List<User> {
    return queryFactory
        .selectFrom(user)
        .where(
            lastUserId?.let { user.id.gt(it) }
        )
        .orderBy(user.id.asc())
        .limit(size.toLong() + 1)
        .fetch()
}
```

반환은 보통 `List`나 별도 응답 객체로 만든다.

```kotlin
data class CursorPage<T>(
    val items: List<T>,
    val nextCursor: Long?,
    val hasNext: Boolean,
)

fun toCursorPage(rows: List<User>, size: Int): CursorPage<User> {
    val hasNext = rows.size > size
    val items = rows.take(size)
    val nextCursor = if (hasNext) items.lastOrNull()?.id else null

    return CursorPage(
        items = items,
        nextCursor = nextCursor,
        hasNext = hasNext,
    )
}
```

## cursor에서 PageRequest.of(0, size)를 쓰는 경우

커서 조건을 쿼리에 직접 넣고, `PageRequest.of(0, size)`를 단순 limit 용도로만 쓰는 경우가 있다.

```kotlin
fun findNext(lastId: Long?, pageable: Pageable): List<User>

repository.findNext(
    lastId = 1000L,
    pageable = PageRequest.of(0, 100, Sort.by("id").ascending()),
)
```

이 경우 page가 항상 0이면 offset은 항상 0이다. 실제 이동은 offset이 아니라 `where id > :lastId` 같은 cursor 조건이 담당한다.

다만 이 방식은 팀 내에서 오해를 만들 수 있다. `PageRequest`를 보는 순간 offset pagination을 떠올릴 수 있기 때문이다. cursor 조회라면 가능하면 `Limit`, `Sort`, 명시적인 `size` 파라미터, 또는 별도 `CursorRequest` 같은 타입으로 의도를 드러내는 편이 더 낫다.

## 삭제나 상태 변경이 있으면 offset이 위험한 이유

offset 기반 조회는 "현재 정렬 결과에서 앞의 N개를 건너뛴다"는 방식이다. 조회 중간에 앞쪽 데이터가 삭제되거나 조건에서 빠지면 다음 offset이 밀려 일부 데이터를 건너뛸 수 있다.

예를 들어 FCM 토큰 실패 건을 처리하면서 실패 토큰을 삭제한다고 가정한다.

```text
처음 데이터: [1, 2, 3, 4, 5, 6]
page=0, size=2 조회: [1, 2]
처리 후 1, 2 삭제
남은 데이터: [3, 4, 5, 6]
page=1, size=2 조회: offset 2부터 조회 -> [5, 6]
결과: [3, 4]를 건너뜀
```

이런 작업은 `Page`나 `Slice`보다 cursor 기반 조회가 적합하다.

```kotlin
var cursor: Long? = null

while (true) {
    val rows = tokenRepository.findFailedTokensAfter(
        lastId = cursor,
        limit = batchSize + 1,
    )

    val hasNext = rows.size > batchSize
    val targets = rows.take(batchSize)

    if (targets.isEmpty()) break

    tokenRepository.deleteAll(targets)
    cursor = targets.last().id

    if (!hasNext) break
}
```

핵심은 삭제 여부와 무관하게 "마지막으로 처리한 id 이후"를 조회한다는 점이다.

## 선택 기준

| 상황 | 추천 |
| --- | --- |
| 전체 개수, 전체 페이지 수가 필요함 | `Page` |
| 다음 페이지 존재 여부만 필요함 | `Slice` |
| 단순히 N개 제한만 필요함 | `List + Limit` 또는 `List + size` |
| 무한 스크롤, 대량 순회, 삭제/변경 동반 처리 | cursor pagination |
| 정렬 조건이 복잡하거나 안정성이 중요함 | cursor 조건에 정렬 기준을 함께 설계 |

## 주의할 점

- `Page`도 `hasNext()`를 가진다. `Page`는 `Slice`를 상속하기 때문이다.
- `Slice`를 쓴다고 자동으로 cursor pagination이 되는 것은 아니다.
- `PageRequest.next()`를 쓰면 page number가 증가하고 offset도 증가한다.
- cursor pagination은 반드시 안정적인 정렬 기준이 필요하다.
- 동률이 생길 수 있는 컬럼으로 cursor를 잡는다면 `createdAt + id`처럼 보조 정렬 키를 함께 써야 한다.
- 삭제나 상태 변경을 처리하는 배치에서 offset pagination을 쓰면 일부 row를 건너뛸 수 있다.

## 관련 개념

- `Pageable`
- `PageRequest`
- `Sort`
- `Limit`
- `Page`
- `Slice`
- cursor pagination
- keyset pagination

## 참고 링크

- [Spring Data Commons - Page API](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/domain/Page.html)
- [Spring Data Commons - Slice API](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/domain/Slice.html)
- [Spring Data Commons - PageRequest API](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/domain/PageRequest.html)
- [Spring Data JPA - Paging, Iterating Large Results, Sorting & Limiting](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.paging-and-sorting)
