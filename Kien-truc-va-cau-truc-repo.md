# Kiến trúc và cấu trúc repo

## Công nghệ đã chốt

| Lớp | Công nghệ |
|---|---|
| Ngôn ngữ | TypeScript |
| Giao diện | React |
| Máy chủ | Node.js |
| Cơ sở dữ liệu | PostgreSQL |

## Kiến trúc tổng quan (đề xuất)

```
Trình duyệt (React)  <-->  API (Node.js, TypeScript)  <-->  PostgreSQL
                                   |
                                   +--> Gửi email (SMTP)
                                   +--> Tác vụ nền: nhắc lịch khám, nhắc uống thuốc
                                   +--> Lưu ảnh JPG của kết quả khám
                                   +--> Tạo file hóa đơn
```

- Giao diện React chỉ nói chuyện với API, theo [[Quy ước API|Quy-uoc-API]].
- API xử lý nghiệp vụ, đọc ghi PostgreSQL theo [[Thiết kế database sơ bộ|Thiet-ke-database-so-bo]].
- Email xác nhận và email nhắc lịch (P12, P15) do API gửi, phần nhắc theo giờ chạy bằng tác vụ nền.
- Ảnh JPG của kết quả khám (P13, D5) được lưu thành file, database chỉ lưu đường dẫn.
- File hóa đơn (P17) do API tạo ra, ghi đúng tên bệnh nhân và số tiền.

## Bộ công cụ (nhóm trưởng đã duyệt)

Bộ công cụ được chọn theo hướng **đơn giản, dễ học**, vì từ 27/11 đến hạn 13/12 cả nhóm chỉ có chưa đầy 3 tuần. Nhóm trưởng đã duyệt toàn bộ các mục dưới đây ngày 25/11/2026. Nhóm trưởng khởi tạo nền tảng nên nếu cần đổi mục nào thì trang này được sửa lại.

| Hạng mục | Đề xuất | Lý do | Phương án khác |
|---|---|---|---|
| Khung máy chủ | Express | Ít khái niệm, học nhanh, tài liệu và ví dụ nhiều | NestJS: có sẵn cấu trúc nhưng cần thời gian làm quen |
| Truy vấn database | Prisma | Khai báo bảng trong một file, có migration và kiểu TypeScript, dễ viết file dữ liệu mẫu | TypeORM, viết SQL trực tiếp |
| Xác thực | JWT lưu trong cookie httpOnly, mật khẩu băm bằng bcrypt | Đủ cho hai vai trò, không cần lưu phiên ở máy chủ | Phiên (session) |
| Dựng giao diện | React với Vite | Khởi động nhanh, cấu hình ít | Next.js (nặng hơn nhu cầu) |
| Thư viện giao diện | Tailwind CSS | Dễ đặt màu chủ đạo xanh lá sáng thành màu dùng chung | MUI, Ant Design: có sẵn nhiều thành phần nhưng khó tùy biến |
| Gửi email | Nodemailer | Phổ biến, đơn giản. Nhóm chưa có tài khoản email để gửi thật. Trong lúc chờ có thể dùng hộp thư thử chạy trên máy, ví dụ Mailpit | Dịch vụ gửi email có trả phí |
| Tác vụ nền (nhắc lịch, nhắc thuốc) | node-cron | Đủ cho quy mô này, chạy chung với máy chủ | Hàng đợi như BullMQ (thừa) |
| Lưu ảnh JPG kết quả khám | Tải file lên thư mục trên máy chủ (multer), database lưu đường dẫn | Đơn giản, không cần dịch vụ ngoài | Lưu trên dịch vụ đám mây |
| Tạo file hóa đơn PDF | PDFKit. Cần nhúng một font hỗ trợ tiếng Việt có dấu | Tạo PDF bằng code, ghi đúng tên và số tiền | Tạo từ trang HTML |
| Kiểm thử tự động | Vitest | Cùng hệ với Vite. Nhóm trưởng làm sau | Jest |

## Cấu trúc repo (đề xuất, chưa tạo)

Nhóm trưởng sẽ quyết cấu trúc thư mục khi dựng nền tảng, trang này sửa theo sau.

Mã nguồn nằm ở repo **`web`** trong tổ chức Serelle-HMS, nhóm vừa tạo ngày 25/11/2026. Một repo chứa cả hai phần:

```
client/    Giao diện React
server/    API Node.js
docs/      Tài liệu bổ sung
```

Repo `info` chỉ dùng cho wiki và README của nhóm.
