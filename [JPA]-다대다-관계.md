`2026-12-20[일]`
## JPA에서 다대다 관계
JPA는 `@ManyToMany` 어노테이션을 활용해 다대다 관계에서 중간 테이블을 제공한다.  
하지만 `@ManyToMany`로 인해 생성된 중간 테이블에는 연관된 엔티티의 id값만 들어가고 컬럼 정보를 추가할 수 없다.  
그래서 보통 `@ManyToMany`대신 중간 엔티티를 두고, `@OneToMany`와 `@ManyToOne`관계 두 개로 나누어 매핑한다. (`Order 1:N OrderItem N:1 Product`)

## 프로젝트 적용
주문과 상품은 다대다 관게여서 `OrderItem`이라는 중간 엔티티를 두고 `1:N,N:1`을 적용한다.

```java
@Entity
@Getter
@NoArgsConstructor
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @JoinColumn(name = "order_id")
    @ManyToOne(fetch = FetchType.LAZY)
    private Order order;

    @JoinColumn(name = "product_id")
    @ManyToOne(fetch = FetchType.LAZY)
    private Product product;
    
    ...
}
```

```java
@Entity
@Getter
@Table(name = "orders")
@NoArgsConstructor
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    @OneToMany(mappedBy = "order")
    private List<OrderItem> orderItems = new ArrayList<>();

    private LocalDateTime createdAt;

    public void addOrderItem(OrderItem orderItem) {
        this.orderItems.add(orderItem);
        orderItem.assignOrder(this);
    }
}
```
`OrderItem`은 항상 `Order`객체가 생기는 시점부터 생기기 때문에 `Order`와 `OrderItem`의 연관관계 편의 메서드는 `Order`엔티티에 두어 관리한다.

```java
@Entity
@Getter
@Table(name = "products")
@NoArgsConstructor
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String description;

    private int stock;

    private LocalDateTime createdAt;
    ...
}
```
`Product` 엔티티에서 `OrderItem`을 조회할 일이 없을 것 같아서 필드에 따로 추가하진 않는다.