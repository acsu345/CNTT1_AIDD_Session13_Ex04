# Trả lời yêu cầu bài tập — Ex04

## 1. Bảng phân loại 8 phát hiện

Đã lập đầy đủ tại [docs/reviews/review-report.md](docs/reviews/review-report.md) theo mẫu `templates/review-report.md`, kèm bằng chứng chạy kiểm thử trực tiếp tại [evidence/verify-8-findings.txt](evidence/verify-8-findings.txt).

Tóm tắt phân loại:
- **Đã xác nhận (3):** #1 (Cao), #6 (Trung bình), #7 (Thấp)
- **Sai (3):** #2 (Cao), #3 (Cao), #8 (Cao)
- **Đúng nhưng đã biết (1):** #5 (Trung bình — đã ghi trong `docs/reschedule-plan.md` là để đợt sau)
- **Tùy bối cảnh (1):** #4 (Cao — `AGENTS.md` mục 6 quy định ứng dụng không có đăng nhập)

## 2. Lỗi đã xác nhận đáng sửa nhất và lý do

- **Lỗi được chọn:** **#1 — `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu.**
- **Lý do:**
  1. Đây là **lỗi mức Cao duy nhất được xác nhận** trong danh sách 8 phát hiện. Khi gửi `title` dài 2 MB (`2,097,152` ký tự), server vẫn trả `201` và lưu toàn bộ vào SQLite — dễ bị lợi dụng làm cạn bộ nhớ RAM hoặc phình tệp CSDL (DoS).
  2. Hai lỗi đã xác nhận còn lại có độ ưu tiên thấp hơn nhiều:
     - **#6 (Trung bình — đặt lịch cho ngày đã qua):** 3 bài test sẵn có trong `tests/booking.api.test.js` đang dùng `POST /api/bookings` với ngày quá khứ để tạo dữ liệu thử nghiệm hủy/đổi giờ lịch quá khứ, nên cần tách sang đợt riêng để đổi cách seed dữ liệu test.
     - **#7 (Thấp — hủy lịch đã hủy vẫn trả 200):** hành vi mang tính idempotent (`cancelledIds: []`), không gây sai lệch dữ liệu.
  3. Giải pháp cho #1 rất gọn và an toàn: đặt giới hạn `MAX_BOOKING_BODY_BYTES = 16 * 1024` (16 KB) cho `POST /api/bookings`, trả `413` với thông báo tiếng Việt `"Dữ liệu gửi lên quá lớn"` khi vượt ngưỡng và không lưu vào CSDL.

## 3. Kiểm tra phạm vi thay đổi qua `git diff --stat`

Kết quả chạy `git diff --stat` ngay sau khi sửa lỗi #1 (xem chi tiết tại [evidence/after-fix-test-and-diff.txt](evidence/after-fix-test-and-diff.txt)):

```text
 server/index.js          | 19 +++++++++++++++++--
 tests/safety.api.test.js | 11 +++++++++++
 2 files changed, 28 insertions(+), 2 deletions(-)
```

- **Có file nào đổi ngoài phạm vi không?** **Không.** Chỉ có đúng 2 tệp trong phạm vi được chỉnh sửa:
  - `server/index.js`: thêm giới hạn 16 KB cho body của `POST /api/bookings` và trả HTTP `413`.
  - `tests/safety.api.test.js`: thêm test `rejects oversized POST /api/bookings payloads with 413 and saves nothing`.
- Toàn bộ 7 phát hiện còn lại đều được giữ nguyên; `npm test` chạy qua **28/28** test (0 lỗi).
