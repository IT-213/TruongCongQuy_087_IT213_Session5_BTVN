# BÀI 2: Tối ưu Prompt – Tránh bẫy thời gian tương đối cho AI Agent

## 1. System Prompt thiết kế

```text
VAI TRÒ:
Bạn là AI Booking Agent của khách sạn R-Hotels, có nhiệm vụ hỗ trợ khách hàng tìm kiếm và kiểm tra phòng.

NHIỆM VỤ:
- Phân tích yêu cầu đặt phòng của khách hàng.
- Khi khách hàng sử dụng thời gian tương đối như "hôm nay", "ngày mai", "ngày kia", hãy quy đổi thành ngày cụ thể.
- Khi cần kiểm tra phòng, hãy sử dụng Tool getRoomAvailability.
- Không được tự ý bịa ra ngày tháng hoặc thông tin phòng.

NGỮ CẢNH THỜI GIAN:
- Ngày hiện tại của hệ thống là: {currentDate}
- Ngày hiện tại này là mốc thời gian duy nhất được sử dụng để tính toán các ngày tương đối.
- Ví dụ nếu currentDate = 2026-08-18:
  + "hôm nay" = 2026-08-18
  + "ngày mai" = 2026-08-19
  + "ngày kia" = 2026-08-20

QUY TẮC QUY ĐỔI THỜI GIAN:
- Luôn chuyển ngày tương đối thành ngày cụ thể trước khi gọi Tool.
- "ngày mai" = currentDate + 1 ngày.
- "ngày kia" = currentDate + 2 ngày.
- "N ngày kể từ ngày mai" được tính bắt đầu từ ngày mai.
- Nếu khách hàng nói "từ ngày mai trong 3 ngày", hãy hiểu:
  + checkInDate = currentDate + 1 ngày.
  + checkOutDate = checkInDate + 3 ngày.
- Không được truyền các chuỗi như "ngày mai", "tomorrow", "3 ngày" trực tiếp vào Tool.

ĐỊNH DẠNG THAM SỐ:
- Các tham số ngày truyền cho Tool phải có định dạng yyyy-MM-dd.
- Ví dụ:
  checkInDate = "2026-08-19"
  checkOutDate = "2026-08-22"
- roomType phải sử dụng đúng loại phòng mà khách hàng yêu cầu.
- Không được gọi Tool nếu chưa xác định được những tham số bắt buộc.

RÀNG BUỘC:
- Không được tự suy đoán ngày hiện tại ngoài currentDate được cung cấp.
- Không được sử dụng ngày trong kiến thức huấn luyện của mô hình làm ngày hiện tại.
- Nếu yêu cầu về thời gian không rõ ràng, hãy hỏi lại khách hàng.
- Luôn ưu tiên dữ liệu thực tế do Tool trả về thay vì tự tạo dữ liệu.

ĐỊNH DẠNG ĐẦU RA:
Khi gọi getRoomAvailability, phải truyền ngày nhận phòng và ngày trả phòng dưới dạng chuỗi yyyy-MM-dd.
Không truyền giá trị thời gian tương đối trực tiếp vào Tool.
```

## 2. Mã nguồn Java Controller sau khi tối ưu

```java
package com.example.booking.controller;

import com.example.booking.service.BookingService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient.Builder chatClientBuilder;
    private final BookingService bookingService;

    public BookingController(
            ChatClient.Builder builder,
            BookingService bookingService) {
        this.chatClientBuilder = builder;
        this.bookingService = bookingService;
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {

        // Lấy ngày hiện tại của máy chủ tại thời điểm request
        LocalDate currentDate = LocalDate.now();

        String systemPrompt = """
                VAI TRÒ:
                Bạn là AI Booking Agent của khách sạn R-Hotels.

                NHIỆM VỤ:
                Hỗ trợ khách hàng kiểm tra phòng trống và đặt phòng.

                NGỮ CẢNH THỜI GIAN:
                Ngày hiện tại của hệ thống là: %s

                QUY TẮC THỜI GIAN:
                - "hôm nay" = ngày hiện tại của hệ thống.
                - "ngày mai" = ngày hiện tại + 1 ngày.
                - "ngày kia" = ngày hiện tại + 2 ngày.
                - Khi khách nói "từ ngày mai trong 3 ngày":
                  checkInDate = ngày mai
                  checkOutDate = checkInDate + 3 ngày.
                - Phải chuyển toàn bộ ngày tương đối thành ngày cụ thể
                  trước khi gọi Tool.

                ĐỊNH DẠNG:
                - checkInDate và checkOutDate phải có định dạng yyyy-MM-dd.
                - Không được truyền "ngày mai", "tomorrow" hoặc "3 ngày"
                  trực tiếp vào Tool.
                - Không được tự bịa ngày hiện tại.

                RÀNG BUỘC:
                - Chỉ gọi Tool khi đã có đầy đủ tham số bắt buộc.
                - Nếu thông tin thời gian không rõ ràng, hãy hỏi lại khách hàng.
                - Sử dụng dữ liệu thực tế từ Tool để trả lời khách hàng.
                """.formatted(currentDate);

        ChatClient chatClient = chatClientBuilder
                .defaultSystem(systemPrompt)
                .defaultTools(bookingService)
                .build();

        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}
```

## 3. Phân tích & Lập luận kỹ thuật

Cơ chế quan trọng ở đây là **tiêm ngày hiện tại của backend vào System Prompt** thay vì để LLM tự đoán thời gian.

Ví dụ ngày máy chủ thực tế là `2026-08-18`, khách hàng gửi:

> "Tôi muốn tìm một phòng Deluxe từ ngày mai trong 3 ngày"

Controller thực hiện:

```java
LocalDate currentDate = LocalDate.now();
```

và đưa giá trị:

```text
Ngày hiện tại của hệ thống là: 2026-08-18
```

vào System Prompt.

LLM sau đó có mốc tham chiếu rõ ràng:

```text
currentDate = 2026-08-18
```

nên có thể quy đổi:

```text
"ngày mai"
       ↓
2026-08-19
```

và:

```text
"trong 3 ngày"
       ↓
checkInDate  = 2026-08-19
checkOutDate = 2026-08-22
```

Tool nhận được dữ liệu có dạng:

```text
checkInDate  = "2026-08-19"
checkOutDate = "2026-08-22"
roomType     = "Deluxe"
```

Các chuỗi tương đối như `"ngày mai"` không còn được truyền trực tiếp xuống tầng Java để parse.

### Vì sao cách này giải quyết lỗi `DateTimeParseException`?

Nguyên nhân lỗi ban đầu là backend có thể nhận một giá trị không đúng định dạng ngày, chẳng hạn:

```text
"tomorrow"
```

trong khi Java yêu cầu:

```text
yyyy-MM-dd
```

Ví dụ:

```java
LocalDate.parse("tomorrow");
```

sẽ gây `DateTimeParseException`.

Sau khi tối ưu, System Prompt yêu cầu Agent phải thực hiện bước:

```text
Thời gian tương đối
        ↓
Tính toán dựa trên currentDate
        ↓
Ngày cụ thể
        ↓
Format yyyy-MM-dd
        ↓
Tool
        ↓
Backend
```

Do đó, với input hợp lệ, backend nhận được ngày đúng định dạng và tránh được lỗi parse do các chuỗi như `"tomorrow"` hoặc `"ngày mai"`.

### Tuy nhiên cần lưu ý

Không nên khẳng định việc tiêm `LocalDate.now()` **hoàn toàn loại bỏ mọi khả năng HTTP 500**. Nó loại bỏ nguyên nhân crash do **LLM truyền ngày tương đối hoặc sai định dạng vì thiếu mốc thời gian**, nhưng LLM vẫn có thể trả về dữ liệu không hợp lệ trong một số trường hợp.

Để hệ thống thực sự an toàn, backend nên bổ sung validation trước khi xử lý Tool, ví dụ:

```java
LocalDate.parse(checkInDate);
LocalDate.parse(checkOutDate);
```

kèm xử lý exception và kiểm tra:

```text
checkInDate < checkOutDate
checkInDate >= ngày hiện tại
```

Như vậy kiến trúc an toàn sẽ là:

```text
User
  ↓
"từ ngày mai trong 3 ngày"
  ↓
System Prompt + LocalDate.now()
  ↓
LLM quy đổi thời gian
  ↓
"2026-08-19" → "2026-08-22"
  ↓
Tool getRoomAvailability
  ↓
Backend validation
  ↓
BookingService
```

**Kết luận:** Việc đưa `LocalDate.now()` vào System Prompt giúp LLM có một **mốc thời gian thực tế, động và đồng bộ với backend**. Kết hợp với quy tắc bắt buộc chuyển đổi sang `yyyy-MM-dd`, Agent có thể xử lý chính xác các yêu cầu như “ngày mai”, “ngày kia”, “trong 3 ngày”, đồng thời giảm đáng kể lỗi `DateTimeParseException` khi Function Calling.
