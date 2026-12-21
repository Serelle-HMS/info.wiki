# Thiết kế giao diện

Trang này là nơi người làm việc **Giao diện** tra cứu khi dựng màn hình: lấy màu, chữ, khoảng cách và link khung Figma của từng chức năng. Thiết kế hoàn tất ngày 02/12/2026; bộ màu **Giấy và mực** và **Trang chủ động** được cập nhật ngày 08/12/2026; luật phong cách **v4** (một họ phông, nút ba cỡ, chip chấm và chữ, nền trắng) và luồng chọn lịch mới (ngày, rồi bác sĩ, rồi giờ) được cập nhật ngày 09/12/2026; **cổng quản trị** (mục 11) được bổ sung ngày 22/12/2026. Người làm giao diện **không tự thiết kế lại** bố cục, màu hay câu chữ.

## 1. Nguồn thiết kế

- File Figma: [Serelle UX/UI prototype](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype)
- File gồm bốn trang:

| Trang Figma | Nội dung |
|---|---|
| [Foundations & Components](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-2) | Biến màu, kiểu chữ, logo, icon, component |
| [Luồng bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-3) | Mọi màn của khách và bệnh nhân |
| [Luồng bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-4) | Mọi màn của bác sĩ |
| [Luồng Admin](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=814-576) | Mọi màn của quản trị viên (mục 11) |

- Prototype bấm thử được: luồng "Luồng bệnh nhân" bắt đầu ở P0 Khách. Bác sĩ không có màn đăng nhập riêng mà dùng chung P1 (khung D0 đã lưu trữ, không code).
- **Phân xử khi khác nhau:** về giao diện thì theo Figma, về nghiệp vụ thì theo [[Danh sách chức năng|Danh-sach-chuc-nang]]. Thấy Figma thiếu một trạng thái (ví dụ lỗi nhập liệu) thì dựng theo component có sẵn và báo nhóm trưởng.
- **Kích thước:** chỉ làm cho máy tính. Thiết kế ở khung 1440 px, phải hiển thị đúng từ 1280 px trở lên. Không làm giao diện điện thoại.
- Lấy số đo và mã màu của một khung: mở khung trong Figma, bật **Dev Mode** (phím Shift + D).

## 2. Bộ màu Giấy và mực

Cả web dùng một tông trắng và đen. Bộ biến `SERELLE Tokens` có hai mode: **`Sáng`** cho mọi màn chức năng (nền trắng) và **`Light`** cho Trang chủ (nền xám trắng `#E8E8E6`, xem [[Trang chủ động|Trang-chu-dong]]). Bảng dưới ghi giá trị mode `Sáng`; giá trị trong file Figma là sự thật. Không có màu nhấn: điểm nhấn chỉ là độ đậm và cỡ chữ. Màu trạng thái (xanh lá, vàng, đỏ) giữ nguyên vì mang ý nghĩa. Không dùng xám lạnh hay bảng màu mặc định của Tailwind. Xanh dương chỉ xuất hiện ở nền cuống Phiếu khám (`#E6EAFF`, xanh tím nhạt). Mọi màu trong Figma đều là biến, trừ màu cuống Phiếu khám đang gán trực tiếp; tên biến dưới đây trùng với Figma.

Tên biến `brand/forest`, `brand/sage`, `brand/jade` được giữ từ bản trước để code không phải đổi tên; giá trị hiện là mực (đen) và trắng pha xanh rất nhạt.

| Biến Figma | Mã màu (mode Sáng) | Dùng cho |
|---|---|---|
| color/brand/forest | #111111 | Mực: nút chính, chữ tiêu đề, logo, vòng ô đang chọn |
| color/brand/forest-hover | #2B2B29 | Nút chính khi rê chuột |
| color/brand/forest-raised | #2B2B29 | Đường kẻ trên nền đen |
| color/brand/sage | #F8F9FF | Nền phụ của ô và mục đang chọn. Chỉ hơn trắng 1,05 lần nên luôn đi cùng viền mực 1,5 px |
| color/brand/sage-50 | #F8F9FF | Nền phụ nhẹ: hàng đang chọn, thanh nhắc |
| color/brand/jade | #111111 | Số bước 01–04, chữ "Hôm nay", badge trên chuông |
| color/brand/jade-soft | #F8F9FF | Nền nhãn "Mới" |
| color/brand/jade-text | #111111 | Chữ trên nền jade-soft |
| color/bg/canvas | #FFFFFF | Nền trang |
| color/bg/surface | #FFFFFF | Thẻ, modal, ô nhập, menu viên thuốc. Thẻ và nền trang cùng trắng nên thẻ tách bằng viền |
| color/bg/mist | #EAEAE7 | Tag, đầu bảng, nền hàng khi rê chuột, vùng phụ |
| color/border/default | #D2D2CE | Đường kẻ, viền thẻ (chỉ để phân vùng, 1,5:1 so với nền trắng) |
| color/border/strong | #858580 | Viền ô nhập, checkbox, radio (3,7:1) |
| color/text/primary | #111111 | Chữ chính |
| color/text/secondary | #555551 | Chữ phụ |
| color/text/muted | #5A5A56 | Placeholder, chữ mờ (xám nhạt nhất được phép cho chữ) |
| color/text/on-brand | #F7F7F5 | Chữ trên nền đen |
| color/text/on-brand-muted | #B5B5B0 | Chữ phụ trên nền đen |
| color/status/success-text / -bg | #2E6A4C / #E2EEE4 | Hoàn tất, Đã thanh toán, Còn chỗ, Không dị ứng |
| color/status/warning-text / -bg | #7E5300 / #F5E8CC | Chờ thanh toán, Sắp đầy, Chưa khai |
| color/status/danger-text / -bg | #9B3426 / #F6E0DA | Dị ứng, Vắng, Đã hủy, nút hủy, lỗi nhập liệu |
| color/status/progress-text / -bg | #5A3D6B / #ECE3F0 | Thôi dùng (Đang khám dùng mực); giữ biến để code không gãy |
| color/overlay/scrim | #111111, độ mờ 45 % | Nền mờ sau modal |

Mọi cặp chữ và nền ở trên đạt chuẩn tương phản WCAG AA (từ 4,5:1 với chữ thường); viền ô nhập đạt 3:1 trở lên. Viền `border/default` chỉ dùng để phân vùng, không dùng làm ranh giới của ô nhập.

**Màu của chip trạng thái.** Chip cao 24, chữ `Caption/12 Medium`, không viền. Chỉ ba trạng thái nguy hiểm còn nền màu; mọi trạng thái khác là chấm 6 px kèm chữ, không nền.

| Trạng thái | Cách tô |
|---|---|
| Chờ khám, Đã hoàn tiền | Chấm xám + chữ secondary |
| Đã đến, Đang khám | Chấm mực + chữ secondary |
| Hoàn tất, Đã thanh toán, Còn chỗ, Không dị ứng | Chấm xanh (success) + chữ secondary |
| Chờ thanh toán, Sắp đầy, Chưa khai | Chấm và chữ warning |
| Hết chỗ, Đã qua | Chấm và chữ muted, không bấm được |
| Vắng, Đã hủy, Dị ứng | Nền danger-bg + chữ danger-text |

**Gợi ý khai báo trong Tailwind** (Tailwind 3, `tailwind.config.ts`; nếu dùng Tailwind 4 thì khai báo tương đương trong `@theme`):

```ts
theme: {
  extend: {
    colors: {
      forest: { DEFAULT: '#111111', hover: '#2B2B29', raised: '#2B2B29' },
      sage: { DEFAULT: '#F8F9FF', 50: '#F8F9FF' },
      jade: { DEFAULT: '#111111', soft: '#F8F9FF', text: '#111111' },
      canvas: '#FFFFFF',
      surface: '#FFFFFF',
      mist: '#EAEAE7',
      line: { DEFAULT: '#D2D2CE', strong: '#858580' },
      ink: { DEFAULT: '#111111', secondary: '#555551', muted: '#5A5A56', 'on-brand': '#F7F7F5', 'on-brand-muted': '#B5B5B0' },
      success: { text: '#2E6A4C', bg: '#E2EEE4' },
      warning: { text: '#7E5300', bg: '#F5E8CC' },
      danger: { text: '#9B3426', bg: '#F6E0DA' },
      progress: { text: '#5A3D6B', bg: '#ECE3F0' },
    },
    fontFamily: {
      sans: ['"Plus Jakarta Sans Variable"', '"Plus Jakarta Sans"', 'sans-serif'],
    },
    borderRadius: { sm: '6px', md: '10px', lg: '16px', xl: '24px' },
  },
},
```

## 3. Kiểu chữ

Một họ phông duy nhất: **Plus Jakarta Sans** (Google Fonts, hỗ trợ tiếng Việt) cho tiêu đề, số lớn và mọi chữ còn lại, giống Trang chủ. Không dùng Inter, Fraunces, Be Vietnam Pro hay phông mặc định của trình duyệt. Tiêu đề nhẹ (Medium), nhấn bằng độ đậm chứ không bằng màu.

| Kiểu (tên trong Figma) | Độ đậm | Cỡ / chiều cao dòng | Giãn chữ | Dùng cho |
|---|---|---|---|---|
| Display/56 | Medium | 56 / 64 | -1 % | Tiêu đề hiển thị lớn |
| Heading/40 | Medium | 40 / 48 | -1 % | Tiêu đề trang lớn |
| Heading/32 | Medium | 32 / 40 | -1 % | Tiêu đề trang |
| Heading/24 | Medium | 24 / 32 | -1 % | Tiêu đề khối |
| Heading/20 | SemiBold | 20 / 28 | -0,5 % | Tiêu đề thẻ |
| Number/36 | Medium | 36 / 40 | 0 | Số thứ tự, số ngày |
| Title/18 | SemiBold | 18 / 26 | 0 | Tên bác sĩ, tên bệnh nhân |
| Title/16 | SemiBold | 16 / 24 | 0 | Tiêu đề hàng, tháng trên lịch |
| Body/16 | Regular | 16 / 26 | 0 | Nội dung |
| Body/16 Medium | Medium | 16 / 26 | 0 | Số ngày trên lịch, chữ nhấn nhẹ |
| Body/14 | Regular | 14 / 22 | 0 | Nội dung phụ |
| Body/14 Medium | Medium | 14 / 22 | 0 | Nhãn ô nhập, tên mục thanh bên |
| Body/14 SemiBold | SemiBold | 14 / 22 | 0 | Nút cỡ M và S, giá trị nổi bật |
| Caption/12 | Regular | 12 / 18 | 0 | Chú thích, dòng báo lỗi |
| Caption/12 Medium | Medium | 12 / 18 | 0 | Chip, thứ trên lịch |
| Overline/12 | SemiBold, chữ hoa | 12 / 16 | +6 % | Menu viên thuốc (cùng giá trị với `v3/Pill/12`) |
| v3/Button/16 | SemiBold | 16 / 20 | 0 | Nút cỡ L |

Không có chữ nào nhỏ hơn 12 px. Chữ hoa có giãn chữ chỉ dùng ở menu viên thuốc. Đoạn văn bài viết rộng tối đa 680 px.

**Kiểu chữ riêng của Trang chủ** (Plus Jakarta Sans, xem [[Trang chủ động|Trang-chu-dong]]):

| Thành phần | Kiểu | Cỡ / chiều cao dòng |
|---|---|---|
| Chữ SERELLE khổng lồ (trong Rive) | ExtraBold 800, giãn chữ -4 % | 248 |
| Logo trên menu | ExtraBold 800, giãn chữ -2 % | 20 / 24 |
| Menu viên thuốc | SemiBold 600, chữ hoa, giãn chữ 0,06 em | 12 / 16 |
| Nút "Đặt lịch khám" | SemiBold 600 | 16 / 20 |
| Câu giới thiệu | Medium 500, giãn chữ -1 % | 24 / 30 (co theo màn hình, tối thiểu 18) |
| Liên kết "Xem cách đặt lịch" | SemiBold 600, giãn chữ 0,08 em | 12 / 16 |
| Câu tuyên ngôn | Medium 500, giãn chữ -2 % | 56 / 66 (co theo màn hình, tối thiểu 36) |

## 4. Khoảng cách, bo góc, bố cục

- **Khoảng cách** chỉ dùng: 4, 8, 12, 16, 24, 32, 48, 64 px.
- **Bo góc:** sm 6, md 10, lg 16, xl 24, pill (bo tròn hẳn).
- **Bên bệnh nhân:** menu viên thuốc ở trên (cao 80), nội dung rộng 1200 px căn giữa. Màn đặt khám chia hai cột: nội dung bên trái, thẻ "Lịch khám của bạn" bên phải.
- **Bên bác sĩ:** sidebar trái rộng 264, nền như trang, đường kẻ dọc 1 px bên phải; mục đang chọn có nền surface và vòng 1,5 px mực; thanh trên cùng có ô tìm bệnh nhân.
- **Thẻ:** nền surface, viền 1 px border/default, bo lg, padding 24 hoặc 32. Không đổ bóng; chỉ modal, menu tài khoản và thông báo nổi (toast) có bóng nhẹ.
- **Mỗi vùng chỉ một nút chính.** Hành động hoàn tất (xác nhận và thanh toán, tôi đã thanh toán, lưu hồ sơ, đăng nhập, đăng ký) dùng nút nền mực đặc; nút "Tiếp tục" trong luồng đặt khám (P5a, P5b) dùng nút viền mực `v4/Nút chính` (luật A3). Nút phụ có viền 1 px mực, nút thứ ba là chữ. Nút ba cỡ: L cao 52, M cao 44, S cao 36.
- **Ô đang chọn (luật A4):** viền 1,5 px màu mực kèm nền sage. Viền mực là dấu hiệu bắt buộc, vì nền sage chỉ hơn trắng 1,05 lần nên không dùng một mình để phân biệt trạng thái. Thẻ chọn dạng radio (ô phương thức, giờ khám) giữ bo 10 như ô nhập.
- **Modal** mở giữa màn hình, có nền mờ phía sau, bấm ra ngoài thì đóng. **Toast** hiện ở góc trên bên phải. **Menu tài khoản** thả xuống ngay dưới avatar.

## 5. Quy tắc câu chữ

- Viết hoa chữ đầu câu, không viết IN HOA cả cụm (trừ logo SERELLE).
- Không nối thông tin bằng dấu "·"; viết thành câu ngắn có dấu phẩy.
- Số thập phân dùng dấu phẩy (5,2 mmol/L). Tiền ghi dạng "150.000 đ". Ngày dạng "Thứ Sáu, 04/12/2026". Giờ dạng "09:00 – 11:00".
- Tên nút nói đúng việc sẽ xảy ra và giữ nguyên trong cả luồng, ví dụ nút "Xem hóa đơn" mở hóa đơn, nút "Hủy phiếu" thì hộp xác nhận cũng ghi "Hủy phiếu".
- Dùng đúng chữ trong Figma: "Thanh toán ngay", "Hướng dẫn thêm", "Đặt lịch lại", "Xem kết quả khám".
- Màu đỏ chỉ dành cho dị ứng, vắng mặt và hủy.

## 6. Component

Mọi component nằm ở trang `Foundations & Components`. Nên dựng thành component React cùng tên để dùng lại.

| Component | Biến thể chính |
|---|---|
| Button | Primary (nền mực), Secondary (viền), Ghost (chữ), Danger soft, Danger; cỡ L 52, M 44, S 36. Riêng nút "Tiếp tục" của luồng đặt khám dùng `v4/Nút chính` (viền mực, rê chuột đổi nền mực, cao 52) |
| Input, Select, Date field, Time field | Default, Focus, Filled, Disabled, Error (Input và Select); cao 48, viền `border/strong`, nhãn ở trên, chú thích ở dưới. Lỗi: viền `danger-text` 1 px kèm dòng `Caption/12` màu `danger-text` ngay dưới ô |
| Radio card, Checkbox, Toggle | Thường và đang chọn |
| Status chip, Demo chip | Theo bảng màu chip ở mục 2: chấm và chữ, nền màu chỉ cho Vắng, Đã hủy, Dị ứng |
| Allergy alert | Dị ứng, Chưa khai, Không dị ứng |
| Header / Khách, Header / Bệnh nhân | Menu viên thuốc, mục đang mở có viền trong 1,5 px; chuông có số chưa đọc |
| Menu tài khoản | Hồ sơ bệnh nhân, Đăng xuất |
| Sidebar / Bác sĩ | Nền như trang; 6 mục đang mở; khối người dùng (avatar, tên, phòng) và Đăng xuất (nút chữ) ở cuối |
| Footer | Nền như trang; chữ SERELLE lớn, hàng thông tin (địa chỉ, giờ khám, liên kết) và chim bói cá đậu |
| Stepper | 4 bước đặt khám: Chuyên khoa, Lịch khám, Xác nhận, Thanh toán |
| Booking summary | Thẻ "Lịch khám của bạn" |
| Doctor card, Time slot | Thẻ bác sĩ (bấm cả thẻ là chọn, không có huy hiệu "Đang chọn"; khung giờ xếp 2 cột); ô khung giờ với 5 trạng thái: Còn chỗ, Sắp đầy, Hết chỗ, Đã qua, Đang chọn |
| `v4/Lịch tháng`, `v4/Ngày lịch` | Lịch chọn ngày ở bước Lịch khám; ô ngày có 4 trạng thái: Thường, Hôm nay, Đang chọn, Không khả dụng |
| Date chip | Thành phần cũ, không còn dùng ở P5b; giữ trong file Figma |
| Phiếu khám | Phiếu có cuống bên trái nền xanh tím nhạt `#E6EAFF` (chữ mực) và số thứ tự lớn. Màu cuống gán trực tiếp trong Figma, chưa có biến |
| Empty state | Màn trống là khung thẻ có tiêu đề, một câu và một nút, không có tranh; tab hoặc danh sách rỗng dùng vòng icon |
| Toast, Modal shell | Thông báo nổi (ba loại: Thành công, Thông tin, Lỗi); khung hộp thoại |
| Logo | Tone Forest hiện màu đen (nền sáng), Tone Ivory hiện trắng ngà (nền đen) |

**Menu viên thuốc.** Mỗi mục menu là một viên bo tròn hẳn, cao 36, nền surface, chữ chính; mục đang mở có viền trong 1,5 px màu chính, không đổi kích thước. Logo ở mọi trang trỏ về `/`.

```css
.nav-pills { display: flex; gap: 6px; }
.nav-pill {
  display: inline-flex;
  align-items: center;
  height: 36px;
  padding: 0 18px;
  border-radius: 9999px;
  background: var(--color-surface);
  color: var(--color-ink);
  font: 600 12px/16px 'Plus Jakarta Sans', sans-serif;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}
.nav-pill[aria-current='page'] { box-shadow: inset 0 0 0 1.5px var(--color-ink); }
```

Icon dùng bộ **Lucide** (`lucide-react`), nét 1,75.

## 7. Ảnh

- **Tranh màu nước:** hiện không màn nào trong Figma dùng, kể cả Trang chủ. Đăng nhập, Hướng dẫn đặt lịch, Bài viết và các màn trống chỉ có chữ và thẻ; hàng cây phía trên footer cũng không còn trong thiết kế. Chín tệp tranh đã xuất sẵn vào `client/public/images/illustrations/` nhưng chưa dùng. Nếu dùng lại thì đặt trên nền trang với chế độ hòa trộn `multiply` (CSS `mix-blend-mode: multiply`) để nền giấy trắng của tranh hòa vào nền trang.
- **Ảnh của Trang chủ:** ảnh hai bàn tay và chim bói cá nằm trong tệp `client/public/rive/serelle-home.riv`; ảnh tĩnh dự phòng là `client/public/images/hero-poster.png`. Không dùng `multiply`.
- **Ảnh chụp:** chân dung 4 bác sĩ, sảnh chờ, phòng khám. Không dùng `multiply`.
- Lấy ảnh: toàn bộ 18 tệp ảnh nền tảng (logo SVG, 6 ảnh chụp, 9 tranh màu nước chưa dùng, `qr-demo.png`) đã xuất sẵn vào `client/public/images/` (xem bảng đường dẫn ở [[Quy ước mã nguồn|Quy-uoc-ma-nguon]] mục 6).
- Ảnh bác sĩ và phòng khám là ảnh minh họa cho bản demo, không phải người và nơi có thật. Ảnh bàn tay và chim bói cá trên Trang chủ được tạo bằng AI cho bản demo.

## 8. Quy ước bổ sung khi dựng màn hình từ Figma

Khi triển khai từng màn, áp dụng các quy tắc đã chốt sau để thống nhất với [[Danh sách API|Danh-sach-API]]:

- **Ảnh kết quả khám (`P13`, `M5`, `D3`, `D5`, `D5c`, `MD1`):** theo mục 5.9, tên ảnh hiển thị chính là `image.name` (tên tệp bỏ đuôi). Không dựng tiêu đề riêng, chip trạng thái hay khối kết luận riêng cho từng ảnh trên `M5`, `MD1`, `P13`, `D3`, `D5`, `D5c`; phần kết luận đọc ở ô `"Kết quả cận lâm sàng"` (`labResults`) của lượt khám.
- **Trạng thái khung giờ (`TimeSlot`):** Còn chỗ, Sắp đầy, Hết chỗ, Đã qua hiện bằng chấm 6 px kèm chữ (xanh, cam, xám, xám), không nền, theo Figma `Time slot` (`282:216`). Nếu `StatusChip` hoặc `labels.ts` còn tô nền hay viền cho Hết chỗ và Đã qua thì đổi theo Figma.
- **Lịch chọn ngày ở `P5b`:** dựng theo Figma `v4/Lịch tháng` (`634:3374`) và `v4/Ngày lịch` (`634:3373`). Ô `Không khả dụng` gồm Thứ 7, Chủ nhật, ngày đã qua, ngày quá 30 ngày và ngày ngoài tháng. Ô ngày không có trạng thái "Hết chỗ": bác sĩ hết lịch được ẩn khỏi danh sách bác sĩ của ngày đó (xem [[Danh sách API|Danh-sach-API]] mục 5.5). `P5b-1`, `P5b-2`, `P5b-3` là ba trạng thái của cùng một màn.
- **Nút "Tiếp tục" ở `P5a` và `P5b`:** dùng `v4/Nút chính` (`651:495`). Khi chưa chọn đủ (P5b-1, P5b-2) nút hiện mờ 0,35 và không bấm được. Nút vô hiệu chưa có biến thể riêng trên Figma: nút nền mực đặc vô hiệu dùng nền `border/default` và chữ `muted`, nút viền vô hiệu dùng viền `border/default` và chữ `muted`; chọn cách làm khi code, miễn nhìn ra được là không bấm được.
- **Lỗi hệ thống và lỗi nhập liệu:** `T6` là toast `Lỗi` ("Có lỗi xảy ra") cho lỗi `INTERNAL_ERROR`; ô nhập lỗi theo trạng thái `Error` ở mục 6, khung mẫu `P1 · Đăng nhập · Sai mật khẩu`.
- **Ba trường hợp ở `P10` (chưa vẽ trên Figma, theo mục 5.24 và 5.26):** `"Đã đến"` hiện 2 nút `"Xem phiếu khám"`, `"Xem hóa đơn"`; `"Vắng"` chỉ hiện `"Xem hóa đơn"` (không hoàn tiền); phiếu chờ thanh toán đã quá giờ nằm ở nhóm `Đã qua`, chip `"Chờ thanh toán"`, ẩn `"Thanh toán ngay"` và chỉ còn nút `"Hủy phiếu"`.
- **Ô `Phường / Xã` ở `P2`:** dùng `Input` nhập tay theo mục 5.10, dù khung Figma `289:1203` vẽ biểu tượng `Select`.
- **Tab `"Ví điện tử"` ở `P8`:** hiển thị cùng ảnh `/images/qr-demo.png`, thêm dòng `"Ví SERELLE Pay (demo)"`, giữ nguyên 3 nút bên dưới.
- **Đích bấm thông báo ở `P12/P15`:** thông báo `MEDICATION_REMINDER` (`target.type = REMINDER`) cuộn tới và tô sáng lịch nhắc tương ứng ở cột phải cùng trang; `RESULT` mở `/ket-qua-kham` chọn đúng lượt khám đó; `APPOINTMENT` mở hộp phiếu khám `M6`.
- **Tên nút gửi thử email:** giữ đúng chữ trên từng khung Figma (`P9`: `"Gửi thử email nhắc"`; trang Thông báo: `"Gửi thử email nhắc lịch"` và `"Gửi thử email nhắc uống thuốc"`).
- **Đầu trang `D6`:** chỉ nối `", có thẻ BHYT"` khi `todayAppointment?.hasInsurance === true`; chip lượt khám dùng đúng chữ Figma `"Lượt của tôi"` và `"Bác sĩ khác, chỉ xem"`.
- **Hóa đơn `P17`:** chỉ dựng dưới dạng hộp thoại `Modal` (`M2`) mở từ `P9`/`P10`, không có trang riêng `/hoa-don/:id`.

## 9. Khung Figma theo chức năng

Link mở thẳng khung trong Figma.

**Khách và bệnh nhân**

| Chức năng | Khung |
|---|---|
| P0 | [H1 Trang chủ · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2464), [H2 Đang cuộn · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2541), [H3 Tuyên ngôn · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2634), [H4 Toàn trang · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2689), [H1b Trang chủ · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2771), [H2b Đang cuộn · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2874), [H3b Tuyên ngôn · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-2993), [H4b Toàn trang · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=446-3061), [Hero (10 biến thể)](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=444-721), [Nút Đặt lịch khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=443-285), [Menu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=443-317), [Câu giới thiệu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=443-318) |
| P0b | [P0b Hướng dẫn · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=283-143), [P0b · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=283-243), [Header / Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=280-159), [Header / Bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=280-411), [Footer](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=280-426) |
| P1 | [P1 Đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-489), [P1 Sai mật khẩu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=711-3818), [P1a Đăng ký](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-547), [P1b Quên mật khẩu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-608), [T3 Đã cập nhật mật khẩu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-2117), [Menu tài khoản](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1872) |
| P2 | [P2 Hồ sơ bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1203), [P2b Hồ sơ từ đặt khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=711-3622), [T1 Đã lưu hồ sơ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1889) |
| P4, P5 | [P5a Chọn chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-604), [P5b-1 Chưa chọn ngày](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=648-3044), [P5b-2 Đã chọn ngày](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=648-2747), [P5b-3 Đã chọn bác sĩ và giờ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-759), [M3 Hồ sơ bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1713), [M4 Chi tiết chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1789), [M7 Khung giờ đã đầy](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=712-3013), [Lịch tháng](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=634-3374), [Ngày lịch](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=634-3373), [Nút chính](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=651-495) |
| P6, P7 | [P6/P7 Xác nhận](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-1008) |
| P8 | [P8 Thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=288-1032), [M1b Hủy phiếu chưa thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1851) |
| P9 | [P9 Phiếu khám điện tử](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=288-1215), [M6a Phiếu khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1993), [M6c Phiếu khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-2057), [T2 Đã gửi email nhắc thử](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1902) |
| P10 | [P10 Lịch hẹn](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1360), [P10 Trống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1559) |
| P11 | [M1 Hủy phiếu đã thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1608), [M1b](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1851), [M1c](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1878), [T4 Đã hủy phiếu đã thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=711-3764), [T5 Đã hủy phiếu chưa thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=711-3777) |
| P12, P15 | [P12/P15 Thông báo và nhắc thuốc](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1619) |
| P13 | [P13 Kết quả khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1430), [P13 Trống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1563), [M5 Ảnh kết quả](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1837), [M5b](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1956) |
| P17 | [M2 Xem trước hóa đơn](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1645), [M2c](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1902), [M2d](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1929) |
| Chung | [T6 Toast Lỗi hệ thống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=712-3082) |
| P18 | [P18 Bài viết · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-246), [P18 · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-417), [Chi tiết · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-602), [Chi tiết · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-697) |

**Bác sĩ**

| Chức năng | Khung |
|---|---|
| D1 | [D0 Đăng nhập (lưu trữ, không code, dùng chung P1)](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=313-988), [D1 Hồ sơ bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=295-562) |
| D2 | [D2 Lịch làm việc](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=294-691) |
| D3, D4 | [D3/D4 Lịch hẹn hôm nay](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=293-2) |
| D5 | [D5 Nhập kết quả khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=293-290), [TD1 Đã lưu kết quả khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=313-973) |
| D6 | [D6 Hồ sơ bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=293-467) |
| D6a | [D6a Danh sách bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=294-314), [D6a Không tìm thấy](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=294-563) |
| D5b | [D5b Đơn thuốc đã kê](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=295-683) |
| D5c | [D5c Kết quả cận lâm sàng](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=295-865), [MD1 Xem ảnh cận lâm sàng](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=295-1046) |

## 10. Trang chủ động (P0)

Trang chủ (`/`) gồm ba phần liền nhau trên nền `#E8E8E6`: menu dính trên cùng, vùng Hero, rồi phần Tuyên ngôn và Footer. Không có khối chuyên khoa, bác sĩ hay bài viết, và chỉ có đúng một nút "Đặt lịch khám".

- **Hero:** chữ SERELLE khổng lồ, hai bàn tay ảnh thật (bác sĩ từ trái, lòng bàn tay úp; bệnh nhân từ phải, lòng bàn tay ngửa) nằm trước chữ, chim bói cá đậu trên nút. Phần hình chạy trong canvas Rive; nút, khẩu hiệu và liên kết là HTML đặt lên trên.
- **Rê chuột vào nút:** chim bay đi, hai ngón trỏ chỉ vào hai mép nút. **Bấm nút:** hai đầu ngón chạm nút, sau 400 ms chuyển trang.
- **Cuộn:** hai bàn tay tách ra hai mép, chữ SERELLE mờ dần, rồi hiện câu tuyên ngôn "Mỗi khung giờ chỉ 15 người, để bác sĩ đủ thời gian lắng nghe bạn." từng dòng một, sau cùng là Footer.
- **Giảm chuyển động** (`prefers-reduced-motion`): đứng yên ở trạng thái thường, tuyên ngôn hiện ngay.
- **Hai bản:** Khách (nút đến Đăng nhập) và Đã đăng nhập (nút đến bước chọn chuyên khoa).

Cách dựng, API điều khiển Rive, tọa độ và mã mẫu: xem [[Trang chủ động|Trang-chu-dong]].

## 11. Cổng quản trị

Cổng quản trị (A1 đến A7) nằm ở trang Figma [Luồng Admin](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=814-576). Cổng này dùng **bộ màu và phông riêng**, khác bộ Giấy và mực của bệnh nhân và bác sĩ; chỉ logo chữ SERELLE và màu trạng thái lấy từ `SERELLE Tokens`. Giá trị trong file Figma là sự thật; bảng dưới ghi giá trị ngày 22/12/2026.

### 11.1 Biến màu `admin/*`

| Biến Figma | Mã màu | Dùng cho |
|---|---|---|
| admin/accent | #1E293B | Nút chính, chip trạng thái đang chọn, trang hiện tại ở phân trang, công tắc bật, loạt dữ liệu 1 của biểu đồ |
| admin/accent-soft | #F1F5F9 | Nền mục đang chọn ở thanh bên, nền icon thẻ số |
| admin/on-accent | #FFFFFF | Chữ và icon trên nền accent |
| admin/bg | #F8F8F6 | Nền vùng nội dung |
| admin/surface | #FFFFFF | Thanh bên, thanh trên cùng, thẻ, hộp thoại |
| admin/border | #E2E2DE | Viền thẻ, đường kẻ bảng |
| admin/border-soft | #ECECE8 | Đường kẻ phụ, nền hàng đầu bảng |
| admin/border-strong | #D0D0CB | Viền nút phụ, viền ô nhập |
| admin/text | #111111 | Chữ chính |
| admin/text-secondary | #575752 | Chữ phụ, nhãn |
| admin/slate-mid | #334155 | Đầu thanh gradient (loạt Đã khám) |
| admin/slate-light | #64748B | Cuối thanh gradient, trục biểu đồ |
| admin/slate-track | #E2E8F0 | Nền thanh tiến độ, nền đồng hồ |
| admin/chart-2 | #E11D48 | Loạt dữ liệu 2 (Đã hủy, Tái khám) |
| admin/chart-3 | #FBBF24 | Phần Lịch đặt ở ô Lượt khám theo chuyên khoa |
| admin/age-1 đến admin/age-5 | #0F172A, #334155, #64748B, #94A3B8, #CBD5E1 | 5 nhóm tuổi, từ Trên 60 đến Dưới 18 |
| admin/trend-up-text, -bg, -border | #15803D, #DCFCE7, #4ADE80 | Chip tăng (kèm ▲) |
| admin/trend-down-text, -bg, -border | #B91C1C, #FEE2E2, #F87171 | Chip giảm (kèm ▼) |

Chip trạng thái của bảng (Hoạt động, Đã khóa, Hoàn tất, Đã hủy, Vắng, Đã thanh toán…) dùng `color/status/*` của `SERELLE Tokens` như mục 2.

### 11.2 Kiểu chữ

Phông **Google Sans Flex** cho mọi chữ của cổng quản trị; riêng logo chữ SERELLE dùng `v3/Logo/20` (Plus Jakarta Sans) như các cổng khác. Text style tiền tố `Admin/`:

| Style | Cỡ / dòng | Dùng cho |
|---|---|---|
| Admin/PageTitle/22 | SemiBold 22 / 28 | Tiêu đề trang ở thanh trên cùng |
| Admin/Greeting/18 | Medium 19 / 24 | Lời chào ở A1 |
| Admin/CardTitle/15 | Medium 15 / 20 | Tiêu đề thẻ |
| Admin/Hero/40 | Medium 40 / 46 | Số lớn ở ô A1 |
| Admin/Number/34 | Medium 34 / 38 | Số lớn phụ |
| Admin/Metric/22 | SemiBold 22 / 26 | Số của thẻ số |
| Admin/SubMetric/18 | SemiBold 18 / 22 | Số ở ô con |
| Admin/Nav/13, Admin/Nav/13 SemiBold | 13 / 18 | Mục thanh bên (thường, đang chọn) |
| Admin/Body/13 | Regular 13 / 19 | Chữ nội dung, câu trong hộp thoại |
| Admin/Table/12, Admin/Table/12 Medium | 12 / 17 | Ô bảng, tiêu đề cột |
| Admin/Label/12, Admin/Badge/12 | 12 / 16 | Nhãn, chip |

Không có chữ nhỏ hơn 12 px.

### 11.3 Khung chung và component

- Khung 1440 × 900. Thanh bên rộng 248, thanh trên cùng cao 68 (chỉ tiêu đề trang). Vùng nội dung nền `admin/bg`, lề 22.
- Component: [Admin/Sidebar](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=810-794) (một biến thể cho mỗi mục đang chọn), [Admin/Topbar](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=810-501). Thẻ số, chip thay đổi, bộ lọc dạng nút, bảng, phân trang, hộp xác nhận và màn trống dựng thành component dùng chung trong `client/src/components/admin/`.
- Mục đang chọn ở thanh bên: nền `admin/accent-soft`, chữ `Admin/Nav/13 SemiBold`.
- Số viết kiểu Việt Nam: dấu chấm ngăn nghìn, dấu phẩy thập phân; tiền ghi "150.000 đ".

### 11.4 Khung Figma theo chức năng

Tên khung trên Figma giữ tên cũ, bảng dưới ghi khung nào thuộc chức năng nào.

| Chức năng | Khung |
|---|---|
| A0 (đăng nhập) | [P1 · Đăng nhập · Tài khoản bị khóa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=817-4529) (trang Luồng bệnh nhân) |
| A1 Tổng quan | [A1 · Tổng quan](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=814-577) |
| A2 Lịch đặt khám | [A5 · Lịch đặt khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=878-2196) |
| A3 Bệnh nhân | [A2 · Bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=864-1793), [A2b · Xác nhận khóa tài khoản](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=815-1444) |
| A4 Chuyên khoa | [A3 · Chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=816-1292), [A3b · Sửa chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=816-1812) |
| A5 Bác sĩ | [A2 · Tài khoản (tab Tài khoản)](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=815-746), [A2a · Tạo tài khoản bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=815-1050), [A2b · Xác nhận khóa tài khoản](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=815-1444), [A2c · Không tìm thấy](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=815-1767), [A3a · Bác sĩ (tab Nhận khám)](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=816-1479) |
| A6 Thanh toán | [A6 · Thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=878-2532) |
| A7 Nhật ký hoạt động | [A4 · Nhật ký hoạt động](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=817-1593), [A4a · Nhật ký trống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=817-1851) |
