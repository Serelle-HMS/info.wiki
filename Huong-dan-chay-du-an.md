# Hướng dẫn chạy dự án

Hướng dẫn cài đặt và chạy dự án **SERELLE** trên máy cá nhân. Mã nguồn nằm ở repo `web` trong tổ chức Serelle-HMS. Dự án **không dùng Docker**.

## 1. Yêu cầu môi trường

- **Node.js 26 LTS** (kèm `npm`), phiên bản được ghi sẵn trong file `.nvmrc` ở gốc repo.
- **PostgreSQL 19** cài trực tiếp trên máy cá nhân (bản thống nhất chung của cả nhóm; mỗi thành viên dùng database cục bộ trên máy mình, không dùng chung).
- **Mailpit** (bản chạy trực tiếp, không cần Docker) để xem email thử khi phát triển: tải tại [github.com/axllent/mailpit/releases](https://github.com/axllent/mailpit/releases) (giải nén `mailpit.exe` vào thư mục nằm trong `PATH` hoặc cài qua `winget install axllent.mailpit`).

## 2. Lấy mã nguồn và cài đặt

```bash
git clone https://github.com/Serelle-HMS/web.git
cd web
npm ci
```

*(Lệnh `npm ci` tự chạy `postinstall` để sinh Prisma Client và cài git hook Husky.)*

## 3. Tạo database `serelle` trong PostgreSQL 19

### Tạo database bằng pgAdmin

1. Mở **pgAdmin 4** và kết nối vào server **PostgreSQL 19** cục bộ.
2. Trong cây thư mục bên trái, mở **Databases** → nhấp chuột phải vào database **`postgres`** → chọn **Query Tool**.
3. Chạy câu lệnh:

```sql
CREATE DATABASE serelle;
```

*(Hoặc chạy tương đương qua terminal `psql -U postgres -c "CREATE DATABASE serelle;"`.)*

### Cách đặt lại mật khẩu user `postgres` nếu lỡ quên (Windows)

1. Mở file `C:\Program Files\PostgreSQL\19\data\pg_hba.conf` bằng trình soạn thảo chạy với quyền Administrator.
2. Tại các dòng kết nối cục bộ (`127.0.0.1/32` và `::1/128`), tạm đổi cột phương thức xác thực từ `scram-sha-256` sang `trust`, sau đó lưu file.
3. Mở **Services** (`services.msc`), tìm dịch vụ **`postgresql-x64-19`** và bấm **Restart**.
4. Mở terminal và đổi mật khẩu (không cần nhập mật khẩu cũ):
   ```bash
   "C:\Program Files\PostgreSQL\19\bin\psql.exe" -U postgres -c "ALTER USER postgres WITH PASSWORD 'mat_khau_moi';"
   ```
5. Mở lại `pg_hba.conf`, đổi phương thức xác thực từ `trust` về lại **`scram-sha-256`** và lưu file.
6. **Restart** lại dịch vụ **`postgresql-x64-19`** trong `services.msc`.

## 4. Cấu hình biến môi trường

Sao chép file mẫu `.env.example` thành `.env` ở thư mục gốc của repo (`.env` đã nằm trong `.gitignore`, không commit lên Git):

```bash
cp .env.example .env
```

*(Trên Windows PowerShell dùng `Copy-Item .env.example .env`.)*

Mở file `.env` và đổi `MAT_KHAU_CUA_BAN` thành mật khẩu user `postgres` bạn đã đặt (nếu mật khẩu chứa ký tự `@`, `#`, `/` thì cần mã hóa URL tương ứng `%40`, `%23`, `%2F`):

```env
DATABASE_URL="postgresql://postgres:MAT_KHAU_CUA_BAN@localhost:5432/serelle"
JWT_SECRET="change-me-to-a-long-random-secret"
SMTP_HOST="localhost"
SMTP_PORT=1025
SMTP_USER=""
SMTP_PASS=""
TZ="Asia/Ho_Chi_Minh"
PORT=3000
```

## 5. Khởi tạo bảng và nạp dữ liệu mẫu

Chạy từ thư mục gốc của repo:

```bash
npm run db:setup
```

Lệnh này chạy tuần tự `prisma migrate dev` và `npm run seed`:
- `prisma migrate dev`: áp toàn bộ migration tạo 13 bảng theo `server/prisma/schema.prisma` và sinh Prisma Client.
- `npm run seed`: đọc các file JSON trong `server/prisma/seed/data/` để nạp 6 chuyên khoa, các bác sĩ (30 người sau khi xong `SE-86`), tài khoản bệnh nhân mẫu và tài khoản quản trị `admin@serelle.test`. Có thể chạy lại nhiều lần không bị trùng dữ liệu.
- `npm run seed:demo` (sau khi xong `SE-98`): nạp thêm dữ liệu demo quy mô lớn cho cổng quản trị (xem [[Danh sách API|Danh-sach-API]] mục 5.49). Chạy sau `npm run seed`.

## 6. Chạy Mailpit, kiểm tra email thử và khởi động ứng dụng

Mở một cửa sổ terminal riêng để bật Mailpit:

```bash
mailpit
```

- Cổng SMTP nhận mail thử: `localhost:1025`
- Giao diện web xem hộp thư thử: `http://localhost:8025`

Kiểm tra nhanh cấu hình gửi email từ thư mục gốc repo:

```bash
npm run mail:test
```

Mở `http://localhost:8025`, xác nhận có thư tiêu đề **`SERELLE · Email thử`** gửi tới `benhnhan@serelle.test`.

Sau đó chạy đồng thời máy chủ API và giao diện:

```bash
npm run dev
```

- Giao diện (Vite + React): `http://localhost:5173`
- Máy chủ API (Express): `http://localhost:3000`
- Mọi đường dẫn `/api/*` gọi từ cổng `5173` được Vite tự động chuyển tiếp sang cổng `3000`.

## 7. Tài khoản mẫu để đăng nhập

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

## 8. Các lệnh kiểm tra trước khi commit và mở PR

Husky và `lint-staged` tự chạy ESLint + Prettier khi bạn `git commit`. Trước khi mở PR, chạy đủ các lệnh kiểm tra sau:

```bash
npm run lint
npm run typecheck
npm run build
npm test
```

## 9. Lỗi thường gặp

- **Sai mật khẩu PostgreSQL (`P1000` / `password authentication failed`):** Kiểm tra lại mật khẩu trong `DATABASE_URL` ở `.env` (chú ý mã hóa URL nếu có `@ # /`), hoặc đặt lại mật khẩu user `postgres` theo mục 3.
- **Chưa tạo database `serelle` (`database "serelle" does not exist`):** Mở pgAdmin → Query Tool trên database `postgres` và chạy `CREATE DATABASE serelle;`.
- **Quên tạo file `.env` (`Environment variable not found: DATABASE_URL` hoặc lỗi `JWT_SECRET`):** Chạy `cp .env.example .env` ở thư mục gốc và điền đúng mật khẩu PostgreSQL.
- **Cổng `5432`, `3000` hoặc `5173` bị chiếm (`EADDRINUSE`):**
  - Cổng `5432`: kiểm tra dịch vụ `postgresql-x64-19` trong `services.msc` (tránh chạy song song nhiều phiên bản PostgreSQL trên cùng cổng).
  - Cổng `3000` hoặc `5173`: đóng tiến trình Node/Vite cũ đang chạy rồi chạy lại `npm run dev`.
- **Prisma báo thiếu client (`Module '@prisma/client' has no exported member...`):** Chạy `npx prisma generate` ở thư mục gốc của repo.
- **Không gửi được email thử (`ECONNREFUSED 127.0.0.1:1025`):** Bật `mailpit` ở một cửa sổ terminal riêng trước khi chạy `npm run mail:test` hoặc thử tính năng gửi email.
- **Mailpit bị Windows Smart App Control chặn (`mailpit.exe` không chạy được):** Cài bản phát hành qua `winget install axllent.mailpit`. Nếu vẫn bị Smart App Control chặn, tạm dùng Gmail của nhóm bằng cách cấu hình `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (App Password) trong file `.env`. Không tắt Smart App Control nếu không thật sự cần vì Windows không cho bật lại trừ khi cài lại hệ điều hành.
