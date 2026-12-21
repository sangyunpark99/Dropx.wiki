## 비관적 락
비관적 락은 어차피 누군가와 부딪힐 것이라고 보고, 데이터를 읽는 시점에 먼저 락을 잡아 다른 트랜잭션이 같은 행을 건드리지 못하게 막는 방식입니다.  
JPA에서는 `LockModeType.PESSIMISTIC_WRITE`로 요청하고, MySQL(InnoDB) 에서는 `SELECT ... FOR UPDATE`가 나갑니다. 락은 **트랜잭션이 커밋되거나 롤백될 때** 풀립니다.  


## JPA에서 비관적 락 거는 방법
```java
public interface OrderJpaRepository extends JpaRepository<Order, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select o from Order o where o.id = :orderId")
    Optional<Order> findByIdForUpdate(long orderId);
}

public interface ProductJpaRepository extends JpaRepository<Product, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select p from Product p where p.id = :productId")
    Optional<Product> findByIdForUpdate(Long productId);
}
```

@Lock(LockModeType.PESSIMISTIC_WRITE) Spring Data JPA가 쿼리를 만들 때 query.setLockMode(PESSIMISTIC_WRITE)를 호출하게 합니다. Hibernate는 이것을 DB Dialect에 맞게 for update로 바꿔 SQL 끝에 붙입니다. 애너테이션 자체가 락을 거는 것이 아니라, DB에 락 SQL을 보내게 하는 것입니다. 실제 락은 InnoDB가 잡고 InnoDB가 풉니다.

## 프로젝트에 적용된 부분
### 주문 생성: 상품 락
```java
@Transactional
public long createOrder(long userId, List<Item> items) {
    User user = ...;
    Order order = new Order(user);

    List<Item> sortedItems = items.stream()
            .sorted(Comparator.comparingLong(Item::productId))   // productId 오름차순
            .toList();

    for (Item item : sortedItems) {
        Product product = productJpaRepository.findByIdForUpdate(item.productId())...;  // X 락
        product.reserve(item.quantity());   // 락을 잡은 뒤에 재고 확인
        order.addOrderItem(new OrderItem(product, item.quantity(), product.getPrice()));
    }
    return orderJpaRepository.save(order).getId();
}
```
`reserve()`의 재고 확인(getAvailableStock() < quantity)이 락을 잡은 뒤에 일어나는 것이 핵심입니다. 확인과 변경 사이에 다른 트랜잭션이 끼어들 수 없습니다.

### 결제: 주문 락 → 상품 락
```java
@Transactional
public PaymentCommand prepare(Long orderId, Long userId) {
    Order order = orderJpaRepository.findByIdForUpdate(orderId)...;   // 주문 X 락
    order.validateOwner(userId);
    order.startPayment();          // READY → PAYMENT_PENDING, 아니면 INVALID_ORDER_STATUS
    return new PaymentCommand(...);
}   // 커밋 → 주문 락 해제

@Transactional
public void complete(Long orderId, PaymentResult result) {
    Order order = orderJpaRepository.findByIdForUpdate(orderId)...;   // 1) 주문 락
    List<OrderItem> sortedItems = ... productId 오름차순 정렬 ...;
    // SUCCESS: order.pay() + 상품마다 findByIdForUpdate → confirm()
    // FAILED : order.failPayment() + 상품마다 findByIdForUpdate → release()
}                                                           
```
같은 주문에 결제 요청이 10번 동시에 와도, prepare가 주문 행을 직렬화하기 때문에 첫 요청만 PAYMENT_PENDING으로 바꾸고 나머지 9개는 락을 얻은 뒤 상태가 이미 바뀐 것을 보고 INVALID_ORDER_STATUS로 거절됩니다.  