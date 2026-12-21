---
date: 2026-06-01
---
# JPA - `@EmbeddedId`와 `@MapsId`는 언제 쓰는가

`@EmbeddedId`와 `@MapsId`는 둘 다 "식별자 전략"에 대한 이야기지만, 해결하려는 문제가 다르다.

- `@EmbeddedId`: 복합 키를 객체로 묶어 식별자 의미를 명확히 표현하고 싶을 때
- `@MapsId`: 자식 엔티티의 PK를 부모 FK와 공유하고 싶을 때

겉으로는 둘 다 PK 관련 애너테이션처럼 보이지만, 실제 역할은 다르다.
이 문서는 두 개념을 "왜 생겼는지", "언제 써야 하는지", "실무에서는 어떻게 판단하는지" 기준으로 정리한다.

## 왜 이런 전략이 필요해졌는가

단순한 엔티티는 `Long id` 하나면 충분하다.
하지만 실무에서는 아래처럼 식별자가 단순하지 않은 경우가 나온다.

1. 주문상품: `order_id + product_id`가 합쳐져야 유일하다.
2. 회원상세: 회원과 1:1이고, 상세 테이블 PK를 따로 만드는 것이 어색하다.
3. 이력 테이블: 여러 컬럼이 합쳐져야 비즈니스적으로 진짜 식별자가 된다.

여기서 고민이 생긴다.

- 단일 `id`만 두면 비즈니스 식별 의미가 코드에서 사라진다.
- 여러 컬럼을 여기저기 흩어 놓으면 식별자 관리가 지저분해진다.
- 1:1 식별 관계인데도 PK와 FK를 따로 두면 데이터 모델이 중복되어 보인다.

`@EmbeddedId`와 `@MapsId`는 이 문제를 각각 다른 방식으로 풀기 위해 나온 전략이다.

## `@EmbeddedId`: 복합 키를 객체로 묶는 방식

`@EmbeddedId`는 복합 PK를 값 타입 객체 하나로 다루게 해 준다.

예를 들어 `OrderItem`의 식별자가 `orderId + productId`라면:

```java
@Embeddable
public class OrderItemId implements Serializable {

    private Long orderId;
    private Long productId;

    protected OrderItemId() {
    }

    public OrderItemId(Long orderId, Long productId) {
        this.orderId = orderId;
        this.productId = productId;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof OrderItemId that)) {
            return false;
        }
        return Objects.equals(orderId, that.orderId)
                && Objects.equals(productId, that.productId);
    }

    @Override
    public int hashCode() {
        return Objects.hash(orderId, productId);
    }
}
```

```java
@Entity
public class OrderItem {

    @EmbeddedId
    private OrderItemId id;

    private int count;

    protected OrderItem() {
    }

    public OrderItem(OrderItemId id, int count) {
        this.id = id;
        this.count = count;
    }
}
```

이 구조의 핵심은 식별자 컬럼 두 개를 단순 필드 나열로 두는 것이 아니라, `OrderItemId`라는 "식별자 객체"로 의미를 묶는 데 있다.

### 장점

- 복합 키를 값 타입처럼 다룰 수 있다.
- 식별자 의미가 코드에서 명확해진다.
- `equals()`, `hashCode()` 책임을 식별자 객체에 집중시킬 수 있다.

### 단점

- JPA 코드가 전반적으로 복잡해진다.
- 조회 시 식별자 객체를 별도로 만들어야 해서 번거롭다.
- 연관관계와 함께 엮으면 매핑 난도가 올라간다.
- 테스트, 수정, 유지보수 비용이 단일 PK보다 높아진다.

즉 `@EmbeddedId`는 "표현력"을 얻는 대신 "복잡성"을 감수하는 전략이다.

## `@MapsId`: FK를 PK와 공유하는 방식

`@MapsId`는 일반적인 복합 키 전략이라기보다, "연관관계의 FK를 PK로도 그대로 쓰는 전략"에 가깝다.

대표적인 사용처는 1:1 식별 관계다.

예를 들어 `Member`와 `MemberProfile`이 있고, 프로필은 회원 없이는 존재할 수 없으며 PK도 회원 PK와 같아야 자연스럽다고 해 보자.

식별자 공유를 하지 않으면 이런 모양이 된다.

```java
@Entity
public class MemberProfile {

    @Id
    @GeneratedValue
    private Long id;

    @OneToOne
    @JoinColumn(name = "member_id", unique = true)
    private Member member;
}
```

이 구조는 동작은 하지만 모델링 관점에서는 애매하다.

- `id`와 `member_id`가 따로 존재한다.
- 실제 의미상 주인은 `member`인데 PK가 별도로 생성된다.
- 데이터 모델에서 중복 느낌이 생긴다.

이럴 때 `@MapsId`를 사용한다.

```java
@Entity
public class Member {

    @Id
    @GeneratedValue
    private Long id;
}
```

```java
@Entity
public class MemberProfile {

    @Id
    private Long id;

    @MapsId
    @OneToOne
    @JoinColumn(name = "member_id")
    private Member member;

    private String address;
}
```

이 매핑의 의미는 단순하다.

- `MemberProfile.id`를 따로 생성하지 않는다.
- `member.id` 값을 그대로 `MemberProfile.id`로 사용한다.
- 즉 PK와 FK가 같은 식별 관계를 형성한다.

한 줄로 요약하면:

`@MapsId` = 연관관계의 FK를 엔티티 PK와 공유하는 매핑

## 둘은 경쟁 관계가 아니다

헷갈리기 쉬운 지점은 `@EmbeddedId`와 `@MapsId`를 같은 층위 개념으로 보는 것이다.
실제로는 역할이 다르기 때문에 같이 쓸 수도 있다.

예를 들어 자식 엔티티의 복합 키가 `parentId + seq`라면:

```java
@Embeddable
public class ChildId implements Serializable {

    private Long parentId;
    private Long seq;
}
```

```java
@Entity
public class Child {

    @EmbeddedId
    private ChildId id;

    @MapsId("parentId")
    @ManyToOne
    @JoinColumn(name = "parent_id")
    private Parent parent;
}
```

이 구조의 의미는 아래와 같다.

- `Child`의 PK 구조 자체는 `@EmbeddedId`로 표현한다.
- 그 PK 안의 `parentId` 값은 `parent` 연관관계에서 가져온다.

즉:

- `@EmbeddedId`: PK 구조를 객체로 모델링
- `@MapsId`: PK의 전체 또는 일부를 FK와 연결

둘은 서로 대체재가 아니라, 서로 다른 문제를 다루는 도구다.

## 언제 무엇을 써야 하나

### `@EmbeddedId`가 맞는 경우

- 복합 키 자체가 도메인 식별자 의미를 강하게 가질 때
- 레거시 DB가 이미 복합 PK 중심으로 설계되어 있을 때
- PK를 객체로 묶는 편이 모델 표현상 더 명확할 때

### `@MapsId`가 맞는 경우

- 1:1 식별 관계를 표현해야 할 때
- 자식이 부모 없이는 존재할 수 없을 때
- 자식 PK를 따로 생성하는 것이 오히려 부자연스러울 때
- 복합 키 일부를 부모 FK와 연결해야 할 때

## 실무에서는 어떻게 판단하나

실무 기본값은 여전히 단순한 단일 PK다.

1. 기본값은 `Long id` 같은 surrogate key를 사용한다.
2. 복합 유일성은 PK보다 unique constraint로 먼저 해결 가능한지 본다.
3. 1:1 식별 관계라면 `@MapsId`를 검토한다.
4. 정말 복합 키 자체가 식별자여야 할 때만 `@EmbeddedId`를 쓴다.

이 판단 기준이 중요한 이유는 JPA가 "단순한 식별자"에 가장 강하기 때문이다.

- 조회 코드가 단순하다.
- 연관관계 매핑이 덜 꼬인다.
- 테스트가 쉽다.
- 영속성 컨텍스트와 식별자 비교 로직을 다루기 편하다.

복합 키는 모델링상 더 정교해 보여도, 실제 개발과 유지보수에서는 난이도를 빠르게 올린다.

## 실무에서 먼저 던져야 할 질문

복합 키나 식별자 공유를 도입하기 전에 아래 질문을 먼저 보는 편이 좋다.

- 이 복합 키를 정말 PK로 써야 하는가?
- 단일 `id`를 두고 비즈니스 컬럼에 unique 제약을 거는 것으로 충분하지 않은가?
- 이 자식 엔티티는 부모 PK를 공유하는 것이 더 자연스러운가?

이 질문에 명확하게 답할 수 있을 때만 `@EmbeddedId`, `@MapsId`를 도입하는 것이 안전하다.

## 같이 보면 좋은 포인트

- `@EmbeddedId`는 보통 `equals()`, `hashCode()` 구현 품질이 매우 중요하다.
- `@MapsId`는 생명주기 의존성이 강하므로, 자식 단독 생성/저장 흐름을 주의해서 설계해야 한다.
- 단방향, 양방향, 지연 로딩, 복합 키 일부 매핑이 섞이면 복잡도가 빠르게 올라간다.

## 한 번에 정리

- `@EmbeddedId`: 복합 PK를 하나의 객체로 묶는 전략
- `@MapsId`: 연관관계 FK를 PK와 공유하는 전략
- 둘은 같은 문제를 푸는 기술이 아니라, 서로 다른 층위의 매핑 도구다
- 실무 기본값은 단일 PK이고, 필요가 명확할 때만 예외적으로 사용한다
