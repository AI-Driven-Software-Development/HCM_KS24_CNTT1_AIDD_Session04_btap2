# Tổng kết

Họ tên: Võ Nguyễn Quốc Đạt
Lớp: HCM_KS24_CNTT1

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` ra stderr, thoát mã `1`, không tạo việc rác | Giữ: đúng ràng buộc tên việc không được rỗng trong `HOP_DONG.md` |
| Ngày `29/02` của năm nhuận và không nhuận | `node todo.js add "Năm nhuận" --han 2028-02-29` và `node todo.js add "Không nhuận" --han 2026-02-29` | Năm 2028: `Đã thêm #1: Năm nhuận (hạn 2028-02-29)` (mã `0`). Năm 2026: `Ngày hạn không hợp lệ: "2026-02-29". Dùng dạng YYYY-MM-DD.` (mã `1`) | Giữ: `isValidDate` kiểm tra bằng `Date.UTC` xử lý chính xác quy tắc năm nhuận |
| Ranh giới đúng ngày hôm nay trong `due` | `node todo.js add "Hôm qua" --han 2026-12-20`; `node todo.js add "Hôm nay" --han 2026-12-21`; `node todo.js due 2026-12-21` | `#2 [ ] Hôm qua (hạn 2026-12-20, quá hạn)` và `#3 [ ] Hôm nay (hạn 2026-12-21)` | Giữ: đúng `HOP_DONG_V2.md`, chỉ hạn `< ngày` mới gắn `, quá hạn`, hạn `=== ngày` không gắn |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày bằng `new Date('2026-02-30')` chấp nhận ngày không có thật | Không xảy ra | Đã ràng buộc rõ trong khung Bước 1 và kiểm bằng `Date.UTC`; `node kiem_tra.js 1` và thử phá `2026-02-29` đều đạt |
| Gán `due: null` cho việc không có `--han` | Không xảy ra | `node kiem_tra.js 1` mục "Lưu trường due trong todos.json; việc không hạn không có due" đạt |
| In `(hạn undefined)` khi đọc dữ liệu cũ `todos_cu.json` | Không xảy ra | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` có `DiffExitCode: 0` |
| Dùng `new Date().toISOString().slice(0, 10)` lấy ngày UTC thay vì giờ máy | Không xảy ra | Đọc diff hàm `todayLocal()` thấy dùng `getFullYear()`, `getMonth() + 1`, `getDate()`; `node kiem_tra.js 3` đạt |
| `due` sắp xếp sai khi cùng hạn hoặc ghi đè `todos.json` | Không xảy ra | `node kiem_tra.js 3` xác nhận thứ tự `#1`, `#3`, `#2` và `todos.json` không đổi sau khi chạy `due` |

Rủi ro không đoán trước: Khi viết `LOI_GIAO.md` ở Bước 1, công cụ `node kiem_khung.js LOI_GIAO.md 3 6 1` báo `HỎNG` ở gạch tiêu chí cuối vì gạch đó chỉ ghi lệnh `node kiem_tra.js 1` mà không chứa lệnh `node todo.js ...` trong dấu backtick; ngoài ra khi truyền `--han` ở giữa tên việc thì cần chặn rõ ràng thay vì để lọt vào tên việc.

## 4. Một lần "đã xong" nhưng chưa đúng

Ở lần kiểm tra khung Bước 1, tôi nghĩ 5 gạch tiêu chí đã đủ chặt nhưng khi chạy `node kiem_khung.js LOI_GIAO.md 3 6 1` thì công cụ báo `HỎNG` 1 mục: gạch cuối chỉ có `` `node kiem_tra.js 1` `` mà thiếu lệnh kiểm tra cụ thể dạng `` `node todo.js ...` ``. Nếu chỉ đọc bằng mắt thường mà không chạy công cụ kiểm chứng thì đã commit một khung chưa đạt hình thức. Sau đó tôi sửa lại gạch đó thành `` `node todo.js done 1` `` kèm kiểm tra `node kiem_tra.js 1`, chạy lại đạt toàn bộ mới commit.

## 5. Nếu làm lại

1. Luôn đảm bảo mọi gạch trong `Tiêu chí hoàn thành` có lệnh dạng `` `node todo.js ...` `` ngay từ khi soạn để qua `kiem_khung.js` ở lần chạy đầu tiên.
2. Thêm rõ vào khung tổng trường hợp cờ `--han` đặt sai vị trí (ở giữa tên việc) và trường hợp ngày năm nhuận (`2028-02-29` so với `2026-02-29`) để đỡ phải suy luận thêm ở bước thử phá.
3. Tạo hàm chạy lệnh kiểm bản lưu bằng UTF-8 ngay từ đầu thay vì chuyển hướng `>` mặc định trên PowerShell để tránh lỗi BOM/UTF-16 khi so `git diff --no-index`.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```text
55bb681 Bước 3: lệnh due
4e39f97 Yêu cầu bước 3
974def0 Bước 2: list hiện hạn
80287a9 Yêu cầu bước 2
b66c978 Bước 1: add có hạn
e39cfb6 Yêu cầu bước 1
e3bb8f2 Thiết kế: hạn của việc
1809bf2 Điểm xuất phát
(Commit kế tiếp: Tổng kết — commit chứa TONG_KET.md)

20/20 tình huống đạt.
```
