# Hướng dẫn chạy dự án

Hướng dẫn cài đặt và chạy dự án **SERELLE** trên máy cá nhân. Mã nguồn nằm ở repo `web` trong tổ chức Serelle-HMS. Dự án **không dùng Docker**.

## 1. Yêu cầu môi trường

- **Node.js 22 LTS** (kèm `npm`), phiên bản được ghi sẵn trong file `.nvmrc` ở gốc repo.
- **PostgreSQL 16 trở lên** cài trực tiếp trên máy cá nhân (mỗi thành viên dùng database cục bộ trên máy mình, không dùng chung).
- **Mailpit** (bản chạy trực tiếp, không cần Docker) để xem email thử khi phát triển: tải tại [github.com/axllent/mailpit/releases](https://github.com/axllent/mailpit/releases) (hoặc trên Windows cài qua `winget install axllent.mailpit`).

## 2. Lấy mã nguồn và cài đặt

```bash
git clone https://github.com/Serelle-HMS/web.git
cd web
npm install
```

## 3. Cấu hình biến môi trường

Sao chép file mẫu `.env.example` thành `.env` ở thư mục gốc của repo (`.env` đã nằm trong `.gitignore`, không commit lên Git):

```bash
cp .env.example .env
```

*(Trên Windows PowerShell có thể dùng `Copy-Item .env.example .env`.)*

Mở file `.env` và sửa `DATABASE_URL` theo tài khoản/mật khẩu PostgreSQL trên máy bạn:

```env
DATABASE_URL="postgresql://postgres:<mật_khẩu_của_bạn>@localhost:5432/serelle?schema=public"
JWT_SECRET="change-me-to-a-long-random-secret"
SMTP_HOST="localhost"
SMTP_PORT=1025
SMTP_USER=""
SMTP_PASS=""
TZ="Asia/Ho_Chi_Minh"
PORT=3000
```

Tạo database trống tên `serelle` trong PostgreSQL (bằng pgAdmin hoặc lệnh `psql`):

```sql
CREATE DATABASE serelle;
```

## 4. Khởi tạo bảng và nạp dữ liệu mẫu

Chạy từ thư mục gốc của repo:

```bash
npx prisma migrate dev
npm run seed
```

- `npx prisma migrate dev`: tạo toàn bộ 13 bảng theo `server/prisma/schema.prisma` và sinh Prisma Client.
- `npm run seed`: đọc các file JSON trong `server/prisma/seed/data/` để nạp 6 chuyên khoa, 12 bác sĩ và tài khoản bệnh nhân mẫu. Có thể chạy lại nhiều lần không bị trùng dữ liệu.

## 5. Chạy Mailpit, API và giao diện

Mở một cửa sổ terminal riêng chạy Mailpit (nếu đang test gửi email):

```bash
mailpit
```

- Cổng SMTP nhận mail thử: `localhost:1025`
- Giao diện xem hộp thư thử: `http://localhost:8025`

Ở cửa sổ terminal trong thư mục repo `web`, chạy đồng thời cả máy chủ API và giao diện:

```bash
npm run dev
```

- Giao diện (Vite + React): `http://localhost:5173`
- Máy chủ API (Express): `http://localhost:3000`
- Mọi đường dẫn `/api/*` gọi từ cổng `5173` được Vite tự động chuyển tiếp sang cổng `3000`.

## 6. Tài khoản mẫu để đăng nhập

Mở `http://localhost:5173/dang-nhap` và dùng mật khẩu chung **`serelle123`**:

| Vai trò | Email | Ghi chú |
|---|---|---|
| Bệnh nhân | `benhnhan@serelle.test` | Đã có sẵn hồ sơ mẫu `BN000001` (Nguyễn Thị Hoa) |
| Bác sĩ (Tiêu hóa) | `bs.tieuhoa1@serelle.test`, `bs.tieuhoa2@serelle.test` | BS. Nguyễn Văn An, BS. Trần Thị Bình |
| Bác sĩ (Nội tiết) | `bs.noitiet1@serelle.test`, `bs.noitiet2@serelle.test` | |
| Bác sĩ (Da liễu) | `bs.dalieu1@serelle.test`, `bs.dalieu2@serelle.test` | |
| Bác sĩ (Tai mũi họng) | `bs.taimuihong1@serelle.test`, `bs.taimuihong2@serelle.test` | |
| Bác sĩ (Mắt) | `bs.mat1@serelle.test`, `bs.mat2@serelle.test` | |
| Bác sĩ (Thần kinh) | `bs.thankinh1@serelle.test`, `bs.thankinh2@serelle.test` | |

## 7. Các lệnh kiểm tra trước khi commit

Husky và `lint-staged` tự chạy ESLint + Prettier khi bạn `git commit`. Bạn cũng có thể chạy thủ công:

```bash
npm run lint
npm run format:check
npm run build
```

## 8. Các lỗi thường gặp

- **`P1000` / `password authentication failed` khi chạy `prisma migrate dev`:** Kiểm tra lại tên user, mật khẩu và cổng PostgreSQL trong `DATABASE_URL` ở file `.env`.
- **`database "serelle" does not exist`:** Cần tạo database `serelle` trong PostgreSQL trước khi chạy migrate.
- **`EADDRINUSE` ở cổng `3000` hoặc `5173`:** Đóng tiến trình đang chiếm cổng cũ rồi chạy lại `npm run dev`.
- **Không gửi được email thử (`ECONNREFUSED 127.0.0.1:1025`):** Đảm bảo đã bật `mailpit` trước khi thử tính năng gửi email.
