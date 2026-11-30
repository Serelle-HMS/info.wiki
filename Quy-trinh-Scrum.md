# Quy trình Scrum

Nhóm làm việc theo Scrum. Công việc được quản lý trên Jira, project **SE**.

## Lịch sprint

Hai sprint, mỗi sprint 7 ngày. Hạn hoàn thành dự án là **13/12/2026**. Ba ngày 11 đến 13/12 không có ticket, dùng làm thời gian đệm.

| Giai đoạn | Bắt đầu | Kết thúc |
|---|---|---|
| Sprint 1 | 27/11/2026 | 03/12/2026 |
| Sprint 2 | 04/12/2026 | 10/12/2026 |
| Đệm (sửa lỗi, nạp dữ liệu mẫu, chạy thử toàn bộ) | 11/12/2026 | 13/12/2026 |

### Nội dung từng sprint

| Sprint | Mục tiêu | Chức năng |
|---|---|---|
| Sprint 1 | Luồng đặt khám cơ bản của bệnh nhân và phần xem lịch của bác sĩ | P1, P2, P4, P5, P6, P7, P8, P9, D1, D2, D3 (11 chức năng) |
| Sprint 2 | Phần còn lại: lịch sử, hủy phiếu, email, hồ sơ sức khỏe, nhắc thuốc, hóa đơn, bài viết, bác sĩ khám bệnh | P10, P11, P12, P13, P15, P17, P18, D4, D5, D6 (10 chức năng) |

Việc **khởi tạo nền tảng** (dựng dự án, cơ sở dữ liệu, khung giao diện, dữ liệu mẫu) và việc **tạo kiểm thử tự động** do nhóm trưởng thực hiện, nên không có ticket trên Jira và không tính là một sprint. Nền tảng dự kiến xong trong ngày 25/11/2026, trước khi Sprint 1 bắt đầu. Kiểm thử tự động thực hiện sau.

## Các sự kiện

| Sự kiện | Khi nào | Mục đích |
|---|---|---|
| Sprint Planning | Ngày đầu mỗi sprint (27/11 và 04/12) | Chọn công việc từ backlog cho sprint, chia task |
| Daily Scrum | Mỗi ngày, ngắn gọn | Mỗi người nói đã làm gì, sẽ làm gì, vướng gì |
| Sprint Review | Ngày cuối mỗi sprint (03/12 và 10/12) | Xem lại phần đã làm xong |
| Sprint Retrospective | Sau Sprint Review | Rút kinh nghiệm cho sprint sau |

Giờ và hình thức họp do nhóm tự sắp xếp, không quy định ở đây.

## Quản lý trên Jira

Công việc được chia theo chức năng, mỗi chức năng tách thành hai việc nhỏ là giao diện và máy chủ.

- **Epic** (5 việc lớn): Tài khoản và hồ sơ bệnh nhân (P1, P2); Đặt khám (P4 đến P7); Thanh toán và phiếu khám (P8 đến P11); Thông báo và hồ sơ sức khỏe (P12, P13, P15, P17, P18); Chức năng bác sĩ (D1 đến D6).
- **Story** (21 chức năng): một chức năng trong [[Danh sách chức năng|Danh-sach-chuc-nang]]. Tiêu đề bắt đầu bằng mã chức năng, ví dụ `P4 – Đặt khám theo ngày`. Story nằm trong sprint của nó.
- **Subtask** (42 việc nhỏ): mỗi Story có hai việc `Giao diện` (React) và `Máy chủ` (API Node.js và cơ sở dữ liệu PostgreSQL). Subtask có người nhận. Chức năng xong khi cả hai việc nhỏ xong và chạy được từ đầu đến cuối.
- Mô tả của Story có 7 mục: mục tiêu, kiến thức cần biết, file liên quan, công việc cần làm, đầu ra, tiêu chí chấp nhận (Acceptance Criteria) và tài liệu tham chiếu. Nội dung chức năng lấy từ [[Danh sách chức năng|Danh-sach-chuc-nang]]. Mô tả của Subtask nói rõ phần việc.

### Cách chia người

Cả 5 thành viên cùng nhận việc chức năng, chia theo thế mạnh đã ghi ở [[Thành viên và vai trò|Thanh-vien-va-vai-tro]]:

- Việc `Giao diện` giao cho Trần Đức Mạnh và Pham Nguyen. Việc `Máy chủ` giao cho Nguyễn Quốc Thịnh và Thanh Minh Dang Le.
- Võ Hữu Bảo Long làm cả hai loại việc (4 giao diện, 4 máy chủ), vì giao diện và máy chủ với nhóm trưởng mạnh như nhau.
- Với mỗi chức năng, người làm giao diện và người làm máy chủ là hai người khác nhau.
- Số việc nhỏ gần bằng nhau: Mạnh 9, Thịnh 9, Pham Nguyen 8, Thanh Minh 8, Long 8.

Nền tảng và kiểm thử tự động là việc riêng của nhóm trưởng, không tính vào các con số trên.

## Định nghĩa "xong"

Một ticket được coi là xong khi:

1. Đáp ứng đủ tiêu chí chấp nhận ghi trong ticket.
2. Đã được ít nhất một thành viên khác xem xét (review). Điều này trùng với quy tắc pull request ở [[Quy ước Git|Quy-uoc-Git]].
3. Đã gộp vào nhánh chính và ứng dụng vẫn chạy được.
4. Đã được thử thủ công theo kịch bản sử dụng. Khi đã có kiểm thử tự động thì các kiểm thử đó cũng phải chạy qua.
