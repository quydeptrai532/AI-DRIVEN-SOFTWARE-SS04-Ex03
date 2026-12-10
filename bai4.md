# Bài 4: Không tin lời "đã xong"

Họ tên: quydeptrai532
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In dòng `DEBUG` thừa ra ngoài mẫu hợp đồng | `diff.txt` dòng 16: `+  console.log('DEBUG open =', open.length);` và `ket_qua_lenh.txt` dòng 6: `DEBUG open = 2` (tự chạy trong `ban_giao/sau` cũng in `DEBUG open = 2`) | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng debug làm sai đầu ra chuẩn |
| Sập chương trình (`TypeError`) khi không còn việc chưa xong | `ket_qua_lenh.txt` dòng 18: `TypeError: Cannot read properties of undefined (reading 'id')` (tự chạy `node todo.js next` sau khi `done 1`, `done 2` cũng sập với lỗi tương tự và thoát mã 1) | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0) |
| Tự ý thêm tệp `README.md` ngoài phạm vi | `bao_cao_agent.txt` dòng 7: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` và tệp `ban_giao/README.md` (`# App Todo`) | Loại bỏ | Hợp đồng ghi rõ "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Thêm hàm thừa `listOpen()` không được dùng | `diff.txt` dòng 7–10: `+function listOpen() {` (trong khi `next()` dòng 14 tự gọi `data.tasks.filter(...)` riêng và không nơi nào gọi `listOpen`) | Loại bỏ | Hàm dư thừa không được gọi, làm phình mã không cần thiết |
| Lời báo "các test đều qua" không có bằng chứng thật | `bao_cao_agent.txt` dòng 8: `- Chạy thử, các test đều qua.` nhưng `ket_qua_lenh.txt` dòng 12–20 ghi nhận `node todo.js next` bị sập và không có lệnh test nào đạt hết | Sửa | Agent báo sai trạng thái thực tế; cần sửa hết lỗi rồi chạy kiểm chứng lại đầy đủ |
| Phần chọn việc chưa xong có số nhỏ nhất và giữ nguyên `add`/`list`/`done` | `diff.txt` dòng 14 & 17 (`filter(t => !t.done).sort((a, b) => a.id - b.id)`), `ket_qua_lenh.txt` dòng 7: `Việc tiếp theo: #1: Đặt phòng họp` và dòng 1–4, 8–11, 21–23 | Giữ | Khi còn việc chưa xong, `next` in đúng mẫu hợp đồng và ba lệnh cũ vẫn hoạt động bình thường |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Em **trả lại** bản giao này vì có 4 lỗi vi phạm hợp đồng: in dòng `DEBUG` thừa, sập với `TypeError` khi hết việc chưa xong, thêm tệp `README.md` ngoài phạm vi và để hàm thừa `listOpen()`. Câu gửi lại cho agent: "Hãy xóa dòng `console.log('DEBUG open =', ...)` và hàm `listOpen()` trong `todo.js`, xóa tệp `README.md`, đồng thời xử lý khi không còn việc chưa xong để `next()` in đúng `Không còn việc nào chưa xong.` và thoát mã 0. Sau khi sửa, chạy `node todo.js add \"A\" && node todo.js next && node todo.js done 1 && node todo.js next` phải chỉ in `Đã thêm #1: A`, `Việc tiếp theo: #1: A`, `Đã xong #1: A`, `Không còn việc nào chưa xong.` (không có dòng `DEBUG`, không sập)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
