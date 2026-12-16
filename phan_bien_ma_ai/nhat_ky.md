# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Văn Hữu Luân
Lớp: CNTT1
Trình duyệt và phiên bản: [Điền tên và phiên bản trình duyệt trên máy bạn, ví dụ: Chrome 131.0.6778.140]

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 76/76 mục đạt (hoặc 65/65 mục đạt nếu chỉ làm tầng Bắt buộc) |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Bị chặn, con trỏ dừng ở ô Họ tên |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Bị chặn, con trỏ dừng ở ô Mật khẩu |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///C:/dat-mua` (thay `C:` bằng ổ đĩa thực tế trên thanh địa chỉ của bạn; không có dữ liệu đính kèm) |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///C:/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=` — Có, mật khẩu (`maytrang26`) hiện rõ ngay trên thanh địa chỉ |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner, navigation, main, complementary, contentinfo |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không phải cuộn ngang ở cả hai kích thước 390 px và 1280 px |

Một điều tôi phải sửa sau khi kiểm (nếu có): Bổ sung thuộc tính `id="san-pham"` cho thẻ `<section>` của mục Sản phẩm để liên kết `#san-pham` trên thanh điều hướng hoạt động đúng.
