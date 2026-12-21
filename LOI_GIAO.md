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
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị thêm `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên hiển thị cho việc không có hạn và dữ liệu cũ.

Bối cảnh: Ở Bước 1 đã hoàn thành mở rộng lệnh `add` hỗ trợ `--han <YYYY-MM-DD>`, kiểm tra ngày hợp lệ bằng `isValidDate` và lưu trường `due` vào `todos.json` (việc không có `--han` không có khóa `due`). Dữ liệu cũ trong `mau_du_lieu/todos_cu.json` gồm 3 việc chưa có trường `due`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm ngoài, chỉ dùng mô-đun có sẵn của Node. Không sửa `HOP_DONG.md`, `HOP_DONG_V2.md`, `kiem_tra.js`, `kiem_khung.js` hay `mau_du_lieu/todos_cu.json`. Chưa thêm lệnh `due` ở bước này. Không làm đổi hành vi của `add` và `done`, và không làm mất trường `due` khi chạy `done`.

Tiêu chí hoàn thành:
- Hiển thị việc có hạn lẫn không hạn: sau `node todo.js add A --han 2026-12-20` và `node todo.js add B`, `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc đã xong vẫn hiện hạn: sau `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và giữ nguyên trường `due` trong `todos.json`.
- Dữ liệu cũ không sập: chép `mau_du_lieu/todos_cu.json` thành `todos.json`, `node todo.js list` in đúng 3 dòng cũ, không có `(hạn undefined)`.
- Lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"` vẫn chạy đúng như trước và `node kiem_tra.js 2` đạt `14/14 tình huống đạt.`
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để liệt kê các việc chưa xong có hạn đến hoặc quá `<ngày>` (mặc định là hôm nay theo giờ máy).

Bối cảnh: Bước 1 (`add ... --han <YYYY-MM-DD>`, hàm `isValidDate`, lưu trường `due`) và Bước 2 (`list` hiện `(hạn <ngày>)`, giữ nguyên dữ liệu cũ) đã hoàn thành trong `todo.js`. Hợp đồng chi tiết của lệnh `due` nằm trong `HOP_DONG_V2.md`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm ngoài, chỉ dùng mô-đun có sẵn của Node. Không sửa `HOP_DONG.md`, `HOP_DONG_V2.md`, `kiem_tra.js`, `kiem_khung.js` hay `mau_du_lieu/todos_cu.json`. Khi thiếu `<ngày>`, dùng ngày hôm nay theo giờ máy (local time, không dùng UTC). Lệnh `due` chỉ đọc, tuyệt đối không ghi đè hay đổi thứ tự trong `todos.json`. Giữ nguyên hành vi của `add`, `list`, `done`.

Tiêu chí hoàn thành:
- Lọc, sắp xếp và đánh dấu quá hạn: `node todo.js due 2026-12-20` chỉ in việc chưa xong có hạn `<= 2026-12-20`, xếp theo hạn tăng rồi `id` tăng; hạn `< 2026-12-20` thêm `, quá hạn` trước dấu `)`.
- Loại bỏ việc đã xong và không có hạn: `node todo.js due 2026-12-31` không in việc đã xong hoặc không có trường `due`.
- Không có việc đến hạn: `node todo.js due 2026-12-01` in `Không có việc đến hạn.` và thoát mã 0.
- Mặc định hôm nay: `node todo.js due` dùng ngày hôm nay theo giờ máy và chỉ in các việc chưa xong có hạn nhỏ hơn hoặc bằng hôm nay.
- Ngày không hợp lệ: `node todo.js due 2026-13-40` và `node todo.js due abc` đều in một dòng lý do ra stderr, thoát mã 1.
- Chỉ đọc và giữ nguyên lệnh cũ: sau khi chạy `node todo.js due 2026-12-31`, tệp `todos.json` giữ nguyên từng byte và `node kiem_tra.js 3` đạt `20/20 tình huống đạt.`
```
