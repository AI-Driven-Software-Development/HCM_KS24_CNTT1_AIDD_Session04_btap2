# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Võ Nguyễn Quốc Đạt
- Lớp: HCM_KS24_CNTT1
- Ngày làm: 21/12/2026

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | `10/10 tình huống đạt.`; hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ ` M todo.js` (`35 insertions(+), 3 deletions(-)`) |
| Chạy thật | `node todo.js add "Đặt phòng họp mới" --han 2026-12-20`; `node todo.js add "Việc lỗi" --han 2026-02-30`; `node todo.js add "Việc không hạn"` | Lần 1 in `Đã thêm #4: Đặt phòng họp mới (hạn 2026-12-20)`; lần 2 in `Ngày hạn không hợp lệ: "2026-02-30". Dùng dạng YYYY-MM-DD.` mã thoát `1`; lần 3 in `Đã thêm #5: Việc không hạn` |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không in khác biệt (`DiffExitCode: 0`) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `isValidDate` kiểm đúng định dạng `/^\d{4}-\d{2}-\d{2}$/` và đối chiếu `Date.UTC` | Giữ | Loại bỏ triệt để ngày sai định dạng và ngày không có thật như `2026-02-30` |
| Chỉ gán `task.due = due` khi `due !== null` | Giữ | Đúng `HOP_DONG_V2.md`, việc không có `--han` không bị thừa khóa `due` |
| Chỉ sửa `todo.js`, bản lưu `ban_luu_b1.txt` và `ban_sau_b1.txt` giống hệt | Giữ | Đúng phạm vi, không làm đổi hành vi lệnh cũ |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | `14/14 tình huống đạt.` |
| Diff | `git status --short`, `git diff --stat` | Chỉ ` M todo.js` (`2 insertions(+), 1 deletion(-)`) |
| Chạy thật | `node todo.js add "A" --han 2026-12-20`; `node todo.js add "B"`; `node todo.js done 4`; `node todo.js list` | In đúng `#1`–`#3` cũ không có hạn, `#4 [x] A (hạn 2026-12-20)`, `#5 [ ] B` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không in khác biệt (`DiffExitCode: 0`) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `const duePart = t.due ? \` (hạn ${t.due})\` : '';` | Giữ | Hiển thị đúng hạn cho việc có `due` (kể cả việc đã xong) và không in `(hạn undefined)` cho dữ liệu cũ |
| Chỉ sửa 2 dòng trong hàm `list` của `todo.js`; `ban_luu_b2.txt` và `ban_sau_b2.txt` giống hệt | Giữ | Không ảnh hưởng hành vi của dữ liệu cũ và các lệnh `add`, `done` |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning (đọc kỹ kế hoạch trước khi sửa), hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | `20/20 tình huống đạt.` |
| Diff | `git status --short`, `git diff --stat` | Chỉ ` M todo.js` (`33 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js due 2026-12-20`; `node todo.js due`; `node todo.js due 2026-13-40` | `due 2026-12-20` xếp `#1` (quá hạn), `#3` (quá hạn), `#2` (đúng hạn); `due` không ngày lấy hôm nay `2026-12-21` nên `#2` cũng thành quá hạn và `#4` không quá hạn; `due 2026-13-40` báo lỗi mã thoát `1` |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không in khác biệt (`DiffExitCode: 0`) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `todayLocal()` dùng `getFullYear()`, `getMonth() + 1`, `getDate()` theo giờ máy | Giữ | Không bị lệch ngày do múi giờ UTC như `toISOString().slice(0, 10)` |
| `due(args)` lọc trên bản sao mới (`.filter().sort()`), không gọi `save(data)` | Giữ | Đúng thứ tự hạn tăng rồi `id` tăng, đảm bảo chỉ đọc và không đổi `todos.json` |
| Chỉ sửa `todo.js`, bản lưu `ban_luu_b3.txt` và `ban_sau_b3.txt` giống hệt | Giữ | Không làm hỏng bất kỳ chức năng nào của Bước 1, Bước 2 và lệnh cũ |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
