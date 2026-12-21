# Lời giao cho từng bước

Họ tên: Võ Nguyễn Quốc Đạt
Lớp: HCM_KS24_CNTT1

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong `todo.js` để hỗ trợ đặt hạn bằng cờ `--han <YYYY-MM-DD>` ở cuối lệnh và lưu trường `due` vào `todos.json`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, hiện chỉ có ba lệnh cũ `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục. Chưa có bước nào được làm trước đó.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm ngoài, chỉ dùng mô-đun có sẵn của Node. Không sửa `HOP_DONG.md`, `HOP_DONG_V2.md`, `kiem_tra.js`, `kiem_khung.js` hay `mau_du_lieu/todos_cu.json`. Chưa đổi hành vi lệnh `list` và chưa thêm lệnh `due` ở bước này. `--han <ngày>` luôn nằm ở cuối lệnh; nếu không có `--han` thì việc mới không được có khóa `due`. Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch; khi lỗi in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm tên nhiều từ không nháy kèm hạn: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #2: Gửi lịch demo (hạn 2026-12-21)`.
- Thêm việc không hạn: `node todo.js add B` in `Đã thêm #3: B` và trong `todos.json` việc này không có khóa `due`.
- Ngày sai hoặc thiếu: `node todo.js add A --han 20-12-2026`, `node todo.js add A --han 2026-02-30` và `node todo.js add A --han` đều in một dòng lỗi ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- Lệnh cũ giữ nguyên: `node todo.js done 1` vẫn in `Đã xong #1: Đặt phòng họp` và `node kiem_tra.js 1` in `10/10 tình huống đạt.`
```

## Bước 2

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
