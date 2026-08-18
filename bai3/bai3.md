# BÀI 3: Đọc hiểu & Dò lỗi – Lập trình phòng thủ chống ảo tưởng tham số

## 1. Phân tích các lỗi logic và điểm yếu

Đoạn mã nguồn ban đầu có nhiều điểm yếu dưới góc nhìn **Defensive Programming**, đặc biệt khi dữ liệu đầu vào đến từ LLM thông qua cơ chế Tool Calling.

### 1.1. Sử dụng nhiều tham số String thô

Phương thức:

```java
getRoomAvailability(String checkIn, String checkOut, String roomType)
```

sử dụng ba tham số `String` độc lập. Cách thiết kế này khiến metadata sinh ra cho Tool kém chặt chẽ và LLM phải tự suy luận ý nghĩa của từng tham số.

Khi đóng gói thành:

```java
RoomCheckRequest
```

Spring AI có thể dựa trên cấu trúc object/record để cung cấp schema rõ ràng hơn cho LLM, giúp mô hình hiểu Tool cần những trường dữ liệu nào.

---

### 1.2. Không kiểm tra null trước khi xử lý

Code hiện tại thực hiện ngay:

```java
LocalDate start = LocalDate.parse(checkIn);
LocalDate end = LocalDate.parse(checkOut);
```

Nếu LLM truyền:

```text
checkOut = null
```

thì việc parse sẽ thất bại.

`roomType` cũng chưa được kiểm tra null/blank trước khi sử dụng.

Về nguyên tắc lập trình phòng thủ, **mọi dữ liệu đến từ bên ngoài đều phải được coi là không đáng tin cậy**. Trong trường hợp này, dữ liệu từ LLM cũng phải được validation trước khi đưa vào business logic.

---

### 1.3. Không kiểm tra định dạng ngày trước khi parse

`LocalDate.parse()` mặc định kỳ vọng định dạng ISO-8601:

```text
yyyy-MM-dd
```

Ví dụ:

```text
2026-07-15
```

Trong khi LLM có thể truyền:

```text
15-07-2026
```

hoặc:

```text
15/07/2026
```

Khi đó `LocalDate.parse()` có thể phát sinh `DateTimeParseException`.

Do đó cần kiểm tra định dạng bằng Regex trước:

```text
^\d{4}-\d{2}-\d{2}$
```

Sau đó mới thực hiện `LocalDate.parse()`.

---

### 1.4. Không xử lý trường hợp ngày không tồn tại

Regex chỉ kiểm tra **hình thức**, không đảm bảo ngày thực sự tồn tại.

Ví dụ:

```text
2026-02-31
```

vẫn phù hợp Regex nhưng không phải ngày hợp lệ.

Vì vậy cần thực hiện cả hai bước:

```text
Regex validation
        ↓
LocalDate.parse()
        ↓
Kiểm tra ngày hợp lệ
```

---

### 1.5. Kiểm tra nghiệp vụ chưa đầy đủ

Code hiện tại chỉ kiểm tra:

```java
if (start.isAfter(end))
```

Trong khi nghiệp vụ đặt phòng thường cần đảm bảo:

```text
checkIn < checkOut
```

Nếu:

```text
checkIn = 2026-07-20
checkOut = 2026-07-20
```

thì `isAfter()` trả về `false`, nghĩa là hệ thống vẫn cho phép khoảng thời gian có 0 đêm.

Do đó nên kiểm tra:

```java
if (!start.isBefore(end))
```

để đảm bảo ngày nhận phòng **phải trước** ngày trả phòng.

---

### 1.6. Ném Exception làm gián đoạn hội thoại

Code cũ:

```java
throw new IllegalArgumentException(
    "Ngày nhận phòng không thể sau ngày trả phòng."
);
```

Đây là thiết kế không phù hợp với Tool dành cho AI Agent.

Thay vì làm Tool thất bại bằng Exception, nên trả về một object có cấu trúc:

```text
isSuccess = false
message = "Ngày nhận phòng phải trước ngày trả phòng."
```

LLM có thể đọc kết quả Tool và tiếp tục hội thoại:

> "Ngày nhận phòng phải trước ngày trả phòng. Bạn vui lòng cung cấp lại ngày nhận phòng và ngày trả phòng."

Như vậy lỗi dữ liệu trở thành **business response** thay vì **application crash**.

---

## 2. Giải trình giải pháp Validation phòng thủ

Giải pháp được xây dựng theo nguyên tắc:

```text
LLM Input
   ↓
RoomCheckRequest
   ↓
Kiểm tra null
   ↓
Kiểm tra blank
   ↓
Kiểm tra Regex
   ↓
LocalDate.parse()
   ↓
Kiểm tra logic nghiệp vụ
   ↓
Business logic
   ↓
RoomCheckResponse
```

Mỗi tầng validation có một nhiệm vụ riêng:

### Bước 1: Kiểm tra null

Đảm bảo LLM không bỏ sót tham số:

```java
if (request == null)
```

và:

```java
request.checkInDate() == null
request.checkOutDate() == null
request.roomType() == null
```

---

### Bước 2: Kiểm tra chuỗi rỗng

Không chỉ kiểm tra `null`, mà còn kiểm tra:

```java
isBlank()
```

để xử lý các trường hợp:

```text
""
"   "
```

---

### Bước 3: Kiểm tra Regex

Ngày phải có dạng:

```text
yyyy-MM-dd
```

Regex:

```java
\\d{4}-\\d{2}-\\d{2}
```

Điều này giúp phát hiện sớm những dữ liệu như:

```text
15-07-2026
15/07/2026
2026/07/15
```

---

### Bước 4: Parse an toàn

Sau khi qua Regex mới thực hiện:

```java
LocalDate.parse(...)
```

và vẫn phải bắt `DateTimeParseException` vì Regex không thể xác nhận ngày thực sự tồn tại.

Ví dụ:

```text
2026-02-31
```

đúng format nhưng không phải ngày hợp lệ.

---

### Bước 5: Kiểm tra logic nghiệp vụ

Sử dụng:

```java
if (!start.isBefore(end))
```

để đảm bảo:

```text
checkInDate < checkOutDate
```

---

### Bước 6: Không ném Exception cho lỗi dữ liệu người dùng

Mọi lỗi validation đều được chuyển thành:

```java
new RoomCheckResponse(
    false,
    false,
    0.0,
    "Mô tả lỗi..."
)
```

Điều này giúp AI Agent nhận biết Tool đã thực hiện nhưng dữ liệu không hợp lệ.

LLM có thể sử dụng `message` để yêu cầu người dùng cung cấp lại thông tin.

---

## 3. Mã nguồn Java sau khi refactor

```java
package com.example.booking.service;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;

@Service
public class BookingService {

    private static final String DATE_REGEX = "^\\d{4}-\\d{2}-\\d{2}$";

    /**
     * Request DTO dùng cho Tool Calling.
     * Record giúp Spring AI mô tả schema tham số rõ ràng hơn cho LLM.
     */
    public record RoomCheckRequest(
            String checkInDate,
            String checkOutDate,
            String roomType
    ) {
    }

    /**
     * Response DTO trả kết quả có cấu trúc cho AI Agent.
     */
    public record RoomCheckResponse(
            boolean isSuccess,
            boolean isAvailable,
            double pricePerNight,
            String message
    ) {
    }

    @Tool(
        description = """
            Kiểm tra tình trạng phòng trống của khách sạn.
            Nhận vào ngày nhận phòng và ngày trả phòng theo định dạng yyyy-MM-dd
            cùng loại phòng.
            Không truyền ngày tương đối như 'hôm nay' hoặc 'ngày mai'.
            Nếu dữ liệu không hợp lệ, Tool trả về isSuccess=false và message
            mô tả nguyên nhân để AI yêu cầu người dùng cung cấp lại thông tin.
            """
    )
    public RoomCheckResponse getRoomAvailability(
            RoomCheckRequest request
    ) {

        // 1. Kiểm tra request null
        if (request == null) {
            return failure(
                    "Dữ liệu yêu cầu không được để trống."
            );
        }

        // 2. Kiểm tra checkInDate
        if (isBlank(request.checkInDate())) {
            return failure(
                    "Ngày nhận phòng không được để trống. "
                    + "Vui lòng cung cấp ngày nhận phòng theo định dạng yyyy-MM-dd."
            );
        }

        // 3. Kiểm tra checkOutDate
        if (isBlank(request.checkOutDate())) {
            return failure(
                    "Ngày trả phòng không được để trống. "
                    + "Vui lòng cung cấp ngày trả phòng theo định dạng yyyy-MM-dd."
            );
        }

        // 4. Kiểm tra roomType
        if (isBlank(request.roomType())) {
            return failure(
                    "Loại phòng không được để trống. "
                    + "Vui lòng cung cấp loại phòng, ví dụ Deluxe hoặc Standard."
            );
        }

        // 5. Kiểm tra format bằng Regex
        if (!request.checkInDate().matches(DATE_REGEX)) {
            return failure(
                    "Ngày nhận phòng không đúng định dạng. "
                    + "Định dạng bắt buộc là yyyy-MM-dd, ví dụ 2026-07-15."
            );
        }

        if (!request.checkOutDate().matches(DATE_REGEX)) {
            return failure(
                    "Ngày trả phòng không đúng định dạng. "
                    + "Định dạng bắt buộc là yyyy-MM-dd, ví dụ 2026-07-15."
            );
        }

        // 6. Parse ngày một cách an toàn
        LocalDate start;
        LocalDate end;

        try {
            start = LocalDate.parse(request.checkInDate());
            end = LocalDate.parse(request.checkOutDate());

        } catch (DateTimeParseException e) {
            return failure(
                    "Ngày không hợp lệ. "
                    + "Vui lòng kiểm tra lại ngày và sử dụng định dạng yyyy-MM-dd."
            );
        }

        // 7. Kiểm tra logic nghiệp vụ
        if (!start.isBefore(end)) {
            return failure(
                    "Ngày nhận phòng phải trước ngày trả phòng."
            );
        }

        // 8. Logic nghiệp vụ giả lập
        boolean isAvailable =
                "Deluxe".equalsIgnoreCase(request.roomType());

        double pricePerNight = isAvailable
                ? 100.0
                : 0.0;

        // 9. Trả kết quả thành công
        return new RoomCheckResponse(
                true,
                isAvailable,
                pricePerNight,
                isAvailable
                        ? "Phòng " + request.roomType()
                            + " còn trống."
                        : "Phòng " + request.roomType()
                            + " hiện đã hết."
        );
    }

    private boolean isBlank(String value) {
        return value == null || value.isBlank();
    }

    private RoomCheckResponse failure(String message) {
        return new RoomCheckResponse(
                false,
                false,
                0.0,
                message
        );
    }
}
```

## 4. Kết quả sau khi áp dụng lập trình phòng thủ

Ví dụ LLM truyền thiếu ngày trả phòng:

```json
{
  "checkInDate": "2026-07-15",
  "checkOutDate": null,
  "roomType": "Deluxe"
}
```

Tool không crash mà trả:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0.0,
  "message": "Ngày trả phòng không được để trống. Vui lòng cung cấp ngày trả phòng theo định dạng yyyy-MM-dd."
}
```

LLM có thể dựa vào `message` để tiếp tục hỏi:

> "Bạn chưa cung cấp ngày trả phòng. Vui lòng cho tôi biết ngày trả phòng theo định dạng yyyy-MM-dd."

Nếu LLM truyền:

```json
{
  "checkInDate": "15-07-2026",
  "checkOutDate": "2026-07-18",
  "roomType": "Deluxe"
}
```

Tool trả:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0.0,
  "message": "Ngày nhận phòng không đúng định dạng. Định dạng bắt buộc là yyyy-MM-dd, ví dụ 2026-07-15."
}
```

Nếu LLM truyền:

```json
{
  "checkInDate": "2026-07-20",
  "checkOutDate": "2026-07-18",
  "roomType": "Deluxe"
}
```

Tool trả:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0.0,
  "message": "Ngày nhận phòng phải trước ngày trả phòng."
}
```

Còn với dữ liệu hợp lệ:

```json
{
  "checkInDate": "2026-07-15",
  "checkOutDate": "2026-07-18",
  "roomType": "Deluxe"
}
```

Tool có thể trả:

```json
{
  "isSuccess": true,
  "isAvailable": true,
  "pricePerNight": 100.0,
  "message": "Phòng Deluxe còn trống."
}
```

**Kết luận:** Bản refactor chuyển Tool từ mô hình **“LLM truyền gì thì backend parse trực tiếp và có thể throw Exception”** sang mô hình **“LLM → Request có schema → Validation → Business Logic → Response có cấu trúc”**. Đây là cách tiếp cận phù hợp với Defensive Programming và giúp AI Agent có thể xử lý lỗi dữ liệu bằng hội thoại thay vì làm gián đoạn request HTTP.
