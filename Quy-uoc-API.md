# Quy ước API

Toàn bộ nội dung trang này là **đề xuất**, nhóm duyệt trước khi bắt đầu code.

## Nguyên tắc chung

- API theo kiểu REST, dữ liệu trao đổi dạng JSON.
- Mọi đường dẫn bắt đầu bằng `/api`.
- Tên tài nguyên dùng danh từ số nhiều, viết thường, nối bằng dấu gạch ngang. Ví dụ: `appointments`, `time-slots`, `medication-reminders`.
- Tên trường trong JSON viết theo kiểu camelCase.
- Ngày giờ theo chuẩn ISO 8601. Máy chủ lưu theo UTC, giao diện hiển thị theo giờ Việt Nam.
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
| 409 | Xung đột, ví dụ khung giờ đã đủ 15 người |
| 500 | Lỗi máy chủ |

## Lỗi

Mọi lỗi trả về cùng một dạng, gồm một mã lỗi ngắn và một thông điệp mô tả. Thông điệp dành cho người dùng viết bằng tiếng Việt.

## Xác thực và phân quyền

- Các API ngoài đăng ký và đăng nhập đều yêu cầu đã đăng nhập.
- Bệnh nhân chỉ xem và sửa dữ liệu của chính mình.
- Bác sĩ chỉ xem dữ liệu liên quan đến lịch hẹn của mình.

## Nhóm tài nguyên theo chức năng

| Nhóm | Chức năng liên quan |
|---|---|
| Tài khoản và đăng nhập | P1, D1 |
| Hồ sơ bệnh nhân | P2, P6 |
| Chuyên khoa, bác sĩ, khung giờ | P4, P5, P7, D2 |
| Lịch hẹn | P4, P5, P9, P10, P11, D3, D4 |
| Thanh toán và hóa đơn | P8, P10, P17 |
| Kết quả khám, đơn thuốc, tái khám | P13, D5, D6 |
| Lịch nhắc uống thuốc | P15 |
| Bài viết sức khỏe | P18 |

Danh sách đường dẫn chi tiết sẽ viết khi thiết kế API chính thức.
