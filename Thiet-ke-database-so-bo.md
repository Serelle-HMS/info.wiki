# Thiết kế database sơ bộ

Toàn bộ nội dung trang này là **đề xuất**, suy ra từ [[Danh sách chức năng|Danh-sach-chuc-nang]]. Nhóm chốt lại trước khi code. Tên bảng và cột chi tiết sẽ đặt khi thiết kế chính thức.

Vì bỏ P3, mỗi tài khoản bệnh nhân có đúng một hồ sơ bệnh nhân.

## Các thực thể chính

| Thực thể | Nội dung chính | Phục vụ |
|---|---|---|
| Tài khoản | Email (duy nhất), mật khẩu đã mã hóa, vai trò (bệnh nhân hoặc bác sĩ) | P1, D1 |
| Hồ sơ bệnh nhân | Mã số người bệnh (tự sinh), họ tên, ngày sinh, giới tính, số điện thoại, địa chỉ, tiền sử dị ứng | P2, D3, D6 |
| Hồ sơ bác sĩ | Họ tên, chuyên khoa, phòng khám | D1 |
| Chuyên khoa | Tên, giá khám (đồng) | P5, P7 |
| Lịch làm việc và khung giờ | Bác sĩ, ngày, giờ bắt đầu, giờ kết thúc (khoảng 2 tiếng), sức chứa (15 bệnh nhân) | P4, P5, D2 |
| Lịch hẹn (phiếu khám) | Bệnh nhân, bác sĩ, chuyên khoa, khung giờ, giá khám lúc đặt, có thẻ BHYT hay không (chọn lúc đặt, không lưu số thẻ), trạng thái, số thứ tự, phòng khám | P4, P5, P6, P9, P10, P11, D3, D4 |
| Thanh toán | Lịch hẹn, số tiền, phương thức (ví điện tử hoặc chuyển khoản QR), trạng thái (đã thanh toán, đã hoàn tiền), mã giao dịch giả, thời điểm | P8, P10, P11 |
| Hóa đơn | Thanh toán, mã hóa đơn, tên bệnh nhân, số tiền, file do hệ thống tạo | P17 |
| Kết quả khám | Lịch hẹn, kết luận, ghi chú, đường dẫn ảnh JPG | P13, D5 |
| Đơn thuốc và các dòng thuốc | Kết quả khám, tên thuốc, liều dùng | P13, P15, D5 |
| Chỉ định tái khám | Lịch hẹn, ngày tái khám | P12, D6 |
| Lịch nhắc uống thuốc | Bệnh nhân, dòng thuốc trong đơn, giờ nhắc, lặp lại, bật hoặc tắt | P15 |
| Nhật ký email | Tài khoản, loại email, thời điểm, trạng thái gửi | P12, P15 |
| Bài viết sức khỏe | Tiêu đề, chủ đề, nội dung, ngày đăng | P18 |

## Quan hệ chính

- Một tài khoản có một hồ sơ (bệnh nhân hoặc bác sĩ).
- Một bác sĩ có nhiều khung giờ. Mỗi khung giờ nhận tối đa 15 lịch hẹn, số 15 đếm theo từng bác sĩ.
- Một bệnh nhân có nhiều lịch hẹn. Mỗi lịch hẹn có tối đa một thanh toán và một kết quả khám.
- Một kết quả khám có nhiều dòng thuốc và có thể kèm một chỉ định tái khám.
- Một lịch nhắc uống thuốc gắn với một dòng thuốc trong đơn thuốc bác sĩ đã kê.

## Trạng thái lịch hẹn (đề xuất)

Chờ thanh toán → Đã thanh toán → Đã đến → Đang khám → Hoàn tất. Lịch hẹn ở trạng thái "Chờ thanh toán" vẫn giữ chỗ trong khung giờ. Từ các trạng thái trước khi khám có thể sang Đã hủy, và hủy thì trả lại chỗ. Nếu bệnh nhân không đến thì chuyển sang Vắng.

## Dữ liệu mẫu (đề xuất)

Chuyên khoa và giá khám tham khảo UMC Care. Trang "Quy định sử dụng" của UMC Care có bảng giá khám như sau: Tư vấn tâm lý 500.000 đồng, Chuyên gia thần kinh 300.000 đồng, Thần kinh nhi 300.000 đồng, Tâm thần kinh 250.000 đồng, Tiêm ngừa 100.000 đồng, các chuyên khoa còn lại 150.000 đồng.

Danh sách đầy đủ chuyên khoa trong app UMC Care cần đăng nhập mới xem được, nên bảng dưới đây lấy từ nguồn công khai. Nhóm đã đồng ý danh sách này ngày 25/11/2026.

| Chuyên khoa mẫu | Giá khám |
|---|---|
| Tiêu hóa | 150.000 đồng |
| Nội tiết | 150.000 đồng |
| Da liễu | 150.000 đồng |
| Tai mũi họng | 150.000 đồng |
| Mắt | 150.000 đồng |
| Thần kinh nhi | 300.000 đồng |

- **Bác sĩ:** mỗi chuyên khoa 2 bác sĩ, tài khoản tạo sẵn.
- **Lịch làm việc:** 4 khung mỗi ngày, thứ 2 đến thứ 6, tạo sẵn cho 30 ngày tới (đề xuất, khớp với đặt trước tối đa 30 ngày).
- **Bệnh nhân demo:** chỉ 1 bệnh nhân, có sẵn lịch sử khám gồm kết quả khám, đơn thuốc và ảnh JPG.
- **Bài viết sức khỏe:** từ 10 bài trở lên, chủ đề tính sau.
