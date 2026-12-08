# Trang chủ động (P0)

Trang này mô tả cách dựng Trang chủ mới của SERELLE (route `/`): canvas Rive chạy bằng WebGL2, kết hợp lớp HTML đặt lên trên. Nguồn thiết kế là file Figma `Serelle UX/UI prototype` (khung ở [[Thiết kế giao diện|Thiet-ke-giao-dien]] mục 9) và tệp Rive `serelle-home.riv`. Thư viện: `@rive-app/react-webgl2@4.42.0` (lõi `@rive-app/webgl2@2.58.0`). Công việc: SE-74, repo `Serelle-HMS/web`, thư mục `client/` (React 19, Vite 6, React Router 7, Tailwind CSS v4).

---

## 1. Tổng quan

Trang chủ mới (`/`) gồm **3 phần nối liền trên cùng nền `#E8E8E6`** (không thêm khối chuyên khoa, bác sĩ, bài viết hay nút đặc thứ hai):

1. **Menu dính trên cùng (`HomeHeader` — HTML):** `position: sticky; top: 0`, logo chữ `SERELLE` bên trái, dải viên thuốc kính mờ bên phải (`Khách` hoặc `Đã đăng nhập`).
2. **Vùng Hero (`HomeHero` — Canvas Rive + Lớp HTML đè lên):**
   - **Bên trong canvas Rive (`serelle-home.riv`, artboard `Hero` `1440 × 900`):** `Nền`, `Nắng`, `Bóng cửa sổ`, `Bóng rèm` (dùng Vector Feathering), chữ `SERELLE` khổng lồ, `Bóng tay bác sĩ`, `Bóng tay bệnh nhân` (độ đục 12%, lệch màn hình `+36, +48`), `Tay bác sĩ` (Cỡ C), `Tay bệnh nhân` (Cỡ C), `Chim bói cá`.
   - **Bên trên canvas (HTML thật để đảm bảo SEO, truy cập bàn phím và chuyển trang):** `<h1 class="sr-only">`, nút `<button>` **`Đặt lịch khám`**, và khối **`Câu giới thiệu`** + link `XEM CÁCH ĐẶT LỊCH` ở góc trái dưới.
   - **Không có listener chuột trong Rive:** mọi tương tác (`hover`, `near`, `press`, `scroll`, `reduceMotion`) được React truyền vào Rive thông qua **ViewModel Data Binding (`HeroVM`)**.
3. **Phần Tuyên ngôn (`HomeManifesto` — HTML) + `Footer` dùng chung** của SERELLE.

---

## 2. Tệp cần có trong `client/public/`

| Tệp nguồn (thư mục bàn giao Trang chủ) | Đường dẫn đích trong repo | Dung lượng / Kích thước |
|---|---|---|
| `rive/serelle-home.riv` | `client/public/rive/serelle-home.riv` | 2.353.866 byte (khoảng 2,24 MB) |
| `assets/hero-poster.png` | `client/public/images/hero-poster.png` | 2.233.225 byte, 2880 × 1800 (2x, trạng thái thường) |

Tệp `.riv` xuất từ gói Rive Free nên trình duyệt hiển thị một màn chào ngắn của Rive khi tải tệp. Không cần xử lý thêm.

---

## 3. Cài đặt thư viện & 4 quy tắc WebGL2 bắt buộc

```bash
cd client
npm install @rive-app/react-webgl2@4.42.0 @fontsource-variable/plus-jakarta-sans
```

### 4 quy tắc bắt buộc phải tuân thủ

- **(a) KHÔNG dùng `@rive-app/react-canvas` (hay `@rive-app/canvas`):** Gói `canvas` dùng Canvas2D **không hỗ trợ Vector Feathering** của Rive — nếu dùng sẽ mất hoàn toàn độ mờ mềm của `Nắng`, `Bóng cửa sổ` và `Bóng rèm` (biến thành các mảng hình sắc cạnh). Phải dùng **`@rive-app/react-webgl2`** (Rive Renderer).
- **(b) Bắt buộc có ảnh tĩnh `"Thường"` làm fallback khi không có WebGL2:** Luôn kiểm tra `supportsWebGL2()` trước khi khởi tạo Rive, và hiển thị `/images/hero-poster.png` trong cả 3 trường hợp: (1) thiết bị/trình duyệt không có WebGL2, (2) `.riv` đang tải (`!ready`), (3) `.riv` tải lỗi (`loadError`). Nút HTML `Đặt lịch khám` và `Câu giới thiệu` vẫn hoạt động bình thường trên nền ảnh poster.
- **(c) Chỉ một instance Rive duy nhất trên trang, dừng khi khuất và hủy sạch khi unmount:** Không render hai `<RiveComponent>` cùng lúc; dùng `IntersectionObserver` gọi `rive.pause()` khi hero ra khỏi khung nhìn và `rive.play()` khi quay lại; gọi `rive.cleanup()` khi component unmount để trả lại WebGL2 context ngay lập tức.
- **(d) Khi `prefers-reduced-motion: reduce` bật — đứng yên ngay ở trạng thái Thường:** Không đợi hook chạy sau frame đầu (sẽ bị nháy khung Intro). Dùng `autoBind: false` kết hợp `onRiveReady` để gán `reduceMotion = true` và `scroll = 0` **trước khi frame 0 render**, khiến `HeroSM` đi thẳng vào `Đứng` (`Tay_Thường`), `ĐậuYên` (`Chim_ĐậuYên`) và `Yên` (`Nắng_Yên`).

---

## 4. API ViewModel Data Binding (`HeroVM`) & State Machine (`HeroSM`)

Phiên bản Rive hiện tại sử dụng **Data Binding (ViewModels)** thay cho State Machine Inputs kiểu cũ (`useStateMachineInput` không điều khiển được các condition của `HeroSM`).

- **Artboard:** `Hero`
- **State Machine:** `HeroSM` (3 layer: `Tay`, `Chim`, `Nắng`; `0` mouse listener)
- **ViewModel mặc định gắn vào `Hero`:** `HeroVM` (instance mặc định: `Instance`)

| Property (`HeroVM`) | Kiểu Rive | Hook React (`@rive-app/react-webgl2`) | Giá trị mặc định | Khi nào code React cập nhật |
|---|---|---|---|---|
| `hover` | Boolean | `useViewModelInstanceBoolean('hover', vmi)` | `false` | `true` khi con trỏ vào nút `Đặt lịch khám` **hoặc** nút nhận focus bàn phím (`Tab`); `false` khi rời chuột / blur. |
| `near` | Boolean | `useViewModelInstanceBoolean('near', vmi)` | `false` | `true` khi con trỏ nằm trong vùng nút nới rộng `160 px` mỗi phía (quy đổi theo bề rộng hero hiện tại); `false` khi ra ngoài hoặc rời hero. |
| `press` | Trigger | `useViewModelInstanceTrigger('press', vmi)` | — | Gọi `triggerPress()` khi bấm chuột hoặc nhấn `Enter`/`Space` trên nút `Đặt lịch khám`, sau đó chờ `400 ms` rồi mới `navigate(...)`. |
| `scroll` | Number (`0–100`) | `useViewModelInstanceNumber('scroll', vmi)` | `0` | Tiến độ cuộn hero × 100 (`0` ở đầu trang → `100` khi đã cuộn hết chiều cao hero). Luôn đặt `0` khi `reduceMotion = true`. |
| `reduceMotion` | Boolean | `useViewModelInstanceBoolean('reduceMotion', vmi)` | `false` | Khớp `window.matchMedia('(prefers-reduced-motion: reduce)').matches` (gán ngay trong `onRiveReady` và lắng nghe sự kiện `change`). |

---

## 5. Công thức 12 Data Binding Formula Converters cho `scroll` (`0–100`)

Cuộn trang được gắn trực tiếp từ `HeroVM.scroll` (`0–100`) lên 6 nhóm cha `Cuộn · *`, không xung đột với keyframe của các lớp con trong `Tay`, `Chim`, `Nắng`. Hai bàn tay và bóng tách ra hai mép với hệ số `800·p`; chim mờ hẳn trước khi chạm menu dính.

> **Lưu ý đơn vị nội bộ của Rive Data Binding:** `x`/`y` tính bằng **px**; `opacity` (key `18`) tính trong khoảng **`0.0 → 1.0`**; `rotation` (key `15`) tính bằng **radian** (`6° = 0.104719755 rad`, chia `100` = `0.00104719755 rad` cho mỗi đơn vị `scroll`).

| # | Nhóm đích trong Rive | Node ID | Property (Key) | Tên Converter | Công thức (`{Input}` = `HeroVM.scroll` `0..100`) | Giá trị tại `0` → `50` → `100` |
|---:|---|---|---|---|---|---|
| 1 | `Cuộn · Ánh sáng` | `1-30` | `y` (`14`) | `Scroll_LightY` | `1.8 * {Input}` | `0` → `+90` → `+180 px` (0,8× tốc độ cuộn) |
| 2 | `Cuộn · Chữ SERELLE` | `1-31` | `y` (`14`) | `Scroll_WordmarkY` | `3.6 * {Input}` | `0` → `+180` → `+360 px` (0,6× tốc độ cuộn) |
| 3 | `Cuộn · Chữ SERELLE` | `1-31` | `opacity` (`18`) | `Scroll_WordmarkOpacity` | `max(0, min(1, (90 - {Input}) / 40))` | `1.0` (`≤50`) → `0.5` (`70`) → `0.0` (`≥90`) |
| 4 | `Cuộn · Tay bác sĩ` | `1-186` | `x` (`13`) | `Scroll_DocX_800` | `-160 - 8.0 * {Input}` | `-160` → `-560` → `-960 px` (`-800·p`) |
| 5 | `Cuộn · Bóng bác sĩ` | `1-184` | `x` (`13`) | `Scroll_DocShadowX_800` | `-124 - 8.0 * {Input}` | `-124` → `-524` → `-924 px` (luôn `+36 px` so với tay) |
| 6 | `Cuộn · Tay bệnh nhân` | `1-187` | `x` (`13`) | `Scroll_PatX_800` | `1600 + 8.0 * {Input}` | `1600` → `2000` → `2400 px` (`+800·p`) |
| 7 | `Cuộn · Bóng bệnh nhân` | `1-185` | `x` (`13`) | `Scroll_PatShadowX_800` | `1636 + 8.0 * {Input}` | `1636` → `2036` → `2436 px` (luôn `+36 px` so với tay) |
| 8 | `Cuộn · Tay bác sĩ` | `1-186` | `r` (`15`) | `Scroll_DocRot` | `0.00104719755 * {Input}` | `0°` → `+3°` → `+6°` (xoay chúi xuống) |
| 9 | `Cuộn · Bóng bác sĩ` | `1-184` | `r` (`15`) | `Scroll_DocRot` | `0.00104719755 * {Input}` | `0°` → `+3°` → `+6°` |
| 10 | `Cuộn · Tay bệnh nhân` | `1-187` | `r` (`15`) | `Scroll_PatRot` | `-0.00104719755 * {Input}` | `0°` → `-3°` → `-6°` (xoay chúi xuống) |
| 11 | `Cuộn · Bóng bệnh nhân` | `1-185` | `r` (`15`) | `Scroll_PatRot` | `-0.00104719755 * {Input}` | `0°` → `-3°` → `-6°` |
| 12 | `Cuộn · Chim` | `1-1247` | `opacity` (`18`) | `Scroll_BirdOpacity` | `max(0, min(1, (14 - {Input}) / 9))` | `1.0` (`≤5`) → `0.44` (`10`) → `0.0` (`≥14`, mờ hẳn trước khi chạm menu) |

---

## 6. Bảng tọa độ thật trên artboard `1440 × 900` & cách canh HTML khớp canvas

Khung `.home-hero` giữ đúng tỉ lệ **`aspect-ratio: 1440 / 900`**, rộng `100%`, **`position: relative`** (**cuộn cùng trang, KHÔNG dùng `position: sticky`**). Canvas Rive phủ kín `100% × 100%` với `Fit.Contain` và `Alignment.Center`, nên mọi phần tử HTML đặt theo **phần trăm của `.home-hero`** sẽ luôn khớp khít tuyệt đối ở mọi độ rộng màn hình (1440 px, 1280 px, 1920 px…).

| Thành phần | Tọa độ thật trên artboard `1440 × 900` | Vị trí CSS theo % | Ghi chú căn chỉnh |
|---|---|---|---|
| **`Mốc nút` (`Đặt lịch khám`)** | Tâm **`(720.5, 222)`**, kích thước **`181 × 52 px`** · mép trái `630`, mép phải `811`, mép trên `196`, mép dưới `248` | `left: 50.03%` (`50%`, `translateX(-50%)`); `top: 21.78%` (`196 / 900`); rộng `181 / 1440 = 12.57%` (hoặc `min-width` + tỷ lệ `clamp`) | Hai đầu ngón trỏ ở `hover = true` chỉ đúng `(606, 222)` & `(835, 222)` (cách mép nút `24 px`); ở `press` chạm `(628, 222)` & `(813, 222)` (`±2 px`). Chân chim bói cá đặt đúng trên `y = 196` (`x = 777`). |
| **Chữ `SERELLE` (trong Rive)** | Vector SVG từ `Plus Jakarta Sans ExtraBold` `248 px`, tracking `-4%`, ink `962.24 × 190.71 px`, `x = 238.9`, cap-top `y = 300.3`, baseline `y = 491.0` | Không dựng bằng HTML (nằm trong Rive) | Đã có `<h1 class="sr-only">` cho screen reader & SEO. |
| **`Câu giới thiệu` (HTML)** | `x = 120`, **`y = 728`** (né cổ tay áo bác sĩ, kết thúc ở `y = 711`), rộng `320` | `left: 8.33%` (`120 / 1440`); `top: 80.89%` (`728 / 900`); `width: 22.22%` (`320 / 1440`) | Trôi cùng trang `1×` và mờ dần theo công thức `clamp((y - 90) / 70, 0, 1)` để không đè lên logo `SERELLE`. |
| **Vùng gần nút (`near`)** | Nới `160 px` quanh hộp nút theo tỉ lệ artboard 1440 | `pad = 160 * (hero.offsetWidth / 1440)` | Dùng trong `onPointerMove` của `.home-hero`. |

### Quy tắc cuộn trang & mờ dần (bắt buộc)

1. **Canvas cuộn cùng trang (KHÔNG sticky) & quy đổi `scroll = 100`:**
   - `.home-hero` nằm trong luồng tài liệu bình thường (`position: relative`).
   - `scroll = 100` ứng với **`window.scrollY === heroRef.current.offsetHeight`** — tức **`900 px`** khi chiều rộng màn hình là `1440 px` (tổng quát: `heroHeight = heroWidth × 900 / 1440`, ví dụ ở màn hình `1280 px` thì `heroHeight = 800 px` → cuộn `800 px` là đạt `scroll = 100`).
   - Công thức:
     ```ts
     const heroHeight = heroRef.current.offsetHeight || 1;
     const p = Math.min(Math.max(window.scrollY / heroHeight, 0), 1);
     setScroll(reduced ? 0 : p * 100);
     ```
2. **Câu giới thiệu mờ dần khi tiến gần menu/logo góc trái trên:**
   - Gọi `y = taglineRef.current.getBoundingClientRect().top` (tọa độ đỉnh khối chữ so với viewport):
     $$\text{opacity}_{\text{tagline}} = \operatorname{clamp}\!\left(\frac{y - 90}{70},\; 0,\; 1\right)$$
   - `y ≥ 160` → `opacity = 1`; `y ≤ 90` → `opacity = 0`; ở giữa nội suy tuyến tính. Đặt `pointer-events: none` khi `opacity < 0.05`.
3. **Nút HTML (`Đặt lịch khám`) và chim (`Chim bói cá`) phải mờ hẳn trước khi ra khỏi khung / đè vào menu dính:**
   - **Chim bói cá (tự động bên trong `.riv`):** converter `Scroll_BirdOpacity = max(0, min(1, (14 - scroll) / 9))` làm chim bắt đầu mờ ở `scroll = 5` (`scrollY = 45 px`) và **mờ hẳn về `0` ở `scroll = 14`** (`scrollY = 126 px`, khi chân chim còn cách mép trên khung `70 px` và nằm dưới menu dính `10 px`).
   - **Nút HTML `Đặt lịch khám` (trong React):** áp dụng cùng dải khoảng hở menu `90..160 px` theo `btnTop = btnRef.current.getBoundingClientRect().top`:
     $$\text{opacity}_{\text{cta}} = \operatorname{clamp}\!\left(\frac{\text{btnTop} - 90}{70},\; 0,\; 1\right)$$
     Tại `scroll = 0`, `btnTop ≈ 196 ≥ 160` nên `opacity = 1`. Khi cuộn xuống `36 → 106 px`, nút mờ mượt về `0` cùng nhịp với chim bói cá và **mờ hẳn trước khi chạm đáy thanh menu dính (`y = 60`) hoặc mép trên khung nhìn (`y = 0`)**. Khi `opacity < 0.05`, đặt `pointer-events: none` và `tabIndex = -1` (nếu không đang focus) để không bấm nhầm.

---

## 7. Đường dẫn thật từ router repo `Serelle-HMS/web` (`client/src/routes.tsx`)

| Nút / Mục điều hướng | Route thật trong `client/src/routes.tsx` |
|---|---|
| Logo `SERELLE` | `/` |
| Nút **`Đặt lịch khám`** (Khách) | `/dang-nhap` (`P1`) |
| Nút **`Đặt lịch khám`** (Đã đăng nhập, vai trò `PATIENT`) | `/dat-lich/chuyen-khoa` (`P5a`) |
| Link **`XEM CÁCH ĐẶT LỊCH`** & menu `HƯỚNG DẪN ĐẶT LỊCH` | `/huong-dan-dat-lich` (`P0b`) |
| Menu `BÀI VIẾT SỨC KHỎE` / `BÀI VIẾT` | `/bai-viet` (`P18`) |
| Menu `ĐĂNG NHẬP` | `/dang-nhap` (`P1`) |
| Menu `LỊCH HẸN` | `/lich-hen` (`P10/P11`) |
| Menu `KẾT QUẢ KHÁM` | `/ket-qua-kham` (`P13`) |
| Nút chuông thông báo | `/thong-bao` (`P12/P15`) |
| Menu tài khoản → `Hồ sơ bệnh nhân` | `/ho-so` (`P2`) |

---

## 8. Mã mẫu `HomeHero.tsx` (TypeScript, React 19 + `@rive-app/react-webgl2@4.42.0`)

```tsx
import { useCallback, useEffect, useMemo, useRef, useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { ArrowRight } from 'lucide-react';
import {
  useRive,
  useViewModelInstanceBoolean,
  useViewModelInstanceNumber,
  useViewModelInstanceTrigger,
  Layout,
  Fit,
  Alignment,
  type Rive,
} from '@rive-app/react-webgl2';
import './HomeHero.css';

const ARTBOARD = 'Hero';
const STATE_MACHINE = 'HeroSM';
const VIEW_MODEL = 'HeroVM';
const NEAR_PX_AT_1440 = 160;

function supportsWebGL2(): boolean {
  if (typeof document === 'undefined') return false;
  try {
    const c = document.createElement('canvas');
    return Boolean(c.getContext('webgl2'));
  } catch {
    return false;
  }
}

function clamp01(v: number): number {
  return Math.min(Math.max(v, 0), 1);
}

interface HomeHeroProps {
  loggedIn: boolean;
}

export function HomeHero({ loggedIn }: HomeHeroProps) {
  const navigate = useNavigate();
  const hasWebGL2 = useMemo(() => supportsWebGL2(), []);

  const heroRef = useRef<HTMLElement>(null);
  const btnRef = useRef<HTMLButtonElement>(null);
  const taglineRef = useRef<HTMLDivElement>(null);
  const navTimerRef = useRef<number | null>(null);

  const [ready, setReady] = useState(false);
  const [loadError, setLoadError] = useState(false);
  const [btnState, setBtnState] = useState<'idle' | 'hover' | 'press'>('idle');
  const [ctaOpacity, setCtaOpacity] = useState(1);
  const [taglineOpacity, setTaglineOpacity] = useState(1);

  // Ràng buộc ViewModel TRƯỚC frame 0 để reduceMotion = true đi thẳng vào tư thế Thường
  const handleRiveReady = useCallback((riveInstance: Rive) => {
    const vm = riveInstance.viewModelByName(VIEW_MODEL);
    const vmi = vm?.defaultInstance();
    if (vmi) {
      const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      const pReduce = vmi.boolean('reduceMotion');
      const pScroll = vmi.number('scroll');
      if (pReduce) pReduce.value = reduced;
      if (pScroll) pScroll.value = 0;
      riveInstance.setViewModelInstance(vmi);
      riveInstance.bind();
    }
    setReady(true);
  }, []);

  const { rive, RiveComponent } = useRive(
    hasWebGL2
      ? {
          src: '/rive/serelle-home.riv',
          artboard: ARTBOARD,
          stateMachines: STATE_MACHINE,
          autoplay: true,
          autoBind: false,
          layout: new Layout({
            fit: Fit.Contain,
            alignment: Alignment.Center,
          }),
          onRiveReady: handleRiveReady,
          onLoadError: () => setLoadError(true),
        }
      : null,
  );

  const vmi = rive?.viewModelInstance ?? null;
  const { setValue: setHover } = useViewModelInstanceBoolean('hover', vmi);
  const { setValue: setNear } = useViewModelInstanceBoolean('near', vmi);
  const { trigger: firePress } = useViewModelInstanceTrigger('press', vmi);
  const { setValue: setScroll } = useViewModelInstanceNumber('scroll', vmi);
  const { setValue: setReduceMotion } = useViewModelInstanceBoolean('reduceMotion', vmi);

  // Hủy instance Rive sạch khi unmount (tránh rò rỉ WebGL2 context)
  useEffect(() => {
    return () => {
      if (navTimerRef.current !== null) {
        window.clearTimeout(navTimerRef.current);
      }
      rive?.cleanup();
    };
  }, [rive]);

  // Đồng bộ prefers-reduced-motion khi người dùng đổi cài đặt hệ thống
  useEffect(() => {
    const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
    const apply = () => {
      setReduceMotion(mq.matches);
      if (mq.matches) setScroll(0);
    };
    apply();
    mq.addEventListener('change', apply);
    return () => mq.removeEventListener('change', apply);
  }, [setReduceMotion, setScroll]);

  // Dừng Rive khi hero khuất khỏi viewport để tiết kiệm GPU
  useEffect(() => {
    const el = heroRef.current;
    if (!el || !rive) return;
    const io = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) rive.play();
        else rive.pause();
      },
      { threshold: 0.01 },
    );
    io.observe(el);
    return () => io.disconnect();
  }, [rive]);

  // Cuộn: scroll 0–100 + làm mờ dần nút HTML và câu giới thiệu trước khi chạm menu / ra khỏi khung
  useEffect(() => {
    let raf = 0;
    const update = () => {
      const hero = heroRef.current;
      if (!hero) return;
      const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      const heroHeight = hero.offsetHeight || 1;
      const p = clamp01(window.scrollY / heroHeight);
      setScroll(reduced ? 0 : p * 100);

      if (taglineRef.current) {
        const y = taglineRef.current.getBoundingClientRect().top;
        setTaglineOpacity(clamp01((y - 90) / 70));
      }
      if (btnRef.current) {
        const btnTop = btnRef.current.getBoundingClientRect().top;
        setCtaOpacity(clamp01((btnTop - 90) / 70));
      }
    };
    const onScrollOrResize = () => {
      cancelAnimationFrame(raf);
      raf = requestAnimationFrame(update);
    };
    update();
    window.addEventListener('scroll', onScrollOrResize, { passive: true });
    window.addEventListener('resize', onScrollOrResize, { passive: true });
    return () => {
      cancelAnimationFrame(raf);
      window.removeEventListener('scroll', onScrollOrResize);
      window.removeEventListener('resize', onScrollOrResize);
    };
  }, [setScroll]);

  // Vùng gần nút (160 px quy đổi theo artboard 1440 px)
  const handlePointerMove = (e: React.PointerEvent<HTMLElement>) => {
    const btn = btnRef.current;
    const hero = heroRef.current;
    if (!btn || !hero || ctaOpacity < 0.05) {
      setNear(false);
      return;
    }
    const r = btn.getBoundingClientRect();
    const pad = NEAR_PX_AT_1440 * (hero.offsetWidth / 1440);
    const inside =
      e.clientX > r.left - pad &&
      e.clientX < r.right + pad &&
      e.clientY > r.top - pad &&
      e.clientY < r.bottom + pad;
    setNear(inside);
  };

  const handleActivate = () => {
    setBtnState('press');
    firePress();
    if (navTimerRef.current !== null) window.clearTimeout(navTimerRef.current);
    navTimerRef.current = window.setTimeout(() => {
      navigate(loggedIn ? '/dat-lich/chuyen-khoa' : '/dang-nhap');
    }, 400);
  };

  const showPoster = !hasWebGL2 || loadError || !ready;

  return (
    <section
      ref={heroRef}
      className="home-hero"
      onPointerMove={handlePointerMove}
      onPointerLeave={() => {
        setNear(false);
        setHover(false);
        setBtnState('idle');
      }}
    >
      <h1 className="sr-only">SERELLE – Đặt lịch khám trực tuyến</h1>

      {showPoster && (
        <img
          className="home-hero__poster"
          src="/images/hero-poster.png"
          alt=""
          aria-hidden="true"
        />
      )}

      {hasWebGL2 && !loadError && (
        <RiveComponent className="home-hero__canvas" aria-hidden="true" />
      )}

      <button
        ref={btnRef}
        type="button"
        className={`home-hero__cta home-hero__cta--${btnState}`}
        style={{
          opacity: ctaOpacity,
          pointerEvents: ctaOpacity < 0.05 ? 'none' : 'auto',
        }}
        onPointerEnter={() => {
          setHover(true);
          setBtnState('hover');
        }}
        onPointerLeave={() => {
          setHover(false);
          setBtnState('idle');
        }}
        onFocus={() => {
          setHover(true);
          setBtnState('hover');
        }}
        onBlur={() => {
          setHover(false);
          setBtnState('idle');
        }}
        onClick={handleActivate}
      >
        <span className="home-hero__cta-icon" aria-hidden="true">
          <ArrowRight size={16} strokeWidth={1.75} />
        </span>
        <span>Đặt lịch khám</span>
      </button>

      <div
        ref={taglineRef}
        className="home-hero__tagline"
        style={{
          opacity: taglineOpacity,
          pointerEvents: taglineOpacity < 0.05 ? 'none' : 'auto',
        }}
      >
        <p className="home-hero__tagline-text">
          Chăm sóc sức khỏe,
          <br />
          bắt đầu từ
          <br />
          sự lắng nghe.
        </p>
        <span className="home-hero__tagline-line" aria-hidden="true" />
        <Link to="/huong-dan-dat-lich" className="home-hero__tagline-link">
          <span>XEM CÁCH ĐẶT LỊCH</span>
          <ArrowRight size={14} strokeWidth={1.75} aria-hidden="true" />
        </Link>
      </div>
    </section>
  );
}
```

---

## 9. CSS mẫu (`HomeHero.css`), Biến màu & Phông chữ

### 9.1 Nạp phông `Plus Jakarta Sans` có subset `vietnamese`

Trong `client/src/main.tsx` (hoặc trang chủ):

```ts
// Kiểm tra gói @fontsource-variable/plus-jakarta-sans có file vietnamese-wght-normal.woff2
import '@fontsource-variable/plus-jakarta-sans';
```

*(Hoặc thêm `<link>` Google Fonts trong `client/index.html` có đủ weights `400;500;600;800` — Google Fonts tự trả về subset `vietnamese` theo `unicode-range`.)*

### 9.2 CSS biến màu, Hero, Sticky Menu & Phần Tuyên ngôn

```css
/* Biến màu Trang chủ v3 (trùng bộ Giấy và mực v2.4) */
:root {
  --home-bg: #e8e8e6;
  --home-bg-light: #f4f4f2;
  --home-ink: #111111;
  --home-ink-soft: #2b2b29;
  --home-muted: #5e5e5a;
  --home-on-ink: #f7f7f5;
  --home-pill: rgb(247 247 245 / 0.8);
  --home-line: rgb(17 17 17 / 0.25);
  --home-shadow: rgb(0 0 0 / 0.12);
  --font-home: 'Plus Jakarta Sans Variable', 'Plus Jakarta Sans', sans-serif;
}

.home-page {
  background: var(--home-bg);
  color: var(--home-ink);
  font-family: var(--font-home);
}

/* Menu dính trên cùng (Trang chủ v3) */
.home-header {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px 40px 0;
  pointer-events: none;
}

.home-header__logo,
.home-header__pills {
  pointer-events: auto;
}

.home-header__logo {
  font-weight: 800;
  font-size: 20px;
  line-height: 24px;
  letter-spacing: -0.02em;
  color: var(--home-ink);
  text-decoration: none;
}

.home-header__pills {
  display: flex;
  align-items: center;
  gap: 6px;
}

.home-header__pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 36px;
  padding: 0 16px;
  border-radius: 999px;
  background: var(--home-pill);
  border: 1px solid rgb(255 255 255 / 0.6);
  backdrop-filter: blur(12px);
  color: var(--home-ink);
  font-size: 12px;
  line-height: 16px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-decoration: none;
}

/* Hero — cuộn cùng trang, KHÔNG sticky */
.home-hero {
  position: relative;
  width: 100%;
  aspect-ratio: 1440 / 900;
  background: var(--home-bg);
  overflow: hidden;
  /* Kéo lên sát đỉnh viewport dưới menu sticky */
  margin-top: -60px;
}

.home-hero__canvas,
.home-hero__poster {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}

/* Nút Đặt lịch khám — căn đúng tâm Mốc nút (720.5, 222), kích thước 181 × 52 trên 1440 × 900 */
.home-hero__cta {
  position: absolute;
  left: 50%;
  top: 21.78%; /* 196 / 900 */
  transform: translateX(-50%) scale(1);
  display: inline-flex;
  align-items: center;
  gap: 12px;
  height: 52px;
  min-width: 181px;
  padding: 0 24px 0 10px;
  border: none;
  border-radius: 999px;
  background: var(--home-ink);
  color: var(--home-on-ink);
  font-family: var(--font-home);
  font-size: 16px;
  line-height: 20px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
  z-index: 3;
}

.home-hero__cta--hover {
  transform: translateX(-50%) scale(1.03);
}

.home-hero__cta--press {
  transform: translateX(-50%) scale(0.97);
  transition-duration: 120ms;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

.home-hero__cta:focus-visible {
  outline: 2px solid var(--home-ink);
  outline-offset: 3px;
}

.home-hero__cta-icon {
  width: 32px;
  height: 32px;
  border-radius: 999px;
  background: var(--home-on-ink);
  color: var(--home-ink);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
}

.home-hero__cta--hover .home-hero__cta-icon {
  transform: translateX(3px);
}

/* Câu giới thiệu — góc trái dưới (x=120, y=728, rộng 320 trên 1440 × 900) */
.home-hero__tagline {
  position: absolute;
  left: 8.33%;  /* 120 / 1440 */
  top: 80.89%;  /* 728 / 900 */
  width: 22.22%; /* 320 / 1440 */
  min-width: 260px;
  display: flex;
  flex-direction: column;
  z-index: 3;
}

.home-hero__tagline-text {
  font-size: clamp(18px, 1.667vw, 24px);
  line-height: 1.25;
  font-weight: 500;
  letter-spacing: -0.01em;
  color: var(--home-ink);
  margin: 0;
}

.home-hero__tagline-line {
  display: block;
  width: 180px;
  height: 1px;
  background: var(--home-line);
  margin: 20px 0 12px;
}

.home-hero__tagline-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  line-height: 16px;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--home-ink);
  text-decoration: none;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Phần Tuyên ngôn (1440 × 900) */
.home-manifesto {
  min-height: 900px;
  background: var(--home-bg);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 120px 24px;
  text-align: center;
}

.home-manifesto__quote {
  max-width: 760px;
  font-size: clamp(36px, 3.89vw, 56px);
  line-height: 1.18;
  font-weight: 500;
  letter-spacing: -0.02em;
  color: var(--home-ink);
}

.home-manifesto__line {
  display: block;
  opacity: 0;
  transform: translateY(24px);
  transition:
    opacity 600ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 600ms cubic-bezier(0.22, 1, 0.36, 1);
}

.home-manifesto--visible .home-manifesto__line {
  opacity: 1;
  transform: translateY(0);
}
.home-manifesto--visible .home-manifesto__line:nth-child(2) { transition-delay: 120ms; }
.home-manifesto--visible .home-manifesto__line:nth-child(3) { transition-delay: 240ms; }

.home-manifesto__rule {
  width: 1px;
  height: 64px;
  margin: 48px 0 16px;
  background: var(--home-line);
  transform: scaleY(0);
  transform-origin: top;
  transition: transform 500ms cubic-bezier(0.22, 1, 0.36, 1) 400ms;
}

.home-manifesto--visible .home-manifesto__rule {
  transform: scaleY(1);
}

.home-manifesto__meta {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  color: var(--home-muted);
  font-size: 14px;
  line-height: 22px;
  opacity: 0;
  transition: opacity 400ms cubic-bezier(0.22, 1, 0.36, 1) 800ms;
}

.home-manifesto--visible .home-manifesto__meta {
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .home-manifesto__line,
  .home-manifesto__rule,
  .home-manifesto__meta {
    opacity: 1 !important;
    transform: none !important;
    transition: none !important;
  }
}
```

### 9.3 Mã mẫu `HomeManifesto.tsx` (`IntersectionObserver` ngưỡng 70%, chạy một lần)

```tsx
import { useEffect, useRef, useState } from 'react';
import { Stethoscope } from 'lucide-react';

export function HomeManifesto() {
  const ref = useRef<HTMLElement>(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      setVisible(true);
      return;
    }
    const io = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setVisible(true);
          io.disconnect(); // Chỉ chạy một lần, không lặp khi cuộn lên
        }
      },
      { rootMargin: '0px 0px -30% 0px', threshold: 0.01 }, // Mép trên đi vào 70% chiều cao màn hình
    );
    io.observe(el);
    return () => io.disconnect();
  }, []);

  return (
    <section ref={ref} className={`home-manifesto ${visible ? 'home-manifesto--visible' : ''}`}>
      <p className="home-manifesto__quote">
        <span className="home-manifesto__line">Mỗi khung giờ chỉ 15 người,</span>
        <span className="home-manifesto__line">để bác sĩ đủ thời gian</span>
        <span className="home-manifesto__line">lắng nghe bạn.</span>
      </p>
      <span className="home-manifesto__rule" aria-hidden="true" />
      <div className="home-manifesto__meta">
        <Stethoscope size={20} strokeWidth={1.5} color="#111111" aria-hidden="true" />
        <p>
          6 chuyên khoa · Thứ 2 – Thứ 6
          <br />
          Khu phố 34, Phường Linh Xuân, TP. Hồ Chí Minh
        </p>
      </div>
    </section>
  );
}
```

---

## 10. Danh sách kiểm thử thủ công trên trình duyệt

- [ ] **Mở trang (`1440 × 900`):** ánh sáng feather mềm hiện ra (0–600 ms), chữ `SERELLE` trồi lên (200–1000 ms), hai tay trượt vào (600–1500 ms), chim bay vào (1300–2200 ms) đậu đúng mép trên nút `Đặt lịch khám`.
- [ ] **Vector Feathering:** `Nắng`, `Bóng cửa sổ`, `Bóng rèm` mềm mịn, không có cạnh sắc (xác nhận đang chạy WebGL2, không dùng `react-canvas`).
- [ ] **Rê chuột vào nút (`hover = true`):** chim bay đi về góc trên phải, hai ngón trỏ chỉ thẳng vào hai mép nút cách `24 px`, nút phóng `1.03×`, mũi tên dịch phải `3 px`.
- [ ] **Rời chuột khỏi nút (`hover = false`):** tay hạ về thở nhẹ, sau đúng `2 giây` chim bay về đậu lại.
- [ ] **Rê chuột vào vùng gần nút (`near = true`):** chim bay đi (tay không đổi); rời rồi quay lại trước 2 giây thì hủy bay về.
- [ ] **Bấm nút / Enter / Space (`press`):** nút thu `0.97×`, hai đầu ngón trỏ chạm mép nút, sau `400 ms` chuyển đúng `/dang-nhap` (Khách) hoặc `/dat-lich/chuyen-khoa` (Đã đăng nhập).
- [ ] **Tab bàn phím:** `Tab` tới nút `Đặt lịch khám` chạy giống hệt hover, hiện vòng focus rõ `2 px #111111` cách nút `3 px`.
- [ ] **Cuộn trang (`0 → 100`):** canvas cuộn cùng trang; nút HTML và chim mờ hẳn trước khi chạm menu dính; câu giới thiệu mờ theo `(y - 90)/70` không đè logo; hai tay tách ra hai mép và ra gần hết ở `80` (hết hoàn toàn ở `81`); `SERELLE` mờ dần từ `50 → 90`; phần Tuyên ngôn hiện từng dòng khi đi vào 70% màn hình (chỉ chạy 1 lần).
- [ ] **`prefers-reduced-motion: reduce`:** tải lại trang không có Intro/thở/lay rèm/nghiêng đầu; `scroll = 0`; hover vẫn hoạt động; tuyên ngôn hiện ngay.
- [ ] **Màn hình `1280 px` rộng:** thu nhỏ cửa sổ còn `1280 px`, nút `Đặt lịch khám`, chim bói cá và `Câu giới thiệu` vẫn khớp đúng vị trí trên canvas.
- [ ] **Fallback không WebGL2:** tắt WebGL2 (hoặc chặn tải `.riv`) → hiện ảnh tĩnh `/images/hero-poster.png`, nút và link vẫn bấm bình thường.
- [ ] **Hiệu năng:** mở DevTools kiểm tra chỉ có 1 WebGL2 context, `rive.pause()` chạy khi cuộn qua Hero, rời trang `/` sang `/dang-nhap` context được giải phóng sạch.
