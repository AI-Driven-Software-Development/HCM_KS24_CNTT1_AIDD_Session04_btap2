# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Võ Nguyễn Quốc Đạt
Lớp: HCM_KS24_CNTT1

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng hạn của việc vào app Todo theo HOP_DONG_V2.md (thêm hạn khi add, hiển thị hạn khi list, và tra cứu việc đến hạn/quá hạn bằng lệnh due) để nhóm quản lý tiến độ công việc đúng hạn.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục (`{ nextId, tasks: [{ id, title, done }] }`). Có sẵn dữ liệu cũ `mau_du_lieu/todos_cu.json` (các việc chưa có trường `due`). Hợp đồng mới nằm trong `HOP_DONG_V2.md`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm ngoài, chỉ dùng mô-đun có sẵn của Node. Không sửa `HOP_DONG.md`, `HOP_DONG_V2.md`, `kiem_tra.js`, `kiem_khung.js` hay `mau_du_lieu/todos_cu.json`. Việc không có `--han` không được có trường `due`. Ngày luôn theo định dạng `YYYY-MM-DD`, phải là ngày có thật trên lịch và khi thiếu ngày ở `due` phải dùng giờ máy (local time, không dùng UTC). Lệnh `due` chỉ đọc, không ghi dữ liệu. Ba lệnh cũ `add`, `list`, `done` và dữ liệu cũ phải giữ nguyên hành vi.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm việc không có hạn: `node todo.js add B` in `Đã thêm #2: B` và đối tượng trong `todos.json` không có khóa `due`.
- Ngày sai hoặc thiếu ở `add`: `node todo.js add A --han 20-12-2026`, `node todo.js add A --han 2026-02-30`, và `node todo.js add A --han` đều in đúng một dòng lý do ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- Hiển thị hỗn hợp: sau khi thêm việc có hạn và không hạn, `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`; việc đã xong có hạn vẫn in `#1 [x] A (hạn 2026-12-20)`.
- Tương thích dữ liệu cũ: chép `mau_du_lieu/todos_cu.json` thành `todos.json` rồi chạy `node todo.js list` vẫn in đúng 3 dòng không có `(hạn undefined)`, mã thoát 0.
- Lệnh `due <ngày>` lọc, sắp xếp và đánh dấu quá hạn: `node todo.js due 2026-12-20` chỉ in việc chưa xong có `due <= 2026-12-20`, xếp theo hạn tăng rồi `id` tăng, và thêm `, quá hạn` cho việc có `due < 2026-12-20`.
- Lệnh `due` không có kết quả, mặc định hôm nay và chỉ đọc: `node todo.js due 2026-12-01` in `Không có việc đến hạn.` mã 0; `node todo.js due` dùng ngày hôm nay theo giờ máy; nội dung `todos.json` không đổi sau khi chạy.
- Lệnh `due` ngày sai và lệnh cũ: `node todo.js due 2026-13-40` và `node todo.js due abc` in đúng một dòng lý do, thoát mã 1; chạy `node kiem_tra.js` đạt `20/20 tình huống đạt.`
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng `add` hỗ trợ `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày hợp lệ có thật trên lịch và lưu trường `due` vào `todos.json` (không có `--han` thì không thêm `due`) | `node kiem_tra.js 1` đạt `10/10 tình huống đạt.`; `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` | Dữ liệu phải có trường `due` hợp lệ trước thì bước hiển thị và truy vấn mới có dữ liệu chuẩn để dùng; dừng ở đây app vẫn chạy bình thường |
| 2 | Cập nhật `list` in thêm `(hạn <ngày>)` cho việc có `due`, giữ nguyên việc không có hạn và dữ liệu cũ `todos_cu.json` | `node kiem_tra.js 2` đạt `14/14 tình huống đạt.`; so bản lưu `ban_luu_b2.txt` với `ban_sau_b2.txt` trên `todos_cu.json` không khác biệt | Tách phần hiển thị ra thành bước nhỏ, dễ đọc diff và chắc chắn không phá định dạng dữ liệu cũ trước khi thêm lệnh truy vấn mới |
| 3 | Thêm lệnh `due [<ngày>]` lọc việc chưa xong có hạn `<= <ngày>` (mặc định hôm nay theo giờ máy), sắp xếp theo hạn tăng rồi `id` tăng, đánh dấu `, quá hạn`, chỉ đọc dữ liệu | `node kiem_tra.js 3` đạt `20/20 tình huống đạt.`; `node todo.js due 2026-12-20` đúng thứ tự và nhãn quá hạn | Lệnh `due` dùng lại hàm kiểm tra ngày của Bước 1 và quy ước định dạng của Bước 2; đặt cuối để mỗi bước đều độc lập và gọn nhẹ |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp | Phạm vi gói gọn trong hàm `add` và hàm phụ `isValidDate`; khung bốn phần đã đủ chi tiết nên Fast đủ gọn và dễ kiểm diff |
| 2 | Fast | Hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp | Thay đổi rất nhỏ, chỉ cập nhật định dạng dòng in trong hàm `list`; rủi ro thấp nhưng vẫn duyệt diff để giữ nguyên dữ liệu cũ |
| 3 | Planning (kiểm tra kỹ kế hoạch trước khi sửa) | Hỏi trước khi chạy lệnh terminal và duyệt từng thay đổi tệp | Có nhiều nhánh logic (mặc định ngày hôm nay theo giờ máy, lọc chưa xong/có hạn, sắp xếp 2 khóa, đánh dấu `, quá hạn`, chỉ đọc dữ liệu) nên cần rà kế hoạch trước khi sửa mã |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày bằng `new Date('2026-02-30')` nên chấp nhận ngày không có thật | JavaScript tự cuộn `2026-02-30` sang tháng 3 thay vì trả `Invalid Date` | Chạy `node todo.js add A --han 2026-02-30` và `node kiem_tra.js 1`: phải in một dòng lỗi, thoát mã 1, giữ nguyên `todos.json` |
| Gán `due: null` cho việc không có `--han` | Hay viết chung `{ id, title, done: false, due }` cho mọi việc | Chạy `node todo.js add B` rồi kiểm `todos.json` và `node kiem_tra.js 1`: việc không hạn không được có khóa `due` |
| In `(hạn undefined)` khi đọc dữ liệu cũ `todos_cu.json` | Nối chuỗi `` `(hạn ${t.due})` `` mà không kiểm tra tồn tại của `t.due` | Chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js list` và so `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` |
| Dùng `new Date().toISOString().slice(0, 10)` lấy ngày hôm nay | Thói quen phổ biến nhưng trả ngày UTC, lệch 1 ngày so với giờ Việt Nam lúc sáng sớm | Đọc diff hàm `todayLocal()` khi duyệt mã và chạy `node kiem_tra.js 3` (kiểm `due` không truyền ngày) |
| Lệnh `due` sắp xếp sai thứ tự khi cùng hạn hoặc làm biến đổi `todos.json` | Quên tiêu chí phụ `id` tăng dần hoặc gọi `sort` / `save` trực tiếp lên dữ liệu gốc | Chạy `node kiem_tra.js 3` (so thứ tự `#1`, `#4`, `#2` và kiểm nội dung `todos.json` trước/sau khi gọi `due`) |
