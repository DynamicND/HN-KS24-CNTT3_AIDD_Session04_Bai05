# Yêu cầu cho lệnh `rename`

Họ tên: Nguyễn Duy Mạnh  
Lớp: HN-K24-CNTT3

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` để đổi tên một việc đã có.
Bối cảnh: `todo.js` có các lệnh `add`, `list`, `done` theo `HOP_DONG.md` và lưu dữ liệu trong `todos.json` nằm cạnh chương trình.
Ràng buộc: Chỉ sửa `todo.js`, dùng mô-đun có sẵn của Node, giữ định dạng và vị trí dữ liệu. Khi đổi tên chỉ cập nhật tên việc được chọn. Mỗi lỗi phải in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên nội dung tệp dữ liệu.
Tiêu chí hoàn thành:
- Từ dữ liệu trống, `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp` và `node todo.js list` in `#1 [x] Đặt phòng họp`.
- Với #1 đã xong, `node todo.js rename 1 "Đặt phòng họp lớn"` thoát mã 0, in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`. `node todo.js list` hiện `#1 [x] Đặt phòng họp lớn` và các việc khác giữ nguyên.
- Với #2 chưa xong và có tên Gửi lịch demo, `node todo.js rename 2 Gửi lịch demo cho khách` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` và `node todo.js list` hiện `#2 [ ] Gửi lịch demo cho khách`.
- `node todo.js rename abc X` báo `Số việc không hợp lệ: "abc".`, thoát mã 1 và giữ nguyên dữ liệu.
- Khi không có #99, `node todo.js rename 99 X` báo `Không có việc #99.`, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js rename 1` báo `Thiếu tên mới.`, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js rename 1 "   "` báo `Tên việc không được rỗng.`, thoát mã 1 và giữ nguyên dữ liệu.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
