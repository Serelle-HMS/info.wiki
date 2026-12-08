# Thiết kế giao diện

Trang này là nơi người làm việc **Giao diện** tra cứu khi dựng màn hình: lấy màu, chữ, khoảng cách và link khung Figma của từng chức năng. Thiết kế hoàn tất ngày 02/12/2026; bộ màu **Giấy và mực** và **Trang chủ động** được cập nhật ngày 08/12/2026. Người làm giao diện **không tự thiết kế lại** bố cục, màu hay câu chữ.

## 1. Nguồn thiết kế

- File Figma: [Serelle UX/UI prototype](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype)
- File gồm ba trang:

| Trang Figma | Nội dung |
|---|---|
| [Foundations & Components](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-2) | Biến màu, kiểu chữ, logo, icon, component |
| [Luồng bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-3) | Mọi màn của khách và bệnh nhân |
| [Luồng bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=276-4) | Mọi màn của bác sĩ |

- Prototype bấm thử được: luồng "Luồng bệnh nhân" bắt đầu ở P0 Khách, luồng "Luồng bác sĩ" bắt đầu ở D0.
- **Phân xử khi khác nhau:** về giao diện thì theo Figma, về nghiệp vụ thì theo [[Danh sách chức năng|Danh-sach-chuc-nang]]. Thấy Figma thiếu một trạng thái (ví dụ lỗi nhập liệu) thì dựng theo component có sẵn và báo nhóm trưởng.
- **Kích thước:** chỉ làm cho máy tính. Thiết kế ở khung 1440 px, phải hiển thị đúng từ 1280 px trở lên. Không làm giao diện điện thoại.
- Lấy số đo và mã màu của một khung: mở khung trong Figma, bật **Dev Mode** (phím Shift + D).

## 2. Bộ màu Giấy và mực

Cả web dùng một tông xám trắng và đen, trùng với Trang chủ, nên khi chuyển từ Trang chủ sang Đăng nhập hay Đặt khám màu không đổi. Xám hơi ấm (đỏ và xanh lá nhỉnh hơn xanh dương một chút) để không bị ám xanh. Không có màu nhấn: điểm nhấn chỉ là độ đậm và cỡ chữ. Màu trạng thái (xanh lá, vàng, đỏ, tím) giữ nguyên vì mang ý nghĩa. Không dùng xanh dương, xám lạnh hay bảng màu mặc định của Tailwind. Mọi màu trong Figma đều là biến, tên biến dưới đây trùng với Figma.

Tên biến `brand/forest`, `brand/sage`, `brand/jade` được giữ từ bản trước để code không phải đổi tên; giá trị hiện là màu đen và xám.

| Biến Figma | Mã màu | Dùng cho |
|---|---|---|
| color/brand/forest | #111111 | Màu chính: nút chính, chữ tiêu đề, logo, sidebar bác sĩ, footer, cuống phiếu khám |
| color/brand/forest-hover | #2B2B29 | Nút chính khi rê chuột |
| color/brand/forest-raised | #2B2B29 | Mục đang chọn trên sidebar, đường kẻ trên nền đen |
| color/brand/sage | #DCDCD8 | Nền ô đang chọn, nền avatar |
| color/brand/sage-50 | #EDEDEA | Nền ô ngày, hàng đang chọn, thanh nhắc |
| color/brand/jade | #111111 | Số bước 01–04, chữ "Hôm nay", badge trên chuông |
| color/brand/jade-soft | #DCDCD8 | Nền nhãn "Mới" |
| color/brand/jade-text | #111111 | Chữ trên nền jade-soft |
| color/bg/canvas | #E8E8E6 | Nền trang |
| color/bg/surface | #F7F7F5 | Nền thẻ, modal, ô nhập |
| color/bg/mist | #DEDEDB | Tag, đầu bảng, chip trung tính, khung giờ bị khóa |
| color/border/default | #D2D2CE | Đường kẻ, viền thẻ |
| color/border/strong | #858580 | Viền ô nhập, nút viền |
| color/text/primary | #111111 | Chữ chính |
| color/text/secondary | #555551 | Chữ phụ |
| color/text/muted | #5A5A56 | Placeholder, chữ mờ |
| color/text/on-brand | #F7F7F5 | Chữ trên nền đen |
| color/text/on-brand-muted | #B5B5B0 | Chữ phụ trên nền đen |
| color/status/success-text / -bg | #2E6A4C / #E2EEE4 | Hoàn tất, Đã thanh toán, Còn chỗ, Không dị ứng |
| color/status/warning-text / -bg | #7E5300 / #F5E8CC | Chờ thanh toán, Sắp đầy, Chưa khai |
| color/status/danger-text / -bg | #9B3426 / #F6E0DA | Dị ứng, Vắng, Đã hủy, nút hủy |
| color/status/progress-text / -bg | #5A3D6B / #ECE3F0 | Đang khám |
| color/overlay/scrim | #111111, độ mờ 45 % | Nền mờ sau modal |

Mọi cặp chữ và nền ở trên đạt chuẩn tương phản WCAG AA (từ 4,5:1 với chữ thường); viền ô nhập đạt 3:1 trở lên.

**Màu của chip trạng thái**

| Trạng thái | Cách tô |
|---|---|
| Chờ khám, Đã hoàn tiền | Nền mist, chữ secondary |
| Đã đến | Không nền, viền và chữ màu chính (`brand/forest`) |
| Đang khám | progress |
| Hoàn tất, Đã thanh toán, Còn chỗ, Không dị ứng | success |
| Chờ thanh toán, Sắp đầy, Chưa khai | warning |
| Vắng, Đã hủy, Dị ứng | danger |
| Hết chỗ, Đã qua | Nền surface, viền border/default (`line`), chữ muted, không bấm được (khớp Figma `280:66`) |

**Gợi ý khai báo trong Tailwind** (Tailwind 3, `tailwind.config.ts`; nếu dùng Tailwind 4 thì khai báo tương đương trong `@theme`):

```ts
theme: {
  extend: {
    colors: {
      forest: { DEFAULT: '#111111', hover: '#2B2B29', raised: '#2B2B29' },
      sage: { DEFAULT: '#DCDCD8', 50: '#EDEDEA' },
      jade: { DEFAULT: '#111111', soft: '#DCDCD8', text: '#111111' },
      canvas: '#E8E8E6',
      surface: '#F7F7F5',
      mist: '#DEDEDB',
      line: { DEFAULT: '#D2D2CE', strong: '#858580' },
      ink: { DEFAULT: '#111111', secondary: '#555551', muted: '#5A5A56', 'on-brand': '#F7F7F5', 'on-brand-muted': '#B5B5B0' },
      success: { text: '#2E6A4C', bg: '#E2EEE4' },
      warning: { text: '#7E5300', bg: '#F5E8CC' },
      danger: { text: '#9B3426', bg: '#F6E0DA' },
      progress: { text: '#5A3D6B', bg: '#ECE3F0' },
    },
    fontFamily: {
      display: ['Fraunces', 'serif'],
      sans: ['"Be Vietnam Pro"', 'sans-serif'],
      home: ['"Plus Jakarta Sans Variable"', '"Plus Jakarta Sans"', 'sans-serif'],
    },
    borderRadius: { sm: '6px', md: '10px', lg: '16px', xl: '24px' },
  },
},
```

## 3. Kiểu chữ

Ba phông, đều có trên Google Fonts và hỗ trợ tiếng Việt: **Fraunces** cho tiêu đề và số lớn, **Be Vietnam Pro** cho mọi chữ còn lại, và **Plus Jakarta Sans** riêng cho Trang chủ. Không dùng Inter hay phông mặc định của trình duyệt.

| Kiểu (tên trong Figma) | Phông | Cỡ / chiều cao dòng | Dùng cho |
|---|---|---|---|
| Display/56 | Fraunces Light | 56 / 64 | Tiêu đề hiển thị lớn |
| Heading/40 | Fraunces Regular | 40 / 48 | Tiêu đề trang lớn |
| Heading/32 | Fraunces Regular | 32 / 40 | Tiêu đề trang |
| Heading/24 | Fraunces Regular | 24 / 32 | Tiêu đề khối |
| Heading/20 | Fraunces SemiBold | 20 / 28 | Tiêu đề thẻ |
| Number/36 | Fraunces Regular | 36 / 40 | Số thứ tự, số ngày |
| Title/18 | Be Vietnam Pro SemiBold | 18 / 26 | Tên bác sĩ, tên bệnh nhân |
| Title/16 | Be Vietnam Pro SemiBold | 16 / 24 | Tiêu đề hàng |
| Body/16 | Be Vietnam Pro Regular | 16 / 26 | Nội dung |
| Body/16 Medium | Be Vietnam Pro Medium | 16 / 26 | Nút cỡ lớn |
| Body/14 | Be Vietnam Pro Regular | 14 / 22 | Nội dung phụ |
| Body/14 Medium | Be Vietnam Pro Medium | 14 / 22 | Nút cỡ vừa, nhãn ô nhập |
| Body/14 SemiBold | Be Vietnam Pro SemiBold | 14 / 22 | Giá trị nổi bật |
| Caption/12 | Be Vietnam Pro Regular | 12 / 18 | Chú thích |
| Caption/12 Medium | Be Vietnam Pro Medium | 12 / 18 | Chip |

Không có chữ nào nhỏ hơn 12 px. Đoạn văn bài viết rộng tối đa 680 px.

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
- **Bên bác sĩ:** sidebar trái rộng 264, nền đen (`brand/forest`); thanh trên cùng có ô tìm bệnh nhân.
- **Thẻ:** nền surface, viền 1 px border/default, bo lg, padding 24 hoặc 32. Không đổ bóng; chỉ modal, menu tài khoản và thông báo nổi (toast) có bóng nhẹ.
- **Mỗi vùng chỉ một nút chính tô đặc**, các nút khác là nút viền hoặc nút chữ.
- **Ô đang chọn:** nền sage (xám nhạt), viền 1,5 px màu chính (đen), kèm dấu check. Nút chính là nền đen đặc, nên ô đang chọn và nút chính phải nhìn khác nhau rõ.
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
| Button | Primary, Secondary (viền), Ghost (chữ), Danger soft, Danger; cỡ L 48, M 40, S 32 |
| Input, Select, Date field, Time field | Default, Focus, Filled, Disabled; nhãn ở trên, chú thích ở dưới |
| Radio card, Checkbox, Toggle | Thường và đang chọn |
| Status chip, Demo chip | Theo bảng màu trạng thái ở mục 2 |
| Allergy alert | Dị ứng, Chưa khai, Không dị ứng |
| Header / Khách, Header / Bệnh nhân | Menu viên thuốc, mục đang mở có viền trong 1,5 px; chuông có số chưa đọc |
| Menu tài khoản | Hồ sơ bệnh nhân, Đăng xuất |
| Sidebar / Bác sĩ | 6 mục đang mở; thẻ bác sĩ và Đăng xuất ở cuối |
| Footer | Nền đen, tranh hàng cây phía trên |
| Stepper | 4 bước đặt khám |
| Booking summary | Thẻ "Lịch khám của bạn" |
| Doctor card, Date chip, Time slot | Thẻ bác sĩ có dải ngày; ô ngày; ô khung giờ với 5 trạng thái |
| Phiếu khám | Phiếu có cuống đen và số thứ tự lớn |
| Empty state | Màn trống có tranh hoặc icon, tiêu đề, một câu và một nút |
| Toast, Modal shell | Thông báo nổi; khung hộp thoại |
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
  font: 600 12px/16px 'Be Vietnam Pro', sans-serif;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}
.nav-pill[aria-current='page'] { box-shadow: inset 0 0 0 1.5px var(--color-ink); }
```

Icon dùng bộ **Lucide** (`lucide-react`), nét 1,75.

## 7. Ảnh

- **Tranh màu nước:** hàng cây (trên footer), ảnh bài viết, tranh trang đăng nhập, tranh 4 bước hướng dẫn, tranh màn trống. Đặt trên nền trang với chế độ hòa trộn `multiply` (CSS `mix-blend-mode: multiply`) để nền giấy trắng của tranh hòa vào nền xám trắng. Trang chủ không dùng tranh màu nước.
- **Ảnh của Trang chủ:** ảnh hai bàn tay và chim bói cá nằm trong tệp `client/public/rive/serelle-home.riv`; ảnh tĩnh dự phòng là `client/public/images/hero-poster.png`. Không dùng `multiply`.
- **Ảnh chụp:** chân dung 4 bác sĩ, sảnh chờ, phòng khám. Không dùng `multiply`.
- Lấy ảnh: toàn bộ 18 tệp ảnh nền tảng (logo SVG, 6 ảnh chụp, 9 tranh màu nước, `qr-demo.png`) đã xuất sẵn vào `client/public/images/` (xem bảng đường dẫn ở [[Quy ước mã nguồn|Quy-uoc-ma-nguon]] mục 6).
- Ảnh bác sĩ và phòng khám là ảnh minh họa cho bản demo, không phải người và nơi có thật. Ảnh bàn tay và chim bói cá trên Trang chủ được tạo bằng AI cho bản demo.

## 8. Quy ước bổ sung khi dựng màn hình từ Figma

Khi triển khai từng màn, áp dụng các quy tắc đã chốt sau để thống nhất với [[Danh sách API|Danh-sach-API]]:

- **Ảnh kết quả khám (`P13`, `M5`, `D3`, `D5`, `D5c`, `MD1`):** theo mục 5.9, tên ảnh hiển thị chính là `image.name` (tên tệp bỏ đuôi). Không dựng tiêu đề riêng, chip trạng thái hay khối kết luận riêng cho từng ảnh trên `M5`, `MD1`, `P13`, `D3`, `D5`, `D5c`; phần kết luận đọc ở ô `"Kết quả cận lâm sàng"` (`labResults`) của lượt khám.
- **Màu chip `Hết chỗ` và `Đã qua`:** theo Figma `280:66` (`bg-surface border border-line text-ink-muted`), đã đồng bộ sẵn trong `StatusChip` và `labels.ts`.
- **Ô ngày bị khóa ở `P5b` (`DateChip`):** trạng thái thứ 4 (chưa vẽ trên Figma) dùng nền `bg-mist`, viền `border-line`, chữ `text-ink-muted`, dòng dưới ghi `"Hết chỗ"` hoặc `"Đã qua"`, trạng thái `disabled` (đã dựng sẵn trong component `DateChip`).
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
| P1 | [P1 Đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-489), [P1a Đăng ký](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-547), [P1b Quên mật khẩu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=286-608), [T3 Đã cập nhật mật khẩu](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-2117), [Menu tài khoản](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1872) |
| P2 | [P2 Hồ sơ bệnh nhân](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1203), [T1 Đã lưu hồ sơ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1889) |
| P4, P5 | [P5a Chọn chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-604), [P5b Chọn bác sĩ và giờ khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-759), [M3 Hồ sơ bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1713), [M4 Chi tiết chuyên khoa](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1789) |
| P6, P7 | [P6/P7 Xác nhận](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=287-1008) |
| P8 | [P8 Thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=288-1032), [M1b Hủy phiếu chưa thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1851) |
| P9 | [P9 Phiếu khám điện tử](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=288-1215), [M6a Phiếu khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1993), [M6c Phiếu khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-2057), [T2 Đã gửi email nhắc thử](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1902) |
| P10 | [P10 Lịch hẹn](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1360), [P10 Trống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=289-1559) |
| P11 | [M1 Hủy phiếu đã thanh toán](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1608), [M1b](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1851), [M1c](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1878) |
| P12, P15 | [P12/P15 Thông báo và nhắc thuốc](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1619) |
| P13 | [P13 Kết quả khám](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1430), [P13 Trống](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=290-1563), [M5 Ảnh kết quả](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1837), [M5b](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1956) |
| P17 | [M2 Xem trước hóa đơn](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=291-1645), [M2c](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1902), [M2d](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=311-1929) |
| P18 | [P18 Bài viết · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-246), [P18 · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-417), [Chi tiết · Khách](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-602), [Chi tiết · Đã đăng nhập](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=285-697) |

**Bác sĩ**

| Chức năng | Khung |
|---|---|
| D1 | [D0 Đăng nhập (bản sao P1)](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=313-988), [D1 Hồ sơ bác sĩ](https://www.figma.com/design/fwN2v5uhZpaPByGMBOjHCW/Serelle-UX-UI-prototype?node-id=295-562) |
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
