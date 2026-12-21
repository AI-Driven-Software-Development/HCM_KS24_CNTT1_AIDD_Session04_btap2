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

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...
