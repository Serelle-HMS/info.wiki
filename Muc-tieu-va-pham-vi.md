# Mục tiêu và phạm vi

## 1. Tổng quan dự án

### 1.1 Bối cảnh

Dự án thuộc môn SE347 – Công nghệ web và ứng dụng, do nhóm 5 thành viên thực hiện. Hệ thống có tên **SERELLE**. Giao diện dùng bộ màu **Giấy và mực**: xám trắng và đen, không có màu nhấn ngoài các màu trạng thái. Chi tiết ở [[Thiết kế giao diện|Thiet-ke-giao-dien]].

Chức năng dành cho bệnh nhân tham khảo ứng dụng UMC Care của Bệnh viện Đại học Y Dược TP.HCM. Chức năng dành cho bác sĩ do nhóm đề xuất, vì UMC Care là ứng dụng dành cho người bệnh.

### 1.2 Mục tiêu

Xây dựng web app SERELLE để:

- **Khách** xem trang chủ, hướng dẫn đặt lịch và bài viết sức khỏe mà không cần đăng nhập.
- **Bệnh nhân** đặt lịch khám, thanh toán, nhận phiếu khám, xem kết quả khám và đặt nhắc uống thuốc.
- **Bác sĩ** xem lịch làm việc, tiếp nhận lượt khám, ghi kết quả khám và tra cứu bệnh nhân của mình.

## 2. Đối tượng sử dụng

| Vai trò | Cách có tài khoản |
|---|---|
| Khách | Không cần tài khoản. Chỉ xem được trang chủ, hướng dẫn đặt lịch và bài viết sức khỏe |
| Bệnh nhân | Tự đăng ký tài khoản và khai hồ sơ |
| Bác sĩ | Tài khoản do nhóm tạo sẵn trong dữ liệu mẫu, bác sĩ không tự đăng ký |

Bệnh nhân và bác sĩ dùng chung một màn đăng nhập. Hệ thống không có vai trò quản trị hoặc lễ tân.

## 3. Phạm vi

Thực hiện toàn bộ **25 chức năng** trong [[Danh sách chức năng|Danh-sach-chuc-nang]]:

- 16 chức năng của bệnh nhân và khách: P0, P1, P2, P4 đến P13, P15, P17, P18.
- 9 chức năng của bác sĩ: D1 đến D6, D5b, D5c, D6a.

Ngày 02/12/2026 nhóm bổ sung P0 (trang công khai) và ba màn của bác sĩ là D5b, D5c, D6a, theo bản thiết kế Figma.

**Không thực hiện:**

- Ba chức năng của UMC Care: P3 (hồ sơ người thân), P14 (hồ sơ tiêm chủng) và P16 (theo dõi sức khỏe tại nhà).
- Hai đề xuất bổ sung ngày 02/12/2026: hỏi đáp sau khám với bác sĩ và chỉ số sức khỏe theo thời gian. Hai mục này đưa vào phần hướng phát triển khi báo cáo.

## 4. Ràng buộc, giả định và phụ thuộc

### 4.1 Ràng buộc

**Thời gian.** Hạn hoàn thành dự án là **21/12/2026** (trước đây là 13/12/2026).

| Giai đoạn | Thời gian |
|---|---|
| Sprint 1 | 27/11 đến 10/12/2026. Kéo dài từ 03/12 vì nền tảng chưa khởi tạo xong |
| Sprint 2 | 11/12 đến 17/12/2026 |
| Đệm | 18/12 đến 21/12/2026, không có ticket |

Chi tiết ở [[Quy trình Scrum|Quy-trinh-Scrum]].

**Nhân lực.** 5 thành viên, chia việc theo thế mạnh của từng người. Chi tiết ở [[Thành viên và vai trò|Thanh-vien-va-vai-tro]].

**Công nghệ và quy trình.** TypeScript, React, Node.js, PostgreSQL. Làm theo Scrum, quản lý công việc trên Jira. Mã nguồn nằm ở repo `web` trong tổ chức Serelle-HMS. Kiểm thử tự động thực hiện sau, nhằm hạn chế sai sót khi nhiều người cùng viết mã. Chi tiết ở [[Kiến trúc và cấu trúc repo|Kien-truc-va-cau-truc-repo]].

**Thiết bị và giao diện.** Chỉ làm web cho **máy tính**: thiết kế ở khung 1440 px và phải hiển thị đúng từ chiều rộng 1280 px trở lên. Không làm giao diện điện thoại và không làm ứng dụng di động riêng.

**Thiết kế.** File Figma (gồm 3 trang `Foundations & Components`, `Luồng bệnh nhân`, `Luồng bác sĩ`) là bản chuẩn về bố cục, màu, chữ và câu chữ. Khi wiki và Figma khác nhau, phần nghiệp vụ theo wiki, phần giao diện theo Figma.

### 4.2 Giả định

**Dữ liệu giả định.** Chuyên khoa, bác sĩ, khung giờ, giá khám và bài viết sức khỏe là dữ liệu nhập sẵn. Chuyên khoa và giá khám tham khảo UMC Care. Độ chính xác chuyên môn y tế không phải trọng tâm của dự án.

**Thanh toán mô phỏng.** Thanh toán không nối cổng thanh toán thật và luôn thành công.

**Ảnh minh họa.** Ảnh bác sĩ, sảnh chờ, phòng khám, tranh màu nước, ảnh bàn tay và chim bói cá trên Trang chủ trong thiết kế được tạo bằng AI cho bản demo, không phải người và nơi có thật. Nếu đưa vào dùng thật, phải thay bằng ảnh thật và được người trong ảnh đồng ý.

**Cách trình diễn.** Chạy trên máy trưởng nhóm, không đưa lên mạng. Dữ liệu mẫu có sẵn 10 bệnh nhân có lịch sử khám (xem [[Danh sách API|Danh-sach-API]]). Trên phiếu khám và trang Thông báo có nút gửi thử email nhắc ngay, để không phải chờ đến ngày thật.

### 4.3 Phụ thuộc

**Nền tảng dự án.** Nhóm trưởng khởi tạo nền tảng (dựng dự án, cơ sở dữ liệu, khung giao diện, dữ liệu mẫu). Kế hoạch ban đầu là xong ngày 25/11/2026 nhưng chưa xong, nên Sprint 1 được kéo dài đến 10/12/2026. Các việc chức năng bắt đầu sau khi nền tảng được đẩy lên nhánh `main`.
