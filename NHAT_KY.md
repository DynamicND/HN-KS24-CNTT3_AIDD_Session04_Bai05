# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Nguyễn Duy Mạnh
- Lớp: HN-K24-CNTT3
- Agent: Codex trong phiên PowerShell hiện tại, thay cho Antigravity như ở Bài 3. Phiên Codex quản lý quyền thực thi. Các thay đổi được duyệt bằng diff và kiểm chứng ở Chặng 6.
- Ngày làm: 10/12/2026
- `node kiem_moi_truong.js` đạt các mục Node và Git. Bài chạy trên Node 24.8.0, đáp ứng điều kiện Node từ 22 trở lên trong `CAI_DAT.md`.
- `node kiem_khung.js YEU_CAU.md 5 7` đạt đủ 12 mục. Khung có bảy tiêu chí và đã commit trước khi Codex đọc nguyên văn từ `git show HEAD:YEU_CAU.md` để triển khai.

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | Ban đầu 5/9, hỏng ca 2–5 vì chưa có `rename`. Sau triển khai đạt 9/9. |
| Diff | `git status --short`, `git diff --stat`, `git diff -- todo.js`, `git diff --check` | Trước khi điền nhật ký chỉ có `todo.js` đổi, thêm 18 dòng và bỏ 2 dòng. Diff cho thấy chỉ cập nhật `title` sau khi kiểm tra hợp lệ. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list > ../ban_sau.txt` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`. Bản sau hiện `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. |
| Ca lỗi | `node todo.js rename 2`, `Get-FileHash todos.json` | In `Thiếu tên mới.`, thoát mã 1. SHA-256 của dữ liệu trước và sau giống hệt. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Mã thoát 1 do có khác biệt. Diff chỉ thay dòng `#2 [ ] Gửi lịch demo` bằng `#2 [ ] Gửi lịch demo cho khách`. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Cách ghép các từ thành tên mới và chỉ cập nhật tên việc được chọn. | Giữ | Bộ kiểm tra xác nhận cách gọi không có dấu nháy và bảo toàn trạng thái. Hai bản lưu chỉ khác tên việc #2. |
| Báo lỗi trước khi lưu dữ liệu. | Giữ | Bốn ca lỗi đạt. Ca thiếu tên chạy thật giữ nguyên SHA-256 và thoát mã 1. |
| Phần đăng ký `rename` và dòng hướng dẫn cú pháp trong `todo.js`. | Giữ | Lệnh chạy được từ terminal, thông báo thành công đúng mẫu và diff thuộc phạm vi yêu cầu. |

## 3. Số liệu

- Một lượt yêu cầu cho Codex. Không cần gửi câu sửa bổ sung.
- Bộ kiểm tra sau lần triển khai đầu và sau khi duyệt đều đạt 9/9.
- Agent chỉ sửa `todo.js` trong chặng triển khai.
- Khung yêu cầu giữ nguyên sau commit `40031f5`.

## 4. Kết quả `git log --oneline`

```text
ce151c2 Thêm lệnh rename
40031f5 Yêu cầu: lệnh rename
54817e6 Điểm xuất phát
```
