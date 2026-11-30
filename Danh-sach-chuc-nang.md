# Danh sách chức năng

Mã **P** là chức năng của bệnh nhân, bóc tách từ UMC Care. Mã **D** là chức năng của bác sĩ, do nhóm đề xuất vì không có trong UMC Care.

Hệ thống gồm **21 chức năng**: 15 của bệnh nhân (P1, P2, P4 đến P13, P15, P17, P18) và 6 của bác sĩ (D1 đến D6). Các mã P3, P14 và P16 không có trong danh sách vì nhóm không thực hiện, xem mục Phạm vi ở [[Mục tiêu và phạm vi|Muc-tieu-va-pham-vi]].

## Bệnh nhân

### Tài khoản và hồ sơ

| Mã | Chức năng | Mô tả |
|---|---|---|
| P1 | Đăng ký và đăng nhập | Dùng email và mật khẩu. Không xác minh email khi đăng ký. Có chức năng quên mật khẩu nhưng **chỉ để demo**: nhập email rồi đi thẳng tới trang đặt mật khẩu mới, không gửi email thật. Có đăng xuất. Không có chức năng đổi mật khẩu khi đã đăng nhập. |
| P2 | Tạo hồ sơ bệnh nhân | Mọi bệnh nhân tự khai hồ sơ, không có nhánh "người đã từng khám". Hồ sơ được lưu, lần sau đăng nhập không phải nhập lại. Bệnh nhân xem và sửa lại hồ sơ trong trang cá nhân. Các trường: họ tên, ngày sinh, giới tính, số điện thoại, email (lấy từ tài khoản), địa chỉ (tỉnh hoặc thành, quận hoặc huyện, phường hoặc xã, số nhà và đường), tiền sử dị ứng (tùy chọn, nhập tự do). Mã số người bệnh do hệ thống tự sinh. Hồ sơ không có giấy tờ tùy thân và số thẻ BHYT. Bệnh nhân chưa có hồ sơ mà bấm đặt khám thì được chuyển sang trang tạo hồ sơ, tạo xong quay lại đặt khám. |

### Đặt khám

| Mã | Chức năng | Mô tả |
|---|---|---|
| P4 | Đặt khám theo ngày | Chọn ngày khám. Không ràng buộc giờ chốt đặt. Đặt trước tối đa 30 ngày. Không chọn được ngày đã qua. |
| P5 | Đặt khám theo chuyên khoa hoặc bác sĩ | Chọn chuyên khoa hoặc bác sĩ, rồi chọn khung giờ. Mỗi ngày bác sĩ có 4 khung giờ, mỗi khung khoảng 2 tiếng: 7:00 đến 9:00, 9:00 đến 11:00, 13:00 đến 15:00, 15:00 đến 17:00. Bác sĩ làm từ thứ 2 đến thứ 6. Mỗi khung giờ nhận tối đa 15 bệnh nhân cho mỗi bác sĩ. Đủ 15 người thì khung giờ hết chỗ, không chọn được. Hủy phiếu thì trả lại chỗ. Phiếu chờ thanh toán giữ chỗ đến khi thanh toán hoặc hủy, không tự hết hạn. Phiếu chờ thanh toán được tạo khi bệnh nhân bấm xác nhận ở màn hình xác nhận đặt khám. Trong ngày hôm nay, khung giờ đã kết thúc không chọn được, khung giờ đang diễn ra vẫn chọn được. Một bệnh nhân không có hai phiếu còn hiệu lực trùng ngày và trùng khung giờ, kể cả khi khác bác sĩ. Phiếu đã hủy không tính. Đặt trùng thì báo lỗi 409. |
| P6 | Xác nhận bảo hiểm y tế | Khi đặt khám, bệnh nhân chọn có thẻ BHYT hoặc không có thẻ. Không bắt buộc có thẻ. Chỉ có hai trường hợp này, không có thẻ hết hạn hay thẻ không tồn tại. Bệnh nhân không nhập số thẻ, hệ thống không lưu số thẻ. BHYT không làm thay đổi giá khám. |
| P7 | Giá khám theo chuyên khoa | Mỗi chuyên khoa có một mức giá (đồng), xem bảng giá mẫu bên dưới. Giá hiện ở bước chọn và ở màn hình xác nhận đặt khám. BHYT không làm thay đổi giá. Giá theo chuyên khoa là cố định: không có chức năng đổi giá và không đổi giá sau khi chốt dữ liệu mẫu. |

**Dữ liệu mẫu chuyên khoa.** Chuyên khoa và giá khám tham khảo nguồn công khai của UMC Care. Mỗi chuyên khoa có 2 bác sĩ, tài khoản tạo sẵn.

| Chuyên khoa mẫu | Giá khám |
|---|---|
| Tiêu hóa | 150.000 đồng |
| Nội tiết | 150.000 đồng |
| Da liễu | 150.000 đồng |
| Tai mũi họng | 150.000 đồng |
| Mắt | 150.000 đồng |
| Thần kinh nhi | 300.000 đồng |

### Thanh toán và phiếu khám

| Mã | Chức năng | Mô tả |
|---|---|---|
| P8 | Thanh toán tiền khám | Bệnh nhân chọn ví điện tử hoặc chuyển khoản QR. Mô phỏng, không nối cổng thanh toán thật. Thanh toán **luôn thành công**, không có trường hợp thất bại. Trang thanh toán giả hiện số tiền (kèm mã QR giả nếu chọn QR) và một nút xác nhận. Thành công thì phiếu chuyển sang "Đã thanh toán", cấp phiếu khám (P9) và gửi email (P12). |
| P9 | Phiếu khám điện tử | Cấp sau khi thanh toán, có số thứ tự, phòng khám và hướng dẫn. Số thứ tự cấp theo thứ tự đặt trong từng khung giờ của từng bác sĩ, người đặt đầu tiên của khung giờ đó là số 1. Phiếu bị hủy thì số không được cấp lại, người đặt sau lấy số kế tiếp. Trên phiếu có nút gửi thử email nhắc ngay, dùng khi demo (xem P12). |
| P10 | Lịch sử đặt khám và thanh toán | Xem lại các phiếu đã đặt và các khoản đã thanh toán. Phiếu chờ thanh toán có nút "Thanh toán tiếp" để mở lại trang thanh toán (P8) và nút "Hủy phiếu" (P11). |
| P11 | Hủy phiếu khám | Hủy phiếu, không ràng buộc giờ chốt hủy. Chỉ hủy được khi lượt khám còn ở trạng thái "Chờ khám", từ "Đã đến" trở đi không hủy được. Phiếu chưa thanh toán thì hủy, không có hoàn tiền. Phiếu đã thanh toán thì hoàn tiền (mô phỏng): giao dịch chuyển sang "Đã hoàn tiền". Đổi lịch hoặc sửa phiếu thì hủy rồi đặt lại, theo cách của UMC Care. |

### Thông báo và hồ sơ sức khỏe

| Mã | Chức năng | Mô tả |
|---|---|---|
| P12 | Thông báo qua email | Gửi tới email bệnh nhân đã đăng ký. Gồm xác nhận đặt khám, xác nhận hủy, nhắc trước ngày khám 1 ngày và nhắc tái khám (D6): gửi ngay khi bác sĩ chỉ định tái khám và gửi lại trước ngày tái khám 1 ngày. Có nút gửi thử email nhắc ngay đặt trên phiếu khám của bệnh nhân, dùng khi demo để khỏi chờ đến ngày thật. Tài khoản email dùng để gửi email thật sẽ xác định sau. |
| P13 | Hồ sơ sức khỏe | Xem kết quả khám và điều trị, kết quả cận lâm sàng, đơn thuốc. Ảnh kết quả là ảnh JPG, thay cho ảnh PACS. Không có giấy ra viện. Hiển thị cả chỉ định tái khám (ngày và ghi chú) của lượt khám đó. |
| P15 | Nhắc lịch uống thuốc | Bệnh nhân chọn thuốc trong đơn thuốc bác sĩ đã kê và đặt giờ nhắc. Hệ thống gửi email theo lịch, trong email ghi luôn danh sách thuốc cần uống. Một lịch nhắc có thể đặt nhiều giờ trong ngày, có ngày bắt đầu và ngày kết thúc. Bệnh nhân sửa, tắt hoặc xóa được lịch nhắc. Có nút gửi thử email nhắc ngay để demo. Lịch nhắc đã đặt giữ nội dung thuốc lúc bệnh nhân chọn, không đổi theo khi bác sĩ sửa đơn thuốc. |
| P17 | Hóa đơn GTGT | Tra cứu và tải hóa đơn. Hệ thống tự tạo file hóa đơn ghi đúng tên bệnh nhân và số tiền của phiếu. File hóa đơn là PDF. Chỉ phiếu ở trạng thái "Đã thanh toán" có hóa đơn, phiếu chờ thanh toán hoặc đã hoàn tiền thì không. |
| P18 | Bài viết sức khỏe | Danh sách bài viết theo chủ đề và trang xem chi tiết một bài. Bài viết do nhóm viết sẵn và nạp vào dữ liệu mẫu, không có vai trò đăng bài. Thay cho phần hỏi đáp ban đầu của P18. Số lượng từ 10 bài trở lên, chủ đề xác định sau. |

## Bác sĩ

| Mã | Chức năng | Mô tả |
|---|---|---|
| D1 | Đăng nhập và hồ sơ bác sĩ | Đăng nhập bằng email. Tài khoản bác sĩ do nhóm tạo sẵn trong dữ liệu mẫu, bác sĩ không tự đăng ký. Hồ sơ gồm chuyên khoa và phòng khám. |
| D2 | Xem lịch làm việc | Hiển thị lịch làm việc và số bệnh nhân trong ngày. Chỉ xem, không chỉnh sửa. |
| D3 | Danh sách lịch hẹn | Xem lịch hẹn theo ngày và thông tin bệnh nhân, gồm tiền sử dị ứng. |
| D4 | Cập nhật trạng thái lượt khám | Sau khi thanh toán, lượt khám có trạng thái ban đầu là "Chờ khám". Bác sĩ chọn một trong các trạng thái: Chờ khám, Đã đến, Đang khám, Hoàn tất, Vắng. Đổi tự do, không có thứ tự bắt buộc, chọn nhầm thì chọn lại. Không bắt buộc nhập kết quả (D5) trước khi chọn "Hoàn tất". |
| D5 | Nhập kết quả khám | Nhập kết quả khám, đơn thuốc và ảnh JPG đính kèm. Đơn thuốc nhập thành danh sách, mỗi thuốc gồm tên thuốc, liều dùng và cách dùng, để bệnh nhân chọn từng thuốc ở P15. Bác sĩ của lịch hẹn sửa lại được kết quả, đơn thuốc và ảnh sau khi lưu. Bệnh nhân xem lại ở P13. |
| D6 | Lịch sử khám và tái khám | Xem lịch sử khám của bệnh nhân, gồm cả các lượt khám với bác sĩ khác và tiền sử dị ứng. Chỉ định tái khám gồm ngày tái khám và ghi chú, để hệ thống gửi nhắc ở P12. |

## Nguồn tham khảo UMC Care

- [UMC Care trên App Store](https://apps.apple.com/app/id1484775684)
- [Quy định sử dụng UMC Care](https://www.bvdaihoc.com.vn/Content/assets/pdf/Quydinhsudung.pdf)
- [Nhân Dân: tính năng xác nhận BHYT trên UMC Care](https://nhandan.vn/ocop/benh-vien-dai-hoc-y-duoc-thanh-pho-ho-chi-minh-cap-nhat-tinh-nang-xac-nhan-bao-hiem-y-te-tren-ung-dung-dien-tu-post949771.html)

Danh sách chức năng chỉ dựa trên mô tả công khai. Chi tiết giao diện thật của UMC Care chưa được xem.
