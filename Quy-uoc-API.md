# Quy ước API

Trang này ghi quy tắc chung. Đường dẫn, tham số và tên trường của từng API do nhóm trưởng chốt ở [[Danh sách API|Danh-sach-API]].

## Nguyên tắc chung

- API theo kiểu REST, dữ liệu trao đổi dạng JSON.
- Mọi đường dẫn bắt đầu bằng `/api`.
- Tên tài nguyên dùng danh từ số nhiều, viết thường, nối bằng dấu gạch ngang. Ví dụ: `appointments`, `time-slots`, `medication-reminders`.
- Tên trường trong JSON viết theo kiểu camelCase.
- Ngày giờ theo chuẩn ISO 8601 (lưu UTC, hiển thị giờ Việt Nam). Riêng ngày khám, ngày sinh và ngày tái khám gửi dạng `YYYY-MM-DD`, hiểu theo giờ Việt Nam (xem [[Danh sách API|Danh-sach-API]]).
- Tiền là số nguyên, đơn vị đồng (VND).

## Phương thức HTTP

| Phương thức | Dùng khi |
|---|---|
| GET | Lấy dữ liệu |
| POST | Tạo mới hoặc thực hiện một hành động |
| PUT hoặc PATCH | Cập nhật |
| DELETE | Xóa |

## Mã trạng thái

| Mã | Ý nghĩa |
|---|---|
| 200 | Thành công |
| 201 | Tạo mới thành công |
| 400 | Dữ liệu gửi lên không hợp lệ |
| 401 | Chưa đăng nhập |
| 403 | Đã đăng nhập nhưng không có quyền |
| 404 | Không tìm thấy |
| 409 | Xung đột, ví dụ khung giờ đã đủ 15 người hoặc bệnh nhân đã có phiếu trùng ngày và khung giờ |
| 500 | Lỗi máy chủ |

## Lỗi

Mọi lỗi trả về cùng một dạng, gồm một mã lỗi ngắn và một thông điệp mô tả. Thông điệp dành cho người dùng viết bằng tiếng Việt.

## Xác thực và phân quyền

- Mọi API đều yêu cầu đã đăng nhập, trừ các API công khai ghi rõ trong [[Danh sách API|Danh-sach-API]] (đăng ký, đăng nhập, đặt lại mật khẩu, tỉnh/thành, chuyên khoa, bác sĩ, bài viết).
- Bệnh nhân chỉ xem và sửa dữ liệu của chính mình.
- Bác sĩ chỉ xem dữ liệu liên quan đến lịch hẹn của mình.
- Quản trị viên chỉ gọi API `/api/auth/` và `/api/admin/`; không đọc nội dung lâm sàng (kết quả, chẩn đoán, đơn thuốc, ảnh, dị ứng). Tài khoản bị khóa nhận 403 `ACCOUNT_LOCKED` ở mọi API cần đăng nhập. Chi tiết ở [[Danh sách API|Danh-sach-API]] mục 5.37, 5.38, 5.47.
- Ngoại lệ ở chức năng D6 và mục "Lần khám trước" ở D3, D5 (kèm ảnh kết quả của các lượt đó): bác sĩ xem được lịch sử khám của bệnh nhân của mình (theo [[Danh sách API|Danh-sach-API]] mục 5.34), kể cả các lượt khám với bác sĩ khác. Ngoại lệ chỉ áp dụng cho việc xem lịch sử. Nhập kết quả khám (D5) và cập nhật trạng thái lượt khám (D4) vẫn chỉ dành cho bác sĩ của lịch hẹn đó.
