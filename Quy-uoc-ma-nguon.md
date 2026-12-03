# Quy ước mã nguồn

Trang này ghi các quy ước viết mã cho repo `web` của dự án **SERELLE**. Mọi thành viên tuân thủ thống nhất để hạn chế xung đột khi gộp code và tránh sai lệch với [[Danh sách API|Danh-sach-API]] và [[Thiết kế giao diện|Thiet-ke-giao-dien]].

## 1. Cây thư mục `client/` và `server/`

```text
web/
├── client/src/
│   ├── api/
│   │   ├── client.ts       # Fetch client (gửi cookie), ApiError và apiClient
│   │   ├── types.ts        # Hợp đồng TypeScript cho mọi API (mục 6 Danh sách API)
│   │   └── mocks/          # Dữ liệu giả tạm (bật bằng VITE_USE_MOCKS=true)
│   ├── components/         # Component dùng chung theo Figma Foundations & Components
│   ├── contexts/           # AuthContext (trạng thái đăng nhập)
│   ├── lib/
│   │   ├── rules.ts        # Hằng số nghiệp vụ (giống hệt server/src/config/rules.ts)
│   │   ├── labels.ts       # Bảng đổi enum sang tiếng Việt & statusChipTone()
│   │   ├── errorMessages.ts# Thông báo mặc định cho 16 mã lỗi
│   │   └── time.ts         # Ngày giờ Việt Nam, định dạng ngày/khung giờ/tiền tệ
│   ├── pages/
│   │   └── _template/      # Trang mẫu ExamplePage.tsx (chỉ tham khảo, không gắn route)
│   └── routes.tsx          # Bảng route P0..D5c và RouteGuard phân quyền
└── server/
    ├── prisma/             # schema.prisma (13 bảng), migrations/, seed/data/*.json
    ├── uploads/            # Nơi lưu ảnh JPG kết quả khám (KHÔNG phục vụ static)
    └── src/
        ├── app.ts          # Khởi tạo Express và đăng ký toàn bộ router
        ├── config/         # clinic.ts (phòng khám, ngân hàng) và rules.ts
        ├── data/           # provinces.ts (34 tỉnh/thành sau sắp xếp 2025)
        ├── jobs/           # Khởi tạo node-cron cho tác vụ nhắc lịch
        ├── lib/            # prisma, auth, errors, pagination, time, mailer, dto, notify, email, summary, access
        ├── middlewares/    # requireAuth, requireRole, validate (Zod), errorHandler
        └── modules/
            ├── _template/  # Module mẫu (chỉ để copy, không đăng ký vào app.ts)
            └── p1-auth .. d6a-patients/
```

## 2. Cách thêm một module máy chủ

1. Copy 3 file `schema.ts`, `service.ts`, `routes.ts` từ `server/src/modules/_template/` sang thư mục chức năng tương ứng đã tạo sẵn (ví dụ `server/src/modules/p5-booking/`). Không sửa trong `_template/` và không đăng ký `_template/` vào `app.ts`.
2. Tổ chức rõ 3 lớp:
   - `schema.ts`: khai báo schema Zod cho `params`, `query`, `body`.
   - `routes.ts`: gắn `requireAuth`, `requireRole(...)`, `validate(...)`; handler chỉ gọi hàm trong `service.ts` và trả JSON.
   - `service.ts`: viết nghiệp vụ, truy vấn Prisma, gọi các hàm dùng chung và ném `AppError` khi vi phạm nghiệp vụ; danh sách phân trang trả qua `paginate()`.
3. Mở `server/src/app.ts`, bỏ comment đúng 2 dòng (`import` và `app.use`) của module mình theo đúng nhóm tiền tố:
   - `/api` (công khai và nghiệp vụ chung: `/api/auth`, `/api/locations`, `/api/specialties`, `/api/doctors`, `/api/appointments`, `/api/files`, `/api/articles`)
   - `/api/me` (bệnh nhân thao tác dữ liệu của chính mình)
   - `/api/doctor` (chỉ dành cho bác sĩ)
4. **Quy tắc đường dẫn khi dùng chung tiền tố:** Nhiều module dùng chung tiền tố `/api/appointments` và `/api/doctor/appointments`; mỗi module chỉ khai báo đúng đường dẫn đầy đủ của mình (vd `'/:id/pay'`), không dùng route bắt tất cả.

## 3. Xử lý lỗi và kiểm tra dữ liệu (Backend)

- **Lỗi nghiệp vụ:** luôn ném `new AppError(code)` (hoặc `new AppError(code, customMessage, fields)`) với đúng 1 trong 16 mã lỗi ở [[Danh sách API|Danh-sach-API]] mục 2. Không tự viết `res.status(...).json({ error: ... })` trong route hay service.
- **Lỗi bất đồng bộ:** dự án dùng Express 5, lỗi ném ra trong handler `async` tự đi vào `errorHandler`, không cần bọc `try/catch` thừa.
- **Kiểm tra dữ liệu:** dùng `zod` kèm middleware `validate(schema, 'body' | 'params' | 'query')`; mọi thông báo lỗi viết bằng tiếng Việt. `errorHandler` tự chuyển `ZodError` sang `400 VALIDATION_ERROR` kèm `fields`.
- **Lưu ý `req.query` trên Express 5:** Express 5 không cho ghi đè thuộc tính `req.query`; sau khi gắn `validate(querySchema, 'query')`, handler gọi `querySchema.parse(req.query)` để lấy dữ liệu đã ép kiểu (xem mẫu trong `server/src/modules/_template/routes.ts`).

## 4. Ngày giờ, hằng số và nhãn tiếng Việt

- **Ngày giờ:** không dùng `new Date()` hay `Date.now()` trực tiếp để so sánh ngày khám hoặc khung giờ. Luôn dùng các hàm trong `server/src/lib/time.ts` và `client/src/lib/time.ts` (`todayVN`, `isWeekday`, `isSlotPassed`, `isSlotEnded`, `addDays`, `mondayOf`, `isWithinBookingWindow`).
- **Cột ngày `@db.Date`:** luôn chuyển đổi qua lại giữa chuỗi `YYYY-MM-DD` và `Date` UTC 00:00 bằng `toDbDate` và `fromDbDate`.
- **Hằng số nghiệp vụ:** không gõ cứng các con số như `15`, `30`, `80`, `'07:00'` trong code. Luôn import từ `server/src/config/rules.ts` (phía server) hoặc `client/src/lib/rules.ts` (phía client). Hai file này phải giống hệt nhau; sửa một bên thì sửa cả bên kia.
- **Nhãn tiếng Việt và màu chip:** phía giao diện luôn lấy từ `client/src/lib/labels.ts` (`ROLE_LABELS`, `VISIT_STATUS_LABELS`, `formatAllergyLabel`, `statusChipTone`...) và truyền đúng giá trị enum của API (`NONE`, `HAS`, `UNDECLARED`, `PAID`, `WAITING`...) vào `StatusChip`.

## 5. Hàm và dữ liệu dùng chung phía máy chủ

Nền tảng đã dựng sẵn khung chạy được để các ticket Sprint 1 làm song song không bị tắc. Người hoàn thiện giữ nguyên chữ ký hàm; các ticket khác chỉ import và gọi lại:

| Hàm / Dữ liệu | Đường dẫn | Người hoàn thiện | Phạm vi sử dụng |
|---|---|---|---|
| `appointmentInclude`, `toAppointmentDto` | `server/src/lib/dto/appointment.ts` | Thịnh (`SE-45`) | P5, P8, P9, P10, P11, P12 |
| `createNotification`, `NOTIFICATION_TEMPLATES` | `server/src/lib/notify.ts` | Thanh Minh (`SE-76`) | P8, P15, D5 |
| `sendEmail` (hỗ trợ `skipDedupe`), `EMAIL_TEMPLATES` | `server/src/lib/email.ts` | Thịnh (`SE-57`) | P8, P11, P12, P15, D5, cron |
| `toSummary` | `server/src/lib/summary.ts` | Hoàn chỉnh ở nền tảng | P13, D3, D5b, D6, D6a |
| `isDoctorsPatient` | `server/src/lib/access.ts` | Hoàn chỉnh ở nền tảng | D5b, D6, D6a, quyền xem ảnh (5.9) |
| `PROVINCES` (34 tỉnh/thành 2025) | `server/src/data/provinces.ts` | Hoàn chỉnh ở nền tảng | P2 (`SE-33`), D6 (`SE-71`) |

## 6. Quy ước phía giao diện (`client/`)

- **Gọi API:** luôn gọi qua `apiClient` (`client/src/api/client.ts`) kết hợp TanStack Query (`useQuery`, `useMutation`), không gọi `fetch` rải rác trong component.
- **Query key:** đặt dạng mảng phản ánh tài nguyên và tham số, ví dụ `['specialties']`, `['appointments', id]`, `['doctor', 'appointments', date]`.
- **Kiểu dữ liệu:** import trực tiếp từ `client/src/api/types.ts`, không tự khai báo lại kiểu trả về của API.
- **Component dùng chung:** dùng các component trong `client/src/components/` (`Button`, `Input`, `Select`, `Modal`, `Toast`, `StatusChip`, `AllergyAlert`, `EmptyState`, `Header`, `DoctorSidebar`, `Footer`, `Stepper`), không tự dựng lại biến thể trùng lặp.
- **Trạng thái màn hình và lỗi biểu mẫu:** xử lý đủ 3 trạng thái đang tải, lỗi và trống (dùng `EmptyState`); hiển thị `err.fields` của `ApiError` ngay dưới từng ô `Input` (xem mẫu `client/src/pages/_template/ExamplePage.tsx`).
- **Dữ liệu giả tạm (`VITE_USE_MOCKS`):** khi API máy chủ chưa sẵn sàng, tạo file `client/.env.local` (đã nằm trong `.gitignore`) với `VITE_USE_MOCKS=true` và thêm file mock tương ứng trong `client/src/api/mocks/` theo đúng kiểu trong `types.ts`. Tắt mock để kiểm tra với máy chủ thật trước khi mở PR.

## 7. Quy ước đặt tên và bảo mật tệp tải lên

- **Đặt tên:**
  - File component và trang React: `PascalCase` (vd `BookingConfirmPage.tsx`, `StatusChip.tsx`).
  - Hàm, biến, hook: `camelCase` (`useAuth`, `toAppointmentDto`).
  - Hằng số toàn cục: `UPPER_SNAKE_CASE` (`SLOT_CAPACITY`, `BOOKING_WINDOW_DAYS`).
  - Đường dẫn trang web: tiếng Việt không dấu, khớp đúng bảng route trong `client/src/routes.tsx`.
- **Ảnh kết quả khám (`server/uploads/`):** không mở `server/uploads/` dưới dạng static (`express.static`). Mọi ảnh chỉ trả về qua `GET /api/files/exam-images/:imageId` sau khi kiểm tra đăng nhập và quyền truy cập theo mục 5.9 và 5.34.

## 8. Định nghĩa Hoàn thành của một việc (Definition of Done)

Khớp mục "Định nghĩa 'xong'" trong [[Quy trình Scrum|Quy-trinh-Scrum]], một việc nhỏ được coi là hoàn thành khi:

1. Đáp ứng đủ tiêu chí chấp nhận (Acceptance Criteria) ghi trong ticket Jira và khớp [[Danh sách API|Danh-sach-API]].
2. Qua toàn bộ kiểm tra tự động: `npm run lint`, `npm run typecheck`, `npm run build`, `npm test`, và CI trên Pull Request xanh.
3. Đã kiểm thử thủ công theo kịch bản sử dụng chính và các trường hợp lỗi liên quan (không có lỗi nghiêm trọng trong Console).
4. Với việc `Giao diện`: hiển thị đúng khung Figma (bố cục, màu Men ngọc, chữ, câu chữ) ở cả chiều rộng **1440 px** và **1280 px**.
5. Được ít nhất một thành viên khác review và gộp vào `main` bằng squash merge.
