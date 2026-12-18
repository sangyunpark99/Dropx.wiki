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

    @OneToOne
    @JoinColumn
    private User user;

    @OneToMany
    private List<Product> products;
}
```
Order 엔티티에서 User 엔티티에 @JoinColumn 어노테이션을 추가할 경우, Order 테이블에 user_id로 외래키가 생기게 된다.
