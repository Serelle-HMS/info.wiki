# Câu hỏi còn mở

Các điểm nhóm chưa biết hoặc chưa quyết. Khi có câu trả lời, ghi lại ở cột cuối và cập nhật các trang liên quan. Dòng có "Đã chốt" là đã có câu trả lời, giữ lại để tra cứu.

| # | Câu hỏi | Ảnh hưởng | Câu trả lời |
|---|---|---|---|
| 1 | Mỗi thành viên phụ trách mảng nào? | Gán task trên Jira | Đã chốt: Trần Đức Mạnh và Pham Nguyen làm giao diện, Nguyễn Quốc Thịnh và Thanh Minh Dang Le làm máy chủ, Võ Hữu Bảo Long làm cả hai. Việc nhỏ trên Jira đã chia theo đó cho cả 5 người, chi tiết ở [[Thành viên và vai trò|Thanh-vien-va-vai-tro]] |
| 2 | Mã nguồn nằm ở repo nào? | Cấu trúc repo, quy ước Git | Đã chốt: repo `web` trong tổ chức Serelle-HMS, nhóm tạo ngày 25/11/2026. Chưa có mã nguồn |
| 3 | P18: "hỏi đáp sức khỏe" là gì? | Phạm vi P18 | Đã chốt: bỏ phần hỏi đáp, thay bằng bài viết sức khỏe do nhóm viết sẵn |
| 4 | P14: ai nhập dữ liệu tiêm chủng? | Phạm vi P14 | Đã chốt: bỏ P14, không còn dữ liệu tiêm chủng |
| 5 | P13: có làm giấy ra viện không? | Phạm vi P13 | Đã chốt: bỏ giấy ra viện |
| 6 | P1: có xác minh email khi đăng ký không? Có quên mật khẩu không? | Phạm vi P1 | Đã chốt: không xác minh email. Có quên mật khẩu nhưng chỉ để demo, nhập email rồi đi thẳng tới trang đặt mật khẩu mới |
| 7 | P2: hồ sơ bệnh nhân gồm những trường nào? | Thiết kế database | Đã chốt: bỏ nghề nghiệp và dân tộc, thêm tiền sử dị ứng. Đã chốt thêm: bỏ giấy tờ tùy thân, bỏ số thẻ BHYT khỏi hồ sơ |
| 8 | Mỗi khung giờ nhận tối đa bao nhiêu bệnh nhân? | Thiết kế database, P5 | Đã chốt: khung giờ khoảng 2 tiếng, tối đa 15 bệnh nhân cho mỗi bác sĩ |
| 9 | Các lựa chọn kỹ thuật (khung máy chủ, truy vấn database, xác thực, giao diện, email, tác vụ nền, lưu ảnh, hóa đơn, kiểm thử) do ai chọn? | Bắt đầu code | Đã chốt: người quản lý đề xuất bộ đơn giản, nhóm trưởng đã duyệt toàn bộ. Bảng công cụ nằm ở trang [[Kiến trúc và cấu trúc repo|Kien-truc-va-cau-truc-repo]] |
| 10 | Hạn hoàn thành dự án là ngày nào? | Lịch sprint | Đã chốt: 13/12/2026. Sprint 1 từ 27/11 đến 03/12, Sprint 2 từ 04/12 đến 10/12, ba ngày 11 đến 13/12 làm đệm không có ticket |
| 11 | Hồ sơ sức khỏe có thêm chỉ số sinh tồn, tiền sử dị ứng, kết quả xét nghiệm dạng PDF không? | Phạm vi P2, P13, D5 | Đã chốt: chỉ thêm tiền sử dị ứng. Không thêm chỉ số sinh tồn, không thêm PDF |
| 12 | Giờ khám và ngày làm việc của bác sĩ | P4, P5, D2 | Đã chốt: 4 khung mỗi ngày (7:00 đến 9:00, 9:00 đến 11:00, 13:00 đến 15:00, 15:00 đến 17:00), thứ 2 đến thứ 6 |
| 13 | P6: khi chọn "có thẻ", bệnh nhân có nhập số thẻ không, hay chỉ chọn có hoặc không? | P2, P6 | Đã chốt: chỉ có hai trường hợp có thẻ hoặc không có thẻ, không bắt buộc. Đã chốt thêm: không nhập số thẻ |
| 14 | Chuyên khoa mẫu | Dữ liệu mẫu | Đã chốt: tham khảo chuyên khoa và giá của UMC Care. Đã đồng ý danh sách 6 chuyên khoa ở trang [[Thiết kế database sơ bộ|Thiet-ke-database-so-bo]], mỗi khoa 2 bác sĩ |
| 15 | Tài khoản email dùng để gửi email thật (P12, P15) là tài khoản nào? | Gửi email | Nhóm chưa có, tính sau |
| 16 | Nút gửi thử email nhắc (dùng khi demo) đặt ở đâu? | Công cụ demo | Đã chốt: đặt ngay trên phiếu khám của bệnh nhân |
| 17 | Cách chia việc trên Jira | Cấu trúc Jira | Đã chốt: theo chức năng, mỗi chức năng hai việc nhỏ là giao diện và máy chủ. Nhóm trưởng tự làm nền tảng và kiểm thử tự động, không tạo ticket. Đã tạo 5 Epic, 21 Story, 42 việc nhỏ ngày 25/11/2026 |
| 18 | Bài viết sức khỏe: chủ đề và số lượng | P18, dữ liệu mẫu | Đã chốt số lượng: từ 10 bài trở lên. Chủ đề tính sau, cần chốt trước khi nạp dữ liệu mẫu cho Sprint 2 |
| 19 | Nhóm trưởng có nhận thêm việc chức năng không, hay chỉ làm nền tảng và kiểm thử? | Chia người trên Jira | Đã chốt: nhóm trưởng cũng nhận một phần chức năng (4 việc giao diện và 4 việc máy chủ). Jira đã chia cho đủ 5 người theo thế mạnh (câu 1) |
| 20 | Nền tảng xong vào ngày nào? Các việc nhỏ của Sprint 1 chỉ bắt đầu được khi nền tảng xong | Lịch Sprint 1 | Đã chốt: xong trong ngày 25/11/2026. Sprint 1 bắt đầu ngày 27/11/2026 |
| 21 | Sprint 1 có 11 chức năng, có nặng quá không? | Lịch Sprint | Đã chốt: giữ nguyên, Sprint 1 có 11 chức năng, Sprint 2 có 10 |
| 22 | Hóa đơn (P17) dùng định dạng nào? | P17 | Đã chốt: PDF |
| 23 | Các quy tắc nghiệp vụ: đặt trước tối đa 30 ngày, thời điểm gửi email, phiếu chờ thanh toán giữ chỗ không tự hết hạn, số thứ tự phiếu theo thứ tự đặt, email nhắc tái khám | P4, P9, P12, D6 | Đã chốt ngày 25/11/2026: giữ đúng như trên |
| 24 | Nhắc uống thuốc (P15) hiển thị thế nào? | P15 | Đã chốt: gửi email theo lịch, trong email ghi luôn danh sách thuốc cần uống |
| 25 | Tên nhánh Git đặt theo mã Jira của Story hay của việc nhỏ? | Quy ước Git | Đã chốt: theo mã của việc nhỏ, mỗi người một nhánh. Các phần còn lại của [[Quy ước Git|Quy-uoc-Git]] nhóm trưởng sẽ xem lại từng trang |
| 26 | Giá khám có đổi sau khi chốt dữ liệu mẫu không? | P7, P17 | Đã chốt: giá theo chuyên khoa là cố định, không đổi |
| 27 | Hồ sơ P2 và trang thanh toán giả P8 | P2, P8 | Đã chốt: danh sách trường hồ sơ như ở Danh sách chức năng; trang thanh toán giả có nút xác nhận |
| 28 | Quy ước commit và pull request | Quy ước Git | Đã chốt: duyệt như trang Quy ước Git (cần 1 người khác duyệt, squash merge, không đẩy ép lên main) |
| 29 | Định nghĩa "xong" | Quy trình Scrum | Đã chốt: 4 điều. Bỏ điều cập nhật tài liệu, giữ điều có người khác xem |
| 30 | Cấu trúc thư mục repo | Kiến trúc | Nhóm trưởng quyết khi dựng nền tảng |
| 31 | Lịch các buổi họp Scrum | Quy trình Scrum | Đã chốt: Sprint Planning ngày đầu sprint, Daily Scrum mỗi ngày, Sprint Review ngày cuối sprint, Retrospective sau Review. Giờ giấc nhóm tự sắp xếp |
