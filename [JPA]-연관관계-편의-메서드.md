`2026-12-18[금]`

## 연관관계 편의 메서드
연관관계 편의 메서드는 양방향 연관관계에서 양쪽 엔티티의 참조를 한 메서드 안에서 함께 설정해 **객체 상태와 DB 상태가 어긋나게 하지 않는 메서드**다.  
양방향 연관관계에서는 **외래 키를 가진 연관관계의 주인**만 DB에 반영된다.   
그래서 주인이 아닌 쪽 컬렉션에만 값을 넣으면 DB에는 저장되지 않고, 반대로 주인인 쪽만 값을 넣으면 반대쪽 컬렉션 값이 비게 된다.  

## 프로젝트 적용
주문 엔티티와 상품 엔티티가 일대다로 양방향 연관관계를 맺고 있다.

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
    private List<Product> products = new ArrayList<>();

    private LocalDateTime createdAt;

    public Order(User user) {
        this.user = user;
        this.createdAt = LocalDateTime.now();
    }

    public void addProduct(Product product) {
        this.products.add(product);
        product.assignOrder(this);
    }
}
```
`addProduct` 편의 메서드를 통해 Order 엔티티와 Product 엔티티가 DB 상태와 어긋나지 않게 한다.  
Product 엔티티의 `assignOrder`만 진행하는 경우엔 DB에 아무런 쿼리도 날라가지 않는다.

### 확인하기
연관관계의 주인인 `Order`객체의 `addProduct`메서드를 호출하는 경우에는 추가된 `Product`의 `Order`가 반영된다. 

```java
@Test
void 주인_쪽을_설정하면_DB에_저장된다() {
    User user = new User("사람");
    Product product = new Product("굿즈", "설명", 10);
    Order order = new Order(user);
    em.persist(user);
    em.persist(product);
    em.persist(order);

    order.addProduct(product);
    em.flush();
    em.clear();

    Product found = em.find(Product.class, product.getId());
    assertThat(found.getOrder()).isNotNull();
}
```

<img width="1017" height="117" alt="image" src="https://github.com/user-attachments/assets/839f02b9-8015-4c42-8f61-321f6fd45bff"/>  


---
연관관계의 주인이 아닌 `Product`객체의 `add()`메서드를 호출하는 경우엔 `Product`의 `Order`가 반영되지 않는다.
```java
@Test
void 주인이_아닌_쪽만_설정하면_DB에_저장되지_않는다() {
    User user = new User("사람");
    Product product = new Product("굿즈", "설명", 10);
    Order order = new Order(user);
    em.persist(user);
    em.persist(product);
    em.persist(order);

    order.getProducts().add(product);
    em.flush();
    em.clear();

    Product found = em.find(Product.class, product.getId());
    assertThat(found.getOrder()).isNull();
}
```
<img width="1022" height="92" alt="image" src="https://github.com/user-attachments/assets/658b93de-5556-4b9a-96fc-568671bd5d5d" />  

update 쿼리가 따로 나가지 않는 것이 확인된다.

## 이후 변경
주문과 상품은 일대다 관계가 아닌 다대다 관계였고 이후 `OrderItem` 중간 엔티티를 두어서 구조를 변경했다.