# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập | Từng dòng `<stt>. <mẫu in>` đang dùng | Luôn có sẵn 3 mẫu khởi đầu từ `make_templates()` |
| 2 | Mẫu in (`str`) | Thêm vào danh sách và in `Đã thêm mẫu <n>.` | Rỗng hoặc > 200 ký tự (sau `strip`): `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; sai ngoặc / thiếu nháy kép: `Lỗi: <thông báo lỗi đầu tiên của check_template>`, không thêm vào danh sách |
| 3 | Cách kiểm tra (`"1"` hoặc `"2"`) và mẫu in (`str`) | Chọn `1`: in `Hợp lệ`; chọn `2`: in `Hợp lệ` | Chọn `1` gặp mẫu lỗi: `Không hợp lệ`; chọn `2` gặp mẫu lỗi: in lỗi đầu tiên (`([)]` báo vị trí 3, `a)(` báo vị trí 2, `{[(` báo ngoặc mở cuối ở vị trí 3, ngoặc trong `"..."` bỏ qua, thiếu `"` báo vị trí nháy mở); mẫu rỗng / > 200 ký tự: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; chọn khác `1`, `2`: `Lựa chọn không hợp lệ.` |
| Menu | Chuỗi chọn `1`–`4` (`str`) | Chạy mục `1`–`3` rồi lặp lại; chọn `4` in `Đã lưu các mẫu in. Tạm biệt!` và dừng | Nhập khác `1`–`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `templates = make_templates()`, lặp `while True` in menu chính và đọc `choice`.
2. Chọn `1`: duyệt `templates` in lần lượt `<stt>. <mẫu>`.
3. Chọn `2`: nhập mẫu, gọi `add_template(templates, ...)` trong `try...except ValueError` (bên trong gọi `clean` rồi `check_template`); hợp lệ thì in `Đã thêm mẫu <len>.`, lỗi thì in `Lỗi: ...`.
4. Chọn `3`: in menu phụ `1. Chỉ báo đúng/sai  2. Chi tiết lỗi`, đọc cách kiểm tra; nếu khác `1`, `2` thì in `Lựa chọn không hợp lệ.` và quay lại menu chính, ngược lại nhập mẫu, `clean` mẫu rồi in kết quả theo chế độ `1` hoặc `2`.
5. Chọn `4`: in `Đã lưu các mẫu in. Tạm biệt!` và `break`; nhập khác `1`–`4` báo lựa chọn không hợp lệ.

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `'('` (6) | `('(', 6)` | Ngoặc mở, đẩy vào ngăn xếp |
| `Giảm (10%]` | `']'` (10) | *(rỗng sau khi pop)* | Lấy `('(', 6)`, `']'` khác `')'` -> dừng, trả `"Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6"` |
| `([)]` | `'('` (1) | `('(', 1)` | Ngoặc mở, đẩy vào ngăn xếp |
| `([)]` | `'['` (2) | `('(', 1) -> ('[', 2)` | Ngoặc mở, đẩy lên đỉnh ngăn xếp |
| `([)]` | `')'` (3) | `('(', 1)` *(sau khi pop đỉnh)* | Lấy `('[', 2)`, `')'` không khớp `'['` -> dừng ngay, trả `"Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2"` |

## 4. Big-O, bộ nhớ

Chỉ đếm số lượng ngoặc mở và ngoặc đóng là không đủ vì không kiểm tra được thứ tự đóng mở lồng nhau: các mẫu như `([)]` hay `)a(` có đủ số ngoặc mở bằng ngoặc đóng nhưng vẫn sai cú pháp, đồng thời cách đếm đơn thuần cũng không tách được ngoặc nằm trong cặp nháy kép `"..."` và không chỉ ra được vị trí lỗi đầu tiên.

- Các phương thức `push`, `pop`, `peek`, `is_empty`, `size` của `LinkedStack` đều thao tác trực tiếp ở `head` và `_size` nên có độ phức tạp `O(1)`.
- Với mẫu dài `n` ký tự, `check_template` duyệt chuỗi một lượt từ trái sang phải, mỗi ký tự xử lý `O(1)` nên thời gian chạy là `O(n)`.
- Bộ nhớ ngăn xếp là `O(n)`, tốn nhiều nhất khi toàn bộ mẫu đều là các dấu ngoặc mở liên tiếp nằm ngoài nháy kép (ví dụ `n` ký tự `"((([[{"`), khi đó cả `n` ngoặc mở cùng nằm trong ngăn xếp.
