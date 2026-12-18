`2026-12-18[금]`

## @OneToOne이란?
**일대일 관계**를 의미하며, 한쪽 테이블이 외래키를 가진다. `@JoinColumn`을 단 부분에 **외래키**가 생긴다.  
양방향 관계일 경우 반대쪽은 `@OneToOne(mappedBy = "필드명")`으로 연관관계의 주인이 아니라는 것을 표시한다.

### 코드 예시
```java
@Entity
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```
Order 엔티티에서 User 엔티티에 @JoinColumn 어노테이션을 추가할 경우, Order 테이블에 user_id로 외래키가 생기게 된다.
사용자와 주문은 1:N 관계이지만 예시를 들고자 현 상황을 추가한다.

## @OneToMany란?
**일대다 관계**를 의미하며, DB의 외래키가 N에 존재하기 때문에 보통 N쪽에 `@ManyToOne`을 두고 연관관계의 주인으로 한다.  
양방향 연관관계라면 N:1에서 1은 `@OneToMany(mappedBy = "필드명")`으로 지정한다.  

## 공통 기본값
- `@ManyToOne`, `@OneToOne`은 기본이 즉시 로딩이라, 데이터를 즉시 로딩하지 않아도 되는 경우에는 `fetch = FetchType.LAZY`해야 한다.
- `@OneToMany`의 기본은 지연 로딩이다.

## 프로젝트 적용 부분
```java
@Entity
@Getter
@NoArgsConstructor
public class Product {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    private String description;

    private int stock;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;

    private LocalDateTime createdAt;
}
```

```java
@Entity
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```
사용자와 주문, 주문과 상품이 `1:N`관계다. 이 관계를 표현하는데 사용했다.

## 참조
• [Hibernate 7 소개서](https://docs.hibernate.org/orm/7.0/introduction/html_single/) (현재 버전, Associations 장)  
• [Hibernate User Guide: Associations](https://docs.hibernate.org/orm/5.2/userguide/html_single/chapters/domain/associations.html) (예제와 실행되는 SQL까지 나와 있어서 이해하기 좋아요. 버전은 예전이지만 내용은 그대로예요)  
• [Jakarta Persistence 3.2 명세](https://jakarta.ee/specifications/persistence/3.2/)  