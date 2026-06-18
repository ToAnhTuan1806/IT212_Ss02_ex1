# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## Đáp án lựa chọn: Phương án C

## Phân tích lý do lựa chọn

Phương án C là phương án tối ưu nhất vì kết hợp đúng loại công cụ AI với từng loại nhiệm vụ, đồng thời giảm tối đa việc chuyển đổi ngữ cảnh (Context Switching) trong quá trình phát triển phần mềm.

Trong dự án hệ thống quản lý thư viện trường học, ba công việc có tính chất khác nhau nên không nên sử dụng một công cụ duy nhất cho tất cả.

### 1. Viết tài liệu hướng dẫn sử dụng API (API Guide)

Đối với việc viết tài liệu API, sử dụng Web Chat như ChatGPT hoặc Claude là phù hợp vì các công cụ này có khả năng xử lý ngôn ngữ tự nhiên tốt, giúp:

- Phân tích yêu cầu nghiệp vụ.
- Viết tài liệu Markdown rõ ràng.
- Trình bày cấu trúc API, request, response và ví dụ sử dụng.
- Dễ dàng chỉnh sửa nội dung theo yêu cầu.

Công việc này không yêu cầu AI phải hiểu toàn bộ mã nguồn trong IDE nên Web Chat là lựa chọn hiệu quả.

### 2. Tái cấu trúc lớp dữ liệu Book

Đây là nhiệm vụ phức tạp liên quan đến nhiều tệp tin:

- Book.java
- BookService.java
- BookController.java
- BookRepository.java

Nếu chỉ dùng công cụ đơn giản, AI chỉ nhìn thấy từng đoạn code riêng lẻ và có thể bỏ sót mối liên hệ giữa các lớp.

Sử dụng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) sẽ tối ưu hơn vì công cụ có khả năng:

- Đọc toàn bộ cấu trúc dự án.
- Hiểu quan hệ giữa các file.
- Theo dõi sự phụ thuộc giữa các lớp.
- Đề xuất hoặc tự động chỉnh sửa đồng bộ nhiều nơi.

Nhờ đó giảm nguy cơ lỗi do thay đổi một file nhưng quên cập nhật các file liên quan.

### 3. Sửa lỗi cú pháp nhỏ (Quick Fix)

Với lỗi nhỏ như:

- Thiếu dấu chấm phẩy (;).
- Sai kiểu dữ liệu ở một dòng code.

Sử dụng Inline Code Assistant ngay trong IDE là lựa chọn phù hợp nhất.

Lý do:

- Không cần gửi code sang nơi khác.
- AI nhìn thấy ngay dòng code hiện tại.
- Đưa ra gợi ý sửa nhanh.
- Không làm gián đoạn luồng lập trình.

Điều này giúp hạn chế Context Switching và tăng tốc độ xử lý lỗi nhỏ.

---

## Vì sao phương án C tối ưu về quản lý ngữ cảnh?

Context Window là khả năng AI ghi nhớ và xử lý lượng thông tin trong một lần làm việc.

Mỗi công cụ có khả năng quản lý ngữ cảnh khác nhau:

- Web Chat phù hợp với nội dung văn bản và yêu cầu độc lập.
- Agentic Assistant phù hợp với dự án lớn cần hiểu nhiều file.
- Inline Assistant phù hợp với thao tác nhỏ trong đoạn code hiện tại.

Phương án C phân chia công việc hợp lý nên:

- Không phải copy toàn bộ code sang Web Chat.
- Không làm mất thông tin liên kết giữa các file.
- Giảm thời gian chuyển đổi giữa IDE và trình duyệt.
- Tăng độ chính xác khi chỉnh sửa mã nguồn.

Nhờ đó lập trình viên duy trì được trạng thái làm việc trong IDE, tránh mất tập trung và tăng năng suất.

---

# Phân tích nhược điểm của các phương án còn lại

## Phương án A: Dùng Web Chat cho cả 3 tác vụ

Phương án này không tối ưu vì gây ra nhiều vấn đề về Context Switching.

Lập trình viên phải liên tục:

- Mở trình duyệt.
- Sao chép code từ IDE sang Web Chat.
- Chờ AI phân tích.
- Sao chép kết quả về IDE.

Nhược điểm:

- Mất thời gian chuyển đổi công cụ.
- Dễ bỏ sót file liên quan khi phải gửi thủ công.
- AI có thể không hiểu toàn bộ cấu trúc dự án.
- Khi refactor nhiều file dễ gây lỗi không đồng bộ.

Đặc biệt với lớp Book liên quan nhiều lớp khác, Web Chat không có khả năng tự quan sát toàn bộ repository nên hiệu quả thấp hơn.

---

## Phương án B: Dùng Inline Code Assistant cho cả 3 tác vụ

Phương án B tốt hơn phương án A vì giảm việc rời khỏi IDE, tuy nhiên vẫn chưa phải lựa chọn tốt nhất.

Hạn chế:

- Inline Assistant chủ yếu hỗ trợ đoạn code nhỏ.
- Không phù hợp để phân tích toàn bộ dự án.
- Khả năng xử lý nghiệp vụ và viết tài liệu dài kém hơn Web Chat.
- Khi refactor nhiều file có thể không hiểu đầy đủ sự phụ thuộc giữa các thành phần.

Ví dụ:
Khi thay đổi Book.java, công cụ có thể gợi ý sửa file hiện tại nhưng không đảm bảo cập nhật chính xác Service, Controller và Repository.

---

# Kết luận

Phương án C là lựa chọn tối ưu vì tận dụng đúng thế mạnh của từng loại AI:

- Web Chat: viết tài liệu, xử lý ngôn ngữ và nghiệp vụ.
- Agentic/Repository-wide Assistant: hiểu toàn bộ dự án và refactor nhiều file.
- Inline Assistant: sửa lỗi nhỏ nhanh chóng.

Cách phân bổ này giúp giảm Context Switching, tận dụng tối đa Context Window và nâng cao hiệu quả làm việc của lập trình viên.