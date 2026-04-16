# Phân Tích Dependency Injection cho NotificationService

## Giới Thiệu Vấn Đề
Hệ thống Cyber Center cần gửi thông báo (Notification) trừ tiền thành công đến khách hàng thông qua EmailSender và SmsSender. Để quản lý các phụ thuộc này, chúng ta sử dụng Dependency Injection (DI) với ba cách chính: Constructor Injection, Field Injection, và Setter Injection. Yêu cầu là phân tích và chọn cách tối ưu nhất, đặc biệt trong bối cảnh có thể xảy ra lỗi kết nối mạng đến dịch vụ SMS.

## Phân Tích Giải Pháp
Chúng ta sẽ so sánh hai giải pháp phổ biến: Constructor Injection và Field Injection. Setter Injection cũng được đề cập ngắn gọn để hoàn thiện.

### 1. Constructor Injection
Trong cách này, các phụ thuộc được truyền vào qua constructor của lớp.

```java
public class NotificationService {
    private final EmailSender emailSender;
    private final SmsSender smsSender;

    public NotificationService(EmailSender emailSender, SmsSender smsSender) {
        this.emailSender = emailSender;
        this.smsSender = smsSender;
    }

    public void sendNotification(String message) {
        emailSender.sendEmail(message);
        try {
            smsSender.sendSms(message);
        } catch (Exception e) {
            // Xử lý lỗi kết nối mạng, ví dụ: log lỗi và gửi email thay thế
            System.err.println("Lỗi gửi SMS: " + e.getMessage());
            emailSender.sendEmail("SMS thất bại, thông báo qua email: " + message);
        }
    }
}
```

### 2. Field Injection
Các phụ thuộc được tiêm trực tiếp vào field thông qua annotation như @Autowired.

```java
public class NotificationService {
    @Autowired
    private EmailSender emailSender;

    @Autowired
    private SmsSender smsSender;

    public void sendNotification(String message) {
        emailSender.sendEmail(message);
        try {
            smsSender.sendSms(message);
        } catch (Exception e) {
            // Xử lý lỗi tương tự
            System.err.println("Lỗi gửi SMS: " + e.getMessage());
            emailSender.sendEmail("SMS thất bại, thông báo qua email: " + message);
        }
    }
}
```

### 3. Setter Injection (Đề Cập Ngắn)
Sử dụng setter methods để tiêm phụ thuộc.

```java
public class NotificationService {
    private EmailSender emailSender;
    private SmsSender smsSender;

    public void setEmailSender(EmailSender emailSender) {
        this.emailSender = emailSender;
    }

    public void setSmsSender(SmsSender smsSender) {
        this.smsSender = smsSender;
    }

    // Phương thức sendNotification tương tự
}
```

## Bảng So Sánh

| Tiêu Chí              | Constructor Injection                          | Field Injection                                |
|-----------------------|------------------------------------------------|------------------------------------------------|
| **Immutability**     | Cao - Dependencies immutable sau khi tạo       | Thấp - Có thể thay đổi sau khi tạo            |
| **Testing**          | Dễ dàng - Inject mocks qua constructor         | Khó hơn - Cần reflection hoặc setters         |
| **Circular Dependencies** | Phát hiện sớm tại compile time              | Có thể gây ra runtime issues                  |
| **Readability**      | Rõ ràng - Dependencies rõ ràng trong constructor | Ít rõ ràng - Dependencies ẩn trong fields     |
| **Flexibility**      | Thấp - Phải cung cấp tất cả dependencies khi tạo | Cao - Có thể inject sau khi tạo object        |
| **Error Handling**   | Tốt - Object luôn ready, xử lý lỗi trong methods | Tương tự, nhưng object có thể null nếu quên inject |
| **Performance**      | Tương đương                                    | Tương đương                                    |

## Xử Lý Bẫy Dữ Liệu
Trong trường hợp kết nối mạng đến dịch vụ SMS bị đứt giữa chừng, cả hai cách đều cho phép xử lý lỗi trong phương thức `sendNotification`. Chúng ta có thể catch exception và fallback sang email. Constructor Injection đảm bảo rằng dependencies không null khi object được tạo, giảm nguy cơ NullPointerException.

## Lựa Chọn Giải Pháp
Dựa trên phân tích, **Constructor Injection** là giải pháp phù hợp nhất. Nó đảm bảo immutability, dễ testing, và phát hiện sớm lỗi dependencies, phù hợp với hệ thống yêu cầu độ tin cậy cao như Cyber Center. Field Injection có thể dẫn đến object không hoàn chỉnh nếu quên inject, đặc biệt trong môi trường phức tạp.
