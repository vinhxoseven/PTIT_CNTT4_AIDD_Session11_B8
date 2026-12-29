# AI Log — ex08/app (Đổi giờ theo lô, dừng sau Task 2)

> Lưu ý: Nếu gói tài nguyên có mẫu `templates/ai-log.md` với cấu trúc cột riêng, hãy đối chiếu và bổ sung thông tin bên dưới vào đúng mẫu đó trước khi nộp.

## 1. Thông tin chung
- **Bài tập:** `[Nâng cao] Đổi giờ theo lô, dừng sau task 2`
- **Thư mục dự án:** `ex08/app`
- **Kế hoạch tham chiếu:** `docs/plans/reschedule.md`
- **Phạm vi giao cho AI:** Chỉ làm Task 1 và Task 2 theo TDD (đỏ rồi xanh), dừng sau Task 2, agent không tự commit.

## 2. Nhật ký tương tác & kiểm chứng

| Bước | Yêu cầu / Prompt cho AI | Hành động AI đã thực hiện | Kết quả kiểm chứng |
|---|---|---|---|
| 1 | Khảo sát dự án và thực hiện Task 1 theo TDD (`tests/date.test.js` viết trước, rồi `src/date.js` và `server/index.js`) | Viết 6 test cho `isBookingNotStarted` và `isValidTimeRange` trong `tests/date.test.js` (chạy đỏ vì chưa export), sau đó cài đặt 2 hàm trong `src/date.js` và dùng chung ở `server/index.js`. | `node --test tests/date.test.js`: 6/6 pass. `npm test`: 15/15 pass. |
| 2 | Thực hiện Task 2 theo TDD (`tests/reschedule.test.js` viết trước, rồi `server/index.js`) và dừng sau Task 2 | Viết 5 test cho `PATCH /api/bookings/:id/reschedule` (404, 400, 409 hủy/đã qua, 501 hợp lệ) trong `tests/reschedule.test.js` (chạy đỏ 4/5 test), sau đó thêm route vào `server/index.js`. | `node --test tests/reschedule.test.js`: 5/5 pass. `npm test`: 20/20 pass. |
| 3 | Kiểm tra điểm dừng, xuất `evidence/test-results.txt`, thử API hợp lệ và lập `answers.md` | Chạy `npm test` lưu vào `evidence/test-results.txt`; gọi thử `PATCH /api/bookings/4/reschedule` với giờ hợp lệ nhận HTTP `501` (`{"error":"Chức năng đổi giờ chưa được hoàn thiện"}`); lập `answers.md` và `ai-log.md`. | Đã xác nhận `20/20` test pass và phản hồi `501` từ API. |

## 3. Ghi chú xử lý sự cố Git
- Xóa `.git` lồng bên trong `ex08/app` để tránh lỗi submodule (`-> app` màu xám, 404) khi đẩy lên repo GitHub `vinhxoseven/PTIT_CNTT4_AIDD_Session11_B8`.
