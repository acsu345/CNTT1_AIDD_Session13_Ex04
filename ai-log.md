# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm và phân loại 8 phát hiện trong `docs/agent-review.md` theo 5 nhóm (`đã xác nhận`, `đúng nhưng đã biết`, `tùy bối cảnh`, `chưa kiểm`, `sai`), soạn kiểm thử trực tiếp trên server thật cho các mục cần xác minh và lập `docs/reviews/review-report.md` theo mẫu `templates/review-report.md`. | Soạn script kiểm thử chạy trực tiếp trên server thật với CSDL tạm (`server-helper.js`) để thử 7 tình huống API (#1, #2, #3, #4, #6, #7, #8), đối chiếu `AGENTS.md` (#4) và `docs/reschedule-plan.md` (#5), rồi lập `docs/reviews/review-report.md` và lưu kết quả vào `evidence/verify-8-findings.txt`. | Đọc trực tiếp đầu ra chạy lệnh trong `evidence/verify-8-findings.txt` và đối chiếu từng dòng mã trong `server/index.js`, `src/MyBookingsView.jsx`, `AGENTS.md`, `docs/reschedule-plan.md`, xác nhận đủ 8/8 mục đều có căn cứ rõ ràng. |
| 2 | Chỉ sửa duy nhất lỗi đã xác nhận đáng sửa nhất (#1: `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên), bổ sung test tự động trong `tests/safety.api.test.js`, giữ nguyên toàn bộ các mục khác. | Thêm giới hạn `MAX_BOOKING_BODY_BYTES = 16 * 1024` (16 KB) cho `POST /api/bookings` trong `server/index.js` (trả `413 {"error":"Dữ liệu gửi lên quá lớn"}`) và thêm test gửi payload 2 MB trong `tests/safety.api.test.js`. | Chạy `npm test` (28/28 test pass, bao gồm test mới) và chạy `git diff --stat` xác nhận chỉ có 2 tệp trong phạm vi (`server/index.js`, `tests/safety.api.test.js`) bị sửa. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ làm lệch ở hai lần giao việc trên; tuy nhiên ở bản review đầu vào (`docs/agent-review.md`) do agent trước tạo ra có tới **3/8 phát hiện sai hoàn toàn** (#2 `weeks=100`, #3 SQL injection ở `owner`, #8 `roomId` không tồn tại) và 2 phát hiện không nên tự ý sửa (#4 không có đăng nhập theo `AGENTS.md`, #5 nút đổi giờ đã hẹn đợt sau trong `docs/reschedule-plan.md`).
- Phát hiện bằng cách nào: Tự chạy kiểm thử trực tiếp trên server thật cho từng phát hiện và đối chiếu lại mã nguồn (`server/index.js`), tài liệu đặc tả (`AGENTS.md`), kế hoạch (`docs/reschedule-plan.md`), sau đó kiểm tra lại sau khi sửa bằng `npm test` (28/28 pass) và `git diff --stat` (chỉ 2 tệp thay đổi, +28/-2 dòng).
- Đã xử lý và kiểm lại ra sao: Phân loại rõ 8 phát hiện vào `docs/reviews/review-report.md`, từ chối sửa các mục sai/đã biết/tùy bối cảnh, chỉ giao sửa đúng lỗi #1 kèm test, và xác nhận lại bằng `npm test` cùng `git diff --stat` không có thay đổi ngoài phạm vi.
