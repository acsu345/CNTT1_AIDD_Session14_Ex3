# Bài 3: Nhật ký tái hiện, sửa và chống quay lại

- Họ tên: Nguyễn Hoàng Phúc
- Lớp: CNTT1
- Phiên bản Node (`node --version`): v22.18.0

Mức AI: AI-0 (không hỏi agent ở cả bốn bước).

Mỗi bước một dòng. Cột "Lệnh" ghi lệnh đã chạy (trong dấu backtick); cột cuối chép kết quả đọc được (dòng tổng kết, số tiền, dòng lỗi).

| Bước | Việc đã làm | Lệnh | Kết quả đọc được |
|---|---|---|---|
| 1. Giả thuyết | Giả thuyết: ở `src/routes/report.js:14-15`, điều kiện `returned_at <= ?` so sánh chuỗi giờ `YYYY-MM-DD HH:MM:SS` với `to` dạng `YYYY-MM-DD`, nên mọi đơn trả trong ngày cuối (kể cả buổi sáng) đều bị loại. | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` và `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` | 14/12–15/12: `order_count: 2`, `total_amount: 156000` ("156.000đ", chỉ có đơn 6, 7; thiếu đơn 8, 9). 16/12–17/12: `order_count: 0`, `total_amount: 0` ("0đ", thiếu đơn 10 trả lúc `2026-12-17 08:00:00`). |
| 2. Tái hiện | Tạo `test/revenue-last-day.test.js` từ mẫu, điền đầu vào 14/12–15/12 với danh sách đơn đếm tay `[6, 7, 8, 9]` và tổng `382000`, kiểm tra đỏ đúng lý do rồi commit trước khi sửa. | `node ../check.mjs red test/revenue-last-day.test.js` và `git commit -m "Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối"` | `tests 1, pass 0, fail 1, skipped 0, todo 0`; `Dòng lỗi: AssertionError`; `Đỏ đúng lý do.` |
| 3. Sửa đúng gốc | Sửa 1 dòng ở `src/routes/report.js:15` từ `.all(from, to)` thành `.all(\`${from} 00:00:00\`, \`${to} 23:59:59\`)`; không sửa test hay tệp khác. | `npm test` và `git diff --stat` | `tests 10, pass 10, fail 0`; `src/routes/report.js` (`1 file changed, 1 insertion(+), 1 deletion(-)`); gọi lại API 14/12–15/12 ra `order_count: 4`, `total_amount: 382000` ("382.000đ"). |
| 4. Chống quay lại | Cất bản sửa để kiểm chứng test tái hiện tự bắt lỗi, lấy lại bản sửa để xác nhận test xanh rồi commit bản sửa. | `git stash push -- src/routes/report.js`, `node --test test/revenue-last-day.test.js`, `git stash pop`, `node --test test/revenue-last-day.test.js` | Sau stash (cất bản sửa): đỏ (`tests 1, pass 0, fail 1`, `AssertionError`, actual `[6, 7]` vs expected `[6, 7, 8, 9]`). Sau stash pop (lấy lại): xanh (`tests 1, pass 1, fail 0`). |

- Lời đoán "giờ quốc tế" của anh thợ đúng hay sai, lệnh nào cho thấy: Sai. Lệnh `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` trả về `order_count: 0`, `total_amount: 0` dù đơn 10 trả lúc buổi sáng `2026-12-17 08:00:00` (nếu do lệch múi giờ UTC+7 thì đơn 08:00 sáng không thể bị đẩy sang ngày hôm sau); nguyên nhân thật là so sánh chuỗi `returned_at <= to` thiếu phần giờ cuối ngày.
- Mã hai commit của em (`git log --oneline -2`): `9d693ae Sửa lỗi: tính trọn ngày cuối (23:59:59) khi lọc doanh thu` và `bc5c21b Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối`
