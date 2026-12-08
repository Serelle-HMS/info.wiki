# Danh sách chức năng

Mã **P** là chức năng của bệnh nhân và khách, bóc tách từ UMC Care (riêng P0 do nhóm bổ sung). Mã **D** là chức năng của bác sĩ, do nhóm đề xuất vì không có trong UMC Care.

Hệ thống gồm **25 chức năng**:

- 16 của bệnh nhân và khách: P0, P1, P2, P4 đến P13, P15, P17, P18.
- 9 của bác sĩ: D1 đến D6, D5b, D5c, D6a.

Các mã P3, P14 và P16 không có trong danh sách vì nhóm không thực hiện, xem mục Phạm vi ở [[Mục tiêu và phạm vi|Muc-tieu-va-pham-vi]].

Cột **Màn Figma** ghi tên khung tương ứng trên Figma. Link từng khung ở [[Thiết kế giao diện|Thiet-ke-giao-dien]]. Giao diện làm đúng theo khung Figma; phần nghiệp vụ làm đúng theo bảng dưới đây.

**Trang công khai và trang cần đăng nhập.** Trang chủ (P0), Hướng dẫn đặt lịch (P0) và Bài viết sức khỏe (P18) xem được khi chưa đăng nhập. Mọi màn khác cần đăng nhập.

## Bệnh nhân

### Trang công khai

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| P0 | Trang chủ và hướng dẫn đặt lịch | **Trang chủ:** nền xám trắng, chữ SERELLE khổng lồ, hai bàn tay (bác sĩ từ trái, bệnh nhân từ phải) hướng vào đúng một nút "Đặt lịch khám" ở giữa, chim bói cá đậu trên nút, khẩu hiệu "Chăm sóc sức khỏe, bắt đầu từ sự lắng nghe." và liên kết "Xem cách đặt lịch". Khi rê chuột tới nút, hai ngón trỏ chỉ vào nút và chim bay đi; khi bấm, hai đầu ngón chạm nút. Khi cuộn, hai bàn tay tách ra hai mép, chữ SERELLE mờ dần, rồi hiện câu tuyên ngôn "Mỗi khung giờ chỉ 15 người, để bác sĩ đủ thời gian lắng nghe bạn." và Footer. Trang chủ không có khối phòng khám hay bác sĩ. **Hướng dẫn đặt lịch:** 4 bước đặt lịch và phần "Lưu ý nhanh" (giờ khám, hủy lịch, hóa đơn). Khách bấm "Đặt lịch khám" thì đi tới Đăng nhập; bệnh nhân đã đăng nhập thì đi tới bước chọn chuyên khoa. Header và footer có hai bản: khách và đã đăng nhập. Nội dung trang là dữ liệu tĩnh hoặc dữ liệu mẫu. | P0 · Trang chủ (Khách, Đã đăng nhập), P0b · Hướng dẫn đặt lịch (Khách, Đã đăng nhập) |

### Tài khoản và hồ sơ

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| P1 | Đăng ký và đăng nhập | Dùng email và mật khẩu, mật khẩu tối thiểu 6 ký tự. Không xác minh email khi đăng ký. Đăng ký xong tự đăng nhập và đi tới trang khai hồ sơ (P2). **Một màn đăng nhập dùng chung** cho bệnh nhân và bác sĩ: đăng nhập xong, bệnh nhân vào bước chọn chuyên khoa, bác sĩ vào Lịch hẹn hôm nay (D3). Quên mật khẩu **chỉ áp dụng cho tài khoản bệnh nhân** (email chưa đăng ký hoặc email của bác sĩ đều báo `"Email này chưa được đăng ký."`, xem mục 5.13), **chỉ để demo** và gồm **một màn**: nhập email, mật khẩu mới và nhập lại mật khẩu mới, không gửi email hay mã nào; cập nhật xong hiện thông báo "Đã cập nhật mật khẩu" kèm nút về Đăng nhập. Đăng xuất nằm trong menu tài khoản (bấm vào avatar). Không có chức năng đổi mật khẩu khi đã đăng nhập. | P1 · Đăng nhập, P1a · Đăng ký, P1b · Quên mật khẩu, T3, Menu tài khoản |
| P2 | Tạo hồ sơ bệnh nhân | Mọi bệnh nhân tự khai hồ sơ, không có nhánh "người đã từng khám". Hồ sơ được lưu, lần sau đăng nhập không phải nhập lại. Bệnh nhân xem và sửa hồ sơ qua mục "Hồ sơ bệnh nhân" trong menu tài khoản. **Các trường:** họ tên, ngày sinh (không ở tương lai), giới tính (**chỉ Nam hoặc Nữ**), số điện thoại (đủ 10 chữ số, bắt đầu bằng 0), email (lấy từ tài khoản, chỉ xem), địa chỉ **3 cấp** (Tỉnh hoặc Thành phố chọn từ danh sách 34 tỉnh/thành mới; **Phường hoặc Xã và Số nhà, tên đường nhập tay** theo mục 5.10; không còn cấp Quận/Huyện), tiền sử dị ứng. **Dị ứng:** chọn "Tôi không có dị ứng" hoặc "Tôi có dị ứng" rồi nhập tự do; bệnh nhân chưa chọn thì bác sĩ thấy "Chưa khai". Mã người bệnh do hệ thống tự sinh (dạng BN000001). Hồ sơ không có giấy tờ tùy thân và số thẻ BHYT. Bệnh nhân chưa có hồ sơ mà bấm đặt khám thì được chuyển sang trang tạo hồ sơ, tạo xong quay lại đặt khám. Lưu xong hiện thông báo "Đã lưu hồ sơ"; nút "Hủy thay đổi" quay về màn trước. | P2 · Hồ sơ bệnh nhân, T1 |

### Đặt khám

Thứ tự đặt khám: **chuyên khoa → bác sĩ → ngày → khung giờ → xác nhận → thanh toán**. Không có lối chọn thẳng bác sĩ mà bỏ qua chuyên khoa. Thanh 4 bước ở đầu màn: Chuyên khoa, Bác sĩ và giờ khám, Xác nhận, Thanh toán. Thẻ "Lịch khám của bạn" bên phải cập nhật theo từng lựa chọn.

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| P4 | Chọn ngày khám | Ngày khám chọn trong dải ngày nằm trong thẻ bác sĩ, sau khi đã chọn bác sĩ. Chỉ có Thứ 2 đến Thứ 6. Đặt trước tối đa 30 ngày. Không chọn được ngày đã qua. Ngày hôm nay chọn được nếu còn khung giờ chưa kết thúc; nếu mọi khung giờ của hôm nay đã kết thúc thì ô ngày bị khóa. Không ràng buộc giờ chốt đặt. | P5b · Chọn bác sĩ và giờ khám |
| P5 | Chọn chuyên khoa, bác sĩ và khung giờ | Chọn 1 trong 6 chuyên khoa (xem chi tiết chuyên khoa trong hộp riêng), rồi chọn bác sĩ của khoa (xem hồ sơ bác sĩ trong hộp riêng), rồi chọn ngày (P4) và khung giờ. Mỗi ngày bác sĩ có 4 khung giờ, mỗi khung 2 tiếng: 07:00–09:00, 09:00–11:00, 13:00–15:00, 15:00–17:00. Bác sĩ làm từ Thứ 2 đến Thứ 6. Mỗi khung giờ nhận tối đa 15 bệnh nhân cho mỗi bác sĩ. **Trạng thái khung:** Còn chỗ, Sắp đầy (còn từ 3 chỗ trở xuống), Hết chỗ (đủ 15 người, không chọn được), Đã qua (khung đã kết thúc trong ngày hôm nay, không chọn được). Khung đang diễn ra vẫn chọn được. Hủy phiếu thì trả lại chỗ. Phiếu chờ thanh toán giữ chỗ đến khi thanh toán hoặc hủy, không tự hết hạn. Mỗi bệnh nhân có tối đa 1 phiếu chờ thanh toán. Một bệnh nhân không có hai phiếu còn hiệu lực trùng ngày và trùng khung giờ, kể cả khi khác bác sĩ. Phiếu đã hủy không tính. Đặt trùng thì báo lỗi 409. | P5a · Chọn chuyên khoa, P5b · Chọn bác sĩ và giờ khám, M3 · Hồ sơ bác sĩ, M4 · Chi tiết chuyên khoa |
| P6 | Xác nhận bảo hiểm y tế | Ở màn xác nhận đặt khám, bệnh nhân chọn "Có thẻ BHYT" hoặc "Không có thẻ BHYT". Không bắt buộc có thẻ. Chỉ có hai trường hợp này, không có thẻ hết hạn hay thẻ không tồn tại. Bệnh nhân không nhập số thẻ, hệ thống không lưu số thẻ. BHYT không làm thay đổi giá khám. Màn xác nhận cũng hiện thông tin người khám (có link "Sửa hồ sơ") và cảnh báo dị ứng. Bấm "Xác nhận và thanh toán" thì tạo phiếu chờ thanh toán. | P6/P7 · Xác nhận |
| P7 | Giá khám theo chuyên khoa | Mỗi chuyên khoa có một mức giá (đồng), xem bảng giá mẫu bên dưới. Giá hiện ở bước chọn chuyên khoa, trong thẻ "Lịch khám của bạn" và ở màn xác nhận. BHYT không làm thay đổi giá. Giá theo chuyên khoa là cố định: không có chức năng đổi giá và không đổi giá sau khi chốt dữ liệu mẫu. | P5a, P6/P7 |

**Dữ liệu mẫu chuyên khoa.** Chuyên khoa và giá khám tham khảo nguồn công khai của UMC Care. Mỗi chuyên khoa có 2 bác sĩ, tài khoản tạo sẵn.

| Chuyên khoa mẫu | Giá khám |
|---|---|
| Tiêu hóa | 150.000 đồng |
| Nội tiết | 150.000 đồng |
| Da liễu | 150.000 đồng |
| Tai mũi họng | 150.000 đồng |
| Mắt | 150.000 đồng |
| Thần kinh | 300.000 đồng |

Chuyên khoa "Thần kinh nhi" đổi tên thành "Thần kinh" và không còn giới hạn chỉ nhận trẻ em.

### Thanh toán và phiếu khám

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| P8 | Thanh toán tiền khám | Bệnh nhân chọn chuyển khoản QR hoặc ví điện tử. Mô phỏng, không nối cổng thanh toán thật, có chip "Bản demo". Thanh toán **luôn thành công**, không có trường hợp thất bại. Tab chuyển khoản QR hiện số tiền, ảnh QR demo (`qr-demo.png`) và thông tin chuyển khoản; tab "Ví điện tử" dùng cùng ảnh QR demo kèm dòng `"Ví SERELLE Pay (demo)"`, ba nút giữ nguyên. Ba nút: "Tôi đã thanh toán" (thanh toán thành công), "Thanh toán sau" (về Lịch hẹn, phiếu vẫn chờ thanh toán), "Hủy phiếu" (mở hộp xác nhận hủy phiếu chưa thanh toán, P11). Phiếu chờ thanh toán đã quá khung giờ hoặc quá ngày khám thì **không thanh toán được** (mục 5.24). Thành công thì phiếu chuyển sang "Đã thanh toán", cấp phiếu khám (P9) và gửi email (P12). | P8 · Thanh toán, M1b |
| P9 | Phiếu khám điện tử | Cấp sau khi thanh toán, mở ra ở màn "Đặt khám thành công". Phiếu có số thứ tự in lớn, phòng khám, chuyên khoa, bác sĩ, ngày, khung giờ, BHYT, người khám, tiền khám, địa chỉ phòng khám, cảnh báo dị ứng và phần "Khi đến khám" (3 bước). Số thứ tự cấp theo thứ tự thanh toán trong từng khung giờ của từng bác sĩ, người thanh toán đầu tiên của khung giờ đó là số 1. Phiếu bị hủy thì số không được cấp lại, người đặt sau lấy số kế tiếp. Trên phiếu có nút "Gửi thử email nhắc", dùng khi demo (xem P12). **Không có nút hủy trên phiếu.** Xem lại phiếu từ Lịch hẹn hoặc Thông báo thì phiếu mở trong hộp riêng. | P9 · Phiếu khám điện tử, M6a, M6c, T2 |
| P10 | Lịch hẹn và thanh toán | Trang "Lịch hẹn" liệt kê các phiếu, chia 3 nhóm: Hôm nay, Sắp tới, Đã qua. Lọc theo: Tất cả, Chờ thanh toán, Đã thanh toán, Đã hủy. Mỗi phiếu hiện ngày, chuyên khoa, bác sĩ, khung giờ, phòng, số thứ tự, trạng thái khám, trạng thái thanh toán và giá. **Nút theo trạng thái (mục 5.24, 5.26):** chờ thanh toán còn hạn có "Thanh toán ngay" (mở lại P8) và "Hủy phiếu"; **chờ thanh toán đã quá giờ** nằm trong nhóm Đã qua, giữ chip "Chờ thanh toán", ẩn "Thanh toán ngay" và **chỉ còn nút "Hủy phiếu"**; đã thanh toán và còn "Chờ khám" có "Xem phiếu khám", "Xem hóa đơn" và "Hủy phiếu"; **"Đã đến"** có "Xem phiếu khám" và "Xem hóa đơn"; "Đang khám" có "Xem phiếu khám" và "Xem hóa đơn"; "Hoàn tất" có "Xem kết quả khám" và "Xem hóa đơn"; **"Vắng"** có "Xem hóa đơn" (không hoàn tiền); đã hủy có "Đặt lịch lại". Chưa có phiếu nào thì hiện màn trống kèm nút "Đặt lịch khám". | P10 · Lịch hẹn, P10 · Lịch hẹn · Trống |
| P11 | Hủy phiếu khám | Hủy phiếu ở trang Lịch hẹn (P10) hoặc màn Thanh toán (P8), không hủy trên phiếu khám. Không ràng buộc giờ chốt hủy. **Điều kiện hủy (mục 5.25):** hủy được khi phiếu ở trạng thái **"Chờ thanh toán"** (`PENDING_PAYMENT`, `visitStatus = null`), hoặc đã thanh toán (`PAID`) và lượt khám còn ở trạng thái **"Chờ khám"** (`WAITING`); từ "Đã đến" trở đi không hủy được. Luôn có hộp xác nhận trước khi hủy. Phiếu chưa thanh toán: hộp xác nhận ghi rõ không mất tiền, nút "Hủy phiếu". Phiếu đã thanh toán: hộp xác nhận ghi số tiền được hoàn (100%), nút "Hủy và hoàn tiền"; giao dịch chuyển sang "Đã hoàn tiền" (mô phỏng). Đổi lịch hoặc sửa phiếu thì hủy rồi đặt lại, theo cách của UMC Care. | M1 · Hủy phiếu đã thanh toán, M1b, M1c · Hủy phiếu chưa thanh toán |

### Thông báo và kết quả khám

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| P12 | Thông báo | **Email** gửi tới email bệnh nhân đã đăng ký: xác nhận đặt khám, xác nhận hủy, nhắc trước ngày khám 1 ngày và nhắc tái khám (gửi ngay khi bác sĩ hẹn tái khám và gửi lại trước ngày tái khám 1 ngày). Câu thông báo tái khám chỉ nêu ngày và chuyên khoa, không trích lời bác sĩ. **Trang Thông báo trong ứng dụng:** chuông trên menu hiện số thông báo chưa đọc, mở trang thì số này mất. Trang có thẻ "Lịch khám sắp tới" và danh sách thông báo gần đây (nhắc uống thuốc, thanh toán thành công, lịch tái khám, đã có kết quả khám); bấm thông báo thì mở đúng màn liên quan. Có nút gửi thử email nhắc lịch ngay, dùng khi demo. Gửi qua một Gmail riêng của nhóm (App Password); trong lúc làm dùng Mailpit (xem [[Danh sách API|Danh-sach-API]]). | P12/P15 · Thông báo và nhắc thuốc, T2 |
| P13 | Kết quả khám | Đổi tên từ "Hồ sơ sức khỏe". Bên trái là danh sách các lượt khám **đã có kết quả** (lượt "Hoàn tất" nhưng bác sĩ chưa nhập kết quả thì không hiện, mục 5.6); chẩn đoán ngắn là dòng đầu tiên của "Kết quả khám và điều trị" tối đa 80 ký tự (mục 5.1). Bên phải là chi tiết lượt đang chọn: chẩn đoán và điều trị, kết quả cận lâm sàng (`labResults`), ảnh kết quả (ảnh JPG thay cho ảnh PACS, tên hiển thị là tên tệp bỏ đuôi, bấm để xem lớn không có kết luận riêng từng ảnh theo mục 5.9), đơn thuốc (Tên thuốc, Liều dùng, Hướng dẫn thêm) và **ngày tái khám** nếu có (chỉ ngày, không có ghi chú). Có nút "Bật nhắc uống thuốc" (đi tới P15 mang theo lượt khám đó) và "Đặt lịch tái khám". Không có giấy ra viện. Chưa có kết quả thì hiện màn trống kèm nút "Xem lịch hẹn". | P13 · Kết quả khám, P13 · Kết quả khám · Trống, M5, M5b |
| P15 | Nhắc uống thuốc | Nằm ở cột phải trang Thông báo. Mỗi lịch nhắc gồm **một giờ** và các thuốc chọn từ đơn thuốc bác sĩ đã kê. Nếu thêm nhắc ngay ở trang Thông báo thì lấy nguồn thuốc từ `latestPrescription` (đơn thuốc của lượt khám gần nhất có kê thuốc; chưa có đơn nào thì ẩn nút thêm, mục 5.7). Bệnh nhân bật, tắt hoặc xóa lịch nhắc. **Không có** ngày bắt đầu, ngày kết thúc và nút sửa; muốn đổi thì xóa rồi thêm lại. Hệ thống gửi email đúng giờ, trong email ghi danh sách thuốc cần uống. Có **một nút chung ở cuối thẻ** `"Gửi thử email nhắc uống thuốc"` gửi email liệt kê thuốc của mọi lịch nhắc đang bật để demo. Lịch nhắc đã đặt giữ nội dung thuốc lúc bệnh nhân chọn, không đổi theo khi bác sĩ sửa đơn thuốc. | P12/P15 · Thông báo và nhắc thuốc |
| P17 | Hóa đơn GTGT | Nút "Xem hóa đơn" mở bản xem trước hóa đơn, trong đó có nút "Tải PDF". Hệ thống tự tạo file hóa đơn PDF ghi đúng tên bệnh nhân, mã người bệnh, dịch vụ và số tiền của phiếu. Chỉ phiếu ở trạng thái "Đã thanh toán" có hóa đơn, phiếu chờ thanh toán hoặc đã hoàn tiền thì không. | M2 · Xem trước hóa đơn, M2c, M2d |
| P18 | Bài viết sức khỏe | Công khai, khách cũng xem được. Danh sách bài viết có bài nổi bật và lọc theo chuyên khoa; trang chi tiết một bài. Bài viết do nhóm viết sẵn và nạp vào dữ liệu mẫu, không có vai trò đăng bài. Mỗi bài ký tên "Đội ngũ SERELLE" và kết thúc bằng câu "Nội dung chỉ để tham khảo, không thay thế chẩn đoán của bác sĩ." Cuối bài có nút đặt lịch khám đúng chuyên khoa của bài. Thay cho phần hỏi đáp ban đầu của P18. Số lượng từ 10 bài trở lên. | P18 · Bài viết, P18 · Chi tiết bài viết (mỗi màn có bản Khách và Đã đăng nhập) |

## Bác sĩ

Bác sĩ điều hướng bằng sidebar bên trái gồm hai cụm: (1) Lịch hẹn hôm nay, Lịch làm việc; (2) Danh sách bệnh nhân, Đơn thuốc đã kê, Kết quả cận lâm sàng. Cuối sidebar là thẻ bác sĩ (mở Hồ sơ bác sĩ) và nút Đăng xuất.

| Mã | Chức năng | Mô tả | Màn Figma |
|---|---|---|---|
| D1 | Đăng nhập và hồ sơ bác sĩ | Đăng nhập bằng email ở màn đăng nhập chung (P1). Tài khoản bác sĩ do nhóm tạo sẵn trong dữ liệu mẫu, bác sĩ không tự đăng ký. Hồ sơ chỉ xem: email đăng nhập, chuyên khoa và giá, phòng khám, lịch làm việc cố định, giới hạn 15 bệnh nhân mỗi khung. Có câu "Thông tin do phòng khám quản lý." | D1 · Hồ sơ bác sĩ. Khung D0 trên trang bác sĩ là bản sao của P1 để nối prototype, khi code chỉ có một màn đăng nhập |
| D2 | Xem lịch làm việc | Lịch theo tuần (Thứ 2 đến Thứ 6), chuyển được tuần trước và tuần sau. Mỗi ngày hiện tổng số bệnh nhân và số người từng khung giờ trên 15 (kèm "Sắp đầy", "Hết chỗ"); con số `x/15` phía bác sĩ **chỉ đếm phiếu đã thanh toán** (mục 5.3). **Bấm vào bất kỳ ngày nào trong tuần** sẽ mở D3 tại `/bac-si/lich-hen?date=YYYY-MM-DD` (đổi trạng thái lượt khám thủ công vẫn chỉ áp dụng cho ngày hôm nay, mục 5.27). Chỉ xem, không chỉnh sửa. | D2 · Lịch làm việc |
| D3 | Lịch hẹn hôm nay | Xem lịch hẹn theo ngày (nhận `?date=YYYY-MM-DD`, mặc định hôm nay), chuyển được ngày. Chỉ hiển thị **phiếu đã thanh toán** (mục 5.3), chia theo khung giờ (kèm số người trên 15). Mỗi hàng: số thứ tự, tên, mã người bệnh, giới tính, năm sinh, BHYT, dị ứng (tên chất, "Không dị ứng" hoặc "Chưa khai") và trạng thái lượt khám. Trên cùng có hàng đếm số lượt theo trạng thái. Bấm một hàng thì panel bên phải hiện bệnh nhân đó: cảnh báo dị ứng, số thứ tự, BHYT, số điện thoại, lần khám trước kèm ảnh, ô chọn trạng thái (D4), nút "Nhập kết quả khám" (D5) và "Mở hồ sơ bệnh nhân" (D6). Có ô tìm bệnh nhân ở thanh trên cùng. | D3/D4 · Lịch hẹn hôm nay |
| D4 | Cập nhật trạng thái lượt khám | Sau khi thanh toán, lượt khám có trạng thái ban đầu là "Chờ khám". Bác sĩ chọn trong ô "Trạng thái lượt khám" ở panel D3 một trong các trạng thái: Chờ khám, Đã đến, Đang khám, Hoàn tất, Vắng. Đổi tự do, không có thứ tự bắt buộc, chọn nhầm thì chọn lại. Không bắt buộc nhập kết quả (D5) trước khi chọn "Hoàn tất". Lưu kết quả ở D5 thì lượt khám tự chuyển sang "Hoàn tất". Bác sĩ chỉ đổi trạng thái thủ công cho lượt khám hôm nay (lưu kết quả ở D5 vẫn chuyển sang "Hoàn tất" với mọi ngày). | D3/D4 · Lịch hẹn hôm nay |
| D5 | Nhập kết quả khám | Nhập kết quả khám và điều trị (bắt buộc), kết quả cận lâm sàng (tùy chọn), đơn thuốc, ảnh JPG đính kèm (kéo thả hoặc chọn tệp) và **ngày tái khám** (tùy chọn, chỉ ngày; hệ thống gửi email nhắc bệnh nhân trước 1 ngày). Đơn thuốc nhập thành danh sách, mỗi thuốc gồm Tên thuốc, Liều dùng và Hướng dẫn thêm, để bệnh nhân chọn từng thuốc ở P15. Cột phải hiện cảnh báo dị ứng, lần khám trước và ảnh kết quả cũ. Nút "Lưu kết quả và hoàn tất" lưu lại, chuyển lượt khám sang "Hoàn tất" và hiện thông báo "Đã lưu kết quả khám". Bác sĩ của lịch hẹn sửa lại được kết quả, đơn thuốc, ảnh và ngày tái khám sau khi lưu. Bệnh nhân xem lại ở P13. | D5 · Nhập kết quả khám, TD1 |
| D6 | Hồ sơ bệnh nhân và lịch sử khám | Mở từ D3 hoặc từ Danh sách bệnh nhân (D6a). Gồm đầu trang thông tin cơ bản (chỉ nối `, có thẻ BHYT` khi hôm nay bệnh nhân có lượt khám và `todayAppointment.hasInsurance === true`), cảnh báo dị ứng, và **4 tab**: `Tổng quan` (thông tin liên hệ, đơn thuốc gần nhất, lịch sử khám gần đây và thẻ lượt khám hôm nay kèm nút "Nhập kết quả khám"), `Lịch sử khám` (gồm cả lượt khám với bác sĩ khác, gắn chip `"Lượt của tôi"` hoặc `"Bác sĩ khác, chỉ xem"`), `Đơn thuốc`, và `Ảnh kết quả`. Tái khám chỉ gồm ngày, nhập ở D5, để hệ thống gửi nhắc ở P12. | D6 · Hồ sơ bệnh nhân |
| D6a | Danh sách bệnh nhân | Liệt kê những bệnh nhân từng có lịch hẹn với bác sĩ. Tìm theo họ tên hoặc mã người bệnh. Lọc theo: Tất cả, Hẹn tái khám, Có dị ứng, Chưa khai. Bốn số đếm ở đầu trang: Khám trong tuần, Hẹn tái khám, Có dị ứng, Chưa khai dị ứng. Bảng gồm: bệnh nhân (tên, mã, giới tính, tuổi), dị ứng, ngày khám gần nhất, chẩn đoán, ngày tái khám. Phân trang 10 người mỗi trang. Bấm một hàng thì mở D6. Tìm không thấy thì hiện màn trống kèm nút "Xóa tìm kiếm". | D6a · Danh sách bệnh nhân, D6a · Không tìm thấy |
| D5b | Đơn thuốc đã kê | Danh sách các đơn thuốc bác sĩ đã kê: bệnh nhân, ngày kê, chẩn đoán và thuốc. Tìm theo tên thuốc, tên bệnh nhân hoặc mã người bệnh. Lọc theo: Tất cả, Bệnh nhân có dị ứng. Bấm một đơn thì panel bên phải hiện chi tiết đơn (từng thuốc với liều dùng và hướng dẫn thêm) cùng cảnh báo dị ứng, kèm nút "Mở hồ sơ bệnh nhân". Chỉ xem. **Không** hiện giờ nhắc uống thuốc của bệnh nhân và **không** có câu khẳng định thuốc an toàn. | D5b · Đơn thuốc đã kê |
| D5c | Kết quả cận lâm sàng | Danh sách kết quả cận lâm sàng bác sĩ đã nhập: bệnh nhân, ngày, kết luận ngắn, ảnh đính kèm và ngày tái khám nếu có. Lọc theo: Tất cả, Có ảnh, Hẹn tái khám. Bấm một kết quả thì panel bên phải hiện ảnh và kết luận, có nút "Xem ảnh lớn" và "Mở hồ sơ bệnh nhân". Chỉ xem. | D5c · Kết quả cận lâm sàng, MD1 · Xem ảnh cận lâm sàng |

## Nguồn tham khảo UMC Care

- [UMC Care trên App Store](https://apps.apple.com/app/id1484775684)
- [Quy định sử dụng UMC Care](https://www.bvdaihoc.com.vn/Content/assets/pdf/Quydinhsudung.pdf)
- [Nhân Dân: tính năng xác nhận BHYT trên UMC Care](https://nhandan.vn/ocop/benh-vien-dai-hoc-y-duoc-thanh-pho-ho-chi-minh-cap-nhat-tinh-nang-xac-nhan-bao-hiem-y-te-tren-ung-dung-dien-tu-post949771.html)

Danh sách chức năng chỉ dựa trên mô tả công khai. Chi tiết giao diện thật của UMC Care chưa được xem.
