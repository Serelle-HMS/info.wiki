# Mục tiêu và phạm vi

## 1. Tổng quan dự án

### 1.1 Bối cảnh

Dự án thuộc môn SE347 – Công nghệ web và ứng dụng, do nhóm 5 thành viên thực hiện. Hệ thống có tên **SERELLE**, màu chủ đạo của giao diện là xanh lá sáng.

Chức năng dành cho bệnh nhân tham khảo ứng dụng UMC Care của Bệnh viện Đại học Y Dược TP.HCM. Chức năng dành cho bác sĩ do nhóm đề xuất, vì UMC Care là ứng dụng dành cho người bệnh.

### 1.2 Mục tiêu

Xây dựng web app SERELLE để:

- **Bệnh nhân** đặt lịch khám, thanh toán, nhận phiếu khám và xem hồ sơ sức khỏe.
- **Bác sĩ** xem lịch làm việc, tiếp nhận lượt khám và ghi kết quả khám cho bệnh nhân.

## 2. Đối tượng sử dụng

| Vai trò | Cách có tài khoản |
|---|---|
| Bệnh nhân | Tự đăng ký tài khoản và khai hồ sơ |
| Bác sĩ | Tài khoản do nhóm tạo sẵn trong dữ liệu mẫu, bác sĩ không tự đăng ký |

Hệ thống không có vai trò quản trị hoặc lễ tân.

## 3. Phạm vi

Thực hiện toàn bộ **21 chức năng** trong [[Danh sách chức năng|Danh-sach-chuc-nang]]: 15 chức năng của bệnh nhân (P1, P2, P4 đến P13, P15, P17, P18) và 6 chức năng của bác sĩ (D1 đến D6).

Ba chức năng của UMC Care không thực hiện: P3 (hồ sơ người thân), P14 (hồ sơ tiêm chủng) và P16 (theo dõi sức khỏe tại nhà).

## 4. Ràng buộc, giả định và phụ thuộc

### 4.1 Ràng buộc

**Thời gian.** Hạn hoàn thành dự án là 13/12/2026. Sprint 1 từ 27/11 đến 03/12/2026, Sprint 2 từ 04/12 đến 10/12/2026. Ba ngày 11 đến 13/12 là thời gian đệm, không có ticket. Chi tiết ở [[Quy trình Scrum|Quy-trinh-Scrum]].

**Nhân lực.** 5 thành viên, chia việc theo thế mạnh của từng người. Chi tiết ở [[Thành viên và vai trò|Thanh-vien-va-vai-tro]].

**Công nghệ và quy trình.** TypeScript, React, Node.js, PostgreSQL. Làm theo Scrum, quản lý công việc trên Jira. Mã nguồn nằm ở repo `web` trong tổ chức Serelle-HMS. Kiểm thử tự động thực hiện sau, nhằm hạn chế sai sót khi nhiều người cùng viết mã. Chi tiết ở [[Kiến trúc và cấu trúc repo|Kien-truc-va-cau-truc-repo]].

**Thiết bị và giao diện.** Chỉ làm web, không làm ứng dụng di động riêng. Trọng tâm là máy tính. Giao diện dùng được trên điện thoại ở mức cơ bản.

### 4.2 Giả định

**Dữ liệu giả định.** Chuyên khoa, bác sĩ, khung giờ, giá khám và bài viết sức khỏe là dữ liệu nhập sẵn. Chuyên khoa và giá khám tham khảo UMC Care. Độ chính xác chuyên môn y tế không phải trọng tâm của dự án.

**Thanh toán mô phỏng.** Thanh toán không nối cổng thanh toán thật và luôn thành công.

**Cách trình diễn.** Chạy trên máy của nhóm, nếu còn thời gian thì đưa lên mạng. Khi trình diễn chỉ dùng 1 bệnh nhân, có sẵn lịch sử khám. Trên phiếu khám có nút gửi thử email nhắc ngay, để không phải chờ đến ngày thật.

### 4.3 Phụ thuộc

**Nền tảng dự án.** Nhóm trưởng khởi tạo nền tảng trong ngày 25/11/2026. Sprint 1 bắt đầu sau khi nền tảng hoàn tất.
