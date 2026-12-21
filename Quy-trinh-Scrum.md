# Quy trình Scrum

Nhóm làm việc theo Scrum. Công việc được quản lý trên Jira, project **SE**.

## Lịch sprint

Hạn hoàn thành mã nguồn là **25/12/2026**, buổi báo cáo ngày **28/12/2026** (hạn trước đây là 21/12/2026, trước nữa là 13/12/2026). Sprint 1 được kéo dài đến 10/12 vì nền tảng chưa khởi tạo xong khi sprint bắt đầu.

| Giai đoạn | Bắt đầu | Kết thúc |
|---|---|---|
| Sprint 1 | 27/11/2026 | 10/12/2026 |
| Sprint 2 | 11/12/2026 | 17/12/2026 |
| Đệm (sửa lỗi, nạp dữ liệu mẫu, chạy thử toàn bộ) | 18/12/2026 | 21/12/2026 |
| Sprint 3 (cổng quản trị) | 22/12/2026 | 25/12/2026 |
| Chuẩn bị báo cáo | 26/12/2026 | 28/12/2026 |

### Nội dung từng sprint

| Sprint | Mục tiêu | Chức năng |
|---|---|---|
| Sprint 1 | Trang công khai, luồng đặt khám cơ bản của bệnh nhân, phần xem lịch và danh sách bệnh nhân của bác sĩ | P0, P1, P2, P4, P5, P6, P7, P8, P9, D1, D2, D3, D6a (13 chức năng) |
| Sprint 2 | Phần còn lại: lịch hẹn, hủy phiếu, thông báo, kết quả khám, nhắc thuốc, hóa đơn, bài viết, bác sĩ khám bệnh, đơn thuốc và kết quả cận lâm sàng | P10, P11, P12, P13, P15, P17, P18, D4, D5, D6, D5b, D5c (12 chức năng) |
| Sprint 3 | Cổng quản trị: vai trò quản trị viên, khóa tài khoản, nhật ký hoạt động, dữ liệu demo quy mô lớn và 7 màn quản trị. Hạn mọi việc của Sprint 3: Thứ Sáu 25/12/2026 | A1 đến A7 (7 chức năng), cùng phần nền tảng A0 |

Việc **khởi tạo nền tảng** (dựng dự án, cơ sở dữ liệu, khung giao diện, dữ liệu mẫu) và việc **tạo kiểm thử tự động** do nhóm trưởng thực hiện, nên không có ticket trên Jira và không tính là một sprint. Các việc chức năng bắt đầu sau khi nền tảng được đẩy lên nhánh `main`. Kiểm thử tự động thực hiện sau.

## Các sự kiện

| Sự kiện | Khi nào | Mục đích |
|---|---|---|
| Sprint Planning | Ngày đầu mỗi sprint (27/11 và 11/12) | Chọn công việc từ backlog cho sprint, chia task |
| Daily Scrum | Mỗi ngày, ngắn gọn | Mỗi người nói đã làm gì, sẽ làm gì, vướng gì |
| Sprint Review | Ngày cuối mỗi sprint (10/12 và 17/12) | Xem lại phần đã làm xong |
| Sprint Retrospective | Sau Sprint Review | Rút kinh nghiệm cho sprint sau |

Giờ và hình thức họp do nhóm tự sắp xếp, không quy định ở đây.

## Quản lý trên Jira

Công việc được chia theo chức năng, mỗi chức năng tách thành hai việc nhỏ là giao diện và máy chủ.

- **Epic** (7 việc lớn): Trang công khai (P0); Tài khoản và hồ sơ bệnh nhân (P1, P2); Đặt khám (P4 đến P7); Thanh toán và phiếu khám (P8 đến P11); Thông báo và kết quả khám (P12, P13, P15, P17, P18); Chức năng bác sĩ (D1 đến D6, D5b, D5c, D6a); Cổng quản trị (A1 đến A7, `SE-87`).
- **Story** (32 chức năng, cùng Story nền tảng `A0` của cổng quản trị): một chức năng trong [[Danh sách chức năng|Danh-sach-chuc-nang]]. Tiêu đề bắt đầu bằng mã chức năng, ví dụ `P4 – Chọn ngày khám`. Story nằm trong sprint của nó.
- **Subtask** (51 việc nhỏ ở Sprint 1 và 2, 17 việc nhỏ ở Sprint 3): mỗi Story có hai việc `Giao diện` (React) và `Máy chủ` (API Node.js và cơ sở dữ liệu PostgreSQL). Riêng P0 chỉ có việc `Giao diện` vì nội dung là dữ liệu tĩnh; P12 có thêm hai việc cho trang Thông báo trong ứng dụng. Subtask có người nhận. Chức năng xong khi các việc nhỏ của nó xong và chạy được từ đầu đến cuối.
- Mô tả của Story có 7 mục: mục tiêu, kiến thức cần biết, file liên quan, công việc cần làm, đầu ra, tiêu chí chấp nhận (Acceptance Criteria) và tài liệu tham chiếu. Nội dung chức năng lấy từ [[Danh sách chức năng|Danh-sach-chuc-nang]]. Mô tả của Subtask nói rõ phần việc.
- **Việc `Giao diện` làm đúng theo khung Figma** ghi trong ticket và theo [[Thiết kế giao diện|Thiet-ke-giao-dien]]: không tự thiết kế lại bố cục, màu hay câu chữ. Thấy Figma thiếu một trạng thái thì dựng bằng component có sẵn và báo nhóm trưởng.
- **API do nhóm trưởng chốt** ở [[Danh sách API|Danh-sach-API]]: đường dẫn, tham số, tên trường, giá trị cố định và mã lỗi. Việc `Giao diện` và việc `Máy chủ` cùng làm theo trang đó, không tự thống nhất riêng giữa hai người. Thấy thiếu hoặc vướng thì báo nhóm trưởng để bổ sung vào trang.

### Cách chia người

Cả 5 thành viên cùng nhận việc chức năng, chia theo thế mạnh đã ghi ở [[Thành viên và vai trò|Thanh-vien-va-vai-tro]]:

- Việc `Giao diện` giao cho Trần Đức Mạnh và Pham Nguyen. Việc `Máy chủ` giao cho Nguyễn Quốc Thịnh và Thanh Minh Dang Le.
- Võ Hữu Bảo Long làm cả hai loại việc (5 giao diện, 4 máy chủ), vì giao diện và máy chủ với nhóm trưởng mạnh như nhau. Nhóm trưởng nhận ít việc chức năng hơn vì còn làm nền tảng và kiểm thử tự động.
- Với mỗi chức năng, người làm giao diện và người làm máy chủ là hai người khác nhau.
- Số việc nhỏ gần bằng nhau: Mạnh 11, Thịnh 11, Pham Nguyen 10, Thanh Minh 10, Long 9.
- **Sprint 3:** toàn bộ 17 việc nhỏ của cổng quản trị (`SE-96` đến `SE-112`) giao cho Võ Hữu Bảo Long, gồm cả giao diện và máy chủ. Story và Epic của Sprint 3 có trường hạn là 25/12/2026; việc nhỏ ghi hạn ở đầu mô tả vì loại Subtask không có trường hạn.

Nền tảng và kiểm thử tự động là việc riêng của nhóm trưởng, không tính vào các con số trên.

## Định nghĩa "xong"

Một ticket được coi là xong khi:

1. Đáp ứng đủ tiêu chí chấp nhận ghi trong ticket.
2. Đã được ít nhất một thành viên khác xem xét (review). Điều này trùng với quy tắc pull request ở [[Quy ước Git|Quy-uoc-Git]].
3. Đã gộp vào nhánh chính và ứng dụng vẫn chạy được.
4. Đã được thử thủ công theo kịch bản sử dụng. Khi đã có kiểm thử tự động thì các kiểm thử đó cũng phải chạy qua.
5. Với việc `Giao diện`: màn hình khớp khung Figma (bố cục, chữ, màu, câu chữ) ở chiều rộng 1440 px và 1280 px.
