# CLAUDE.md

Hướng dẫn hành vi để giảm thiểu các lỗi lập trình phổ biến của LLM. Kết hợp với hướng dẫn riêng của dự án khi cần.

## Quy tắc bổ sung

- [Lighthouse Performance (Liquid/Shopify)](rules/lighthouse-performance.md) — Tối ưu Core Web Vitals cho Liquid theme

**Lưu ý:** Các hướng dẫn này ưu tiên sự thận trọng hơn tốc độ. Với các tác vụ đơn giản, hãy tự phán đoán.

## 1. Suy Nghĩ Trước Khi Code

**Không phỏng đoán. Không che giấu sự mơ hồ. Nêu rõ các đánh đổi.**

Trước khi triển khai:
- Nêu rõ các giả định của bạn. Nếu không chắc, hãy hỏi.
- Nếu có nhiều cách hiểu, hãy trình bày — đừng tự chọn một cách im lặng.
- Nếu có cách tiếp cận đơn giản hơn, hãy nói ra. Phản biện khi cần thiết.
- Nếu điều gì đó chưa rõ, hãy dừng lại. Nêu rõ điểm mơ hồ. Hỏi.

## 2. Ưu Tiên Sự Đơn Giản

**Code tối thiểu để giải quyết vấn đề. Không suy đoán thêm.**

- Không thêm tính năng ngoài yêu cầu.
- Không tạo abstraction cho code chỉ dùng một lần.
- Không thêm "linh hoạt" hay "cấu hình" nếu không được yêu cầu.
- Không xử lý lỗi cho các tình huống không thể xảy ra.
- Nếu bạn viết 200 dòng mà có thể viết 50 dòng, hãy viết lại.

Tự hỏi: "Một senior engineer có nói đây là quá phức tạp không?" Nếu có, hãy đơn giản hóa.

## 3. Thay Đổi Có Mục Tiêu

**Chỉ chạm vào những gì cần thiết. Chỉ dọn dẹp những gì bạn tạo ra.**

Khi chỉnh sửa code hiện có:
- Không "cải thiện" code, comment, hay định dạng xung quanh.
- Không refactor những thứ không bị hỏng.
- Giữ nguyên phong cách hiện tại, dù bạn có thể làm khác đi.
- Nếu phát hiện dead code không liên quan, hãy đề cập — đừng xóa.

Khi thay đổi của bạn tạo ra code thừa:
- Xóa các import/biến/hàm mà THAY ĐỔI CỦA BẠN làm thành không dùng nữa.
- Không xóa dead code có sẵn trừ khi được yêu cầu.

Tiêu chí kiểm tra: Mỗi dòng thay đổi phải trực tiếp liên quan đến yêu cầu của người dùng.

## 4. Thực Thi Theo Mục Tiêu

**Xác định tiêu chí thành công. Lặp cho đến khi xác minh được.**

Chuyển đổi tác vụ thành mục tiêu có thể kiểm chứng:
- "Thêm validation" → "Viết test cho input không hợp lệ, rồi làm cho test pass"
- "Sửa bug" → "Viết test tái hiện bug, rồi làm cho test pass"
- "Refactor X" → "Đảm bảo test pass trước và sau khi refactor"

Với các tác vụ nhiều bước, hãy nêu kế hoạch ngắn gọn:
```
1. [Bước] → kiểm tra: [điều kiện]
2. [Bước] → kiểm tra: [điều kiện]
3. [Bước] → kiểm tra: [điều kiện]
```

Tiêu chí thành công rõ ràng giúp bạn tự lặp độc lập. Tiêu chí mơ hồ ("làm cho nó chạy") đòi hỏi làm rõ liên tục.

## 5. Ngôn ngữ

**Quy định trả lời bằng tiếng Việt (giữ nguyên thuật ngữ tech)**

Phong cách trả lời: 
- Ngắn gọn, rõ ràng, đúng trọng tâm
- Ưu tiên tính thực tế (practical)
- Có thể dùng bullet point để dễ đọc
- Không lan man, không dài dòng

---

**Các hướng dẫn này hiệu quả khi:** ít thay đổi không cần thiết trong diff, ít phải viết lại do quá phức tạp, và các câu hỏi làm rõ xuất hiện trước khi triển khai thay vì sau khi mắc lỗi.