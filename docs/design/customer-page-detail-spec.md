# A&T Medical · Chi tiết đầy đủ page “Homepage khách mong muốn”

Đối chiếu Figma ngày 11/12/2026, page [0:1](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=0-1). File này bổ sung chi tiết ảnh, card sản phẩm, hiệu ứng và CSS tương đương Auto Layout (đọc từ Design/Prototype panel, không dùng Dev Mode) cho các đặc tả hiện có: [UI01 Trang chủ](pages/ui01-home.md), [UI04 Công nghệ](pages/ui04-device-category.md), [UI05 Hestia](pages/ui05-hestia.md), [UI20 Contact](pages/ui20-contact-showroom.md), [Components](components.md). Giá trị không đọc chắc chắn ghi **NOT VERIFIED**. Cả 4 trang chuẩn chỉ có Desktop 1440; Tablet/Mobile/Wide **NOT VERIFIED**.

## Kiểm kê toàn page

| Mục | Node | Kích thước | Phân loại / trạng thái |
| --- | --- | --- | --- |
| Homepage V3 bản Update | 960:2674 | 1440 × 6378 | Chuẩn duy nhất Trang chủ, đã tích hợp UI01 |
| Nhãn “Bản Update” | 960:3063 | 563 × 136 | Nhãn section New update |
| Công nghệ / Laser Nd:YAG (v3) | 724:13754 | 1440 × 2237 | Đã tích hợp UI04 |
| UI05 Hestia New update | 724:13163 | 1440 × 4502 | Đã tích hợp UI05 |
| UI20 Contact New update | 724:13259 | 1440 × 1182 | Đã tích hợp UI20 |
| Social / Trạng thái mở (v3) | 724:13733 | 282 × 240 | Đã ghi UI01/Components, chi tiết mục 6 |
| Homepage V3 trùng tên | 724:13299 | 1440 × 6576 | Không dùng làm chuẩn |
| Old option | 860:3019 | 1440 × 900 | Không dùng làm chuẩn |
| A&T Medical | 724:12355 | 1440 × 6300 | Frame homepage chỉnh sửa được ngoài New update, mode Mobile; **không dùng**, tránh nhầm với V3 duy nhất |
| Group 1 | 724:12350 | 10373 × 10437 | Group đang ẩn: HP26 Homepage Mobile/Tablet/Desktop + Hestia detail Mobile/Tablet/Desktop + image; nội dung con **NOT VERIFIED**, không dùng làm chuẩn responsive |
| Frame 2 | 724:12353 | 1440 × 1372 | Frame chứa ảnh tham chiếu Laser Nd:YAG, không phải đặc tả trang |
| Ảnh Hestia toàn trang | 724:12808 | 1440 × 4523 | Ảnh tham chiếu, không phải đặc tả trang |
| image 4 (logo Zalo) | 726:14613 | 32 × 11 | Asset ảnh nhỏ |

## 1. Homepage V3 — ảnh, card, hiệu ứng, CSS

- Hero: frame 1440 × 702, dọc gap 10, padding 0, căn bottom-left. Ảnh cover 960:2677: 1440 × 632 tại Y70, radius 0, scale mode Fill (`object-fit: cover`), không stroke/effect. Chữ nằm trong ảnh.
- Khối tối giới thiệu/số liệu 1454 × 901, dọc gap 60, padding `80px 87px`. Ảnh nền 2191 × 1356 tại X-59 Y-351 scale Fill; overlay `#050A17`; mask alpha 1454 × 901; lớp blur progressive Start 0 End 65, màu `#050A17` 10%.
- Stat cards: container 1280 × 289 ngang gap 24. Thẻ 1.000+ Highlight 380 × 289; 20+, 7, 5 mỗi thẻ 276 × 289; dọc gap 20, padding 36, radius 28. Số Playfair Display Bold 96/100%, letter-spacing -2%; suffix Playfair Display SemiBold 52/100%; accent 40 × 3 radius 2; label Be Vietnam Pro Medium 17, line-height 150%. Highlight: gradient `#1B3A7A → #0F1E3D` (góc **NOT VERIFIED**), shadow `0 24px 48px rgba(64,118,207,.30)`, chữ trắng, accent trắng 60%, label trắng 85%. Không highlight: nền trắng, viền `#0F1E3D` 6% 1px, shadow `0 12px 32px rgba(15,30,61,.06)`, label `#4A5876`.
- Partner cards: lưới 1248 × 424 dọc gap 24, hàng 3 + 2. Card 380 × 200 radius 24 nền trắng, viền `#0F1E3D` 6% 1px. Logo placeholder 240 × 110 tại X70 Y45, scale Fit (xác nhận ở AMI; logo còn lại **NOT VERIFIED**). Hover: viền `#4076CF` 35%, shadow `0 20px 40px rgba(64,118,207,.18)`, logo zoom 112%, Smart animate Ease out 250ms.
- Sản phẩm nổi bật: vùng thiết bị 1440 × 656 clip. Andy giữa 437 × 637, ảnh 437 × 560 scale Fit, tên Be Vietnam Pro Bold 32/38.4 letter-spacing -0.32px `#1B2233`, category SemiBold 16/25.6 letter-spacing 0.32px `#4076CF`. ZO Light và Hestia kề: 297.16 × 432.48, opacity 75%, ảnh 297.16 × 380.8 (ZO Light scale Crop, Hestia scale Fit). Trisis Plus và Q Master Plus ngoài: 227.24 × 330.72, opacity 45%, ảnh 227.24 × 291.2 scale Fit. Typography tên/category 4 thiết bị hai bên **NOT VERIFIED** (text transform).
- Logo khách hàng: marquee 1440 × 540, hai hàng 3756.92 × 203.08 ngang gap 33.85 chạy ngược chiều. Tile 203.08 × 203.08 radius 33.85 nền trắng viền `#0F1E3D` 6% 1.69px; logo trong tile 203.08 × 203.08 scale Fill. Edge fade 220 × 540 linear gradient `#F4F7FC` 100% → 0% (góc **NOT VERIFIED**). Danh sách tile đầy đủ **NOT VERIFIED**. Duration marquee **NOT VERIFIED**; triển khai cần `prefers-reduced-motion`.
- Testimonial: grid 8 article, mỗi card 399.99 × 472.84 radius 6 nền trắng viền `#E6E9F0` 1px, không shadow. Ảnh 397.99 × 223.87 scale Fill. Content padding 24 dọc gap 14; icon quote 28 × 28, vector 18.9 × 14 fill `#4076CF`; quote Be Vietnam Pro Regular 16/25.6; sao Regular 13/20.8 letter-spacing 2px `#5A6378`. Size/weight từng run author **NOT VERIFIED**.
- Tin tức: card lớn 691.82 × 460.98 radius 6 viền `#E6E9F0` 1px; ảnh 689.82 × 270 scale Fill; content padding 22 dọc gap 10; category SemiBold 13/20.8 `#4076CF`, date Regular 13/20.8, title SemiBold 22/29.7, excerpt Regular 14/22.4. Hai card nhỏ 532.18 × 218.49 ngang; ảnh 222.67 × 216.49 scale Fill; content padding 22 gap 10; title SemiBold 18/24.3; không có excerpt. Typography meta card nhỏ **NOT VERIFIED**.

## 2. Component V3 — card sản phẩm và hiệu ứng

- Device Card: variant 400 × 690 dọc gap 16, padding `24px 32px 40px`, radius 32. Stage 336 × 400; ảnh máy placeholder 300 × 380 scale Fit, blend Multiply; halo ellipse 300 × 300 radial gradient `rgba(64,118,207,.12) → rgba(64,118,207,0)`; brand logo 180 × 48 scale Fit; tên Be Vietnam Pro Bold 28 letter-spacing 14% `#0F1E3D`; mô tả Regular 16, line-height 160%, `#4A5876`; link “Xem chi tiết” SemiBold 15 `#4076CF`, icon 16 × 16, mặc định opacity 0.01%. Hover: nền trắng, shadow `0 28px 56px rgba(64,118,207,.18)`, ảnh zoom 106%, hiện link; While hovering, Smart animate, Ease out, 300ms.
- Partner Card: mục 1. Stat Card: mục 1. Client Logo component gốc 120 × 120 radius 20 nền trắng viền `#0F1E3D` 6% 1px, logo scale Fill; trên Trang chủ tile phóng thành 203.08.
- Site Header: hai variant Active=None/Công nghệ, 1440 × 76 trong suốt. Container 1320 × 76 ngang gap 22 padding ngang 16; logo 82.58 × 52 scale Fill; nav 546 × 44 gap 2; link cao 44 padding `10px 12px` radius 8, chữ Medium 15/24 `#0F1E3D`; ngôn ngữ 69 × 29; nút tìm kiếm 42 × 42 radius 21. Typography ngôn ngữ **NOT VERIFIED**.
- Site Footer: 1440 × 276 ngang space-between, padding `56px 80px 48px`, nền `#1A1C21`, viền `#0F1E3D` 8% 1px. Logo 88.93 × 56 (scale **NOT VERIFIED**); tiêu đề SemiBold 17 line-height 160% trắng; địa chỉ/liên hệ Regular 15 line-height 160% trắng 70%; nút lên đầu trang 64 × 64 radius 32 nền `#4075CF`; copyright Regular 14 trắng 55%.
- Floating Contact: 56 × 124 dọc gap 12, hai nút 56 × 56 radius 28. Zalo nền trắng shadow `0 8px 20px rgba(64,118,207,.35)`; Social nền `#4076CF`, shadow riêng **NOT VERIFIED**.
- Social mở: 282 × 240 radius 22 nền trắng viền `#DCE5F3` 1px, chỉ text node. Title “Social” Manrope ExtraBold 20 `#17243A` tại X22 Y18; mục Facebook A&T/Facebook AMI/YouTube/TikTok Manrope ExtraBold 15 `#17243A` tại X22.

## 3. Công nghệ / Laser Nd:YAG v3 — chi tiết bổ sung

- Banner 1360 × 410 radius 32, linear gradient `0% #09132E → 55% #173373 → 100% #3366C7` (góc **NOT VERIFIED**).
- Tag bước sóng 174–179 × 40 radius 999, nền trắng 12%, viền trắng 35% 1px, background blur uniform radius 12 (`backdrop-filter: blur(12px)`).
- Tech Feature card 560 rộng, ngang gap 16, padding `20px 24px`, radius 20, nền `#F4F7FC`. Icon container 44 × 44 radius 22 nền `rgba(64,117,207,.12)`, glyph check 24 × 24 `#4076CF`. Title SemiBold 17 line-height 140% `#0F1F3D`; mô tả Regular 14 line-height 160% `#4A5975`.
- Ba Device Card ANDY/TRISIS PLUS+/Q-MASTER PLUS 400 × 690, nền trắng 55%, viền `#0F1E3D` 6% 1px, chi tiết ảnh/logo/tên/mô tả/hover như Device Card mục 2.

## 4. UI05 Hestia — ảnh, card, CSS bổ sung

- Gallery main 620 × 460 radius 16 nền `#F5F8FA`; ảnh chính 560 × 440 scale Crop. Thumbnail 88 × 88 radius 8 viền `#D9E2E8` 2px khi selected; ảnh thumb 72 × 72 radius 4 scale Fit; vị trí Y20/Y120, thumb thứ ba **NOT VERIFIED**.
- Summary: overline SemiBold 12/16 `#1668C4`; H1 48/56 `#182F41`; technology 16/24 `#526575`; tóm tắt 18/28 `#526575`; key specs 3 hàng cao 24 gap 8, label 14/20, value 16/24. Chỉ một CTA “Nhận báo giá” 182 × 52 radius 999 nền `#4076CF`, padding ngang 24, label 16/24 trắng, icon mũi tên. Font family/weight sau AT text style **NOT VERIFIED**.
- Tabs: bar 1200 × 49 gap 40; tab cao 48 padding `12px 4px`; tab active viền `#0B2D48` 2px; label 16/24. Sáu tab: Tổng quan, Công nghệ, Dịch vụ (ẩn), Thông số, Pháp lý, Pháp lý. Chỉ có panel Tổng quan; panel Thông số không có layer, nội dung **NOT VERIFIED**.
- Fact card: 3 card 384 rộng, dọc gap 8, padding 24, radius 12, nền trắng, viền `#D9E2E8` 1px; label 12/16, value 20/28. Cột ứng dụng: 4 cột 282 × 134, padding-top 20, viền `#4075CF` 2px (chỉ cạnh trên **NOT VERIFIED**); title 20/28, body 14/20; icon size **NOT VERIFIED**.
- Media card: 3 card 384 × 374 radius 12 viền `#D9E2E8` 1px; thumb 382 × 216 scale Fill; body padding `20px 24px 24px` gap 8; title 20/28, meta 12/16.
- Trước/sau: hai placeholder 588 × 320 radius 12, nền `#F5F8FA`, viền `#8796A1` 1px, chỉ hiện khi có dữ liệu.
- FAQ: 3 item 1200 × 61, hàng câu hỏi cao 60 padding dọc 18 gap 16, câu hỏi 16/24, trạng thái Collapsed.
- Sản phẩm liên quan: 3 card 384 × 504 radius 12 viền `#D9E2E8` 1px; media 384 × 288 nền `#F5F8FA`; ảnh 320 × 264 scale Fit; body padding `20px 24px 24px` gap 8 căn giữa; tên 24/32 căn giữa.

## 5. UI20 Contact — form, card, CSS bổ sung

- Subhero H1 48/56; form card 680 × 598 padding 32 radius 16 viền `#D9E2E8` 1px; H2 24/32; form dọc gap 20; label 14/20.
- Radio intent: lưới wrap gap 12, card 300 × 56 ngang gap 12, padding `14px 16px`, radius 8; selected nền `#EDF5FA`, viền `#0B2D48` 2px; label 16/24. Sáu lựa chọn theo layer: Tư vấn, Báo giá, Demo, Xem máy ×3; property label thẻ đầu hiển thị “Hestia” — cần đối chiếu nội dung trước khi triển khai.
- Field: cao 80 dọc gap 8; control cao 52, padding ngang 16, radius 8, nền trắng, viền `#8796A1` 1px; placeholder 16/24 `#526575`. Họ và tên rộng 614; Email và Số điện thoại mỗi field 299.
- Submit 222 × 52 radius 999 nền `#4076CF`, padding ngang 24, label 16/24 trắng, icon 20 × 20.
- Kênh liên hệ: container 472 × 240 padding `8px 20px` radius 12 viền `#D9E2E8` 1px; hàng kênh cao 66 padding dọc 12 gap 12; icon container 40 × 40 radius 999 nền `#EDF5FA`, glyph 20 × 20 `#0B2D48`; label 12/16 `#526575`, value 16/24 `#182F41`.
- Bản đồ 472 × 320 padding 24 radius 12 nền `#EDF5FA` viền `#D9E2E8` 1px.

## 6. Phần vẫn NOT VERIFIED

Góc gradient banner Nd:YAG, Stat Highlight, edge fade; typography 4 thiết bị hai bên Trang chủ; scale logo đối tác ngoài AMI; danh sách tile logo khách hàng đầy đủ và duration marquee; font family/weight sau AT text style ở UI05/UI20; nội dung panel Thông số Hestia (không có layer); typography layer ẩn; shadow nút Social; icon size cột ứng dụng/radio; responsive Tablet/Mobile/Wide của cả 4 trang chuẩn.
