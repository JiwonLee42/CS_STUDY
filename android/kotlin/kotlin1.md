---
date: 2026-05-11
---
# Kotlin 기초 정리

---

## 1. 변수 선언

| 키워드 | 의미 | 재할당 |
|--------|------|--------|
| `val` | 불변 (Java `final`) | ❌ |
| `var` | 가변 | ✅ |

```kotlin
val name: String = "이지원"   // 타입 명시
val age = 25                   // 타입 추론 (Int)
var count = 0
count = 1  // ✅

val pi = 3.14
pi = 3.15  // ❌ 컴파일 에러
```

---

## 2. 기본 타입

| Kotlin | Java | 설명 |
|--------|------|------|
| `Int` | `int` / `Integer` | 정수 |
| `Long` | `long` / `Long` | 큰 정수 |
| `Double` | `double` | 실수 |
| `Boolean` | `boolean` | 참/거짓 |
| `String` | `String` | 문자열 |
| `Char` | `char` | 문자 하나 |

> Kotlin은 기본적으로 모든 타입이 객체. 컴파일러가 내부적으로 primitive로 최적화함.

---

## 3. Null 안전성

Kotlin의 핵심 특징. 컴파일 타임에 NullPointerException 방지.

```kotlin
var a: String = "hello"
a = null   // ❌ 컴파일 에러

var b: String? = "hello"  // ? 붙이면 null 허용
b = null   // ✅
```

### Null 처리 연산자

| 연산자 | 이름 | 설명 |
|--------|------|------|
| `?.` | Safe Call | null이면 null 반환, 아니면 실행 |
| `?:` | Elvis | null이면 오른쪽 값 사용 |
| `!!` | Not-null Assert | null이면 NPE 던짐 (위험, 지양) |
| `let` | null 아닐 때만 블록 실행 | |

```kotlin
val user: User? = getUser()

// Safe Call
val name = user?.name           // user가 null이면 name = null

// Elvis
val name = user?.name ?: "익명"  // null이면 "익명"

// let: null이 아닐 때만 실행
user?.let {
    println(it.name)
}

// !! 지양
val name = user!!.name  // user가 null이면 NPE
```

---

## 4. 함수

```kotlin
// 기본 함수
fun add(a: Int, b: Int): Int {
    return a + b
}

// 단일 표현식 함수 (반환 타입 추론)
fun add(a: Int, b: Int) = a + b

// 기본값 파라미터
fun greet(name: String, greeting: String = "안녕") {
    println("$greeting, $name!")
}
greet("지원")           // 안녕, 지원!
greet("지원", "Hello") // Hello, 지원!

// 이름 있는 인자 (Named Arguments)
greet(name = "지원", greeting = "Hi")
greet(greeting = "Hi", name = "지원")  // 순서 바꿔도 OK
```

### 확장 함수 (Extension Function)

```kotlin
// 기존 클래스에 함수 추가 (상속 없이)
fun String.addExclamation(): String = "$this!"

"안녕".addExclamation()  // "안녕!"

fun Int.isEven(): Boolean = this % 2 == 0
4.isEven()  // true
```

---

## 5. 문자열 템플릿

```kotlin
val name = "지원"
val age = 25

println("이름: $name")            // 단순 변수
println("나이: ${age + 1}")       // 표현식은 {} 필요
println("길이: ${name.length}")   // 프로퍼티/함수도 {}
```

---

## 6. 조건문

```kotlin
// if-else (표현식으로도 사용 가능)
val max = if (a > b) a else b

// when (Java switch 대체, 훨씬 강력)
val result = when (score) {
    100 -> "만점"
    in 90..99 -> "A"
    in 80..89 -> "B"
    else -> "C"
}

// 타입 체크
when (obj) {
    is String -> println("문자열: $obj")
    is Int -> println("정수: $obj")
    else -> println("기타")
}

// 인자 없는 when (복잡한 조건)
when {
    age < 20 -> "미성년자"
    age < 65 -> "성인"
    else -> "노인"
}
```

---

## 7. 반복문

```kotlin
// for-in
for (i in 1..5) print(i)        // 1 2 3 4 5
for (i in 1 until 5) print(i)   // 1 2 3 4 (5 제외)
for (i in 5 downTo 1) print(i)  // 5 4 3 2 1
for (i in 0..10 step 2) print(i) // 0 2 4 6 8 10

// 컬렉션 순회
val list = listOf("A", "B", "C")
for (item in list) println(item)

// 인덱스 포함
for ((index, value) in list.withIndex()) {
    println("$index: $value")
}

// while
var i = 0
while (i < 5) { i++ }
```

---

## 8. 클래스

```kotlin
// 기본 클래스
class Person(val name: String, var age: Int) {  // 주 생성자
    fun greet() = "안녕, 나는 $name"
}

val p = Person("지원", 25)
println(p.name)    // 지원
println(p.greet()) // 안녕, 나는 지원

// 초기화 블록
class Person(val name: String) {
    init {
        require(name.isNotBlank()) { "이름은 비워둘 수 없습니다" }
    }
}

// 보조 생성자
class Person(val name: String) {
    var age: Int = 0

    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }
}
```

### data class

```kotlin
// equals, hashCode, toString, copy 자동 생성
data class User(val id: Int, val name: String, val email: String)

val user1 = User(1, "지원", "a@b.com")
val user2 = user1.copy(email = "c@d.com")  // 일부만 변경한 복사본

println(user1 == user2)    // false (email 다름)
println(user1.toString())  // User(id=1, name=지원, email=a@b.com)
```

### object (싱글톤)

```kotlin
object AppConfig {
    val baseUrl = "https://api.example.com"
    fun getToken() = "..."
}

AppConfig.baseUrl  // 인스턴스 생성 없이 바로 접근
```

### companion object (Java static 대체)

```kotlin
class MyClass {
    companion object {
        const val TAG = "MyClass"
        fun create() = MyClass()
    }
}

MyClass.TAG
MyClass.create()
```

---

## 9. 상속과 인터페이스

```kotlin
// 기본적으로 모든 클래스는 final → open 키워드로 상속 허용
open class Animal(val name: String) {
    open fun speak() = println("...")
}

class Dog(name: String) : Animal(name) {
    override fun speak() = println("멍멍")
}

// 인터페이스 (다중 구현 가능)
interface Flyable {
    fun fly()
    fun land() = println("착지")  // 기본 구현 가능
}

interface Swimmable {
    fun swim()
}

class Duck : Animal("오리"), Flyable, Swimmable {
    override fun fly() = println("훨훨")
    override fun swim() = println("첨벙")
}
```

---

## 10. sealed class / interface

> 상속 가능한 클래스를 **같은 파일 안으로 제한** → when 분기를 완전하게 처리 가능

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Success(val data: String) : UiState
    data class Error(val message: String) : UiState
}

// when에서 else 없어도 컴파일러가 모든 케이스 체크
fun render(state: UiState) = when (state) {
    is UiState.Loading -> showLoading()
    is UiState.Success -> showData(state.data)
    is UiState.Error -> showError(state.message)
}
```

---

## 11. 컬렉션

| 종류 | 불변 | 가변 |
|------|------|------|
| 리스트 | `listOf()` | `mutableListOf()` |
| 셋 | `setOf()` | `mutableSetOf()` |
| 맵 | `mapOf()` | `mutableMapOf()` |

```kotlin
val list = listOf(1, 2, 3)
val map = mapOf("a" to 1, "b" to 2)

// 주요 컬렉션 함수
val numbers = listOf(1, 2, 3, 4, 5)

numbers.filter { it > 2 }           // [3, 4, 5]
numbers.map { it * 2 }              // [2, 4, 6, 8, 10]
numbers.find { it > 3 }             // 4 (첫 번째 일치)
numbers.any { it > 4 }              // true
numbers.all { it > 0 }              // true
numbers.none { it > 10 }            // true
numbers.sumOf { it }                // 15
numbers.groupBy { if (it % 2 == 0) "짝수" else "홀수" }
// {"홀수": [1,3,5], "짝수": [2,4]}
```

---

## 12. 람다와 고차 함수

```kotlin
// 람다: 변수에 저장 가능한 함수
val double: (Int) -> Int = { x -> x * 2 }
val sum: (Int, Int) -> Int = { a, b -> a + b }

double(3)   // 6
sum(2, 3)   // 5

// 파라미터 하나면 it으로 생략
val isPositive: (Int) -> Boolean = { it > 0 }

// 고차 함수: 함수를 파라미터로 받거나 반환
fun doSomething(value: Int, action: (Int) -> String): String {
    return action(value)
}

doSomething(5) { "값은 $it" }  // "값은 5"

// 마지막 파라미터가 람다면 괄호 밖으로 (Trailing Lambda)
listOf(1, 2, 3).forEach { println(it) }
```

---

## 13. 코루틴 기초

> 비동기 처리를 동기 코드처럼 작성할 수 있게 해주는 Kotlin 기능

```kotlin
// suspend 함수: 코루틴 안에서만 호출 가능
suspend fun fetchData(): String {
    delay(1000)  // 1초 기다림 (스레드 블로킹 없음)
    return "데이터"
}

// 코루틴 시작
viewModelScope.launch {       // ViewModel 생명주기에 맞춘 스코프
    val data = fetchData()    // suspend 함수 호출
    _uiState.value = data
}

// 값을 반환하는 코루틴
viewModelScope.launch {
    val result = async { fetchData() }  // 병렬 실행
    println(result.await())             // 결과 기다림
}
```

### Dispatcher — 어느 스레드에서 실행할지

| Dispatcher | 용도 |
|-----------|------|
| `Dispatchers.Main` | UI 업데이트 (메인 스레드) |
| `Dispatchers.IO` | 네트워크, DB, 파일 I/O |
| `Dispatchers.Default` | CPU 집약적 연산 |

```kotlin
viewModelScope.launch {
    val data = withContext(Dispatchers.IO) {
        api.fetchUser()  // IO 스레드에서 실행
    }
    // 여기는 다시 Main 스레드
    _uiState.value = data
}
```

---

## 14. 핵심 체크리스트

- [ ] `val` / `var` 차이 + 언제 쓰는지
- [ ] `?` / `?.` / `?:` / `!!` null 처리 연산자 구분
- [ ] 확장 함수 작성 가능
- [ ] `data class` 자동 생성 메서드 암기
- [ ] `sealed class` / `sealed interface` 역할 이해
- [ ] `when` 표현식으로 타입 분기 처리
- [ ] `filter`, `map`, `find` 등 컬렉션 함수 활용
- [ ] 람다 문법과 Trailing Lambda 이해
- [ ] `suspend` 함수와 코루틴 스코프 (`viewModelScope`) 연결
- [ ] `Dispatchers.IO` vs `Dispatchers.Main` 차이

---

> 참고: [Kotlin 공식 문서](https://kotlinlang.org/docs/home.html) · [코루틴 가이드](https://kotlinlang.org/docs/coroutines-guide.html) · [Kotlin Playground](https://play.kotlinlang.org)
