# Phiếu ghi kết quả kiểm

Họ tên: ...
Lớp: ...
Ngày kiểm: ...
Trình duyệt và phiên bản: ...

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | .../... (tất cả đạt) |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Ô Họ tên (trình duyệt báo "Vui lòng điền vào trường này") |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Ô Mật khẩu (báo cần dùng ít nhất 8 ký tự, hiện đang dùng 7 ký tự) |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///C:/dat-mua`, trang báo không tìm thấy tệp; địa chỉ không chứa dữ liệu nào |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///C:/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=`; có, mật khẩu `maytrang26` hiện rõ trên địa chỉ. Đã đổi lại `post`. |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner, navigation, main, complementary, contentinfo |
| Ngăn Accessibility: tên của ô mật khẩu | "Mật khẩu" |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không phải cuộn ngang ở cả 390 px và 1280 px |

Một điều tôi phải sửa sau khi kiểm (nếu có): Số lượng ban đầu ghi `max="10"`, sửa thành `max="3"` cho đúng quy định từ 1 đến 3; thay các `div`/`br` bọc từng ô bằng `p`.
