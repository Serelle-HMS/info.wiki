# Danh sách API

Trang này do **nhóm trưởng chốt** ngày 02/12/2026, bổ sung cổng quản trị ngày 22/12/2026. Việc `Giao diện` và việc `Máy chủ` làm đúng theo trang này. Không tự đặt đường dẫn hay tên trường, và hai người không tự thống nhất riêng với nhau. Thấy thiếu hoặc vướng thì báo nhóm trưởng để bổ sung vào trang.

Quy tắc chung cho mọi API vẫn theo [[Quy ước API|Quy-uoc-API]]. Nghiệp vụ theo [[Danh sách chức năng|Danh-sach-chuc-nang]]. Mục 5 dưới đây chốt thêm những điểm mà trang đó chưa nói rõ.

## 1. Nền tảng kỹ thuật

| Hạng mục | Đã chốt |
|---|---|
| Cấu trúc repo `web` | Hai thư mục `client/` (React, Vite) và `server/` (Express, Prisma) trong cùng repo. File `package.json` ở gốc có lệnh `npm run dev` chạy cả hai |
| Node.js | Node 26 LTS, dùng npm |
| Cơ sở dữ liệu khi làm | Mỗi người cài PostgreSQL 19 trực tiếp trên máy mình (không dùng Docker), chạy kèm Mailpit bản chạy trực tiếp để xem email thử. Không dùng chung database |
| Cổng | Giao diện chạy cổng 5173, API chạy cổng 3000. Vite chuyển tiếp `/api` sang cổng 3000 nên không cần cấu hình CORS |
| Đăng nhập | JWT lưu trong cookie httpOnly tên `serelle_token`, hạn 7 ngày |
| Bảng và dữ liệu mẫu | Long tạo **toàn bộ bảng chính** (mục 4) và khung dữ liệu mẫu ngay trong việc khởi tạo nền tảng. Các việc khác chỉ thêm cột khi thật cần |
| Mốc nền tảng | Nền tảng (bảng, dữ liệu mẫu, đăng nhập, khung giao diện) được đẩy lên `main` trước hết ngày 04/12/2026 |
| Nơi chạy demo | Máy trưởng nhóm, không đưa lên mạng |
| Gửi email thật | Dùng một Gmail riêng của nhóm, gửi qua mật khẩu ứng dụng (App Password). Trong quá trình phát triển cục bộ dùng Mailpit |
| Ảnh giao diện | Đặt trong `client/public/images/` (logo SVG, ảnh bác sĩ, phòng khám, tranh màu nước, `qr-demo.png`) |

## 2. Quy ước chung

| Hạng mục | Đã chốt |
|---|---|
| Tiền tố đường dẫn | Mọi API bắt đầu bằng `/api`. API chỉ dành cho bác sĩ bắt đầu bằng `/api/doctor/`. API của bệnh nhân về chính mình bắt đầu bằng `/api/me/`. API chỉ dành cho quản trị viên bắt đầu bằng `/api/admin/` |
| Dạng lỗi | `{ "error": { "code": "SLOT_FULL", "message": "Khung giờ đã đủ 15 người.", "fields": { "phone": "Số điện thoại phải có 10 chữ số." } } }`. `fields` chỉ có khi lỗi 400 ở biểu mẫu |
| Phân trang | `{ "items": [...], "page": 1, "pageSize": 10, "total": 37 }`, tham số `?page=1` |
| Mã định danh | `id` là số nguyên tự tăng. Mã người bệnh dạng `BN000001`. Số hóa đơn dạng `HD-2026-000131`. Mã phiếu (`LK-2026-055450`) và mã giao dịch (`GD-2026-061650`) chỉ để hiển thị, xem 5.41 |
| Ngày và giờ | Ngày khám, ngày sinh và ngày tái khám gửi dạng `YYYY-MM-DD`, hiểu theo giờ Việt Nam. Các thời điểm (tạo, thanh toán, hủy) gửi dạng ISO 8601 theo UTC |
| Khung giờ | `timeSlot` là giờ bắt đầu: `"07:00"`, `"09:00"`, `"13:00"`, `"15:00"`. Giao diện tự hiện thành "07:00 – 09:00" |
| Phân quyền | Bác sĩ chỉ xem dữ liệu của bệnh nhân từng có lịch hẹn với mình. **Ngoại lệ:** lịch sử khám ở D6 và "Lần khám trước" ở D3, D5 lấy lượt khám của **mọi** bác sĩ (xem 5.4). Quản trị viên chỉ gọi API `/api/auth/` và `/api/admin/`, không đọc nội dung lâm sàng (xem 5.37, 5.47) |

### Mã lỗi

| HTTP | `code` | Khi nào |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Dữ liệu gửi lên sai hoặc thiếu |
| 400 | `DATE_NOT_ALLOWED` | Ngày khám đã qua, quá 30 ngày, hoặc rơi vào Thứ 7, Chủ nhật |
| 400 | `SLOT_PASSED` | Khung giờ hôm nay đã kết thúc |
| 400 | `FILE_INVALID` | Ảnh không phải JPG hoặc quá dung lượng |
| 401 | `UNAUTHENTICATED` | Chưa đăng nhập |
| 401 | `INVALID_CREDENTIALS` | Sai email hoặc mật khẩu |
| 403 | `FORBIDDEN` | Không có quyền, ví dụ xem phiếu của người khác |
| 403 | `PROFILE_REQUIRED` | Bệnh nhân chưa có hồ sơ mà đặt khám |
| 404 | `NOT_FOUND` | Không tìm thấy, gồm cả phiếu chưa có hóa đơn |
| 409 | `EMAIL_TAKEN` | Email đã được đăng ký |
| 409 | `SLOT_FULL` | Khung giờ đã đủ 15 người |
| 409 | `DUPLICATE_BOOKING` | Đã có phiếu còn hiệu lực trùng ngày và khung giờ |
| 409 | `NOT_PENDING_PAYMENT` | Thanh toán phiếu không còn ở trạng thái chờ thanh toán |
| 409 | `TOO_MANY_PENDING` | Bệnh nhân đã có một phiếu chờ thanh toán. Thông báo: "Bạn còn một phiếu chờ thanh toán. Hãy thanh toán hoặc hủy phiếu đó trước." |
| 409 | `NOT_CANCELLABLE` | Phiếu không thuộc trường hợp được hủy (xem 5.25) |
| 403 | `ACCOUNT_LOCKED` | Tài khoản đã bị khóa. Thông báo: "Tài khoản đã bị khóa. Liên hệ phòng khám để được hỗ trợ." (xem 5.38) |
| 409 | `NOT_ACCEPTING` | Bác sĩ hoặc chuyên khoa đang tạm ngưng nhận khám. Thông báo: "Bác sĩ hoặc chuyên khoa này đang tạm ngưng nhận khám." (xem 5.39) |
| 500 | `INTERNAL_ERROR` | Lỗi máy chủ |

## 3. Giá trị cố định

API dùng mã tiếng Anh viết hoa. Giao diện đổi mã sang chữ tiếng Việt khi hiển thị.

| Trường | Giá trị | Hiển thị |
|---|---|---|
| `role` | `PATIENT`, `DOCTOR`, `ADMIN` | Bệnh nhân, Bác sĩ, Quản trị viên |
| `action` của nhật ký | `LOGIN`, `LOCK_ACCOUNT`, `UNLOCK_ACCOUNT`, `CREATE_DOCTOR`, `UPDATE_CATALOG`, `CREATE_RECORD`, `UPDATE_RECORD`, `COMPLETE_RECORD`, `OPEN_PATIENT_RECORD` | Đăng nhập, Khóa tài khoản, Mở khóa tài khoản, Tạo tài khoản bác sĩ, Sửa danh mục, Tạo hồ sơ khám, Sửa hồ sơ, Hoàn tất hồ sơ, Mở hồ sơ bệnh nhân (nhóm ở 5.45) |
| `gender` | `MALE`, `FEMALE` | Nam, Nữ |
| `allergyStatus` | `NONE`, `HAS`, `UNDECLARED` | Không dị ứng, tên chất dị ứng, Chưa khai |
| `status` của phiếu | `PENDING_PAYMENT`, `PAID`, `CANCELLED` | Chờ thanh toán, Đã thanh toán, Đã hủy |
| `visitStatus` | `WAITING`, `ARRIVED`, `IN_PROGRESS`, `COMPLETED`, `NO_SHOW` | Chờ khám, Đã đến, Đang khám, Hoàn tất, Vắng. Chỉ có khi phiếu đã thanh toán |
| `paymentMethod` | `QR`, `EWALLET` | Chuyển khoản QR, Ví điện tử |
| `paymentStatus` | `PAID`, `REFUNDED` | Đã thanh toán, Đã hoàn tiền |
| `state` của khung giờ | `AVAILABLE`, `ALMOST_FULL`, `FULL`, `PASSED` | Còn chỗ, Sắp đầy, Hết chỗ, Đã qua |
| `type` của thông báo | `MEDICATION_REMINDER`, `PAYMENT_SUCCESS`, `FOLLOW_UP`, `RESULT_READY` | Nhắc uống thuốc, Thanh toán thành công, Lịch tái khám, Đã có kết quả khám |

### Loại thông báo

| `type` | Tạo khi | `target.type` | `target.id` |
|---|---|---|---|
| `PAYMENT_SUCCESS` | Thanh toán thành công | `APPOINTMENT` | id phiếu |
| `RESULT_READY` | Bác sĩ lưu kết quả lần đầu | `RESULT` | id phiếu |
| `FOLLOW_UP` | Bác sĩ đặt hoặc đổi ngày tái khám | `RESULT` | id phiếu |
| `MEDICATION_REMINDER` | Hệ thống gửi email nhắc thuốc theo giờ đã đặt | `REMINDER` | id lịch nhắc |

## 4. Bảng dữ liệu

Tên bảng là tên model Prisma. Long tạo các bảng này khi khởi tạo nền tảng.

| Bảng | Cột chính |
|---|---|
| `User` | id, email, passwordHash, role, isActive (mặc định `true`, `false` là đã khóa), createdAt |
| `Patient` | id, userId, patientCode, fullName, dateOfBirth, gender, phone, provinceCode, ward, street, allergyStatus, allergyNote, createdAt (lúc khai hồ sơ) |
| `Specialty` | id, name, isActive (đang nhận khám, mặc định `true`), shortDescription (một dòng dưới tên khoa ở P5a; ở A4 gọi là "Phạm vi khám"), price, scope (danh sách gạch đầu dòng), note (lưu ý trước khi khám) |
| `Doctor` | id, userId, specialtyId, isAcceptingBookings (mặc định `true`), fullName, title ("BS.", "ThS. BS."), avatarUrl, room, floor, experience ("Hơn 12 năm"), scopeText, tags |
| `Appointment` | id, patientId, doctorId, date, timeSlot, status, visitStatus, hasInsurance, price (giá chốt lúc đặt), ticketNumber, createdAt, cancelledAt |
| `Payment` | id, appointmentId, method, status, amount, invoiceNumber, paidAt, refundedAt |
| `ExamResult` | id, appointmentId, resultText, labResults, followUpDate, createdAt, updatedAt |
| `PrescriptionItem` | id, examResultId, name, dosage, instructions, sortOrder |
| `ExamImage` | id, appointmentId, fileName, filePath, size, createdAt. Gắn vào lượt khám, không gắn vào `ExamResult`, vì ảnh được tải lên trước khi bác sĩ lưu kết quả |
| `MedicationReminder` | id, patientId, appointmentId, time, enabled, medications (bản chụp tên, liều và hướng dẫn lúc tạo) |
| `Notification` | id, patientId, type, title, body, targetType, targetId, readAt, createdAt |
| `Article` | id, slug, title, excerpt, content, coverImageUrl, specialtyId, readingMinutes, isFeatured, publishedAt |
| `EmailLog` | id, kind, appointmentId (có thể rỗng), medicationReminderId (có thể rỗng), refDate, sentAt. Dùng để không gửi trùng email. `refDate` là ngày khám, ngày tái khám hoặc ngày gửi nhắc thuốc. `kind`: `BOOKING_CONFIRMED`, `CANCELLED`, `APPOINTMENT_REMINDER`, `FOLLOW_UP_NOTICE`, `FOLLOW_UP_REMINDER`, `MEDICATION_REMINDER` |
| `AuditLog` | id, actorUserId, action, targetLabel, createdAt. Chỉ mục trên `createdAt`, `action`, `actorUserId`. Không chứa nội dung lâm sàng (xem 5.45) |

## 5. Nghiệp vụ chốt thêm

| # | Điểm | Đã chốt | Việc liên quan |
|---|---|---|---|
| 5.1 | Cột "chẩn đoán" ở D3, D6, D6a, D5b | Không thêm ô mới. Chỗ nào ghi chẩn đoán thì hiện dòng đầu tiên của "Kết quả khám và điều trị", cắt còn tối đa 80 ký tự và thêm "…" nếu dài hơn. Trong API, trường này tên là `summary` | SE-69, SE-51, SE-71, SE-81, SE-83 |
| 5.2 | Số thứ tự | Cấp khi thanh toán thành công. Đếm liên tục theo từng bác sĩ trong từng ngày, qua mọi khung giờ, bắt đầu từ 1, theo thứ tự thanh toán thành công (không đánh lại từ 1 ở mỗi khung giờ). Phiếu chờ thanh toán chưa có số và hiện "—". Số của phiếu đã hủy không cấp lại | SE-43, SE-45, SE-53 |
| 5.3 | Con số "x/15" | **Phía bệnh nhân (P4, P5):** đếm phiếu chờ thanh toán và phiếu đã thanh toán, vì cả hai đều giữ chỗ; đây là con số quyết định Hết chỗ. **Phía bác sĩ (D1 `todayCount`, D2, D3):** chỉ đếm phiếu đã thanh toán. Danh sách bệnh nhân ở D3 chỉ hiện phiếu đã thanh toán | SE-37, SE-49, SE-51 |
| 5.4 | "Lần khám trước" ở D3 và D5 | Lượt khám có kết quả gần nhất của bệnh nhân với bất kỳ bác sĩ nào, **không tính lượt đang mở**. Ảnh của lượt đó xem được theo 5.9 | SE-51, SE-69 |
| 5.5 | Bác sĩ hết lịch trong một ngày | Bác sĩ không còn khung giờ nào chọn được trong ngày đó (cả 4 khung đều Hết chỗ hoặc Đã qua) thì không có trong danh sách bác sĩ của ngày đó (`GET /api/specialties/:id/doctors?date=`). Ô ngày trên lịch không bị khóa vì lý do hết chỗ | SE-37, SE-35, SE-34 |
| 5.6 | Lượt "Hoàn tất" chưa có kết quả | Không hiện ở P13. P13 chỉ hiện lượt đã có kết quả | SE-59 |
| 5.7 | Nguồn thuốc của nhắc uống thuốc | Lấy từ đơn thuốc của lượt khám đang xem ở P13: nút "Bật nhắc uống thuốc" mang theo lượt khám đó. Nếu thêm nhắc ngay ở trang Thông báo thì dùng `latestPrescription` trả về từ `GET /api/me/medication-reminders`: đơn thuốc của lượt khám gần nhất **có kê thuốc**. Không có đơn nào thì ẩn nút thêm | SE-61, SE-60, SE-58 |
| 5.8 | Giờ gửi email nhắc | Nhắc lịch khám và nhắc tái khám gửi lúc 08:00 sáng hôm trước, giờ Việt Nam. Nhắc uống thuốc gửi đúng phút đã đặt | SE-57, SE-61, SE-69 |
| 5.9 | Ảnh kết quả | Chỉ nhận JPG, tối đa 5 MB mỗi ảnh và 10 ảnh mỗi lượt khám. Tên ảnh lấy theo tên tệp bỏ đuôi, không có ô đặt tên. Ảnh mở được khi đã đăng nhập và là: bệnh nhân của lượt khám, hoặc bác sĩ có bệnh nhân đó theo 5.34 (gồm cả ảnh do bác sĩ khác tải lên, theo ngoại lệ ở mục 2). Các trường hợp khác trả `FORBIDDEN` | SE-69, SE-68, SE-59 |
| 5.10 | Địa chỉ 3 cấp | Tỉnh hoặc Thành phố chọn từ danh sách 34 tỉnh, thành mới. Phường hoặc Xã và Số nhà, tên đường thì nhập tay | SE-33, SE-32 |
| 5.11 | Kiểm tra dữ liệu hồ sơ | Số điện thoại đủ 10 chữ số, bắt đầu bằng 0. Ngày sinh không được ở tương lai | SE-33, SE-32 |
| 5.12 | Sau khi đăng ký | Tự đăng nhập và vào thẳng trang khai hồ sơ | SE-31, SE-30 |
| 5.13 | Quên mật khẩu | Chỉ áp dụng cho tài khoản bệnh nhân. Email chưa đăng ký, email của bác sĩ hoặc của quản trị viên đều báo "Email này chưa được đăng ký." | SE-31, SE-30 |
| 5.14 | Hoàn tiền khi hủy phiếu đã thanh toán | Hoàn đủ 100% số tiền đã trả | SE-55, SE-54 |
| 5.15 | Thông báo trong ứng dụng | Đúng 4 loại theo Figma: thanh toán thành công, đã có kết quả khám, lịch tái khám, nhắc uống thuốc. Hủy phiếu chỉ gửi email, không tạo thông báo. Trang Thông báo hiện 20 thông báo mới nhất | SE-76, SE-43, SE-69, SE-61 |
| 5.16 | Nội dung chuyển khoản | `SERELLE BN000001 04122026` (mã người bệnh và ngày khám). Không cần duy nhất vì thanh toán là mô phỏng | SE-43 |
| 5.17 | Mã QR ở P8 | Ảnh QR giả cố định nằm trong giao diện. Máy chủ không tạo QR | SE-42, SE-43 |
| 5.18 | Hóa đơn | Số hóa đơn cấp khi thanh toán thành công. Không có dòng thuế. Phiếu đã hoàn tiền không xem được hóa đơn | SE-63, SE-62 |
| 5.19 | Phân trang D5b, D5c | 10 dòng mỗi trang, giống D6a | SE-83, SE-85 |
| 5.20 | Phạm vi D5c | Lượt khám có nhập kết quả cận lâm sàng hoặc có ít nhất một ảnh | SE-85 |
| 5.21 | Nội dung trang chủ | Viết trong code giao diện, không gọi API. Trang chủ không có khối bác sĩ hay phòng khám. P0 không có việc máy chủ | SE-74 |
| 5.22 | Nội dung bài viết | Lưu dạng Markdown, giao diện hiển thị bằng `react-markdown` | SE-65, SE-64 |
| 5.23 | Chuyên khoa và bác sĩ | Hai API danh sách này công khai, để P0 và P18 dùng lại được | SE-37 |
| 5.24 | Phiếu chờ thanh toán | Mỗi bệnh nhân có tối đa **1** phiếu chờ thanh toán. Đặt thêm thì trả `TOO_MANY_PENDING`. Phiếu đã quá giờ thì **không thanh toán được**: khung giờ hôm nay đã kết thúc trả `SLOT_PASSED`, ngày khám đã qua trả `DATE_NOT_ALLOWED`, áp dụng cho cả `payment-info` và `pay`. Ở P10, phiếu này nằm trong nhóm Đã qua, ẩn nút "Thanh toán ngay" và chỉ còn "Hủy phiếu" | SE-37, SE-43, SE-52 |
| 5.25 | Điều kiện hủy phiếu | Hủy được khi phiếu ở `PENDING_PAYMENT`, hoặc ở `PAID` và lượt khám đang `WAITING`. Các trường hợp còn lại trả `NOT_CANCELLABLE` | SE-55, SE-54 |
| 5.26 | Nút ở P10 cho "Đã đến" và "Vắng" | "Đã đến": Xem phiếu khám, Xem hóa đơn. "Vắng": Xem hóa đơn, không hoàn tiền | SE-52 |
| 5.27 | Ngày được đổi trạng thái lượt khám | Bác sĩ chỉ đổi được trạng thái của lượt khám **hôm nay**. Ngày khác trả `VALIDATION_ERROR`. Lưu kết quả ở D5 vẫn chuyển lượt khám sang `COMPLETED` với mọi ngày | SE-67, SE-66, SE-69 |
| 5.28 | Đổi ngày tái khám | Chặn gửi trùng theo bộ ba: phiếu, loại email và ngày tái khám. Bác sĩ đổi sang ngày mới thì hệ thống gửi email và tạo thông báo lịch tái khám mới. Email nhắc trước 1 ngày theo ngày mới | SE-69, SE-57, SE-76 |
| 5.29 | Thông tin phòng khám và tài khoản nhận tiền | Lưu thành hằng số trong file cấu hình ở `server/`, không có bảng riêng. Địa chỉ phòng khám dùng địa chỉ UIT | SE-43, SE-45, SE-63 |
| 5.30 | Lịch chọn ngày ở P4 | Từ hôm nay đến hôm nay cộng 30 ngày, tính cả hai đầu, chỉ Thứ 2 đến Thứ 6. Giao diện tự tính để làm mờ các ô ngày không chọn được; máy chủ kiểm lại và trả `DATE_NOT_ALLOWED` | SE-35, SE-34 |
| 5.31 | Giá trị mặc định | `GET /api/doctor/schedule` thiếu `weekStart` thì lấy Thứ 2 của tuần hiện tại. `GET /api/doctor/appointments` thiếu `date` thì lấy hôm nay. `GET /api/appointments` thiếu `status` thì lấy `ALL` | SE-49, SE-51, SE-53 |
| 5.32 | `user.hasProfile` | Bệnh nhân: `true` khi đã có hồ sơ. Bác sĩ: luôn `true` | SE-31 |
| 5.33 | Phiếu đã hủy | `visitStatus` chuyển về `null`, giữ nguyên số thứ tự. Ở P10, phiếu đã hủy vẫn xếp nhóm theo ngày khám (ngày tương lai nằm ở Sắp tới) | SE-55, SE-53 |
| 5.34 | "Bệnh nhân của bác sĩ" | Bệnh nhân có ít nhất một phiếu **đã thanh toán** với bác sĩ đó, kể cả phiếu sau này bị hủy. Dùng cho D6a, D6, D5b và quyền xem ở mục 2 | SE-81, SE-71 |
| 5.35 | Lọc "Hẹn tái khám" | Lượt khám có `followUpDate` từ hôm nay trở đi (D6a, D5c) | SE-81, SE-85 |
| 5.36 | Sửa kết quả khám | Lưu lần đầu tạo thông báo `RESULT_READY`. Sửa lần sau không tạo thêm. Ngày tái khám xử lý theo 5.28 | SE-69, SE-76 |
| 5.37 | Vai trò quản trị viên | Vai trò `ADMIN`. Đăng nhập ở `POST /api/auth/login` như mọi vai trò; giao diện chuyển tới `/admin`. Mọi API `/api/admin/` dùng `requireAuth` và `requireRole('ADMIN')`. Quản trị viên gọi API của bệnh nhân (`/api/me/`, đặt khám) hoặc của bác sĩ (`/api/doctor/`) nhận `FORBIDDEN`. `user.fullName` của quản trị viên là "Quản trị viên", `hasProfile` luôn `true` | SE-96, SE-97 |
| 5.38 | Khóa tài khoản | `User.isActive = false`. Tài khoản bị khóa: `POST /api/auth/login` trả `ACCOUNT_LOCKED` (kiểm mật khẩu trước, sai mật khẩu vẫn trả `INVALID_CREDENTIALS`); `requireAuth` kiểm `isActive` ở mỗi lần gọi, bị khóa thì trả `ACCOUNT_LOCKED` và xóa cookie. Không khóa được tài khoản quản trị (`VALIDATION_ERROR`). Khóa tài khoản bác sĩ thì đặt luôn `isAcceptingBookings = false`; mở khóa không tự bật lại. Khóa không xóa phiếu, hồ sơ hay kết quả khám đã có | SE-96, SE-103, SE-107 |
| 5.39 | Tạm ngưng nhận khám | `Specialty.isActive = false`: khoa không có trong `GET /api/specialties`. `Doctor.isAcceptingBookings = false` hoặc tài khoản bác sĩ bị khóa: bác sĩ không có trong `GET /api/specialties/:id/doctors`. Gọi `GET /api/doctors/:doctorId/slots` hoặc `POST /api/appointments` với bác sĩ hoặc khoa tạm ngưng trả `NOT_ACCEPTING`. Phiếu đã có không đổi: vẫn thanh toán, khám, hủy như thường. Bài viết P18 của khoa tạm ngưng vẫn hiện | SE-96, SE-105, SE-107 |
| 5.40 | Đổi giá khám | Quản trị viên sửa `Specialty.price` ở A4. Giá mới chỉ dùng cho phiếu tạo sau khi lưu; phiếu đã có giữ `Appointment.price` và `Payment.amount`. Ở A6, giao dịch có `amount` khác giá hiện tại của khoa trả `isOldPrice: true` (giao diện hiện "Áp dụng giá cũ") | SE-105, SE-109 |
| 5.41 | Mã phiếu và mã giao dịch | Không thêm cột. Máy chủ tạo khi trả dữ liệu. **Mã phiếu:** `LK-<năm tạo phiếu>-<id phiếu, đủ 6 chữ số>`, ví dụ phiếu `id = 55450` tạo năm 2026 là `LK-2026-055450`. **Mã giao dịch:** `GD-<năm thanh toán>-<id Payment, đủ 6 chữ số>`. Ô tìm nhận đủ mã hoặc chỉ phần số. Nhật ký ghi lượt khám bằng mã phiếu. Số hóa đơn `HD-…` của P17 giữ nguyên | SE-101, SE-109, SE-96 |
| 5.42 | Kỳ thống kê | Ngày tính theo giờ Việt Nam. `WEEK`: Thứ 2 đến Chủ nhật của tuần chứa hôm nay. `NEXT_WEEK`: tuần kế tiếp. `MONTH`: ngày 1 đến ngày cuối của tháng này. `LAST_7_DAYS`: hôm nay và 6 ngày trước. `LAST_30_DAYS`: hôm nay và 29 ngày trước. Năm: 01/01 đến 31/12. `CUSTOM`: `from` đến `to` (`YYYY-MM-DD`, tính cả hai đầu, tối đa 366 ngày). **Kỳ trước:** kỳ liền trước có cùng độ dài; riêng ô Lượt khám theo năm so với cùng kỳ năm trước (01/01 đến cùng ngày). **Thay đổi** = (kỳ này − kỳ trước) / kỳ trước × 100, làm tròn 1 chữ số thập phân; kỳ trước bằng 0 thì trả `null` và giao diện không hiện chip. Tỷ lệ (%) làm tròn 1 chữ số thập phân. Kỳ của A2 tính theo ngày khám; kỳ của A6 tính theo thời điểm thanh toán | SE-99, SE-101, SE-109, SE-111 |
| 5.43 | Định nghĩa số liệu | **Phiếu đã đặt:** phiếu đã từng thanh toán, tức có bản ghi `Payment` (`PAID` hoặc `REFUNDED`). **Lượt khám trong kỳ:** phiếu đã đặt có ngày khám trong kỳ, gồm cả phiếu hủy sau khi thanh toán. **Đã khám:** `visitStatus = COMPLETED`. **Vắng:** `NO_SHOW`. **Đã hủy:** phiếu đã đặt rồi hủy (`status = CANCELLED`). **Chờ khám (A2):** `status = PAID` và `visitStatus` là `WAITING`, `ARRIVED` hoặc `IN_PROGRESS`. **Tái khám:** lượt khám của người bệnh đã có ít nhất một lượt Đã khám ở cùng chuyên khoa, với ngày khám trước ngày của lượt này. **Mới:** các lượt còn lại. **Hồ sơ đã khai:** bản ghi `Patient`. **Chưa khai hồ sơ:** tài khoản `PATIENT` chưa có bản ghi `Patient`. **Hồ sơ mới trong kỳ:** `Patient.createdAt` trong kỳ. **Nhóm tuổi** (tuổi tròn tính đến hôm nay): Dưới 18, 18–30 (18 đến 29), 30–45 (30 đến 44), 45–60 (45 đến 59), Trên 60 (từ 60); thay đổi của từng nhóm so với số hồ sơ của nhóm đó tính đến cuối tháng trước. **Tổng bệnh nhân (A3):** tài khoản `PATIENT`; thay đổi so với số tài khoản 30 ngày trước | SE-99, SE-101, SE-103 |
| 5.44 | Sức chứa | **Bác sĩ đang nhận khám:** `isAcceptingBookings = true` và tài khoản hoạt động. **Sức chứa của kỳ** = số bác sĩ đang nhận khám (tại lúc xem) × 4 khung × số ngày Thứ 2 đến Thứ 6 trong kỳ × 15. Mỗi bác sĩ có 300 chỗ một tuần. **Đã đặt** = số lượt khám trong kỳ (5.43). **Tỷ lệ lấp đầy** = Đã đặt / Sức chứa. Sức chứa kỳ trước tính bằng số bác sĩ đang nhận khám tại lúc xem, vì hệ thống không lưu lịch sử bật, tắt nhận khám | SE-99, SE-107 |
| 5.45 | Nhật ký hoạt động | Hàm `writeAudit(actorUserId, action, targetLabel)` trong `server/src/lib/audit.ts`. Chín hành động, chia ba nhóm: **Tài khoản** gồm `LOGIN` "Đăng nhập" (đăng nhập thành công, mọi vai trò), `LOCK_ACCOUNT` "Khóa tài khoản", `UNLOCK_ACCOUNT` "Mở khóa tài khoản", `CREATE_DOCTOR` "Tạo tài khoản bác sĩ"; **Danh mục** gồm `UPDATE_CATALOG` "Sửa danh mục" (lưu chuyên khoa ở A4, bật hoặc tắt nhận khám của khoa ở A4 hoặc của bác sĩ ở A5; việc tự tắt nhận khám khi khóa bác sĩ không ghi thêm dòng); **Hồ sơ** gồm `CREATE_RECORD` "Tạo hồ sơ khám" (D5 lưu kết quả lần đầu), `UPDATE_RECORD` "Sửa hồ sơ" (D5 lưu từ lần thứ hai), `COMPLETE_RECORD` "Hoàn tất hồ sơ" (lượt khám chuyển sang `COMPLETED` ở D4 hoặc D5), `OPEN_PATIENT_RECORD` "Mở hồ sơ bệnh nhân" (bác sĩ mở D6; mỗi bác sĩ, mỗi bệnh nhân ghi tối đa một dòng trong 10 phút). **Đối tượng (`targetLabel`):** "Tài khoản <email>", "Chuyên khoa <tên>", "Bác sĩ <tên>", "Lượt khám <mã phiếu> · <mã BN>", "Hồ sơ bệnh nhân <mã BN>". Không ghi chẩn đoán, kết quả, đơn thuốc hay dị ứng. Lỗi khi ghi nhật ký không làm hỏng thao tác chính | SE-96, SE-111 |
| 5.46 | Phân trang cổng quản trị | Dạng phân trang như mục 2. A2, A3, A6 và tab Tài khoản của A5: 8 dòng mỗi trang. A7: 10 dòng mỗi trang. Tab Nhận khám của A5 và A4: không phân trang | SE-101, SE-103, SE-107, SE-109, SE-111 |
| 5.47 | Quản trị viên và nội dung lâm sàng | API `/api/admin/` không trả kết quả khám, chẩn đoán, đơn thuốc, ảnh, dị ứng hay tên người bệnh trong danh sách phiếu và giao dịch (chỉ mã người bệnh). Riêng A3 trả họ tên, email, ngày sinh, số điện thoại để quản lý tài khoản | Mọi việc Sprint 3 |
| 5.48 | Tạo tài khoản bác sĩ | `fullName` 2 đến 100 ký tự. `title` là `BS.`, `ThS. BS.` hoặc `TS. BS.`. `email` đúng dạng, chưa dùng (trùng thì `EMAIL_TAKEN`). `tempPassword` từ 6 ký tự (như P1). `specialtyId` phải tồn tại. `room`, `floor` bắt buộc. Tài khoản mới hoạt động và đang nhận khám; `avatarUrl`, `experience`, `tags` để trống (giao diện hiện chữ viết tắt tên). Bác sĩ đăng nhập bằng mật khẩu tạm thời; hệ thống không bắt đổi mật khẩu | SE-107, SE-108 |
| 5.49 | Dữ liệu demo quy mô lớn | Lệnh `npm run seed:demo`, chạy sau `npm run seed`, không xóa dữ liệu mẫu nhỏ. Khoảng 18.500 tài khoản bệnh nhân (khoảng 42 chưa khai hồ sơ, khoảng 7 bị khóa), khoảng 1.350 phiếu đã thanh toán mỗi tuần từ 01/01/2025 đến 30 ngày tới, khoảng 9% vắng hoặc hủy, khoảng 1/3 lượt là tái khám, nhật ký tương ứng. Phân bố tuổi: Trên 60 khoảng 18%, 45–60 khoảng 24%, 30–45 khoảng 27%, 18–30 khoảng 22%, Dưới 18 khoảng 9%. Không khung nào quá 15 phiếu mỗi bác sĩ, không có phiếu Thứ 7, Chủ nhật. Hạt giống ngẫu nhiên cố định; chạy lại không nhân đôi. Dữ liệu sinh thêm không có kết quả khám, đơn thuốc hay ảnh | SE-98, SE-86 |

### Phân công phần dùng chung

| Điểm | Đã chốt |
|---|---|
| API tạo phiếu | SE-37 (Thịnh) làm `POST /api/appointments`. Phần kiểm tra ngày, khung giờ, trùng phiếu và đếm chỗ nằm trong một giao dịch. SE-39 (Thanh Minh) làm sau SE-37 và thêm phần BHYT vào chính API đó: trường `hasInsurance` bắt buộc, được lưu và trả về |
| Nội dung dữ liệu mẫu | Long dựng khung. Thịnh viết 6 chuyên khoa và 12 bác sĩ (SE-37, SE-41); SE-86 nâng lên 30 bác sĩ, 5 người mỗi khoa. Dữ liệu demo quy mô lớn cho cổng quản trị ở SE-98 (xem 5.49). Long viết từ 10 bài viết trở lên (SE-65). Thanh Minh tạo 10 bệnh nhân mẫu có sẵn lịch sử khám, kết quả, đơn thuốc và ảnh, xong trong Sprint 1 để D3 và D6a có dữ liệu (SE-81). **Hạn nộp nội dung dữ liệu mẫu: 06/12/2026, dạng file JSON trong `server/prisma/seed/data/`.** |
| Hàm dùng chung | Nền tảng viết khung chạy được cho `toAppointmentDto`, `createNotification`, `sendEmail` (cùng `toSummary`, `isDoctorsPatient` và `PROVINCES`). Thịnh hoàn thiện `toAppointmentDto` (SE-45) và `sendEmail` (SE-57). Thanh Minh hoàn thiện `createNotification` (SE-76). Các việc khác gọi lại các hàm này, không viết riêng và không đổi chữ ký hàm |
| Tài khoản demo | Bệnh nhân: `benhnhan@serelle.test`. Bác sĩ: `bs.<mã khoa><số>@serelle.test`, số từ 1 đến 5, ví dụ `bs.tieuhoa1@serelle.test`. Quản trị viên: `admin@serelle.test`. Mật khẩu chung: `serelle123` |

## 6. API theo chức năng

Dòng tiêu đề của mỗi chức năng ghi việc Máy chủ làm API và việc Giao diện dùng API. Mọi API cần đăng nhập, trừ những API ghi **Công khai**.

**Dữ liệu một phiếu** (gọi tắt là `Appointment`), dùng chung ở P8, P9, P10 và hộp M6:

`id, status, visitStatus, ticketNumber, date, timeSlot, specialty {id, name}, doctor {id, fullName, title, room, floor}, hasInsurance, price, patient {fullName, patientCode, email, allergyStatus, allergyNote}, clinic {name, address}, payment {method, status, paidAt, refundedAt} hoặc null, invoiceNumber hoặc null, hasResult, createdAt`

### Sprint 1

**P0 · Trang chủ** · Giao diện SE-74 (Pham). Không có API, xem 5.21.

**P1 · Đăng ký và đăng nhập** · Máy chủ SE-31 (Long) · Giao diện SE-30 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `POST /api/auth/register` | email, password | 201 `{ user }`, đặt cookie | `EMAIL_TAKEN` |
| `POST /api/auth/login` | email, password | 200 `{ user }`, đặt cookie | `INVALID_CREDENTIALS` |
| `POST /api/auth/logout` | | 204, xóa cookie | |
| `GET /api/auth/me` | | 200 `{ user }` | `UNAUTHENTICATED` |
| `POST /api/auth/reset-password` · Công khai | email, newPassword | 200 `{ message }` | `NOT_FOUND` |

`user` gồm: `id, email, role, fullName, avatarUrl, hasProfile`.

**P2 · Hồ sơ bệnh nhân** · Máy chủ SE-33 (Thịnh) · Giao diện SE-32 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/me/profile` | | 200 `{ profile }`. Chưa có hồ sơ thì `profile: null` | |
| `PUT /api/me/profile` | fullName, dateOfBirth, gender, phone, provinceCode, ward, street, allergyStatus, allergyNote | 200 `{ profile }` | `VALIDATION_ERROR` |
| `GET /api/locations/provinces` · Công khai | | 200 `[{ code, name }]` | |

`profile` gồm các trường gửi lên, cộng thêm `patientCode`, `email`, `provinceName`.

**P4 · Chọn ngày khám** · Máy chủ SE-35 (Thanh Minh) · Giao diện SE-34 (Mạnh)

Không có API riêng cho dải ngày. Lịch tháng do giao diện tự dựng theo mục 5.30. Chọn ngày xong, giao diện gọi `GET /api/specialties/:id/doctors?date=` (xem P5 bên dưới). Phần máy chủ của P4 là hàm kiểm tra ngày khám dùng chung (trả `DATE_NOT_ALLOWED`) và phần lọc bác sĩ còn lịch theo ngày mà API bác sĩ của P5 gọi.

**P5 · Chuyên khoa, bác sĩ, khung giờ** · Máy chủ SE-37 (Thịnh) · Giao diện SE-36 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/specialties` · Công khai | | 200 `[{ id, name, shortDescription, price, scope, note, doctors: [{ id, fullName, title, room }] }]`, đủ dữ liệu cho hộp M4 | |
| `GET /api/specialties/:id/doctors?date=` · Công khai | | 200 `[{ id, fullName, title, avatarUrl, room, floor, experience, scopeText, tags, price }]`, đủ dữ liệu cho hộp M3. `date` (`YYYY-MM-DD`) là tùy chọn: có `date` thì chỉ trả bác sĩ còn lịch ngày đó (mục 5.5), không có thì trả mọi bác sĩ của khoa | `NOT_FOUND`, `DATE_NOT_ALLOWED` |
| `GET /api/doctors/:doctorId/slots?date=` | | 200 `[{ timeSlot, booked, capacity, remaining, state }]` | `DATE_NOT_ALLOWED` |
| `POST /api/appointments` | doctorId, date, timeSlot, hasInsurance | 201 `Appointment` ở trạng thái chờ thanh toán | `TOO_MANY_PENDING`, `SLOT_FULL`, `DUPLICATE_BOOKING`, `SLOT_PASSED`, `DATE_NOT_ALLOWED`, `PROFILE_REQUIRED` |

**P6 · Bảo hiểm y tế** · Máy chủ SE-39 (Thanh Minh) · Giao diện SE-38 (Long)

Không có API riêng. Trường `hasInsurance` (bắt buộc, `true` hoặc `false`) nằm trong `POST /api/appointments`. Màn xác nhận lấy thông tin người khám từ `GET /api/me/profile`.

**P7 · Giá khám** · Máy chủ SE-41 (Thịnh) · Giao diện SE-40 (Pham)

Không có API riêng. Giá nằm trong `GET /api/specialties` và được chốt vào trường `price` của phiếu lúc đặt.

**P8 · Thanh toán** · Máy chủ SE-43 (Thanh Minh) · Giao diện SE-42 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/appointments/:id/payment-info` | | 200 `{ amount, bankName, accountNumber, accountName, transferContent }` | `NOT_PENDING_PAYMENT`, `SLOT_PASSED`, `DATE_NOT_ALLOWED` |
| `POST /api/appointments/:id/pay` | method | 200 `Appointment` đã thanh toán, có số thứ tự và số hóa đơn | `NOT_PENDING_PAYMENT`, `SLOT_PASSED`, `DATE_NOT_ALLOWED` |

Nút hủy phiếu ở màn này dùng API của P11.

**P9 · Phiếu khám điện tử** · Máy chủ SE-45 (Thịnh) · Giao diện SE-44 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/appointments/:id` | | 200 `Appointment` | `FORBIDDEN`, `NOT_FOUND` |

**D1 · Hồ sơ bác sĩ** · Máy chủ SE-47 (Thanh Minh) · Giao diện SE-46 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/me` | | 200 `{ id, fullName, title, email, avatarUrl, specialty {id, name, price}, room, floor, capacityPerSlot, todayCount }` | `FORBIDDEN` khi không phải bác sĩ |

`todayCount` là số phiếu đã thanh toán hôm nay (5.3), hiện cạnh mục "Lịch hẹn hôm nay" ở sidebar.

**D2 · Lịch làm việc** · Máy chủ SE-49 (Long) · Giao diện SE-48 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/schedule?weekStart=` | `weekStart` là ngày Thứ 2 | 200 `{ weekStart, days: [{ date, total, slots: [{ timeSlot, booked, capacity, state }] }] }` | `VALIDATION_ERROR` |

**D3 · Lịch hẹn hôm nay** · Máy chủ SE-51 (Thịnh) · Giao diện SE-50 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/appointments?date=` | | 200 `{ date, counts: { WAITING, ARRIVED, IN_PROGRESS, COMPLETED, NO_SHOW }, slots: [{ timeSlot, booked, capacity, appointments: [{ id, ticketNumber, patient {id, fullName, patientCode, gender, birthYear, allergyStatus, allergyNote}, hasInsurance, visitStatus }] }] }` | |
| `GET /api/doctor/appointments/:id` | | 200 `{ id, ticketNumber, date, timeSlot, visitStatus, hasInsurance, patient {id, fullName, patientCode, gender, dateOfBirth, phone, allergyStatus, allergyNote}, previousVisit {appointmentId, date, specialty {id, name}, doctorName, summary, images: [{ id, name, url }]} hoặc null }` | `FORBIDDEN`, `NOT_FOUND` |

**D6a · Danh sách bệnh nhân** · Máy chủ SE-81 (Thanh Minh) · Giao diện SE-80 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/patients?q=&filter=&page=` | `filter`: `ALL`, `FOLLOW_UP`, `ALLERGY`, `UNDECLARED` | 200 `{ counts: { all, visitedThisWeek, followUp, allergy, undeclared }, items: [{ id, fullName, patientCode, gender, age, allergyStatus, allergyNote, lastVisitDate, lastSummary, followUpDate }], page, pageSize, total }` | |

Ô tìm kiếm ở thanh trên cùng bên bác sĩ mở trang này kèm tham số `q`.

### Sprint 2

**P10 · Lịch hẹn** · Máy chủ SE-53 (Long) · Giao diện SE-52 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/appointments?status=` | `status`: `ALL`, `PENDING_PAYMENT`, `PAID`, `CANCELLED` | 200 `{ counts: { ALL, PENDING_PAYMENT, PAID, CANCELLED }, today: [Appointment], upcoming: [Appointment], past: [Appointment] }`. `counts` là số trên 4 tab lọc, không phụ thuộc `status`. Máy chủ chia nhóm theo giờ Việt Nam. Nhóm Hôm nay xếp theo khung giờ, Sắp tới xếp ngày gần lên trước, Đã qua xếp ngày mới lên trước | |

**P11 · Hủy phiếu** · Máy chủ SE-55 (Thanh Minh) · Giao diện SE-54 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `POST /api/appointments/:id/cancel` | | 200 `{ appointment, refundAmount }`. `refundAmount` bằng 0 nếu phiếu chưa thanh toán | `NOT_CANCELLABLE` |

**P12 · Email** · Máy chủ SE-57 (Thịnh) · Giao diện SE-56 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `POST /api/appointments/:id/send-reminder` | | 202, gửi ngay email nhắc lịch (nút demo) | `NOT_FOUND` khi phiếu chưa thanh toán hoặc đã hủy |

Các email tự động không có API: xác nhận đặt khám (sau khi thanh toán), xác nhận hủy, nhắc trước ngày khám, nhắc tái khám.

**P12 · Trang Thông báo** · Máy chủ SE-76 (Thanh Minh) · Giao diện SE-75 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/me/notifications` | | 200 `{ unreadCount, upcoming: Appointment hoặc null, items: [{ id, type, title, body, createdAt, isRead, target: { type, id } }] }` | |
| `GET /api/me/notifications/unread-count` | | 200 `{ count }`, dùng cho chuông trên menu | |
| `POST /api/me/notifications/read-all` | | 204, gọi khi mở trang | |

`target.type` là `APPOINTMENT`, `RESULT` hoặc `REMINDER`, để giao diện mở đúng màn.

**P13 · Kết quả khám** · Máy chủ SE-59 (Thịnh) · Giao diện SE-58 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/me/exam-results` | | 200 `[{ appointmentId, date, specialty {id, name}, doctorName, summary, imageCount, medicationCount }]`, ngày mới lên trước | |
| `GET /api/me/exam-results/:appointmentId` | | 200 `{ appointmentId, date, timeSlot, specialty {id, name}, doctor {id, fullName, title, room}, resultText, labResults, images: [{ id, name, fileName, size, url }], prescription: [{ id, name, dosage, instructions }], followUpDate }` | `NOT_FOUND` |
| `GET /api/files/exam-images/:imageId` | | Tệp ảnh JPG | `FORBIDDEN` |

Endpoint `GET /api/files/exam-images/:imageId` do `SE-59` (module `p13-exam-results`, khớp `server/src/app.ts`) triển khai duy nhất và kiểm tra quyền cho cả bệnh nhân lẫn bác sĩ theo 5.9 và 5.34. `SE-69` (D5) chỉ gọi/hiển thị URL ảnh, không khai báo lại route này.

**P15 · Nhắc uống thuốc** · Máy chủ SE-61 (Thanh Minh) · Giao diện SE-60 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/me/medication-reminders` | | 200 `{ latestPrescription: { appointmentId, date, items: [{ id, name, dosage, instructions }] } hoặc null, items: [{ id, time, enabled, medications: [{ name, dosage, instructions }], appointmentId }] }` | |
| `POST /api/me/medication-reminders` | appointmentId, time (`"08:00"`), prescriptionItemIds | 201 lịch nhắc | `VALIDATION_ERROR` |
| `PATCH /api/me/medication-reminders/:id` | enabled | 200 lịch nhắc | `NOT_FOUND` |
| `DELETE /api/me/medication-reminders/:id` | | 204 | `NOT_FOUND` |
| `POST /api/me/medication-reminders/send-test` | | 202, gửi ngay một email liệt kê thuốc của mọi lịch nhắc đang bật (nút demo cuối thẻ) | `NOT_FOUND` khi chưa có lịch nhắc nào đang bật |

**P17 · Hóa đơn** · Máy chủ SE-63 (Thanh Minh) · Giao diện SE-62 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/appointments/:id/invoice` | | 200 `{ invoiceNumber, issuedDate, seller {name, address, email}, buyer {fullName, patientCode, email}, paymentMethod, items: [{ description, amount }], total }` | `NOT_FOUND` khi phiếu chưa thanh toán hoặc đã hoàn tiền |
| `GET /api/appointments/:id/invoice.pdf` | | Tệp PDF, tên dạng `HD-2026-000131.pdf` | `NOT_FOUND` |

**P18 · Bài viết** · Máy chủ SE-65 (Long) · Giao diện SE-64 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/articles?specialtyId=` · Công khai | | 200 `{ counts: { all, bySpecialty: [{ specialtyId, count }] }, items: [{ id, slug, title, excerpt, coverImageUrl, specialty {id, name}, readingMinutes, publishedAt, isFeatured }] }`. `counts` luôn tính trên toàn bộ bài viết, không phụ thuộc `specialtyId` | |
| `GET /api/articles/:slug` · Công khai | | 200 bài viết, có thêm `content` (Markdown), `specialty {id, name, price, doctors: [{ id, fullName, title, avatarUrl }]}` cho khối đặt lịch cuối bài, và `relatedArticles`: tối đa 3 bài, ưu tiên cùng chuyên khoa (mới nhất trước), nếu thiếu thì bù bài mới nhất của chuyên khoa khác, không lặp lại chính bài đang xem | `NOT_FOUND` |

**D4 · Trạng thái lượt khám** · Máy chủ SE-67 (Thanh Minh) · Giao diện SE-66 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `PATCH /api/doctor/appointments/:id/visit-status` | visitStatus | 200 `{ id, visitStatus }` | `FORBIDDEN`. Phiếu chưa thanh toán, đã hủy hoặc không phải ngày hôm nay thì trả `VALIDATION_ERROR` |

**D5 · Nhập kết quả khám** · Máy chủ SE-69 (Thịnh) · Giao diện SE-68 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/appointments/:id/exam-result` | | 200 `ExamResult`. Chưa lưu lần nào thì các trường nội dung rỗng, `images` vẫn có ảnh đã tải | `FORBIDDEN` |
| `PUT /api/doctor/appointments/:id/exam-result` | resultText (bắt buộc), labResults, prescription: [{ name, dosage, instructions }], followUpDate | 200 `ExamResult`. Lượt khám chuyển sang `COMPLETED` | `VALIDATION_ERROR`, `FORBIDDEN` |
| `POST /api/doctor/appointments/:id/images` | Tệp ảnh ở trường `images`, chọn được nhiều tệp | 201 `[{ id, name, fileName, size, url }]` | `FILE_INVALID` |
| `DELETE /api/doctor/appointments/:id/images/:imageId` | | 204 | `NOT_FOUND` |

`ExamResult`: `{ appointmentId, resultText, labResults, followUpDate, prescription: [{ id, name, dosage, instructions }], images: [{ id, name, fileName, size, url }], createdAt, updatedAt }`. `createdAt` là `null` khi chưa lưu lần nào.

Mọi API của D5 chỉ dùng với phiếu đã thanh toán của chính bác sĩ đó; phiếu chờ thanh toán hoặc đã hủy trả `VALIDATION_ERROR`. `followUpDate` phải sau ngày khám, rơi vào Thứ 2 đến Thứ 6 và không quá 180 ngày. `prescription` gửi lên thay toàn bộ đơn cũ.

Ảnh được tải lên ngay khi chọn, đúng như khung D5 hiện tên tệp và dung lượng. Cột phải của D5 (lần khám trước) lấy từ `GET /api/doctor/appointments/:id` của D3. Route phục vụ tệp ảnh `GET /api/files/exam-images/:imageId` do `SE-59` (`p13-exam-results`) triển khai; `SE-69` chỉ trả URL và không đăng ký lại route này.

**D6 · Hồ sơ bệnh nhân** · Máy chủ SE-71 (Thịnh) · Giao diện SE-70 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/patients/:patientId` | | 200 `{ patient {id, fullName, patientCode, gender, dateOfBirth, age, phone, email, address, allergyStatus, allergyNote}, latestPrescription {appointmentId, date, items} hoặc null, history: [{ appointmentId, date, specialty {id, name}, doctorName, isMine, summary, resultText, labResults, followUpDate, imageCount }], prescriptions: [{ appointmentId, date, doctorName, items: [{ name, dosage, instructions }] }], images: [{ id, name, url, size, date, appointmentId }], todayAppointment {id, ticketNumber, date, timeSlot, room, specialty {id, name}, hasInsurance, visitStatus} hoặc null }`. `prescriptions` và `images` dùng cho hai tab Đơn thuốc và Ảnh kết quả; `address` là chuỗi đã ghép 3 cấp | `FORBIDDEN` khi bệnh nhân chưa từng có lịch hẹn với bác sĩ này |

**D5b · Đơn thuốc đã kê** · Máy chủ SE-83 (Thịnh) · Giao diện SE-82 (Mạnh)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/prescriptions?q=&filter=&page=` | `filter`: `ALL`, `ALLERGY` | 200 `{ counts: { all, allergy }, items: [{ appointmentId, date, patient {id, fullName, patientCode, allergyStatus, allergyNote}, summary, medications: [{ name, dosage, instructions }] }], page, pageSize, total }` | |

**D5c · Kết quả cận lâm sàng** · Máy chủ SE-85 (Thịnh) · Giao diện SE-84 (Pham)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/doctor/lab-results?filter=&page=` | `filter`: `ALL`, `HAS_IMAGES`, `FOLLOW_UP` | 200 `{ counts: { all, hasImages, followUp }, items: [{ appointmentId, date, patient {id, fullName, patientCode}, labResults, images: [{ id, name, url, size }], followUpDate }], page, pageSize, total }` | |


### Sprint 3 · Cổng quản trị

Mọi API dưới đây cần vai trò `ADMIN` (5.37); bệnh nhân hoặc bác sĩ gọi nhận `FORBIDDEN`. Tham số kỳ theo 5.42, định nghĩa số liệu theo 5.43, 5.44. Trường `...Change` là phần trăm thay đổi so với kỳ trước, có thể `null`.

**A0 · Nền tảng** · Máy chủ SE-96 (Long) · Giao diện SE-97 (Long) · Dữ liệu demo SE-98 (Long)

Không có API riêng. Sửa `POST /api/auth/login`, `requireAuth` (5.38), `GET /api/specialties`, `GET /api/specialties/:id/doctors`, `GET /api/doctors/:doctorId/slots`, `POST /api/appointments` (5.39) và gắn `writeAudit()` vào P1, D4, D5, D6 (5.45).

**A1 · Tổng quan** · Máy chủ SE-99 (Long) · Giao diện SE-100 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/stats/capacity?period=` | `period`: `WEEK` (mặc định), `MONTH` | 200 `{ from, to, booked, capacity, rate, bookedChange, capacityChange, acceptingDoctors }` | `VALIDATION_ERROR` |
| `GET /api/admin/stats/patients?period=` | `period`: `LAST_7_DAYS` (mặc định), `LAST_30_DAYS` | 200 `{ totalProfiles, newProfiles }` | `VALIDATION_ERROR` |
| `GET /api/admin/stats/return-rate?period=` | `period`: `LAST_7_DAYS` (mặc định), `LAST_30_DAYS` | 200 `{ returnVisits, totalVisits, rate, updatedAt }` | `VALIDATION_ERROR` |
| `GET /api/admin/stats/visits-by-month?year=` | `year`: mặc định năm nay | 200 `{ year, months: [{ month, completed, cancelled }], totalCompleted, totalCancelled, completedChange, cancelledChange }`. Đủ 12 tháng; tháng chưa tới trả 0 | `VALIDATION_ERROR` |
| `GET /api/admin/stats/visits-by-specialty?period=` | `period`: `LAST_7_DAYS` (mặc định), `LAST_30_DAYS` | 200 `[{ specialtyId, name, booked, completed }]`, đủ 6 khoa | `VALIDATION_ERROR` |
| `GET /api/admin/stats/upcoming?period=` | `period`: `WEEK` (mặc định, từ hôm nay đến Chủ nhật), `NEXT_WEEK` | 200 `[{ doctor {id, fullName, title}, specialty {id, name}, date, count }]`, tối đa 3 dòng, theo ngày tăng dần rồi số phiếu giảm dần. `count` là số phiếu `PAID` chưa hủy | `VALIDATION_ERROR` |
| `GET /api/admin/stats/patients-by-week?weeks=` | `weeks`: `6` (mặc định) hoặc `12`, tính cả tuần này | 200 `[{ weekStart, newVisits, returnVisits }]` | `VALIDATION_ERROR` |
| `GET /api/admin/stats/age-groups` | | 200 `[{ group, count, percent, change }]`, `group` là `OVER_60`, `45_60`, `30_45`, `18_30`, `UNDER_18` | |

**A2 · Lịch đặt khám** · Máy chủ SE-101 (Long) · Giao diện SE-102 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/appointments?status=&period=&from=&to=&specialtyId=&doctorId=&q=&sort=&order=&page=` | `status`: `ALL` (mặc định), `WAITING`, `COMPLETED`, `CANCELLED`, `NO_SHOW`. `period`: `WEEK` (mặc định), `MONTH`, `CUSTOM`. `q`: mã phiếu hoặc mã người bệnh. `sort`: `code` (mặc định), `date`, `specialty`, `doctor`, `patientCode`, `price`, `status`. `order`: `desc` (mặc định), `asc` | 200 `{ summary { from, to, total, totalChange, waiting, completed, noShowOrCancelled }, items: [{ id, code, date, timeSlot, specialty {id, name}, doctor {id, fullName, title}, patientCode, price, status }], page, pageSize, total }`. `status` của dòng: `WAITING`, `ARRIVED`, `IN_PROGRESS`, `COMPLETED`, `NO_SHOW`, `CANCELLED`. `summary` tính theo kỳ, chuyên khoa, bác sĩ đang lọc, không theo `status` và `q` | `VALIDATION_ERROR` |

**A3 · Bệnh nhân** · Máy chủ SE-103 (Long) · Giao diện SE-104 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/patients?status=&profile=&q=&page=` | `status`: `ALL`, `ACTIVE`, `LOCKED`. `profile`: `ALL`, `DECLARED`, `UNDECLARED`. `q`: tên, email hoặc mã người bệnh | 200 `{ summary { total, totalChange, active, locked, undeclared }, items: [{ userId, email, fullName, patientCode, dateOfBirth, phone, registeredAt, isActive }], page, pageSize, total }`. Tài khoản chưa khai hồ sơ có `fullName`, `patientCode`, `dateOfBirth`, `phone` là `null`. Mới đăng ký ở trên | `VALIDATION_ERROR` |
| `PATCH /api/admin/users/:userId/lock` | `{ locked: true \| false }` | 200 `{ userId, isActive, isAcceptingBookings }` (`isAcceptingBookings` chỉ có với bác sĩ). Dùng chung cho A3 và A5 | `VALIDATION_ERROR`, `NOT_FOUND` |

**A4 · Chuyên khoa** · Máy chủ SE-105 (Long) · Giao diện SE-106 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/specialties?accepting=` | `accepting`: `ALL` (mặc định), `ACTIVE`, `PAUSED` | 200 `{ summary { activeSpecialties, totalSpecialties, acceptingDoctors, totalDoctors, minPrice, maxPrice }, items: [{ id, name, shortDescription, note, price, doctorCount, isActive }] }` | `VALIDATION_ERROR` |
| `PATCH /api/admin/specialties/:id` | Một phần của `{ name, shortDescription, note, price, isActive }`. `name` không rỗng, không trùng khoa khác; `price` là số nguyên từ 1.000 đến 10.000.000 | 200 một `item` như trên | `VALIDATION_ERROR`, `NOT_FOUND` |

**A5 · Bác sĩ** · Máy chủ SE-107 (Long) · Giao diện SE-108 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/doctors?status=&accepting=&specialtyId=&q=&page=` | `status`: `ALL`, `ACTIVE`, `LOCKED`. `accepting`: `ALL`, `ACCEPTING`, `PAUSED`. `q`: họ tên, email hoặc phòng. Có `page` thì 8 dòng mỗi trang (tab Tài khoản); không có `page` thì trả tất cả (tab Nhận khám) | 200 `{ summary { total, specialtyCount, active, locked, accepting, paused, pausedLocked, weeklyCapacity }, items: [{ doctorId, userId, fullName, title, email, avatarUrl, specialty {id, name}, room, floor, experience, createdAt, isActive, isAcceptingBookings }], page, pageSize, total }` | `VALIDATION_ERROR` |
| `POST /api/admin/doctors` | `{ fullName, title, email, tempPassword, specialtyId, room, floor }` (5.48) | 201 một `item` như trên | `VALIDATION_ERROR`, `EMAIL_TAKEN` |
| `PATCH /api/admin/doctors/:id/accepting` | `{ isAcceptingBookings }`. Bác sĩ đang bị khóa không bật được | 200 một `item` như trên | `VALIDATION_ERROR`, `NOT_FOUND` |

Khóa và mở khóa bác sĩ dùng `PATCH /api/admin/users/:userId/lock` của A3.

**A6 · Thanh toán** · Máy chủ SE-109 (Long) · Giao diện SE-110 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/payments?status=&period=&from=&to=&specialtyId=&q=&sort=&order=&page=` | `status`: `ALL` (mặc định), `PAID`, `REFUNDED`. `period`: `WEEK` (mặc định), `MONTH`, `CUSTOM`, tính theo `paidAt`. `q`: mã giao dịch hoặc mã phiếu. `sort`: `code` (mặc định), `paidAt`, `appointmentCode`, `specialty`, `patientCode`, `amount`, `status`. `order`: `desc` (mặc định), `asc` | 200 `{ summary { netRevenue, netRevenueChange, paidCount, paidRate, refundedCount, refundedRate, refundedAmount }, items: [{ id, code, paidAt, appointmentCode, specialty {id, name}, patientCode, amount, status, isOldPrice }], page, pageSize, total }`. `netRevenue` = tổng `amount` trong kỳ trừ tổng `amount` đã hoàn. `summary` tính theo kỳ và chuyên khoa đang lọc | `VALIDATION_ERROR` |

**A7 · Nhật ký hoạt động** · Máy chủ SE-111 (Long) · Giao diện SE-112 (Long)

| API | Gửi lên | Trả về | Lỗi riêng |
|---|---|---|---|
| `GET /api/admin/audit-logs?group=&period=&from=&to=&actorUserId=&page=` | `group`: `ALL` (mặc định), `ACCOUNT`, `RECORD`, `CATALOG`. `period`: `TODAY`, `LAST_7_DAYS` (mặc định), `CUSTOM` | 200 `{ items: [{ id, createdAt, actor { userId, name, role, subtitle }, action, targetLabel }], page, pageSize, total }`, mới nhất ở trên. `subtitle`: "Quản trị hệ thống", "Bác sĩ · <khoa>" hoặc "Bệnh nhân · <mã BN>" | `VALIDATION_ERROR` |
| `GET /api/admin/audit-logs/actors` | | 200 `[{ userId, name, role }]`: quản trị viên và mọi bác sĩ | |
