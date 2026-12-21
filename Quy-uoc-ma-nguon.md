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

### 6.1 Các bước tạo trang mới

1. Tham khảo mẫu `client/src/pages/_template/ExamplePage.tsx` (không sửa và không gắn trực tiếp `_template/` vào route).
2. Tạo file trang mới trong `client/src/pages/` theo `PascalCase` (hoặc thư mục con theo luồng, ví dụ `client/src/pages/booking/SpecialtyPage.tsx`, `client/src/pages/doctor/SchedulePage.tsx`).
3. Mở `client/src/routes.tsx`, tìm đúng dòng có comment `// SE-xx`, thay `<PlaceholderPage ... />` bằng trang mới của bạn. Không tự thêm/đổi đường dẫn hay quyền `roles` ngoài bảng đã chốt.
4. Luôn gọi API qua `apiClient` (`client/src/api/client.ts`) kết hợp TanStack Query (`useQuery`, `useMutation`) và import kiểu trực tiếp từ `client/src/api/types.ts`. Không gọi `fetch` trực tiếp trong component và không tự khai báo lại kiểu trả về của API.
5. Kiểm tra hiển thị ở cả hai chiều rộng **1440 px** và **1280 px**, không tràn ngang.

### 6.2 Bảng `queryKey` chuẩn và quy tắc làm mới cache (`invalidateQueries`)

Mọi màn hình dùng thống nhất cùng một `queryKey` cho mỗi tài nguyên để khi mutation hoàn tất có thể làm mới đúng dữ liệu liên quan:

| Tài nguyên / API | `queryKey` chuẩn | Làm mới (`invalidateQueries`) sau mutation nào |
|---|---|---|
| Phiên đăng nhập (`GET /api/auth/me`) | `['auth', 'me']` (`AUTH_QUERY_KEY`) | Đăng nhập, đăng ký, đăng xuất, lưu hồ sơ P2 lần đầu |
| Hồ sơ bệnh nhân (`GET /api/me/profile`) | `['me', 'profile']` | `PUT /api/me/profile` (cùng `['auth', 'me']`) |
| Danh sách tỉnh/thành (`GET /api/locations/provinces`) | `['locations', 'provinces']` | Không cần (dữ liệu tĩnh, đặt `staleTime: Infinity`) |
| Danh sách chuyên khoa (`GET /api/specialties`) | `['specialties']` | Không cần (tĩnh theo phiên) |
| Bác sĩ theo khoa (`GET /api/specialties/:id/doctors?date=`) | `['specialties', specialtyId, 'doctors', date]` (chưa chọn ngày thì bỏ phần tử cuối) | `POST /api/appointments`, `POST /api/appointments/:id/cancel` |
| Khung giờ bác sĩ (`GET /api/doctors/:id/slots?date=`) | `['doctors', doctorId, 'slots', date]` | `POST /api/appointments`, `POST /api/appointments/:id/cancel` |
| Chi tiết một phiếu (`GET /api/appointments/:id`) | `['appointments', id]` | `POST /api/appointments/:id/pay`, `POST /api/appointments/:id/cancel` |
| Thông tin thanh toán (`GET /api/appointments/:id/payment-info`) | `['appointments', id, 'payment-info']` | `POST /api/appointments/:id/pay` |
| Danh sách lịch hẹn (`GET /api/appointments?status=`) | `['appointments', 'list', status]` | `POST /api/appointments`, `.../pay`, `.../cancel` (invalidate prefix `['appointments']`) |
| Hóa đơn (`GET /api/appointments/:id/invoice`) | `['appointments', id, 'invoice']` | `POST /api/appointments/:id/cancel` |
| Thông báo (`GET /api/me/notifications`) | `['notifications', 'list']` | `POST /api/me/notifications/read-all`, `.../pay` |
| Số chưa đọc (`GET /api/me/notifications/unread-count`) | `['notifications', 'unread-count']` | `POST /api/me/notifications/read-all`, `.../pay` |
| Kết quả khám (`GET /api/me/exam-results`, `/:id`) | `['exam-results']`, `['exam-results', appointmentId]` | Không có mutation phía bệnh nhân |
| Nhắc uống thuốc (`GET /api/me/medication-reminders`) | `['medication-reminders']` | `POST`, `PATCH`, `DELETE /api/me/medication-reminders*` |
| Bài viết (`GET /api/articles?specialtyId=`, `/:slug`) | `['articles', specialtyId ?? 'all']`, `['articles', 'detail', slug]` | Không có mutation |
| Hồ sơ bác sĩ (`GET /api/doctor/me`) | `['doctor', 'me']` | `PATCH .../visit-status`, `PUT .../exam-result` |
| Lịch tuần bác sĩ (`GET /api/doctor/schedule?weekStart=`) | `['doctor', 'schedule', weekStart]` | Không có mutation phía bác sĩ |
| Lịch hẹn theo ngày (`GET /api/doctor/appointments?date=`, `/:id`) | `['doctor', 'appointments', date]`, `['doctor', 'appointments', 'detail', id]` | `PATCH .../visit-status`, `PUT .../exam-result` (invalidate prefix `['doctor', 'appointments']`) |
| Kết quả lượt khám (`GET /api/doctor/appointments/:id/exam-result`) | `['doctor', 'exam-result', appointmentId]` | `PUT .../exam-result`, `POST/DELETE .../images` |
| Danh sách & hồ sơ BN (`GET /api/doctor/patients`, `/:patientId`) | `['doctor', 'patients', { q, filter, page }]`, `['doctor', 'patients', patientId]` | `PUT .../exam-result`, `POST/DELETE .../images` (invalidate prefix `['doctor', 'patients']`) |
| Đơn thuốc & Cận lâm sàng (`D5b`, `D5c`) | `['doctor', 'prescriptions', { q, filter, page }]`, `['doctor', 'lab-results', { filter, page }]` | `PUT .../exam-result`, `POST/DELETE .../images` |
| Thống kê Tổng quan (`GET /api/admin/stats/*`) | `['admin', 'stats', <tên ô>, <kỳ>]` | `PATCH /api/admin/specialties/:id`, `PATCH /api/admin/doctors/:id/accepting`, `PATCH /api/admin/users/:userId/lock` (invalidate prefix `['admin', 'stats']`) |
| Danh sách quản trị (`GET /api/admin/appointments`, `/patients`, `/specialties`, `/doctors`, `/payments`, `/audit-logs`) | `['admin', '<tài nguyên>', filters]` | Mutation của chính tài nguyên đó; khóa hoặc mở khóa làm mới cả `['admin', 'patients']` và `['admin', 'doctors']` |

### 6.3 Cách dùng dữ liệu giả tạm (`VITE_USE_MOCKS`)

Khi API máy chủ tương ứng chưa merge vào `main`, tạo file `client/.env.local` (đã nằm trong `.gitignore`):

```env
VITE_USE_MOCKS=true
# Tùy chọn: bật giả lập lỗi 409 TOO_MANY_PENDING khi thử P6/P7
# VITE_MOCK_TOO_MANY_PENDING=true
```

- Nền tảng đã có sẵn mock cho toàn bộ API Sprint 1 trong `client/src/api/mocks/` (`specialties.mock.ts`, `appointment.mock.ts`, `sprint1.mock.ts`) và đăng ký trong `resolveMockResponse()` ở `client/src/api/mocks/index.ts`.
- Khi cần thêm mock cho API Sprint 2, tạo file `<chuc-nang>.mock.ts` dùng đúng kiểu trong `client/src/api/types.ts` và thêm nhánh khớp `method` + `pathname` trong `client/src/api/mocks/index.ts`.
- **Bắt buộc:** tắt `VITE_USE_MOCKS` (đặt `false` hoặc xóa `client/.env.local`) và kiểm thử lại với máy chủ thật trước khi mở PR.

### 6.4 Danh sách component dùng chung (`client/src/components/`)

Toàn bộ 22 component giao diện thuần đã có sẵn và export tại `client/src/components/index.ts`. Các màn hình import và truyền props trực tiếp, **không tự dựng lại biến thể trùng lặp**:

| Nhóm | Component | Màn hình sử dụng |
|---|---|---|
| Thương hiệu & khung | `Logo`, `Header`, `Footer`, `DoctorSidebar` | Khung `Layouts.tsx`, `P0`, `P0b`, `P18`, toàn bộ cổng bác sĩ |
| Trang chủ động | `HomeHero`, `HomeManifesto` | `P0` (xem [[Trang chủ động\|Trang-chu-dong]]) |
| Nút & biểu mẫu | `Button`, `Input`, `Select`, `DateField`, `TimeField`, `RadioCard`, `Checkbox`, `Toggle` | Mọi biểu mẫu (`P1`, `P2`, `P6/P7`, `P8`, `P15`, `D3`, `D5`, `D6a`, `D5b`, `D5c`) |
| Đặt khám & phiếu | `Stepper`, `BookingSummary`, `DoctorCard`, `DateChip` (không còn dùng ở `P5b` từ 09/12; lịch tháng dựng theo Figma `v4/Lịch tháng`), `TimeSlot`, `ExamTicket` | `P5a`, `P5b`, `P6/P7`, `P8`, `P9`, `M6`, `P10` |
| Trạng thái & phản hồi | `StatusChip`, `DemoChip`, `AllergyAlert`, `EmptyState`, `Toast` (`useToast`), `Modal` | Toàn bộ màn bệnh nhân và bác sĩ |

### 6.5 Ảnh tĩnh (`client/public/images/`) và quy tắc `mix-blend-multiply`

Tất cả ảnh giao diện nền tảng đã xuất sẵn từ Figma (< 400 KB/ảnh):

- **Logo SVG:** `/images/brand-mark-forest.svg`, `/images/brand-mark-ivory.svg` (dùng qua `<Logo />`).
- **Ảnh chụp (KHÔNG dùng `mix-blend-multiply`):**
  - Bác sĩ: `/images/doctors/bs-nguyen-van-an.jpg`, `bs-tran-thi-binh.jpg`, `bs-le-hoang-cuong.jpg`, `bs-hoang-minh-duc.jpg`.
  - Phòng khám: `/images/clinic/sanh-cho.jpg`, `phong-kham.jpg`.
- **Tranh màu nước (đã xuất sẵn, hiện không màn nào dùng; nếu dùng lại thì BẮT BUỘC gắn class `mix-blend-multiply` trên nền `bg-canvas` hoặc `bg-surface`):**
  - `/images/illustrations/hang-cay-footer.png`, `tranh-dang-nhap.png`, `tranh-buoc-1.png`..`tranh-buoc-4.png`, `tranh-trong-lich-hen.png`, `tranh-trong-ket-qua.png`. Figma hiện không dùng tranh nào ở Footer, Đăng nhập (`P1`, `P1a`, `P1b`), Hướng dẫn (`P0b`) hay màn trống (`P10 Trống`, `P13 Trống`).
- **Ảnh QR demo (`P8`):** `/images/qr-demo.png`.
- **Trang chủ (`P0`):** `/images/hero-poster.png` (ảnh tĩnh dự phòng, KHÔNG dùng `mix-blend-multiply`) và `/rive/serelle-home.riv` (xem [[Trang chủ động|Trang-chu-dong]]).
- Ảnh bìa bài viết (`client/public/images/articles/*.jpg`) thuộc phạm vi `SE-65`.

### 6.6 Quy tắc hiển thị 11 mã lỗi nghiệp vụ và lỗi phiên `401`/`403`/`404`

Hiển thị lỗi trường biểu mẫu (`err.fields`) ngay dưới từng ô `Input`/`Select`. Với các mã lỗi nghiệp vụ chung, áp dụng thống nhất bảng sau:

| Mã lỗi | HTTP | Màn hình | Cách hiển thị thống nhất |
|---|---|---|---|
| `SLOT_FULL` | 409 | `P6/P7` (`SE-38`) | Hộp thoại `M7` "Khung giờ này đã hết chỗ": nút chính `"Chọn giờ khác"` quay về `P5b-2`, nút phụ `"Đóng"` |
| `DUPLICATE_BOOKING` | 409 | `P6/P7` (`SE-38`) | Hộp cảnh báo `bg-danger-bg` ngay trên nút xác nhận (hiện nguyên `err.message`) |
| `TOO_MANY_PENDING` | 409 | `P6/P7` (`SE-38`) | Hộp cảnh báo `bg-danger-bg` kèm link `"Xem lịch hẹn"` (`/lich-hen`) |
| `SLOT_PASSED` | 400 | `P6/P7` (`SE-38`), `P8` (`SE-42`) | Hộp cảnh báo `bg-danger-bg` + khóa nút thanh toán (`P8`) hoặc quay về `P5b` (`P6/P7`) |
| `DATE_NOT_ALLOWED` | 400 | `P5b`, `P6/P7`, `P8` | Hộp cảnh báo `bg-danger-bg` hoặc `Toast` tone `error` |
| `PROFILE_REQUIRED` | 403 | `P5a`, `P6/P7` (`SE-36`, `SE-38`) | Chuyển sang `/ho-so` (`P2`) kèm `Toast` info `"Vui lòng tạo hồ sơ bệnh nhân trước khi đặt khám."` |
| `EMAIL_TAKEN` | 409 | `P1a` (`SE-30`) | `Input.error` ngay dưới ô Email |
| `INVALID_CREDENTIALS` | 401 | `P1` (`SE-30`) | Ô nhập ở trạng thái `Error` kèm dòng `Caption/12` màu `danger-text` `"Email hoặc mật khẩu không đúng."` ngay dưới ô mật khẩu (khung `P1 · Đăng nhập · Sai mật khẩu`) |
| `FILE_INVALID` | 400 | `D5` (`SE-68`) | Dòng lỗi `text-danger-text text-caption-12` dưới khung kéo thả ảnh + `Toast` error |
| `NOT_CANCELLABLE` | 409 | `M1`/`M1b`/`M1c` (`SE-54`) | `Toast` error + đóng modal và làm mới lại danh sách lịch hẹn |
| `INTERNAL_ERROR` | 500 | Mọi màn | `Toast` tone `error` (khung `T6`): `"Có lỗi xảy ra"`, `"Hệ thống chưa xử lý được yêu cầu. Vui lòng thử lại sau."` |
| `401` / `403` / `404` | 401/403/404 | Mọi trang cần đăng nhập | `401` đã được `UnauthorizedSessionBridge` xử lý tự động về `/dang-nhap` + Toast `"Phiên đăng nhập đã hết hạn"`; `403`/`404` tài nguyên hiện `EmptyState` kèm nút quay về trang chính |

### 6.7 Quy tắc trạng thái màn hình

Mọi màn hình có gọi API đều phải xử lý đủ 3 trạng thái ngoài trạng thái có dữ liệu:
1. **Đang tải:** skeleton hoặc spinner gọn trong vùng nội dung; nút gửi biểu mẫu bật `isLoading`.
2. **Trống:** dùng component `EmptyState` (khung thẻ có tiêu đề, một câu và một nút, không có tranh, cho `P10 Trống`, `P13 Trống`; vòng icon `64px` cho tab/danh sách rỗng và tìm không thấy).
3. **Lỗi tải API:** khung lỗi rõ ràng bằng tiếng Việt kèm nút `"Thử lại"` gọi `refetch()`.

### 6.8 Quy tắc nút Sprint 2 trên màn hình Sprint 1

Với các điều khiển thuộc Sprint 2 nhưng xuất hiện trên màn hình Sprint 1 — gồm nút `"Hủy phiếu"` ở `P8` (`SE-42`), nút `"Gửi thử email nhắc"` và `"Xem hóa đơn"` ở `P9` (`SE-44`), và ô chọn `"Trạng thái lượt khám"` ở `D3` (`SE-50`):
- Ở Sprint 1: dựng sẵn đúng giao diện và vị trí theo Figma ở trạng thái `disabled` kèm thuộc tính `title="Có ở Sprint 2"`.
- Ở Sprint 2: các ticket tương ứng (`SE-54`, `SE-56`, `SE-62`, `SE-66`) bỏ `disabled` và nối API thật vào đúng vị trí đó.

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
4. Với việc `Giao diện`: hiển thị đúng khung Figma (bố cục, màu Giấy và mực, chữ, câu chữ) ở cả chiều rộng **1440 px** và **1280 px**.
5. Được ít nhất một thành viên khác review và gộp vào `main` bằng squash merge.
