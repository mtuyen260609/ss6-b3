# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch

## Phân tích các lỗ hổng nghiêm trọng

* Không kiểm tra dữ liệu đầu vào (`order` hoặc `order.getItems()` có thể `null` hoặc rỗng).
* Không kiểm tra sản phẩm có tồn tại hay không, dễ gây `NullPointerException`.
* Không kiểm tra số lượng tồn kho trước khi trừ kho, có thể dẫn đến số lượng âm.
* Không xử lý lỗi từ `PaymentGateway`, nếu thanh toán thất bại hệ thống vẫn có thể cập nhật dữ liệu không nhất quán.
* Không sử dụng `@Transactional`, nếu xảy ra lỗi sau khi đã trừ kho thì dữ liệu không được rollback, vi phạm tính **Atomicity** của ACID.
* Không ghi log quá trình xử lý, gây khó khăn cho việc giám sát và truy vết lỗi.
* Không trả về kết quả chuẩn sau khi đặt hàng, gây khó mở rộng và tích hợp với các hệ thống khác.

---

# Prompt vòng 1 (Robustness)

```text id="i7vj8r"
Bạn là Senior Java Developer.

Hãy refactor đoạn code OrderPlacementService.

Yêu cầu:

- Kiểm tra order không được null.
- Kiểm tra danh sách sản phẩm không được rỗng.
- Kiểm tra Product tồn tại.
- Kiểm tra số lượng tồn kho.
- Nếu số lượng mua lớn hơn tồn kho thì ném OutOfStockException.
- Nếu Payment Gateway phát sinh lỗi thì ném PaymentFailedException.
- Chưa cần sử dụng @Transactional.
- Chưa cần ghi log.
```

---

# Prompt vòng 2 (Maintainability & Clean Code)

```text id="u56kkw"
Tiếp tục cải tiến đoạn code ở vòng 1.

Yêu cầu:

- Thêm @Transactional.
- Đảm bảo khi thanh toán thất bại thì toàn bộ việc trừ kho được rollback.
- Sử dụng Lombok (@RequiredArgsConstructor).
- Sử dụng @Slf4j.
- Ghi log INFO:
    + Bắt đầu đặt hàng.
    + Trừ kho thành công.
    + Thanh toán thành công.
    + Lưu đơn hàng thành công.
- Ghi log ERROR khi có ngoại lệ.
- Tuân thủ Spring Boot Best Practices.
```

---

# Prompt vòng 3 (Context-specific Tuning)

```text id="cmt76u"
Tiếp tục cải tiến đoạn code ở vòng 2.

Yêu cầu:

- Trả về OrderPlacementResult gồm:
  + orderId
  + status
  + message

- Viết JUnit 5 sử dụng Mockito.

- Mock:
  + InventoryRepository
  + PaymentGateway
  + OrderRepository

- Viết test case:

Khi Payment Gateway ném PaymentFailedException thì:

- Exception được ném ra.
- Transaction rollback.
- Đơn hàng không được lưu.

Cuối cùng sinh toàn bộ mã nguồn hoàn chỉnh.
```

---

# Minh chứng chạy thực tế

## AI Response

```text id="aj5g8b"
AI:

Đã refactor thành Production-ready Service.

Các cải tiến:

- Kiểm tra dữ liệu đầu vào.
- Kiểm tra tồn kho.
- Sử dụng @Transactional.
- Thêm Lombok.
- Thêm @Slf4j.
- Bắt PaymentFailedException.
- Trả về OrderPlacementResult.
- Viết JUnit + Mockito kiểm thử trường hợp thanh toán thất bại.

OrderPlacementService:

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class OrderPlacementService {

    ...

}

JUnit Test:

@ExtendWith(MockitoExtension.class)

class OrderPlacementServiceTest {

    ...

}
```

## Mã nguồn Java

```java id="o0gmjq"
@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementResult placeOrder(Order order) {

        if (order == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order is invalid.");
        }

        log.info("Start placing order.");

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new OutOfStockException("Product not found."));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Insufficient stock.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            log.error("Payment failed.", ex);
            throw new PaymentFailedException("Payment failed.");
        }

        orderRepository.save(order);

        log.info("Order completed successfully.");

        return new OrderPlacementResult(
                order.getId(),
                "SUCCESS",
                "Order placed successfully."
        );
    }
}
```

## JUnit Test

```java id="8d8qdz"
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    InventoryRepository inventoryRepository;

    @Mock
    PaymentGateway paymentGateway;

    @Mock
    OrderRepository orderRepository;

    @InjectMocks
    OrderPlacementService service;

    @Test
    void shouldThrowPaymentFailedException() {

        Order order = new Order();

        doThrow(new PaymentFailedException("Payment Error"))
                .when(paymentGateway)
                .charge(any(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order)
        );

        verify(orderRepository, never()).save(any());
    }
}
```
