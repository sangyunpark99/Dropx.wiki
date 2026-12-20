`2026-12-20[일]`

## CaseCade와 OrphanRemoval
`casecade`는 부모 엔티티에 적용되는 `persist`, `remove`같은 `EntityManger` 작업을 연관된 자식 객체에도 그대로 전파하는 설정이다.  
`orphanRemoval`은 부모 엔티티와 관계가 끊어진 자식 엔티티(고아 객체)를 DB에서 지우는 설정이다.  
두 설정 모두 자식 엔티티의 생명주기를 부모가 책임진다는 선언이다.

## 프로젝트 적용

### 현재 구조와 문제
```java
order.addOrderItem(item1);
order.addOrderItem(item2);
em.persist(item1);   // cascade가 없어서 OrderItem을 하나씩 직접 저장해야 함
em.persist(item2);
```
`OrderItem`(자식)과 `Order`(부모)에서 casecade를 적용하지 않아서 각각 따로 persist를 해주어야 한다.  
추후 비즈니스 로직에서도 각각 따로 `save`메서드를 호출해서 저장해야 한다.

### CaseCade와 OrphanRemoval 적용
```java
@OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST, orphanRemoval = true)
private List<OrderItem> orderItems = new ArrayList<>();
```
`CascadeType.PERSIST`, `orphanRemoval = true`를 적용한다. 
`CascadeType.PERSIST`를 적용한 이유는 저장 하는 경우에만 전파가 일어나도 충분하다고 생각한다.
`CascadeType.REMOVE`를 따로 해주지 않은 이유는 `orphanRemoval`을 통해서 `OrderItem`이 어차피 고아 객체가 되면 삭제된다.