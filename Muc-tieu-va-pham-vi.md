# Mục tiêu và phạm vi

## Mục tiêu

Xây dựng web app **SERELLE** giúp **bệnh nhân** đặt lịch khám, thanh toán, nhận phiếu khám và xem hồ sơ sức khỏe. Web app cũng giúp **bác sĩ** xem lịch làm việc, tiếp nhận lượt khám và ghi kết quả khám cho bệnh nhân.

Chức năng của bệnh nhân tham khảo UMC Care. Chức năng của bác sĩ do nhóm đề xuất, vì UMC Care là ứng dụng dành cho người bệnh.

## Vai trò người dùng

- **Bệnh nhân**
- **Bác sĩ**

Không có vai trò quản trị. Dữ liệu chuyên khoa, bác sĩ, khung giờ, giá khám và bài viết sức khỏe là **dữ liệu giả định**, được nhập sẵn vào hệ thống.

## Phạm vi

Làm **toàn bộ 21 chức năng** trong [[Danh sách chức năng|Danh-sach-chuc-nang]]. **Không làm P3** (hồ sơ người thân), **P14** (hồ sơ tiêm chủng) và **P16** (theo dõi sức khỏe tại nhà).

## Ngoài phạm vi

- P3: quản lý hồ sơ người thân, tra cứu hồ sơ người thân bằng OTP.
- P14: hồ sơ tiêm chủng.
- P16: theo dõi sức khỏe tại nhà.
- Chỉ số sinh tồn (huyết áp, đường huyết, cân nặng) trong hồ sơ sức khỏe.
- Kết quả xét nghiệm dạng PDF (chỉ nhận ảnh JPG).
- Giấy ra viện trong hồ sơ sức khỏe.
- Hỏi đáp sức khỏe.
- Xác minh email khi đăng ký và gửi email đặt lại mật khẩu thật.
- Nhập số thẻ BHYT, kiểm tra thẻ BHYT thật, và các trường hợp thẻ hết hạn hoặc không tồn tại.
- Giấy tờ tùy thân (CCCD, hộ chiếu) trong hồ sơ bệnh nhân.
- Vai trò quản trị hoặc lễ tân.
- Thanh toán thật qua cổng thanh toán.
- Ứng dụng di động riêng (chỉ làm web).
- Dữ liệu thật của bệnh viện.

## Các điều nhóm đã chốt

| Nội dung | Quyết định |
|---|---|
| Tên và màu | Tên web là SERELLE. Màu chủ đạo là xanh lá sáng |
| Đăng nhập | Bằng email |
| Đăng ký (P1) | Không xác minh email. Quên mật khẩu chỉ để demo: nhập email rồi đi thẳng tới trang đặt mật khẩu mới |
| Hồ sơ bệnh nhân (P2) | Mọi bệnh nhân tự khai hồ sơ, không có nhánh "người đã từng khám". Hồ sơ được lưu, bệnh nhân xem và sửa lại được. Có thêm tiền sử dị ứng. Không có nghề nghiệp, dân tộc, giấy tờ tùy thân và số thẻ BHYT |
| Tài khoản bác sĩ | Do nhóm tạo sẵn trong dữ liệu mẫu, bác sĩ không tự đăng ký |
| Thông báo lịch hẹn | Gửi qua email bệnh nhân đã đăng ký |
| Đặt khám theo ngày | Không ràng buộc giờ chốt đặt, không cần mốc 0h |
| Khung giờ khám | Mỗi ngày 4 khung, mỗi khung khoảng 2 tiếng (7:00 đến 9:00, 9:00 đến 11:00, 13:00 đến 15:00, 15:00 đến 17:00), từ thứ 2 đến thứ 6. Mỗi khung tối đa 15 bệnh nhân cho mỗi bác sĩ |
| Bảo hiểm y tế (P6) | Chỉ phân biệt có thẻ hoặc không có thẻ, không bắt buộc có thẻ. Không nhập số thẻ |
| Giá khám (P7) | Theo chuyên khoa, tham khảo bảng giá UMC Care. BHYT không làm thay đổi giá |
| Thanh toán (P8) | Mô phỏng bằng ví điện tử hoặc chuyển khoản QR. Luôn thành công, không có thất bại |
| Hủy phiếu | Không ràng buộc giờ chốt hủy |
| Hình ảnh trong hồ sơ sức khỏe | Dùng ảnh JPG thay cho ảnh PACS |
| Nhắc uống thuốc (P15) | Bệnh nhân chọn thuốc từ đơn thuốc bác sĩ đã kê. Email nhắc ghi luôn danh sách thuốc cần uống |
| Hóa đơn (P17) | Hệ thống tự tạo file PDF ghi đúng tên bệnh nhân và số tiền |
| Dữ liệu mẫu chuyên khoa | 6 chuyên khoa: Tiêu hóa, Nội tiết, Da liễu, Tai mũi họng, Mắt (150.000 đồng mỗi khoa) và Thần kinh nhi (300.000 đồng). Mỗi chuyên khoa 2 bác sĩ |
| Email gửi thật (P12, P15) | Nhóm chưa có tài khoản email để gửi, tính sau |
| Việc nền tảng | Nhóm trưởng khởi tạo nền tảng trong ngày 25/11/2026, không có ticket trên Jira |
| Lịch sprint | Hạn hoàn thành dự án là 13/12/2026. Sprint 1 từ 27/11 đến 03/12, Sprint 2 từ 04/12 đến 10/12. Ba ngày 11 đến 13/12 làm đệm, không có ticket |
| Chia việc chức năng | Theo chức năng, mỗi chức năng hai việc nhỏ (giao diện, máy chủ). Nhóm trưởng cũng nhận một phần chức năng. Chia theo thế mạnh từng người, đã gán đủ 5 người trên Jira. Chi tiết ở [[Quy trình Scrum|Quy-trinh-Scrum]] |
| Bộ công cụ kỹ thuật | Nhóm trưởng đã duyệt bộ công cụ ở trang [[Kiến trúc và cấu trúc repo|Kien-truc-va-cau-truc-repo]] |
| Bài viết sức khỏe (P18) | Do nhóm viết sẵn, thay cho phần hỏi đáp. Số lượng từ 10 bài trở lên, chủ đề tính sau |
| Lịch làm việc của bác sĩ | Chỉ hiển thị lịch làm việc và số bệnh nhân trong ngày |
| Dữ liệu | Dữ liệu giả định. Chuyên khoa và giá khám tham khảo UMC Care. Khi demo chỉ dùng 1 bệnh nhân, có sẵn lịch sử khám |
| Công cụ demo | Có một nút gửi thử email nhắc ngay, để demo không phải chờ 1 ngày. Nút đặt trên phiếu khám của bệnh nhân |
| Giao diện | Dùng được trên điện thoại ở mức cơ bản, trọng tâm là máy tính |
| Cách chạy demo | Chạy trên máy của nhóm. Nếu còn thời gian thì đưa lên mạng |
| Kiểm thử | Sẽ có kiểm thử tự động để hạn chế sai sót khi nhiều người cùng code. Làm sau |
| Mã nguồn | Repo `web` trong tổ chức Serelle-HMS |
| Mức độ chuyên môn y tế | Không phải trọng tâm, không cần chính xác chuyên môn |
| Quy trình | Scrum |
| Công nghệ | TypeScript, React, Node.js, PostgreSQL |
| Số ngày được đặt trước | Tối đa 30 ngày, như UMC Care |
| Thời điểm gửi email | Khi đặt khám thành công, khi hủy phiếu, và nhắc trước ngày khám 1 ngày. Có thêm email nhắc tái khám khi bác sĩ chỉ định tái khám |
| Phiếu chờ thanh toán | Giữ chỗ đến khi thanh toán hoặc hủy, không tự hết hạn |
| Số thứ tự phiếu khám | Cấp theo thứ tự đặt trong ngày của từng bác sĩ, người đặt đầu tiên là số 1 |

Những điểm nhóm chưa biết hoặc chưa quyết nằm ở [[Câu hỏi còn mở|Cau-hoi-con-mo]].
