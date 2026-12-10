# Component và trạng thái dùng chung

## Màu component theo trạng thái

Đối chiếu bản xuất Figma của thư viện component public ngày 27/11/2026. Mã màu bên dưới tra cùng [Foundations](foundations.md). Các bảng variant trong tài liệu này dẫn đến từng mẫu Figma.

### Nút và liên kết

| Biến thể nút | Nền mặc định | Nền hover | Nền khi nhấn | Chữ và icon | Khi vô hiệu hóa |
| --- | --- | --- | --- | --- | --- |
| Primary | `#0B2D48` | `#0F3556` | `#071F35` | `#FFFFFF` | Nền `#EAF0F4`, chữ/icon `#6B7C8A` |
| Accent | `#B99555` | `#D9C190` | `#D9C190` | `#0B2D48` | Nền `#EAF0F4`, chữ/icon `#6B7C8A` |
| Secondary | `#FFFFFF` | `#F5F8FA` | `#F5F8FA` | `#0B2D48`, cùng màu viền | Nền trắng, viền `#D9E2E8`, chữ/icon `#6B7C8A` |
| Tertiary | Trong suốt | Trong suốt | Trong suốt | `#0B2D48` | Nền trong suốt, chữ/icon `#6B7C8A` |

Nút có focus bàn phím giữ nền mặc định và thêm vòng focus. Khi đang gửi, dùng variant Loading và khóa thao tác gửi lặp. Liên kết chữ chuyển từ navy sang `#0F3556` khi hover. Dùng vòng focus cho nút icon và liên kết theo variant tương ứng.

### Ô nhập, điều hướng và thẻ

| Component | Trạng thái | Thay đổi trong thiết kế |
| --- | --- | --- |
| Field | Focus | Nền trắng, viền `#12699C` 2 px, thêm vòng focus |
| Field | Error | Nền trắng, viền `#B53838` 1,5 px, thông báo lỗi cùng màu |
| Field | Disabled | Nền `#EAF0F4`, viền `#D9E2E8` 1 px, chữ `#6B7C8A` |
| Nav item | Hover / Active | Chữ `#0B2D48`. Giữ dấu hiệu mục hiện hành theo variant Active |
| Tab sản phẩm v2 | Default / Active | Chữ mặc định `#526575`, chữ đang chọn `#182F41`, vạch dưới tab đang chọn `#0B2D48`. Xem [thanh tab desktop](pages/ui05-hestia.md#màu-thanh-tab-desktop) |
| Product card | Hover | Nền trắng, viền `#0B2D48` 1,5 px, bóng `AT/Elevation/Card` |
| Product card | Focus | Nền trắng, viền `#D9E2E8` 1 px, thêm vòng focus |
| Gallery thumb | Selected | Nền `#F5F8FA`, viền `#0B2D48` 2 px |
| Gallery thumb | Focus | Nền `#F5F8FA`, viền `#D9E2E8` 1 px, thêm vòng focus |

- Hover là khi trỏ chuột lên component. Áp dụng trên thiết bị hỗ trợ hover. Trên màn hình cảm ứng, thao tác chạm và trạng thái đã chọn phải hoạt động đầy đủ.
- Pressed là lúc đang nhấn. Active hoặc Selected thể hiện mục đang mở hoặc đã chọn. Focus bàn phím phải thấy rõ kể cả khi một phần tử đồng thời đang được chọn.
- Dùng `AT/Focus/Ring` theo variant. Bản xuất component thể hiện bóng viền `0 0 0 3px rgba(18, 105, 156, 0.5)`. Foundations cũng ghi quy tắc chung 2 px với offset 2 px, nên khi đối chiếu component cụ thể dùng thông số của variant đã xác nhận.
- Lỗi cần có thông báo bằng chữ. Khi Disabled hoặc Loading, kiểm tra cả khả năng tương tác, ngoài màu hiển thị.


## Component Homepage V3

Các component dưới đây thuộc Homepage V3 bản Update [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674) và thay component tương ứng của hệ cũ khi triển khai Trang chủ. Chi tiết section/hiệu ứng xem [UI01 · Trang chủ](pages/ui01-home.md#chuẩn-hiện-hành-homepage-v3-hoàn-thiện-desktop-1440).

| Component | Node | Kích thước mẫu | Trạng thái / hiệu ứng đã xác nhận |
| --- | --- | --- | --- |
| `Site Header` | [728:3008](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3008) | 1488 × 224 (component set) | Chỉ hai variant `Active=None` và `Active=Công nghệ`; header trong suốt, không pill/shadow; mục active màu `#4076CF` |
| `Site Footer` | [728:3014](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3014) | 1440 × 276 | Footer tối giản: logo, địa chỉ, hotline, email, copyright |
| `Floating Contact` | [728:3026](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3026) | 56 × 124 | Hai nút Zalo + Social; trạng thái mở [724:13733](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13733) |
| `Device Card` | [724:13862](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13862) | 920 × 770 (component set) | 400 × 690, radius 32, padding 24/32/40; Hover nền trắng, shadow `0 28px 56px rgba(64,118,207,.18)`, radial glow, ảnh zoom 106%, Smart animate Ease out 300 ms |
| `Partner Card` | [724:13728](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13728) | 880 × 280 (component set) | 380 × 200, radius 24; Hover viền `#4076CF` 35%, shadow `0 20px 40px rgba(64,118,207,.18)`, logo zoom 112%, Smart animate Ease out 250 ms |
| `Stat Card` | [724:13739](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13739) | 932 × 319 (component set) | Highlight=False nền trắng; Highlight=True gradient navy, chữ trắng; padding 36, radius 28, gap 20; gradient stops/shadow/font số NOT VERIFIED |
| `Client Logo` | [724:13752](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13752) | 120 × 120 (component set) | Radius 20, nền trắng, viền `#0F1E3D` 6% 1 px; trên Trang chủ chạy marquee hai hàng ngược chiều, duration NOT VERIFIED |

## Thư viện component và variant

Nguồn [358:1073](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=358-1073). Kích thước variant là kích thước mẫu trong thư viện.
- AT / Icon / search · [360:33](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-33) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / menu · [360:37](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-37) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / close · [360:40](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-40) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / chevron-down · [360:43](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-43) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / chevron-up · [360:46](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-46) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / chevron-left · [360:49](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-49) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / chevron-right · [360:52](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-52) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / arrow-right · [360:55](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-55) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / arrow-left · [360:58](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-58) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / external · [360:61](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-61) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / download · [360:64](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-64) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / file · [360:67](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-67) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / play · [360:71](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-71) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / zoom · [360:74](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-74) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / filter · [360:78](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-78) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / check · [360:81](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-81) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / plus · [360:84](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-84) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / minus · [360:87](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-87) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / phone · [360:90](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-90) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / mail · [360:93](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-93) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / pin · [360:97](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-97) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / clock · [360:101](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-101) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / calendar · [360:105](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-105) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / user · [360:109](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-109) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / alert · [360:113](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-113) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / info · [360:117](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-117) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / check-circle · [360:121](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-121) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / refresh · [360:125](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-125) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / shield · [360:128](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-128) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / wrench · [360:132](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-132) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / training · [360:135](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-135) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / globe · [360:139](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-139) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / message · [360:143](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-143) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / video · [360:146](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-146) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / image · [360:150](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-150) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / layers · [360:155](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-155) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / building · [360:159](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-159) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Icon / eye · [360:162](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-162) · 24 × 24 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Brand / Logo · [360:166](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-166) · 84 × 56 · W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP

### AT / Button · [360:575](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-575)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Emphasis=Primary, Size=MD, State=Default | [360:167](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-167) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Primary, Size=MD, State=Hover | [360:175](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-175) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #0F3556 | 8.0 |
| Emphasis=Primary, Size=MD, State=Pressed | [360:183](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-183) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #071F35 | 8.0 |
| Emphasis=Primary, Size=MD, State=Focus | [360:191](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-191) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Primary, Size=MD, State=Disabled | [360:199](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-199) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #EAF0F4 | 8.0 |
| Emphasis=Primary, Size=MD, State=Loading | [360:207](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-207) | 245 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Primary, Size=SM, State=Default | [360:218](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-218) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Primary, Size=SM, State=Hover | [360:226](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-226) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #0F3556 | 8.0 |
| Emphasis=Primary, Size=SM, State=Pressed | [360:234](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-234) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #071F35 | 8.0 |
| Emphasis=Primary, Size=SM, State=Focus | [360:242](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-242) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Primary, Size=SM, State=Disabled | [360:250](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-250) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #EAF0F4 | 8.0 |
| Emphasis=Primary, Size=SM, State=Loading | [360:258](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-258) | 215 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #0B2D48 | 8.0 |
| Emphasis=Accent, Size=MD, State=Default | [360:269](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-269) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Accent, Size=MD, State=Hover | [360:277](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-277) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #D9C190 | 8.0 |
| Emphasis=Accent, Size=MD, State=Pressed | [360:285](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-285) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #D9C190 | 8.0 |
| Emphasis=Accent, Size=MD, State=Focus | [360:293](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-293) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Accent, Size=MD, State=Disabled | [360:301](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-301) | 217 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #EAF0F4 | 8.0 |
| Emphasis=Accent, Size=MD, State=Loading | [360:309](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-309) | 245 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Accent, Size=SM, State=Default | [360:320](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-320) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Accent, Size=SM, State=Hover | [360:328](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-328) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #D9C190 | 8.0 |
| Emphasis=Accent, Size=SM, State=Pressed | [360:336](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-336) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #D9C190 | 8.0 |
| Emphasis=Accent, Size=SM, State=Focus | [360:344](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-344) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Accent, Size=SM, State=Disabled | [360:352](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-352) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #EAF0F4 | 8.0 |
| Emphasis=Accent, Size=SM, State=Loading | [360:360](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-360) | 215 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #B99555 | 8.0 |
| Emphasis=Secondary, Size=MD, State=Default | [360:371](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-371) | 220 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=MD, State=Hover | [360:379](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-379) | 220 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #F5F8FA | 8.0 |
| Emphasis=Secondary, Size=MD, State=Pressed | [360:387](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-387) | 220 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #F5F8FA | 8.0 |
| Emphasis=Secondary, Size=MD, State=Focus | [360:395](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-395) | 220 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=MD, State=Disabled | [360:403](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-403) | 220 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=MD, State=Loading | [360:411](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-411) | 248 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/24/0/24, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=SM, State=Default | [360:422](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-422) | 190 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=SM, State=Hover | [360:430](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-430) | 190 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #F5F8FA | 8.0 |
| Emphasis=Secondary, Size=SM, State=Pressed | [360:438](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-438) | 190 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #F5F8FA | 8.0 |
| Emphasis=Secondary, Size=SM, State=Focus | [360:446](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-446) | 190 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=SM, State=Disabled | [360:454](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-454) | 190 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Secondary, Size=SM, State=Loading | [360:462](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-462) | 218 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Default | [360:473](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-473) | 177 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Hover | [360:481](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-481) | 177 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Pressed | [360:489](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-489) | 177 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Focus | [360:497](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-497) | 177 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Disabled | [360:505](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-505) | 177 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=MD, State=Loading | [360:513](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-513) | 205 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Default | [360:524](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-524) | 159 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Hover | [360:532](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-532) | 159 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Pressed | [360:540](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-540) | 159 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Focus | [360:548](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-548) | 159 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Disabled | [360:556](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-556) | 159 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |
| Emphasis=Tertiary, Size=SM, State=Loading | [360:564](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-564) | 187 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | 8.0 |


### AT / Icon button · [360:621](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-621)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Style=Ghost, State=Default | [360:576](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-576) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Ghost, State=Focus | [360:581](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-581) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Ghost, State=Disabled | [360:586](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-586) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Outline, State=Default | [360:591](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-591) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Outline, State=Focus | [360:596](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-596) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Outline, State=Disabled | [360:601](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-601) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | 999.0 |
| Style=Solid, State=Default | [360:606](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-606) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #0B2D48 | 999.0 |
| Style=Solid, State=Focus | [360:611](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-611) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #0B2D48 | 999.0 |
| Style=Solid, State=Disabled | [360:616](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-616) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #EAF0F4 | 999.0 |


### AT / Text link · [360:637](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-637)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [360:622](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-622) | 108 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| State=Hover | [360:627](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-627) | 108 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| State=Focus | [360:632](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-632) | 108 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | 4.0 |


### AT / Badge · [360:652](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-652)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Tone=Neutral | [360:638](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-638) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #F5F8FA | 999.0 |
| Tone=Navy | [360:640](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-640) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #0B2D48 | 999.0 |
| Tone=Gold | [360:642](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-642) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #F7F2E8 | 999.0 |
| Tone=Success | [360:644](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-644) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #EEF8F2 | 999.0 |
| Tone=Error | [360:646](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-646) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #FFF2F2 | 999.0 |
| Tone=Warning | [360:648](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-648) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #FFF4DE | 999.0 |
| Tone=Info | [360:650](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=360-650) | 127 × 24 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 4/10/4/10, constraint LEFT/TOP | #EDF5FA | 999.0 |


### AT / Field · [361:393](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-393)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Kind=Text, State=Default | [361:147](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-147) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Text, State=Focus | [361:156](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-156) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Text, State=Filled | [361:165](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-165) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Text, State=Error | [361:174](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-174) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Text, State=Disabled | [361:187](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-187) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Select, State=Default | [361:196](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-196) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Select, State=Focus | [361:208](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-208) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Select, State=Filled | [361:220](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-220) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Select, State=Error | [361:232](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-232) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Select, State=Disabled | [361:248](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-248) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Textarea, State=Default | [361:260](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-260) | 400 × 156 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Textarea, State=Focus | [361:269](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-269) | 400 × 156 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Textarea, State=Filled | [361:278](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-278) | 400 × 156 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Textarea, State=Error | [361:287](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-287) | 400 × 156 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Textarea, State=Disabled | [361:300](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-300) | 400 × 156 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Search, State=Default | [361:309](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-309) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Search, State=Focus | [361:325](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-325) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Search, State=Filled | [361:341](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-341) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Search, State=Error | [361:357](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-357) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Kind=Search, State=Disabled | [361:377](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-377) | 400 × 80 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |


### AT / Checkbox · [361:423](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-423)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Unchecked | [361:394](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-394) | 420 × 84 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 10/0/10/0, constraint LEFT/TOP | — | — |
| State=Checked | [361:399](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-399) | 420 × 84 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 10/0/10/0, constraint LEFT/TOP | — | — |
| State=Focus | [361:407](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-407) | 420 × 84 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 10/0/10/0, constraint LEFT/TOP | — | — |
| State=Error | [361:412](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-412) | 420 × 108 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 10/0/10/0, constraint LEFT/TOP | — | — |
| State=Disabled | [361:418](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-418) | 420 × 84 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 10/0/10/0, constraint LEFT/TOP | — | — |


### AT / Intent option · [361:440](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-440)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [361:424](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-424) | 240 × 76 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 14/16/14/16, constraint LEFT/TOP | #FFFFFF | 8.0 |
| State=Selected | [361:429](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-429) | 240 × 78 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 14/16/14/16, constraint LEFT/TOP | #EDF5FA | 8.0 |
| State=Focus | [361:435](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-435) | 240 × 76 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 14/16/14/16, constraint LEFT/TOP | #FFFFFF | 8.0 |


### AT / Filter chip · [361:455](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-455)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [361:441](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-441) | 106 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 10/16/10/16, constraint LEFT/TOP | #FFFFFF | 999.0 |
| State=Selected | [361:443](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-443) | 126 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 10/16/10/16, constraint LEFT/TOP | #0B2D48 | 999.0 |
| State=Focus | [361:451](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-451) | 106 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 10/16/10/16, constraint LEFT/TOP | #FFFFFF | 999.0 |
| State=Disabled | [361:453](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-453) | 106 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 10/16/10/16, constraint LEFT/TOP | #FFFFFF | 999.0 |


### AT / Tab · [361:462](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-462)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [361:456](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-456) | 91 × 48 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 12/4/12/4, constraint LEFT/TOP | — | — |
| State=Active | [361:458](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-458) | 91 × 48 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 12/4/12/4, constraint LEFT/TOP | — | — |
| State=Focus | [361:460](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=361-460) | 91 × 48 | trục HORIZONTAL, wrap NO_WRAP, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 12/4/12/4, constraint LEFT/TOP | — | — |


### AT / Nav item · [362:196](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-196)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [362:176](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-176) | 61 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | — |
| State=Hover | [362:181](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-181) | 61 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | — |
| State=Active | [362:186](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-186) | 61 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | — |
| State=Open | [362:191](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-191) | 61 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — | — |


### AT / Header · [362:268](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-268)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Device=Desktop | [362:197](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-197) | 1440 × 80 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, pad 0/120/0/120, constraint LEFT/TOP | #FFFFFF | — |
| Device=Mobile | [362:248](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-248) | 390 × 64 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, pad 0/20/0/20, constraint LEFT/TOP | #FFFFFF | — |

- AT / Breadcrumb · [362:269](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-269) · 224 × 20 · trục HORIZONTAL, wrap NO_WRAP, gap 8, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP
- AT / Pagination · [362:279](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-279) · 252 × 44 · trục HORIZONTAL, wrap NO_WRAP, gap 8, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP

### AT / Subhero · [362:326](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-326)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Device=Desktop | [362:300](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-300) | 1440 × 192 | trục VERTICAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 32/120/32/120, constraint LEFT/TOP | #F5F8FA | — |
| Device=Mobile | [362:313](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-313) | 390 × 184 | trục VERTICAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 20/20/24/20, constraint LEFT/TOP | #F5F8FA | — |

- AT / In-page nav · [362:327](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-327) · 1440 × 56 · trục HORIZONTAL, wrap NO_WRAP, gap 24, căn phụ MAX, W FIXED, H FIXED, scroll SCROLLS, pad 0/120/0/120, constraint LEFT/TOP

### AT / Mobile drawer · [362:457](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-457)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Main | [362:342](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-342) | 390 × 844 | trục VERTICAL, wrap NO_WRAP, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | — |
| State=Devices open | [362:395](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-395) | 390 × 844 | trục VERTICAL, wrap NO_WRAP, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | — |

- AT / Mega menu · [362:458](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-458) · 1440 × 297 · trục HORIZONTAL, wrap NO_WRAP, gap 48, W FIXED, H HUG, scroll SCROLLS, pad 32/120/40/120, constraint LEFT/TOP

### AT / Alert · [363:323](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-323)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Type=Info | [363:291](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-291) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #EDF5FA | 8.0 |
| Type=Success | [363:299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-299) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #EEF8F2 | 8.0 |
| Type=Warning | [363:307](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-307) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #FFF4DE | 8.0 |
| Type=Error | [363:315](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-315) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #FFF2F2 | 8.0 |


### AT / Toast · [363:366](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-366)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Type=Info | [363:324](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-324) | 420 × 68 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 12/12/12/16, constraint LEFT/TOP | #071F35 | 8.0 |
| Type=Error | [363:338](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-338) | 420 × 68 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 12/12/12/16, constraint LEFT/TOP | #071F35 | 8.0 |
| Type=Success | [363:352](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-352) | 420 × 68 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 12/12/12/16, constraint LEFT/TOP | #071F35 | 8.0 |

- AT / Error summary · [363:367](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-367) · 560 × 106 · trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, pad 16/20/16/20, constraint LEFT/TOP

### AT / State panel · [363:540](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-540)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Type=No results | [363:375](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-375) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |
| Type=Load error | [363:406](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-406) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |
| Type=Partial data | [363:433](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-433) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |
| Type=No upcoming | [363:460](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-460) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |
| Type=Not found | [363:487](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-487) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |
| Type=Network error | [363:514](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-514) | 560 × 280 | trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 40/32/40/32, constraint LEFT/TOP | #F5F8FA | 12.0 |

- AT / Skeleton card · [363:541](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-541) · 384 × 392 · trục VERTICAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 0/0/20/0, constraint LEFT/TOP
- AT / Success confirmation · [363:549](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=363-549) · 640 × 364 · trục VERTICAL, wrap NO_WRAP, gap 20, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP

### AT / Product card · [364:456](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-456)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [364:408](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-408) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |
| State=Hover | [364:424](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-424) | 384 × 507 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |
| State=Focus | [364:440](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-440) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |


### AT / Event card · [364:557](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-557)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Status=Open | [364:457](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-457) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |
| Status=Full | [364:482](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-482) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |
| Status=Cancelled | [364:507](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-507) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |
| Status=Ended | [364:532](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-532) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF | 12.0 |

- AT / Article card · [364:558](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-558) · 384 × 422 · trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP
- AT / Handover card · [364:570](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-570) · 384 × 398 · trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP
- AT / Media card · [364:592](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-592) · 384 × 314 · trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP

### AT / Trust item · [364:611](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-611)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Type=Metric | [364:601](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-601) | 282 × 102 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, pad 20/0/0/0, constraint LEFT/TOP | #FFFFFF | — |
| Type=Capability | [364:604](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-604) | 282 × 114 | trục VERTICAL, wrap NO_WRAP, gap 8, W FIXED, H HUG, scroll SCROLLS, pad 20/0/0/0, constraint LEFT/TOP | — | — |

- AT / Partner tile · [364:612](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-612) · 220 × 112 · trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP
- AT / Showroom card · [364:614](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-614) · 560 × 206 · trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP

### AT / Contact item · [364:670](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-670)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Type=Phone | [364:635](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-635) | 360 × 66 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | #FFFFFF | — |
| Type=Email | [364:643](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-643) | 360 × 66 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | #FFFFFF | — |
| Type=Address | [364:652](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-652) | 360 × 90 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | #FFFFFF | — |
| Type=Hours | [364:661](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=364-661) | 360 × 66 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | #FFFFFF | — |


### AT / Gallery thumb · [365:510](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-510)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Default | [365:504](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-504) | 88 × 88 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA | 8.0 |
| State=Selected | [365:506](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-506) | 88 × 88 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA | 8.0 |
| State=Focus | [365:508](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-508) | 88 × 88 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA | 8.0 |


### AT / Spec row · [365:523](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-523)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Status=Verified, Layout=Row | [365:511](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-511) | 720 × 57 | trục HORIZONTAL, wrap NO_WRAP, gap 24, W FIXED, H HUG, scroll SCROLLS, pad 16/0/16/0, constraint LEFT/TOP | — | — |
| Status=Verified, Layout=Stacked | [365:514](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-514) | 350 × 73 | trục VERTICAL, wrap NO_WRAP, gap 4, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | — | — |
| Status=Updating, Layout=Row | [365:517](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-517) | 720 × 57 | trục HORIZONTAL, wrap NO_WRAP, gap 24, W FIXED, H HUG, scroll SCROLLS, pad 16/0/16/0, constraint LEFT/TOP | — | — |
| Status=Updating, Layout=Stacked | [365:520](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-520) | 350 × 73 | trục VERTICAL, wrap NO_WRAP, gap 4, W FIXED, H HUG, scroll SCROLLS, pad 12/0/12/0, constraint LEFT/TOP | — | — |


### AT / Document link · [365:569](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-569)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Available | [365:524](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-524) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 16/20/16/20, constraint LEFT/TOP | #FFFFFF | 8.0 |
| State=Unavailable | [365:536](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-536) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 16/20/16/20, constraint LEFT/TOP | #FFFFFF | 8.0 |
| State=Loading | [365:549](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-549) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 16/20/16/20, constraint LEFT/TOP | #FFFFFF | 8.0 |
| State=Error | [365:556](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-556) | 560 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 16/20/16/20, constraint LEFT/TOP | #FFFFFF | 8.0 |

- AT / Product summary · [365:570](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-570) · 560 × 88 · trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 12/16/12/16, constraint LEFT/TOP

### AT / FAQ item · [365:600](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-600)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Collapsed | [365:580](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-580) | 720 × 61 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| State=Expanded | [365:586](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-586) | 720 × 105 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| State=Focus | [365:594](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-594) | 720 × 61 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |

- AT / Lightbox · [365:601](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-601) · 960 × 668 · trục VERTICAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP

### AT / Floating contact · [365:683](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-683)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Device=Desktop, State=Collapsed | [365:627](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-627) | 164 × 48 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Device=Desktop, State=Expanded | [365:633](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-633) | 300 × 230 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Device=Mobile, State=Collapsed | [365:656](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-656) | 52 × 52 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |
| Device=Mobile, State=Expanded | [365:661](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-661) | 350 × 234 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | — |


### AT / CTA section · [365:710](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-710)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Device=Desktop | [365:684](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-684) | 1440 × 176 | trục HORIZONTAL, wrap NO_WRAP, gap 24, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 56/120/56/120, constraint LEFT/TOP | #0B2D48 | — |
| Device=Mobile | [365:698](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-698) | 390 × 240 | trục VERTICAL, wrap NO_WRAP, gap 24, W FIXED, H HUG, scroll SCROLLS, pad 40/20/40/20, constraint LEFT/TOP | #0B2D48 | — |


### AT / Video poster · [365:722](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-722)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Poster | [365:711](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-711) | 720 × 405 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #071F35, Image FILL | 12.0 |
| State=Unavailable | [365:716](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-716) | 720 × 405 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA | 12.0 |


### AT / Map · [365:747](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-747)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Loaded | [365:723](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-723) | 560 × 320 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #EDF5FA | 12.0 |
| State=Unavailable | [365:735](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-735) | 560 × 320 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #F5F8FA | 12.0 |


### AT / Search panel · [365:847](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-847)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| State=Suggestions | [365:748](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-748) | 720 × 256 | trục VERTICAL, wrap NO_WRAP, gap 16, W FIXED, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #FFFFFF | 12.0 |
| State=Loading | [365:786](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-786) | 720 × 140 | trục VERTICAL, wrap NO_WRAP, gap 16, W FIXED, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #FFFFFF | 12.0 |
| State=Error | [365:816](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-816) | 720 × 140 | trục VERTICAL, wrap NO_WRAP, gap 16, W FIXED, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #FFFFFF | 12.0 |

- AT / Search result row · [365:848](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=365-848) · 720 × 105 · trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 16/0/16/0, constraint LEFT/TOP

### AT / Footer · [362:568](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-568)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Device=Desktop | [362:504](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-504) | 1440 × 381 | trục VERTICAL, wrap NO_WRAP, gap 48, W FIXED, H HUG, scroll SCROLLS, pad 72/120/40/120, constraint LEFT/TOP | #071F35 | — |
| Device=Mobile | [362:536](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=362-536) | 390 × 737 | trục VERTICAL, wrap NO_WRAP, gap 32, W FIXED, H HUG, scroll SCROLLS, pad 48/20/32/20, constraint LEFT/TOP | #071F35 | — |


### AT / Language switch · [401:655](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-655)

| Variant | Node | Kích thước | Auto Layout | Fill | Radius |
| --- | --- | --- | --- | --- | --- |
| Lang=VI, Size=Compact | [401:635](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-635) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF | 999.0 |
| Lang=EN, Size=Compact | [401:640](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-640) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF | 999.0 |
| Lang=VI, Size=Block | [401:645](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-645) | 350 × 46 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF | 999.0 |
| Lang=EN, Size=Block | [401:650](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-650) | 350 × 46 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF | 999.0 |



## Overlay, prototype và trạng thái

Các chiều rộng dưới đây là kích thước frame snapshot. Các luồng thành công/thất bại trong prototype là mô phỏng.

| Frame | Node | Kích thước |
| --- | --- | --- |
| Overlay / Mega menu open / Desktop | [373:15059](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15059) | 1440 × 900 |
| Overlay / Search / Desktop / Suggestions | [373:15161](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15161) | 1440 × 900 |
| Overlay / Search / Desktop / Loading | [373:15245](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15245) | 1440 × 900 |
| Overlay / Search / Desktop / Error | [373:15318](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15318) | 1440 × 900 |
| Overlay / Hestia gallery lightbox / Desktop | [373:15393](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15393) | 1440 × 900 |
| Overlay cũ – Popup khuyến mãi (không thuộc Homepage V3) | [387:18157](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=387-18157) | 1440 × 900 |
| Overlay cũ – Menu mở (không thuộc Homepage V3) | [387:18195](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=387-18195) | 1440 × 900 |
| Overlay / Mobile drawer / Main | [373:15721](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15721) | 390 × 844 |
| Overlay / Mobile drawer / Devices open | [373:15806](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15806) | 390 × 844 |
| Overlay / Search / Mobile / Suggestions | [373:15902](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15902) | 390 × 844 |
| Overlay / Hestia gallery lightbox / Mobile | [373:15948](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15948) | 390 × 844 |
| Overlay / Filter drawer / Mobile | [373:15984](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-15984) | 390 × 844 |
| Overlay / Floating contact expanded / Mobile | [373:16056](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16056) | 390 × 844 |
| Mobile – Popup khuyến mãi | [387:18621](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=387-18621) | 375 × 812 |
| Mobile – Menu mở | [387:18656](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=387-18656) | 375 × 812 |


### Section · Flow Desktop (page 03)
- Flow · Đường đi · Điểm mô phỏng · Frame bắt đầu
- D1 · Trang chủ V3 → sản phẩm · Homepage V3 → Tất cả sản phẩm → Catalog → tìm “Hestia” / lọc Laser CO₂ → Hestia; Homepage V3 → thiết bị nổi bật → chi tiết · Chỉ dùng một Trang chủ V3 bản Update · Homepage V3 [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674)
- D2 · Hestia → báo giá → thành công · Hestia → Nhận báo giá (giữ Hestia + Báo giá) → Gửi (trống) → lỗi → Đã điền → Đang gửi (1,5s) → Thành công → Quay lại sản phẩm; Open zoom → Lightbox; FAQ 1 → mở · Thành công là mô phỏng, không chứng minh CRM / email · UI05 / Product / Hestia
- D3 · Demo Andy → lỗi → thử lại · Andy → Đăng ký demo → Đã điền → Đang gửi → Lỗi mạng (giữ dữ liệu) → Thử lại → Đang gửi → Thành công · Lỗi mạng là giả lập · UI21 · Andy · Demo · Filled
- D4 · Sự kiện → chi tiết · Sự kiện → thẻ sự kiện → chi tiết (APEX đã kết thúc) → bài recap · Không có sự kiện sắp tới đã xác nhận → state “No upcoming” · UI13 / Events
- D5 · Đăng ký sự kiện (mẫu) · Sự kiện mẫu Mở đăng ký → Gửi trống → lỗi → Gửi → Thành công; frame Full / Cancelled để tham chiếu · Dữ liệu sự kiện mẫu (C13), không phải sự kiện thật · UI14 · Open (sample)
- D6 · Tin tức → bài → liên quan · Tin tức → bài viết → bài liên quan; lỗi mạng / không tìm thấy có nút thử lại / về trang chủ · — · UI17 / News
- D7 · Tìm kiếm toàn trang · Header Tìm kiếm → gợi ý → Xem tất cả kết quả → UI22 → Hestia / bài viết; Loading tự chuyển; Lỗi → Thử lại · Gợi ý tĩnh · Overlay / Search / Suggestions

### Section · Flow Mobile (page 04)
- Flow · Đường đi · Điểm mô phỏng · Frame bắt đầu
- M1 · Trang chủ V3 Mobile · Chưa có frame V3 Mobile; không dùng flow/menu của Home cũ thay thế · NOT VERIFIED · Homepage V3 Desktop [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674)
- M2 · Danh mục → bộ lọc → chi tiết · Catalog → Bộ lọc (drawer) → Áp dụng / Đặt lại → thẻ sản phẩm → chi tiết; tìm “Hestia”; trống → Xem tất cả · — · UI03 / All devices / Mobile
- M3 · Hestia → báo giá → thành công · Hestia → Nhận báo giá → Gửi trống → lỗi → Đang gửi (1,5s) → Thành công → Quay lại · Thành công là mô phỏng · UI05 / Product / Hestia / Mobile
- M4 · Đăng ký sự kiện (mẫu) · Mở đăng ký → lỗi → thành công · Dữ liệu mẫu (C13) · UI14 · Open (sample) Mobile
- M5 · Tin tức → bài · Tin tức → bài → liên quan · — · UI17 / News / Mobile
- M6 · Tìm kiếm · Search overlay → Xem tất cả → kết quả → Hestia / bài · — · Overlay / Search / Mobile

### Section · Tương tác chỉ mô tả (dev triển khai, không prototype đầy đủ)
- Hạng mục · Hành vi mong muốn
- Gallery thumbnails · Click thumb đổi ảnh chính; ←/→ trong lightbox; Esc đóng; focus trả về nút mở
- Tabs / in-page nav · Anchor cuộn mượt, offset theo header; mục hiện tại đánh dấu khi cuộn (scroll-spy)
- Accordion FAQ · Một mục mở tại một thời điểm; aria-expanded; chỉ prototype FAQ 1 của Hestia
- Pagination / load more · Danh mục 8 sản phẩm — chưa cần phân trang; component Pagination dùng cho Tin tức khi > 9 bài
- Validation realtime · Kiểm tra khi blur; tóm tắt lỗi đầu form với link tới field; giữ dữ liệu khi lỗi mạng
- Toast · Góc dưới, không che CTA / form, tự ẩn 5s, có nút đóng

### Section · Chỉ mục state
- Nhóm · Frame
- Form (UI21) · Hestia · Báo giá: Default / Invalid / Filled / Submitting / Success · Andy · Demo: Filled / Submitting / Failure / Retry / Success · Viola · Xem máy · Mobile: Default / Invalid / Submitting / Success / Failure
- Sự kiện (UI14) · Open (sample) · Register invalid · Success · Full · Cancelled · Ended (APEX)
- Catalog (UI03) · Search “Hestia” · Filtered Laser CO₂ · No results · Loading · Network error · Partial data (+Toast)
- Tìm kiếm / lỗi · UI22 Loading / No results / Network error · UI23 service error · UI18 network error / not found
- Overlay · Mega menu · Search suggestions / loading / error · Lightbox · FAQ expanded · Drawer main / devices · Filter drawer · Floating contact expanded
