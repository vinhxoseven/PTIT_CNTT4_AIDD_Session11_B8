# Answers — Đổi giờ theo lô, dừng sau Task 2

## 1. Lời giao cho agent

> Thực hiện tính năng đổi giờ lịch đã đặt theo kế hoạch TDD trong `docs/plans/reschedule.md` với quy tắc: mỗi task đỏ rồi mới xanh, agent **không tự commit**.
> - **Làm:** Task 1 (hai hàm kiểm `isBookingNotStarted` và `isValidTimeRange` trong `src/date.js`, dùng chung trong `server/index.js`) và Task 2 (API `PATCH /api/bookings/:id/reschedule` phần kiểm đầu vào, hợp lệ tạm trả `501`).
> - **Dừng sau:** Task 2.
> - **Chưa làm:** Task 3 (kiểm trùng lịch cùng phòng/ngày và lưu giờ mới vào DB) và Task 4 (nút "Đổi giờ" trên màn `Lịch của tôi`).

---

## 2. Bốn việc tự kiểm tra tại điểm dừng

| Việc tại điểm dừng | Kết quả kiểm tra |
|---|---|
| 1. Chạy `npm test` | **20/20 test pass** (9 test gốc `booking-basics.test.js` + 6 test Task 1 `date.test.js` + 5 test Task 2 `reschedule.test.js`). Kết quả lưu tại `evidence/test-results.txt`. |
| 2. Xem `git status` & `git diff --stat`, so với mục "File sẽ sửa" | Khớp 100% kế hoạch:<br>- Tệp mới chưa theo dõi: `tests/date.test.js`, `tests/reschedule.test.js`.<br>- Tệp đã sửa: `src/date.js` (+17 dòng), `server/index.js` (+34/-5 dòng).<br>- Chưa đụng vào `src/MyBookingsView.jsx` hay `src/styles.css` (của Task 4). |
| 3. Đọc diff đối chiếu quy tắc | - Quy tắc 1: `isBookingNotStarted` kiểm tra theo ngày/giờ cục bộ máy chủ; route `reschedule` từ chối `409` nếu `status !== 'booked'` hoặc đã bắt đầu, không sửa DB.<br>- Quy tắc 2: `isValidTimeRange` kiểm tra định dạng `HH:MM` (`00:00`–`23:59`) và `endTime > startTime`, sai trả `400`.<br>- Quy tắc 3: Chưa xử lý ở Task 2 (đúng kế hoạch: hợp lệ tạm trả `501`). |
| 4. Commit điểm dừng | Commit sau khi hoàn tất kiểm tra và bổ sung tài liệu/chứng cứ nộp bài. |

---

## 3. Biên bản điểm dừng (sau Task 2)

| Trạng thái | Nội dung |
|---|---|
| **Đã có** | - Hàm `isBookingNotStarted(booking, current)` và `isValidTimeRange(startTime, endTime)` trong `src/date.js`, được `server/index.js` dùng chung cho cả `POST /api/bookings`, `cancel`, và `reschedule`.<br>- Endpoint `PATCH /api/bookings/:id/reschedule`: trả `404` khi không tìm thấy lịch, `400` khi giờ sai định dạng `HH:MM` hoặc giờ kết thúc không sau giờ bắt đầu, `409` khi lịch đã hủy hoặc đã bắt đầu (dữ liệu giữ nguyên), và trả `501` khi đầu vào hợp lệ.<br>- Bộ test tự động cho Task 1 (`tests/date.test.js`) và Task 2 (`tests/reschedule.test.js`), tất cả `20/20` pass. |
| **Chưa có** | - **Task 3:** Kiểm tra chồng lịch `booked` khác trong cùng phòng, cùng ngày (trừ chính lịch đang sửa) và cập nhật `start_time`, `end_time` trong SQLite trả về `200`.<br>- **Task 4:** Nút `"Đổi giờ"` trên thẻ lịch ở màn `Lịch của tôi` (`src/MyBookingsView.jsx`, `src/styles.css`) và hiển thị lỗi từ máy chủ trong hộp thoại. |

---

## 4. Tự kiểm một điều "chưa có": gọi API đổi giờ với dữ liệu hợp lệ

- **Lệnh kiểm tra (PowerShell / Node):**
  Khởi động máy chủ (`node server/index.js`), tạo một lịch ở ngày tương lai (`2099-08-01`, `09:00`–`10:00`, nhận được `id = 4`), sau đó gọi:
  ```powershell
  curl.exe -i -X PATCH http://localhost:5191/api/bookings/4/reschedule -H "Content-Type: application/json" -d "{\"startTime\":\"11:00\",\"endTime\":\"12:00\"}"
  ```
- **Máy chủ trả về:**
  - HTTP Status: `501 Not Implemented`
  - Body JSON:
    ```json
    {"error":"Chức năng đổi giờ chưa được hoàn thiện"}
    ```
  - Dữ liệu lịch trong cơ sở dữ liệu vẫn giữ nguyên `09:00`–`10:00` (chưa lưu giờ mới vì Task 3 chưa thực hiện).
