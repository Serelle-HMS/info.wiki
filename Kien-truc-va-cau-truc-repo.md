# Kiến trúc và cấu trúc repo

## Công nghệ đã chốt

| Lớp | Công nghệ |
|---|---|
| Ngôn ngữ | TypeScript |
| Giao diện | React |
| Máy chủ | Node.js 26 LTS |
| Cơ sở dữ liệu | PostgreSQL 19 |

## Kiến trúc tổng quan

```
Trình duyệt (React)  <-->  API (Node.js, TypeScript)  <-->  PostgreSQL
                                   |
                                   +--> Gửi email (SMTP)
                                   +--> Tác vụ nền: nhắc lịch khám, nhắc uống thuốc
                                   +--> Lưu ảnh JPG của kết quả khám
                                   +--> Tạo file hóa đơn
```

- Giao diện React chỉ nói chuyện với API, theo [[Quy ước API|Quy-uoc-API]].
- API xử lý nghiệp vụ và đọc ghi PostgreSQL.
- Email xác nhận và email nhắc lịch (P12, P15) do API gửi, phần nhắc theo giờ chạy bằng tác vụ nền.
- Ảnh JPG của kết quả khám (P13, D5) được lưu thành file, database chỉ lưu đường dẫn.
- File hóa đơn (P17) do API tạo ra, ghi đúng tên bệnh nhân và số tiền.

## Bộ công cụ

Bộ công cụ được chọn theo hướng **đơn giản, dễ học**, vì từ 27/11 đến hạn 21/12/2026 cả nhóm chỉ có khoảng 3 tuần.

| Hạng mục | Công cụ | Lý do |
|---|---|---|
| Khung máy chủ | Express | Ít khái niệm, học nhanh, tài liệu và ví dụ nhiều |
| Truy vấn database | Prisma | Khai báo bảng trong một file, có migration và kiểu TypeScript, dễ viết file dữ liệu mẫu |
| Xác thực | JWT lưu trong cookie httpOnly, mật khẩu băm bằng bcrypt | Đủ cho hai vai trò, không cần lưu phiên ở máy chủ |
| Dựng giao diện | React với Vite | Khởi động nhanh, cấu hình ít |
| Thư viện giao diện | Tailwind CSS | Khai báo bộ màu Giấy và mực, kiểu chữ và bo góc thành theme dùng chung, theo [[Thiết kế giao diện\|Thiet-ke-giao-dien]] |
| Icon | lucide-react | Cùng bộ icon Lucide dùng trong Figma |
| Hiển thị bài viết (P18) | react-markdown | Hiển thị nội dung bài viết lưu dạng Markdown |
| Gửi email | Nodemailer | Phổ biến, đơn giản. Dùng một Gmail riêng của nhóm qua mật khẩu ứng dụng (App Password); trong lúc phát triển cục bộ dùng Mailpit |
| Tác vụ nền (nhắc lịch, nhắc thuốc) | node-cron | Đủ cho quy mô này, chạy chung với máy chủ |
| Lưu ảnh JPG kết quả khám | Tải file lên thư mục trên máy chủ (multer), database lưu đường dẫn | Đơn giản, không cần dịch vụ ngoài |
| Tạo file hóa đơn PDF | PDFKit. Cần nhúng một font hỗ trợ tiếng Việt có dấu | Tạo PDF bằng code, ghi đúng tên và số tiền |
| Kiểm thử tự động | Vitest | Cùng hệ với Vite. Thực hiện sau |

## Cấu trúc repo

Repo `web` chia thành hai thư mục `client/` (React, Vite) và `server/` (Express, Prisma), kèm `package.json` ở gốc có lệnh `npm run dev` chạy cả hai (xem [[Danh sách API|Danh-sach-API]] mục 1):

```text
web/
├── client/
│   └── src/
│       ├── api/          # Fetch client (cookie), types.ts và mocks/ (VITE_USE_MOCKS)
│       ├── components/   # Component dùng chung theo Figma Foundations & Components
│       ├── contexts/     # Trạng thái đăng nhập (AuthContext)
│       ├── lib/          # rules.ts, labels.ts, errorMessages.ts, time.ts
│       ├── pages/        # Màn hình theo chức năng và _template/ExamplePage.tsx
│       └── routes.tsx    # Bảng định tuyến P0..D5c và phân quyền
├── server/
│   ├── prisma/
│   │   ├── schema.prisma # 13 bảng dữ liệu chính
│   │   ├── migrations/   # Migration khởi tạo
│   │   └── seed/         # Khung seed đọc từ thư mục data/*.json
│   ├── uploads/          # Ảnh JPG kết quả khám (KHÔNG phục vụ static)
│   └── src/
│       ├── config/       # Hằng số phòng khám, ngân hàng (clinic.ts) và rules.ts
│       ├── data/         # provinces.ts (34 tỉnh/thành sau sắp xếp 2025)
│       ├── jobs/         # Khởi tạo node-cron
│       ├── lib/          # prisma, auth, errors, pagination, time, mailer, dto, notify, email, summary, access
│       ├── middlewares/  # requireAuth, requireRole, validate (Zod), errorHandler
│       └── modules/      # _template/ và thư mục theo mã chức năng (p1-auth .. d6a-patients)
├── .github/              # CI workflow (Node 26 + PostgreSQL 19), PR template, CODEOWNERS
├── .env.example
├── .nvmrc                # 26
└── package.json
```

Mã nguồn nằm ở repo **`web`** trong tổ chức Serelle-HMS, tạo ngày 25/11/2026. Repo `info` chỉ dùng cho wiki và README của nhóm.
