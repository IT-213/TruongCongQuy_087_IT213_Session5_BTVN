# BÀI 4: Tích hợp – Thiết kế ChatMemory bền vững (Persistent Memory) cho Booking Agent

## 1. Giải pháp thiết kế và phân tách phiên chat

### 1.1. Vấn đề của InMemoryChatMemory

`InMemoryChatMemory` lưu lịch sử hội thoại trực tiếp trong RAM của một JVM.

Khi hệ thống chạy một Pod:

```text
Client
  ↓
Load Balancer
  ↓
Pod A
  ↓
InMemoryChatMemory
  ↓
RAM của Pod A
```

Nếu request tiếp theo được chuyển sang Pod B:

```text
Client
  ↓
Load Balancer
  ↓
Pod B
  ↓
InMemoryChatMemory
  ↓
RAM của Pod B
```

Pod B không có dữ liệu lịch sử mà Pod A đang giữ.

Ngoài ra, khi Pod A restart:

```text
RAM
 ↓
Xóa
 ↓
Toàn bộ ChatMemory mất
```

Do đó không nên sử dụng `InMemoryChatMemory` làm nơi lưu trữ chính trong môi trường Production có nhiều instance.

---

### 1.2. Kiến trúc đề xuất

Sử dụng `JdbcChatMemory` để lưu lịch sử hội thoại vào MySQL dùng chung:

```text
                    ┌─────────────────┐
                    │     Client      │
                    └────────┬────────┘
                             │
                     conversationId
                             │
                             ▼
                    ┌─────────────────┐
                    │ Load Balancer   │
                    └────────┬────────┘
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
        ┌─────────┐     ┌─────────┐     ┌─────────┐
        │ Pod A   │     │ Pod B   │     │ Pod C   │
        │Spring AI│     │Spring AI│     │Spring AI│
        └────┬────┘     └────┬────┘     └────┬────┘
             │               │               │
             └───────────────┼───────────────┘
                             ▼
                    ┌─────────────────┐
                    │  JdbcChatMemory │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │      MySQL      │
                    │ Shared Database │
                    └─────────────────┘
```

Điểm quan trọng là **conversationId phải được giữ ổn định trong suốt một cuộc hội thoại**.

Ví dụ:

```text
conversationId =
550e8400-e29b-41d4-a716-446655440000
```

Request thứ nhất:

```text
conversationId = 550e8400-e29b-41d4-a716-446655440000
```

Request thứ hai:

```text
conversationId = 550e8400-e29b-41d4-a716-446655440000
```

Request thứ ba:

```text
conversationId = 550e8400-e29b-41d4-a716-446655440000
```

Dù các request được Load Balancer chuyển tới Pod A, B hoặc C thì tất cả đều truy xuất cùng một lịch sử trong MySQL.

---

## 2. Mã nguồn Java cấu hình và Controller

### 2.1. DatabaseChatMemoryConfig

```java
package com.example.booking.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.jdbc.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    /**
     * ChatMemory dùng chung cho toàn bộ các Pod.
     *
     * JdbcChatMemory lưu dữ liệu vào database thông qua JdbcTemplate.
     */
    @Bean
    public JdbcChatMemory jdbcChatMemory(
            JdbcTemplate jdbcTemplate) {

        return JdbcChatMemory.builder()
                .jdbcTemplate(jdbcTemplate)
                .build();
    }

    /**
     * Advisor chịu trách nhiệm lấy lịch sử hội thoại
     * từ ChatMemory và đưa vào context của LLM.
     */
    @Bean
    public MessageChatMemoryAdvisor messageChatMemoryAdvisor(
            JdbcChatMemory jdbcChatMemory) {

        return MessageChatMemoryAdvisor.builder(jdbcChatMemory)
                .build();
    }

    /**
     * ChatClient sử dụng Persistent ChatMemory.
     */
    @Bean
    public ChatClient chatClient(
            ChatClient.Builder builder,
            MessageChatMemoryAdvisor memoryAdvisor) {

        return builder
                .defaultSystem("""
                    Bạn là AI Booking Agent của R-Hotels.
                    Hãy hỗ trợ khách hàng kiểm tra phòng và đặt phòng.
                    Hãy sử dụng lịch sử hội thoại để hiểu ngữ cảnh
                    của khách hàng trong cùng một conversation.
                    """)
                .defaultAdvisors(memoryAdvisor)
                .build();
    }
}
```

> Lưu ý: Tên package/API builder của `JdbcChatMemory` có thể thay đổi theo phiên bản Spring AI đang sử dụng. Nếu project dùng một phiên bản Spring AI khác với ví dụ trên, cần đối chiếu API tương ứng của phiên bản đó.

---

### 2.2. REST Controller

```java
package com.example.booking.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    public BookingController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @GetMapping("/chat")
    public String chat(
            @RequestParam String message,
            @RequestParam(required = false) String conversationId) {

        // Nếu Client chưa có conversationId,
        // tạo Session ID mới.
        if (conversationId == null || conversationId.isBlank()) {
            conversationId = UUID.randomUUID().toString();
        }

        return chatClient
                .prompt()
                .user(message)
                .advisors(advisor -> advisor
                        .param(
                                "chat_memory_conversation_id",
                                conversationId
                        )
                )
                .call()
                .content();
    }
}
```

### 2.3. Cơ chế tạo Session ID

Ở request đầu tiên, Client có thể gửi:

```http
GET /api/booking/chat?message=Tôi muốn đặt phòng Deluxe
```

Không có `conversationId`, Controller tạo:

```java
UUID.randomUUID().toString()
```

Ví dụ:

```text
550e8400-e29b-41d4-a716-446655440000
```

Sau đó truyền ID vào:

```java
.param(
    "chat_memory_conversation_id",
    conversationId
)
```

Client nên nhận và lưu ID này để gửi lại ở các request tiếp theo.

Ví dụ:

```http
GET /api/booking/chat
    ?message=Tôi muốn đặt phòng Deluxe
    &conversationId=550e8400-e29b-41d4-a716-446655440000
```

Request tiếp theo:

```http
GET /api/booking/chat
    ?message=Ở 3 đêm
    &conversationId=550e8400-e29b-41d4-a716-446655440000
```

Spring AI sẽ sử dụng cùng `conversationId` để lấy lịch sử hội thoại tương ứng.

---

## 3. Thuyết minh kiến trúc đồng bộ dữ liệu

Luồng xử lý của một request có thể mô tả như sau:

```text
Client
   │
   │ message + conversationId
   ▼
BookingController
   │
   │ chat_memory_conversation_id
   ▼
ChatClient
   │
   ▼
MessageChatMemoryAdvisor
   │
   ├── Đọc lịch sử theo conversationId
   │
   ▼
JdbcChatMemory
   │
   ▼
MySQL
   │
   │ lịch sử hội thoại
   ▼
MessageChatMemoryAdvisor
   │
   │ history + message hiện tại
   ▼
LLM
   │
   ▼
Response
   │
   └── lưu message/response vào ChatMemory
```

### 3.1. Khi request đi vào Pod A

Pod A nhận:

```text
conversationId = ABC
```

Advisor truy vấn MySQL:

```text
conversationId = ABC
```

và lấy lịch sử:

```text
User: Tôi muốn đặt phòng Deluxe.
AI: Phòng Deluxe còn trống.
User: Tôi muốn ở 3 đêm.
```

LLM có đầy đủ context để hiểu `"3 đêm"` đang nói về phòng Deluxe.

---

### 3.2. Request tiếp theo đi vào Pod B

Load Balancer có thể chuyển request tiếp theo sang Pod B:

```text
Client
   ↓
Load Balancer
   ↓
Pod B
```

Nhưng Pod B vẫn nhận:

```text
conversationId = ABC
```

Pod B không cần có dữ liệu trong RAM của Pod A.

Nó chỉ cần truy vấn:

```text
MySQL
   ↓
conversationId = ABC
```

và lấy được chính xác lịch sử cũ.

Đây chính là ưu điểm quan trọng nhất của Persistent ChatMemory khi triển khai **scale-out**.

---

## 4. Vì sao giải pháp hoạt động khi Scale-out?

Với `InMemoryChatMemory`:

```text
Pod A → RAM A
Pod B → RAM B
Pod C → RAM C
```

Các vùng nhớ độc lập:

```text
RAM A ≠ RAM B ≠ RAM C
```

Do đó việc chuyển request giữa các Pod làm mất context.

Với `JdbcChatMemory`:

```text
Pod A ─┐
Pod B ─┼──→ MySQL
Pod C ─┘
```

Tất cả Pod đều sử dụng cùng một nguồn dữ liệu trung tâm.

Vì vậy:

```text
Pod A → conversationId ABC → MySQL
Pod B → conversationId ABC → MySQL
Pod C → conversationId ABC → MySQL
```

đều truy cập cùng một conversation.

### 4.1. Không cần Sticky Session

Không cần cấu hình Load Balancer bắt buộc:

```text
User A → luôn luôn Pod A
```

Thay vào đó có thể:

```text
Request 1 → Pod A
Request 2 → Pod C
Request 3 → Pod B
Request 4 → Pod A
```

miễn là tất cả request sử dụng cùng `conversationId`.

---

### 4.2. Không mất dữ liệu khi Pod restart

Nếu Pod A restart:

```text
Pod A
  ↓
Restart
  ↓
RAM bị xóa
```

thì lịch sử không mất vì lịch sử nằm ở:

```text
MySQL
```

Pod mới khởi động chỉ cần kết nối lại MySQL và tiếp tục sử dụng cùng `conversationId`.

---

## 5. Một số yêu cầu bảo mật cần bổ sung trong Production

`conversationId` giúp phân tách các cuộc hội thoại nhưng **không nên được xem là cơ chế xác thực người dùng**.

Ví dụ không nên chỉ dựa vào:

```text
conversationId = ABC
```

để cho phép người dùng đọc lịch sử.

Trong hệ thống Production nên kết hợp:

```text
User Authentication
        +
User ID
        +
conversationId
```

và kiểm tra:

```text
conversationId ABC
        ↓
thuộc User ID 123?
        ↓
Có → cho phép truy cập
Không → từ chối
```

Điều này ngăn một người dùng biết được `conversationId` của người khác rồi truy cập lịch sử hội thoại.

---

## Kết luận

Giải pháp thay thế `InMemoryChatMemory` bằng `JdbcChatMemory` giúp đưa lịch sử hội thoại từ **bộ nhớ riêng của từng JVM** sang **kho dữ liệu MySQL dùng chung**.

Cùng với `conversationId` được tạo bằng UUID và truyền qua `chat_memory_conversation_id`, mỗi cuộc hội thoại có một định danh riêng. Nhờ đó:

* Các Pod có thể dùng chung lịch sử.
* Load Balancer có thể phân phối request tự do.
* Không cần Sticky Session.
* Restart Pod không làm mất lịch sử.
* Có thể scale-out nhiều Kubernetes Pods.
* `MessageChatMemoryAdvisor` tự động đưa lịch sử phù hợp vào context của LLM.

Kiến trúc cuối cùng:

```text
                    CLIENT
                       │
             conversationId
                       │
                       ▼
                 LOAD BALANCER
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
        POD A        POD B        POD C
          │            │            │
          └────────────┼────────────┘
                       ▼
          MessageChatMemoryAdvisor
                       │
                       ▼
                JdbcChatMemory
                       │
                       ▼
                    MySQL
                       │
                       ▼
             Persistent Chat History
```

Đây là kiến trúc phù hợp hơn cho môi trường Production vì **trạng thái hội thoại được tách khỏi lifecycle của từng application instance**.
