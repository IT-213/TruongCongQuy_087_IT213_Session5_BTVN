Phương án lựa chọn: Phương án B

Phân tích phương án chọn:
Phương án B là tối ưu nhất vì mô tả rõ mục đích nghiệp vụ, dữ liệu đầu vào, định dạng tham số và kết quả đầu ra của từng Tool. Đây chính là những thông tin quan trọng để LLM thực hiện Function Calling chính xác.

Với getRoomAvailability, mô tả chỉ rõ:

checkInDate: ngày nhận phòng, định dạng yyyy-MM-dd.
checkOutDate: ngày trả phòng, định dạng yyyy-MM-dd.
roomType: loại phòng như Deluxe, Standard.
Kết quả trả về: trạng thái phòng và đơn giá mỗi đêm.

Nhờ vậy, khi người dùng yêu cầu “Kiểm tra phòng Deluxe từ ngày 20/08 đến 23/08”, LLM có đủ thông tin để lựa chọn đúng Tool và xây dựng đúng các tham số.

Với calculateTotalPrice, mô tả xác định rõ đây là Tool dùng để tính tổng chi phí, đồng thời yêu cầu roomType và numberOfDays. Điều kiện numberOfDays > 0 cũng giúp hạn chế việc LLM truyền giá trị không hợp lệ.
Quan trọng hơn, hai Tool có mục đích khác nhau rõ ràng:
getRoomAvailability → kiểm tra phòng còn trống và lấy đơn giá.
calculateTotalPrice → tính tổng tiền dựa trên loại phòng và số ngày.

Trong cơ chế Function Calling của Spring AI, metadata/description được cung cấp cho LLM để mô hình quyết định Tool nào cần gọi và cần truyền tham số gì. Vì vậy, description càng rõ về mục đích và tham số thì khả năng LLM chọn đúng Tool càng cao.

Phân tích các phương án loại trừ:

Phương án A – Không tối ưu

Mô tả quá ngắn như "Check phòng trống khách sạn" và "Tính toán giá tiền phòng" chỉ cho LLM biết ý nghĩa tổng quát của Tool nhưng không cung cấp đầy đủ thông tin về tham số.

Rủi ro:

LLM không biết getRoomAvailability cần checkInDate, checkOutDate, roomType.
Không biết định dạng ngày cần truyền.
Không biết calculateTotalPrice yêu cầu numberOfDays > 0.
Khi hai Tool đều liên quan đến “phòng” và “giá”, LLM có thể khó xác định chính xác Tool cần sử dụng trong những yêu cầu phức tạp.
Có thể xảy ra việc gọi Tool đúng nhưng truyền thiếu hoặc sai tham số.

Phương án C – Không tối ưu

Phương án C cung cấp nhiều thông tin nhưng lại tập trung vào chi tiết triển khai nội bộ thay vì nghiệp vụ mà LLM cần hiểu.

Ví dụ, các thông tin như BookingService, room_status, MySQL, JPA hay cách đếm bản ghi không giúp LLM quyết định Tool nào phù hợp với yêu cầu của người dùng. Thậm chí mô tả quá thiên về kỹ thuật có thể làm metadata dài và nhiễu.

Với calculateTotalPrice, mô tả "trả về kiểu double đại diện cho tích của đơn giá phòng nhân với số ngày" cũng thiên về implementation. Trong khi đó, thông tin quan trọng hơn đối với LLM là Tool dùng để tính tổng chi phí lưu trú và cần những tham số nào.

Kết luận: Phương án B phù hợp nhất vì cân bằng được giữa ngắn gọn, rõ mục đích nghiệp vụ và đầy đủ thông tin về tham số. Đây là cách mô tả giúp LLM phân biệt Tool, trích xuất tham số và thực hiện Function Calling trong Spring AI chính xác hơn.