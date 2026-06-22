# BÀI 4: Phân tích & Lựa chọn Prompt học kiến thức kỹ thuật nâng cao

## Đáp án

**Chọn phương án B.**

---

## Vì sao phương án B là lựa chọn tối ưu nhất?

Phương án B được thiết kế theo đúng các nguyên tắc học kiến thức kỹ thuật nâng cao:

### 1. Level-based Explanation (Giải thích đa cấp độ)

Prompt B yêu cầu giải thích theo 2 cấp độ:

#### Cấp độ người mới bắt đầu

Sử dụng ví dụ thực tế và phép ẩn dụ.

Ví dụ:

```text
Camera điện thoại có bộ lọc ảnh.

Ảnh gốc giống Business Logic.
Bộ lọc giống Aspect.

Bộ lọc có thể áp dụng lên nhiều ảnh mà không cần sửa từng ảnh.
```

Nhờ đó người học dễ hình dung bản chất của AOP.

#### Cấp độ Senior Developer

Giới thiệu các khái niệm:

- Aspect
- Join Point
- Pointcut
- Advice

và mối quan hệ giữa chúng.

Điều này giúp xây dựng hiểu biết từ cơ bản đến chuyên sâu.

---

### 2. Comparative Analysis (So sánh khái niệm)

Prompt B yêu cầu so sánh:

```text
AOP vs OOP
```

Đây là kỹ thuật học rất hiệu quả vì giúp trả lời:

```text
Tại sao cần AOP khi đã có OOP?
```

Người học hiểu được:

| OOP                     | AOP                              |
| ----------------------- | -------------------------------- |
| Tổ chức nghiệp vụ       | Xử lý chức năng cắt ngang        |
| Tập trung vào đối tượng | Tập trung vào hành vi chung      |
| Khó tái sử dụng logging | Logging dùng chung toàn hệ thống |

---

### 3. Practical Examples (Ví dụ thực tiễn)

Prompt B yêu cầu:

```text
Ví dụ @Aspect
@Before
@After
```

Điều này giúp chuyển từ:

```text
Biết khái niệm
```

sang

```text
Biết áp dụng vào dự án thật
```

Đúng với mục tiêu học công nghệ.

---

### Đánh giá theo 5 thành phần Prompt

| Thành phần | Có trong Prompt B                       |
| ---------- | --------------------------------------- |
| Vai trò    | System Architect                        |
| Mục tiêu   | Học hiểu Spring AOP                     |
| Ngữ cảnh   | Dự án Spring Boot                       |
| Ràng buộc  | Giải thích nhiều cấp độ, so sánh, ví dụ |
| Định dạng  | Chia thành 3 phần rõ ràng               |

---

## Vì sao không chọn phương án A?

### Prompt A

> "Giải thích Spring AOP là gì và viết cho tôi một ví dụ ghi log bằng Spring AOP."

### Nhược điểm

- Quá ngắn gọn.
- Không có lộ trình học.
- Không yêu cầu giải thích đa cấp độ.
- Không so sánh với OOP.
- Dễ khiến AI trả lời hời hợt.

### Rủi ro

Người học chỉ biết cách copy code nhưng chưa hiểu bản chất AOP.

---

## Vì sao không chọn phương án C?

### Prompt C

> "Hãy viết một class Aspect trong Spring Boot để ghi log khi chạy ứng dụng. Giải thích cách cấu hình trong file pom.xml."

### Nhược điểm

- Chỉ tập trung vào code.
- Không giải thích bản chất AOP.
- Không đề cập Aspect, Pointcut, Advice.
- Không có ví dụ trực quan.
- Không hỗ trợ quá trình học tập.

### Rủi ro

Có thể triển khai được nhưng không hiểu khi nào nên sử dụng AOP.

---

## Kết luận

**Phương án B là lựa chọn tốt nhất** vì:

- Giải thích từ dễ đến khó.
- So sánh với OOP để làm rõ bản chất.
- Có ví dụ thực tế.
- Có cấu trúc học tập rõ ràng.
- Giúp hiểu sâu thay vì chỉ sao chép mã nguồn.

---

## Ví dụ Aspect ghi log trong Spring Boot

```java
package com.example.aop;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Before("execution(* com.example.service.*.*(..))")
    public void beforeMethod(JoinPoint joinPoint) {

        log.info(
                "Bắt đầu thực thi: {}",
                joinPoint.getSignature().getName()
        );
    }

    @After("execution(* com.example.service.*.*(..))")
    public void afterMethod(JoinPoint joinPoint) {

        log.info(
                "Kết thúc thực thi: {}",
                joinPoint.getSignature().getName()
        );
    }
}
```

## Ví dụ Service

```java
package com.example.service;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    public void createUser() {

        System.out.println("Creating user...");
    }
}
```

## Kết quả log

```text
Bắt đầu thực thi: createUser
Creating user...
Kết thúc thực thi: createUser
```

Trong ví dụ trên:

- `@Aspect` xác định đây là Aspect.
- `@Before` là Advice chạy trước phương thức.
- `@After` là Advice chạy sau phương thức.
- `execution(...)` là Pointcut xác định phạm vi áp dụng.
- `JoinPoint` cung cấp thông tin về phương thức đang được thực thi.

Nhờ AOP, việc ghi log được áp dụng cho toàn bộ Service mà không cần viết log thủ công trong từng class.
