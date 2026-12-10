# UI01 · Trang chủ

Đọc [Foundations](../foundations.md), [Components](../components.md) và [ghi chú bàn giao](../handoff.md). Nguồn và phiên bản ở [mục lục](../figma-spec.md).

## Chuẩn hiện hành: Homepage V3 hoàn thiện (Desktop 1440)

Đối chiếu Figma ngày 10/12/2026. Trang chủ dùng frame [A&T Medical · Homepage v3 (theo feedback KH) · 960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674), kích thước **1440 × 6378**, có nhãn cam “Bản Update” [960:3063](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-3063) đặt phía trên. Frame nằm trong section `New update (5/12)` [733:15684](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=733-15684) trên page `🗄 Homepage khách mong muốn (19/11)` [0:1](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=0-1). Dù page mang tên archive và Readme cũ ghi page này chỉ để tham khảo, quyết định hiện hành là lấy V3 bản Update làm chuẩn Trang chủ.

Không dùng các frame sau làm chuẩn Trang chủ:

- Frame trùng tên `A&T Medical · Homepage v3 (theo feedback KH)` [724:13299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13299), 1440 × 6576: bản V3 còn lại, không có nhãn “Bản Update”.
- `HP26 / Homepage / Desktop 1440` [578:18742](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=578-18742), 1440 × 6396: bản cũ đang khóa.
- Hệ UI01 cũ [367:2](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-2) và các frame Mobile/Tablet/Wide liên quan: chỉ giữ ở phần dưới làm tham chiếu lịch sử, không thay cho V3.

### Phạm vi viewport của V3

V3 hiện chỉ có **Desktop 1440**. Tìm kiếm toàn file theo “v3” không cho frame Tablet 768, Mobile 375/390 hay Wide 1920 của V3. Không suy diễn responsive V3 từ UI01, HP26, R01 hay R04. Khi triển khai các viewport khác, cần thiết kế V3 tương ứng hoặc quy tắc responsive được duyệt riêng; phần chưa có thiết kế ghi **NOT VERIFIED**.

### Cấu trúc section V3

Frame V3 có ba layer con: `Floating Contact`, `Header` và `Body` [960:2675](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2675). `Body` là Auto Layout dọc, 1440 × 6300, `gap: 0`, `padding: 0`. Header phủ tuyệt đối trên hero; Floating Contact nằm ngoài luồng Body. Tên layer section trong Figma chủ yếu là tên generic (`Frame 1`, `Section`), nhãn nội dung dưới đây lấy từ heading nhìn thấy trên canvas.

| Thứ tự | Phần | Layer / node | Y trong Body | Kích thước | Ghi chú layout |
| --- | --- | --- | ---: | --- | --- |
| Overlay | Header | [960:2948](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2948) | 0 tuyệt đối | 1440 × 76 | Instance `Site Header`, variant `Active=None`; phủ trên hero |
| 1 | Hero | `Frame 1` · [960:2676](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2676) | 0 | 1440 × 702 | Hero sáng, ảnh thiết bị |
| 2 | Giới thiệu / số liệu | `Section` · [960:2678](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2678) | 702 | 1454 × 901 | Khối tối; rộng hơn frame 14 px |
| 3 | Đối tác phân phối độc quyền | `Section` · [960:2705](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2705) | 1603 | 1440 × 900 | Section cao 900 |
| 4 | Sản phẩm nổi bật | `Section` · [960:2719](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2719) | 2503 | 1440 × 900 | Section cao 900 |
| 5 | Khách hàng của A&T Medical | `Section` · [960:2753](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2753) | 3403 | 1440 × 900 | Logo khách hàng |
| 6 | Khách hàng nói gì về chúng tôi | `Section` · [960:2794](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2794) | 4303 | 1440 × 900 | Testimonial |
| 7 | Sự kiện và tin tức | `Section` · [960:2904](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2904) | 5203 | 1440 × 900 | Sự kiện / tin tức |
| 8 | Footer | [960:2947](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2947) | 6103 | 1440 × 276 | Instance `Site Footer`; logo, địa chỉ, hotline, email, copyright |
| Overlay | Floating Contact | [960:2949](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2949) | X 1364, Y 756 | 56 × 124 | Hai nút nổi Zalo và Social |

CSS khung trang tương đương ở Desktop 1440:

```css
.home-v3 { width: 1440px; }
.home-v3__body { display: flex; flex-direction: column; gap: 0; padding: 0; }
.home-v3__header { position: absolute; inset: 0 0 auto; height: 76px; }
.home-v3__hero { height: 702px; }
.home-v3__section { height: 900px; }
.home-v3__footer { height: 276px; }
```

Chiều cao trên là kích thước đo trong frame Desktop, không tự động thành `100vh` ở mọi viewport. Ghi chú V3 nói bố cục section full-screen; khi triển khai cần đối chiếu lại với viewport thực tế thay vì khóa cứng mọi section ở 900 px nếu nội dung thay đổi.

### Thay đổi và hiệu ứng V3 đã ghi trong Figma

Nguồn ghi chú [724:12807](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-12807):

- Ghi chú yêu cầu chọn lại font cho title / chữ lớn; heading section đọc trực tiếp trong bản Update vẫn là Be Vietnam Pro SemiBold. Không ghi tên font title khác khi layer chưa thể hiện.
- Nền off-white tông xanh.
- Bố cục section full-screen.
- Logo đối tác zoom khi hover.
- Logo khách hàng chạy marquee hai hàng ngược chiều.
- Footer đơn giản.
- Floating Contact gồm hai icon: Zalo và mạng xã hội.
- Ghi chú nhắc header dạng pill bo tròn có shadow nhẹ, nhưng Header thực tế trong bản Update trong suốt, không pill container và không shadow.

Component V3 liên quan:

| Component | Node | Kích thước mẫu | Vai trò / trạng thái |
| --- | --- | --- | --- |
| `Site Header` | [728:3008](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3008) | 1488 × 224 (component set) | Header V3; variant `Active` là mục menu đang chọn |
| `Site Footer` | [728:3014](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3014) | 1440 × 276 | Footer tối giản V3 |
| `Floating Contact` | [728:3026](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=728-3026) | 56 × 124 | Zalo + Social; trạng thái mở ở [724:13733](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13733) |
| `Device Card` | [724:13862](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13862) | 920 × 770 (component set) | Variant Hover phóng to ảnh thiết bị; nền radial gradient |
| `Partner Card` | [724:13728](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13728) | 880 × 280 (component set) | Hover zoom logo |
| `Stat Card` | [724:13739](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13739) | 932 × 319 (component set) | Thẻ số liệu |
| `Client Logo` | [724:13752](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13752) | 120 × 120 (component set) | Logo khách hàng |

### Chi tiết spacing, CSS và hiệu ứng từng phần V3

Số liệu đọc trực tiếp từ panel Design ngày 10/12/2026. Dev Mode không khả dụng trong lượt đọc, nên CSS dưới đây là CSS tương đương suy ra từ Auto Layout và thuộc tính layer, không phải CSS xuất từ Dev Mode. Giá trị không đọc được ghi **NOT VERIFIED**.

Quy ước lặp lại: container nội dung thường `max-width: 1280px` tại X 80, padding ngang 16 nên inner rộng 1248. Heading section thường Be Vietnam Pro SemiBold, `letter-spacing: -1%`, màu `#3A4458`, căn giữa. Màu lặp lại: ink `#0F1E3D`, blue `#4076CF`, border `#E6E9F0`, nền variable `AT/Background/Ivory Blue`. Hex trực tiếp của variable **NOT VERIFIED**; edge fade marquee dùng `#F4F7FC`, nên `#F4F7FC` là giá trị suy ra cho Ivory Blue, không ghi như hex đã xác nhận trực tiếp.

#### Header V3

- Instance [960:2948](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2948), variant `Active=None`, 1440 × 76, trong suốt, không fill/stroke/effect ở root. Thiết kế thực tế không có pill container hay shadow, dù ghi chú thay đổi từng nhắc header pill.
- Container trong rộng tối đa 1320, cao 76, flex ngang, `gap: 22px`, `padding: 0 16px`, căn giữa theo chiều dọc.
- Logo 82.58 × 52. Nav 546 × 44, `gap: 2px`, `padding-left: 8px`; năm mục Công nghệ, Thương hiệu, Sự kiện, Kiến thức, Tuyển dụng. Mỗi link mẫu cao 44, `padding: 10px 12px`, `border-radius: 8px`, Be Vietnam Pro Medium 15/24, màu `#0F1E3D`.
- Cụm phải gồm VI/EN 69 × 29 và nút tìm kiếm 42 × 42, `border-radius: 21px`; không có CTA.

```css
.header-v3 { height: 76px; background: transparent; }
.header-v3__container { max-width: 1320px; height: 76px; margin: 0 auto; padding: 0 16px; display: flex; align-items: center; gap: 22px; }
.header-v3__nav { display: flex; gap: 2px; padding-left: 8px; }
.header-v3__nav a { padding: 10px 12px; border-radius: 8px; font: 500 15px/24px "Be Vietnam Pro", sans-serif; color: #0F1E3D; }
```

#### Hero V3

- `Frame 1` [960:2676](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2676): 1440 × 702, flex dọc, `gap: 10px`, padding 0, không fill/stroke/effect.
- Ảnh cover [960:2677](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2677) tại Y 70, 1440 × 632, scale mode Fill, tương đương `object-fit: cover`. Không có heading/overline/CTA dạng text; chữ nằm trong ảnh cover.

```css
.hero-v3 { height: 702px; padding-top: 70px; }
.hero-v3 img { display: block; width: 1440px; height: 632px; object-fit: cover; }
```

#### Giới thiệu độc quyền và số liệu

- Section [960:2678](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2678): X -7, 1454 × 901, flex dọc, `gap: 60px`, `padding: 80px 87px`, clip tắt.
- Nền hai Mask group 1454 × 901 màu `#050A17`; lớp thứ hai có progressive layer blur Start 0, End 65, màu `#050A17` 10%. Ảnh nền chi tiết trong Mask group **NOT VERIFIED**.
- Intro [960:2687](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2687): 1280 × 366, flex ngang, `gap: 64px`, `overflow: hidden`. Content 880 × 366, flex dọc, `gap: 24px`.
- Heading “Nhà phân phối độc quyền / Laser Fractional CO2 HESTIA tại Việt Nam”: Be Vietnam Pro SemiBold, line-height 130%, màu trắng, cỡ chữ Mixed nên từng cỡ **NOT VERIFIED**. Paragraph 556 × 108, Regular 16, line-height 170%, trắng 88%.
- CTA pill 285 × 52, `gap: 10px`, `padding: 16px 24px 16px 28px`, `border-radius: 999px`, nền `#1F4F9E`, chữ Medium 16 màu trắng.
- Ảnh lễ ký kết 520 × 360, `border-radius: 28px`; scale mode **NOT VERIFIED**. Content 880 + gap 64 + ảnh 520 = 1464, vượt Intro 1280 nên khoảng 184 px bên phải ảnh bị clip trong frame.
- Stats [960:2700](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2700): 1280 × 289, flex ngang, `gap: 24px`, bốn Stat Card. Thẻ đầu 380 × 289, `Highlight=True`, giá trị `1.000+`, nhãn “Khách hàng đã tin tưởng”; kích thước ba thẻ còn lại **NOT VERIFIED**.

```css
.intro-v3 { width: 1454px; height: 901px; padding: 80px 87px; display: flex; flex-direction: column; gap: 60px; background: #050A17; }
.intro-v3__row { width: 1280px; display: flex; gap: 64px; overflow: hidden; }
.intro-v3__stats { width: 1280px; display: flex; gap: 24px; }
```

#### Đối tác phân phối độc quyền

- Section [960:2705](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2705): 1440 × 900, `min-height: 900px`, `padding: 100px 0 48px`, nền Ivory Blue, clip bật.
- Container 1280 × 521 tại X 80, `padding: 0 16px`. Heading “Đối tác phân phối độc quyền” SemiBold 42/50.4, `letter-spacing: -1%`, màu `#3A4458`, căn giữa.
- Lưới cách heading 45 px, flex dọc `gap: 24px`. Hàng đầu ba Partner Card 380 × 200, hàng sau hai thẻ 380 × 200, mỗi hàng `gap: 24px`, căn giữa; tổng năm đối tác theo bố cục 3 + 2.

```css
.partners-v3 { min-height: 900px; padding: 100px 0 48px; }
.partners-v3__container { max-width: 1280px; margin: 0 auto; padding: 0 16px; }
.partners-v3__grid { margin-top: 45px; display: flex; flex-direction: column; gap: 24px; }
.partners-v3__row { display: flex; justify-content: center; gap: 24px; }
```

#### Sản phẩm nổi bật

- Section [960:2719](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2719): 1440 × 900, `min-height: 900px`, `padding: 100px 0 24px`, nền trắng, clip bật.
- Container heading 1280 × 120, flex dọc căn giữa, `gap: 20px`, `padding: 0 16px 25px`. Heading “Sản phẩm nổi bật” SemiBold 46/50.4, `letter-spacing: -1%`, màu `#3A4458`. Link “Tất cả sản phẩm” 148 × 24, SemiBold 15/24, màu `#4076CF`, kèm icon mũi tên.
- Vùng thiết bị [960:2728](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2728) cao 656, freeform, clip bật, năm Link xếp thủ công kiểu carousel; section này không dùng instance `Device Card`.
- Thiết bị giữa Andy 437 × 637 tại X 501.5, Y -20.5, opacity 100%; ảnh 437 × 560, tên Bold 32/38.4, `letter-spacing: -0.32px`, màu `#1B2233`; công nghệ “Laser Nd:YAG” SemiBold 16/25.6, `letter-spacing: 0.32px`, màu `#4076CF`.
- Hai thiết bị kề 297.16 × 432.48, opacity 75%. Hai thiết bị ngoài 227.24 × 330.72, opacity 45%. Tên bốn thiết bị bên và scale mode ảnh **NOT VERIFIED**.

```css
.devices-v3 { position: relative; height: 656px; overflow: hidden; }
.devices-v3__center { position: absolute; left: 501.5px; top: -20.5px; width: 437px; height: 637px; }
.devices-v3__near { width: 297.16px; height: 432.48px; opacity: .75; }
.devices-v3__far { width: 227.24px; height: 330.72px; opacity: .45; }
```

#### Logo khách hàng và marquee

- Section [960:2753](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2753): 1440 × 900, `min-height: 900px`, flex dọc căn giữa, `gap: 56px`, `padding: 72px 0`, nền Ivory Blue, clip bật.
- Heading “Khách hàng của A&T Medical” SemiBold 46, `letter-spacing: -1%`, màu `#0F1E3D`, căn giữa; vùng heading padding ngang 80.
- Marquee [960:2757](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2757): 1440 × 540, freeform, clip bật. Hai hàng logo, mỗi hàng 3756.92 × 203.08, flex ngang, `gap: 33.85px`; hàng trên chạy sang trái, hàng dưới chạy sang phải. Duration/easing **NOT VERIFIED** vì prototype không ghi.
- Edge fade trái 220 × 540, linear gradient `#F4F7FC` 100% tại 0% đến `#F4F7FC` 0% tại 100%; edge fade phải tương ứng về mặt thị giác, node/kích thước **NOT VERIFIED**.

```css
.clients-v3 { min-height: 900px; padding: 72px 0; display: flex; flex-direction: column; align-items: center; gap: 56px; overflow: hidden; }
.clients-v3__marquee { position: relative; width: 1440px; height: 540px; overflow: hidden; }
.clients-v3__row { display: flex; gap: 33.85px; width: 3756.92px; }
```

#### Khách hàng nói gì về chúng tôi

- Section [960:2794](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2794): 1440 × 900, `padding: 60px 0 48px`, nền trắng, clip bật.
- Container 1280, `padding: 0 16px`; heading SemiBold 46/50.4, `letter-spacing: -1%`, màu `#3A4458`. Lưới cách heading 45 px.
- Track gồm tám Article 399.99 × 472.84, gap 24, tràn ngang kiểu carousel trong khung inner 1248; khoảng ba thẻ nhìn thấy. Thẻ `border-radius: 6px`, nền trắng, viền `#E6E9F0` 1 px, không effect.
- Ảnh thẻ 397.99 × 223.87, nền `#E7ECF3`. Nội dung padding 24, flex dọc `gap: 14px`; đoạn trích Regular 16/25.6, màu `#1B2233`. Chi tiết tác giả **NOT VERIFIED**.
- Điều hướng prev/next tại X 669, Y 795, tổng 102 × 46, `gap: 10px`; mỗi nút 46 × 46, `border-radius: 23px`, nền trắng, viền `#E6E9F0` 1.5 px.

```css
.testimonials-v3 { height: 900px; padding: 60px 0 48px; background: #FFFFFF; overflow: hidden; }
.testimonials-v3__track { display: flex; gap: 24px; overflow: hidden; }
.testimonials-v3 article { width: 399.99px; height: 472.84px; border: 1px solid #E6E9F0; border-radius: 6px; background: #FFFFFF; }
```

#### Sự kiện và tin tức

- Section [960:2904](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2904): 1440 × 900, nền Ivory Blue, clip bật. Container trong `padding: 60px 0`; container nội dung 1280, `padding: 0 16px`.
- Heading “Sự kiện và tin tức” SemiBold 46/50.4, `letter-spacing: -1%`, màu `#3A4458`. Link pill bên phải 137 × 49, `padding: 14px 26px`, `border-radius: 999px`, nền trắng, viền `#E6E9F0` 1.5 px; text CTA **NOT VERIFIED**.
- Lưới cách heading 45 px, hai cột 691.82 và 532.18, `gap: 24px`. Thẻ lớn 691.82 × 460.98; cột phải gồm hai thẻ nhỏ xếp dọc, tổng 532.18 × 460.98, gap 24. Thẻ `border-radius: 6px`, nền trắng, viền `#E6E9F0` 1 px. Nội dung chữ/ảnh từng thẻ **NOT VERIFIED**.

```css
.news-v3 { height: 900px; overflow: hidden; }
.news-v3__grid { display: grid; grid-template-columns: 691.82px 532.18px; gap: 24px; }
.news-v3__side { display: grid; grid-template-rows: 1fr 1fr; gap: 24px; }
```

#### Footer và Floating Contact V3

- Footer instance [960:2947](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2947): 1440 × 276, flex ngang, `justify-content: space-between`, `padding: 56px 80px 48px`, nền `#1A1C21`, viền `#0F1E3D` 8% 1 px, không effect.
- Cụm Info flex dọc `gap: 24px`: logo, “Văn phòng & Showroom”, địa chỉ 166-168A Phạm Phú Thứ, P. Bảy Hiền, TP.HCM, hotline 0948 818 159, email customercare@atmedical.vn. Màu chữ trắng 100%/70%/55%, điểm nhấn `#4075CF`; font/size từng dòng **NOT VERIFIED**.
- Cụm Right căn phải, gồm copyright và nút back-to-top tròn xanh; kích thước nút **NOT VERIFIED**.
- Floating Contact [960:2949](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2949) tại X 1364, Y 756, 56 × 124. Component gồm hai nút 56 × 56, `border-radius: 28px`, `gap: 12px`, shadow `0 8px 20px rgba(64, 118, 207, .35)`.

```css
.footer-v3 { height: 276px; padding: 56px 80px 48px; display: flex; justify-content: space-between; background: #1A1C21; color: #FFFFFF; }
.floating-v3 { width: 56px; display: flex; flex-direction: column; gap: 12px; }
.floating-v3 button { width: 56px; height: 56px; border-radius: 28px; box-shadow: 0 8px 20px rgba(64, 118, 207, .35); }
```

#### Prototype và hover V3

- Frame V3 không có Flow starting point, Interactions trống, Overflow là No scrolling; không thấy dây prototype ở cấp frame.
- `Partner Card`: While hovering chuyển Default sang Hover, Smart animate, Ease out, **250 ms**. Hover đổi viền thành `#4076CF` 35%, thêm shadow `0 20px 40px rgba(64, 118, 207, .18)`, logo zoom **112%** theo mô tả component.
- `Device Card`: While hovering chuyển Default sang Hover, Smart animate, Ease out, **300 ms**. Hover nền trắng, shadow `0 28px 56px rgba(64, 118, 207, .18)`, radial gradient glow xanh sau thiết bị, hiện “Xem chi tiết”, ảnh zoom **106%** theo mô tả component.
- Marquee và testimonial carousel không có duration/interaction đọc được trong prototype: **NOT VERIFIED**. Khi triển khai animation cần bổ sung `prefers-reduced-motion` theo quy tắc accessibility chung.

### Bất nhất cần giữ nguyên khi đối chiếu

- Cả hai frame Homepage V3 1440 đang gắn variable mode `AT/Layout = Mobile` trong panel Design. Đây là trạng thái file hiện tại, không đổi chuẩn Desktop 1440 ở trên.
- `Body` cao 6300, nhưng Footer kết thúc tại Y 6103 + 276 = 6379 trong frame cao 6378; Body thấp hơn tổng section khoảng 78–79 px và Clip content đang tắt. Không tự sửa số đo khi viết CSS; kiểm tra overflow thực tế khi triển khai.
- Section giới thiệu/số liệu rộng 1454, hơn frame 14 px. Cần kiểm tra tràn ngang; không coi 1454 là container chuẩn.
- Tài liệu Foundations/Components/Prototype/Handoff cũ chưa nhắc V3. Khi thông số V3 khác hệ UI01–UI24, dùng V3 cho Trang chủ và ghi ngoại lệ tại file này.

---

## Tham chiếu lịch sử: hệ UI01 cũ

Phần từ đây trở xuống mô tả hệ UI01 cũ theo snapshot trước. Chỉ dùng để đối chiếu lịch sử hoặc các viewport chưa có bản V3, không dùng làm chuẩn nội dung/bố cục Trang chủ hiện hành.

## Homepage — thứ tự và kích thước section

Mỗi ô ghi node, Y tính từ đỉnh frame và chiều cao. Chiều cao là kết quả đo trong thiết kế, có thể thay đổi khi nội dung xuống dòng.

| Section | 390 | 768 | 1440 | 1920 |
| --- | --- | --- | --- | --- |
| Header | [367:615](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-615) · Y 0 · H 64 | [373:16201](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16201) · Y 0 · H 64 | [401:17231](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-17231) · Y 0 · H 80 | [373:17042](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17042) · Y 0 · H 80 |
| Hero | [367:640](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-640) · Y 64 · H 862 | [373:16202](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16202) · Y 64 · H 746 | [367:64](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-64) · Y 80 · H 714 | [373:17043](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17043) · Y 80 · H 714 |
| Device needs | [367:675](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-675) · Y 926 · H 604 | [373:16219](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16219) · Y 810 · H 410 | [367:109](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-109) · Y 794 · H 424 | [373:17060](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17060) · Y 794 · H 424 |
| Focus devices | [367:730](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-730) · Y 1530 · H 2332 | [373:16254](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16254) · Y 1220 · H 1278 | [367:164](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-164) · Y 1218 · H 1348 | [373:17095](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17095) · Y 1218 · H 1348 |
| Partnership & handover | [367:807](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-807) · Y 3862 · H 1252 | [373:16267](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16267) · Y 2498 · H 800 | [367:278](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-278) · Y 2566 · H 866 | [373:17110](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17110) · Y 2566 · H 866 |
| Services | [367:876](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-876) · Y 5114 · H 1072 | [373:16282](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16282) · Y 3298 · H 794 | [367:383](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-383) · Y 3432 · H 624 | [373:17126](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17126) · Y 3432 · H 624 |
| Knowledge | [367:929](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-929) · Y 6186 · H 1070 | [373:16297](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16297) · Y 4092 · H 664 | [367:439](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-439) · Y 4056 · H 734 | [373:17141](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17141) · Y 4056 · H 734 |
| Short inquiry | [367:966](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-966) · Y 7256 · H 1292 | [373:16308](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16308) · Y 4756 · H 1134 | [367:492](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-492) · Y 4790 · H 928 | [373:17153](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17153) · Y 4790 · H 928 |
| Footer | [367:1047](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-1047) · Y 8548 · H 737 | [373:16330](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16330) · Y 5890 · H 553 | [367:575](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-575) · Y 5718 · H 381 | [373:17175](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17175) · Y 5718 · H 381 |

### Cấu trúc và hành vi

- **Header:** logo, điều hướng và tìm kiếm. Desktop dùng mega menu. Dưới 1200 dùng menu drawer. Đối chiếu selector ngôn ngữ với variant của thư viện.
- **Hero:** Hestia, overline, H1, mô tả và hai CTA **Khám phá thiết bị** / **Đăng ký demo**. Desktop và wide đặt copy cạnh media. Mobile và tablet xếp dọc.
- **Device needs:** bốn nhóm nhu cầu. **Focus devices:** dùng Product Card và liên kết xem tất cả. **Partnership & handover**, **Services** và **Knowledge:** dùng thẻ theo nội dung thực tế của từng section.
- **Short inquiry:** desktop và wide đặt nội dung cạnh form, mobile và tablet xếp dọc. Họ tên, SĐT Việt Nam và đồng ý chính sách là bắt buộc theo handoff. Email và công ty tùy chọn. Khi gửi, disable nút và hiện spinner. Lỗi mạng giữ dữ liệu, hiển thị lỗi và nút thử lại. Success hiển thị tóm tắt, không hứa thời gian phản hồi.
- **Footer và floating contact:** dùng component thư viện. Floating contact desktop/wide 164 × 48, mobile/tablet 52 × 52. Dùng rule hiển thị theo viewport và form, thay vì tọa độ canvas.
- Tương tác bàn phím theo handoff: vùng chạm tối thiểu 44 px. Drawer/modal/lightbox giữ focus, đóng bằng Esc, trả focus về trigger. Accordion/nav dùng `aria-expanded`. Lỗi form dùng `aria-describedby` và bản tóm tắt lỗi có liên kết.


## Điểm cần xác nhận

- Tablet: token `layout/header-h` là **72 px**, layer Header của Home 768 đo **64 px**. Token toàn cục là mặc định triển khai hợp lý. Nếu mục tiêu là đối chiếu pixel với riêng frame 768, xác nhận chiều cao 64 px với người duyệt.
- Focus devices: Readme ghi **4** thiết bị. Frame 1440 và 1920 có **6** (Hestia, Andy, Dermaxel, Antige, Viola, ZO Light), frame 390 và 768 có **4** (Hestia, Andy, Viola, ZO Light). Dùng bảng layer để kiểm thử từng frame. Cần xác nhận danh sách chuẩn trước khi chốt nội dung hiển thị.
- Focus/Ring có hiệu ứng minh họa spread **3 px** trong export, ghi chú accessibility quy định ring **2 px** + offset **2 px**. Dùng thông số trong ghi chú khi triển khai bàn phím.
- JSON có dữ liệu layer, màu đã resolve, liên kết variable và văn bản bàn giao. Dữ liệu không kèm ảnh nhị phân, file font hoặc toàn bộ định nghĩa collection. Dùng imageRef để đối chiếu asset, và dùng ảnh thực tế đã duyệt khi triển khai.


## Chi tiết layer theo viewport

Padding theo thứ tự trên/phải/dưới/trái. W/H là quy tắc resize trong Auto Layout. Các layer trong bảng được chọn để đọc bố cục, nội dung và component của mỗi section.

### UI01 / Home / Mobile · [367:614](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-614)

#### Header

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Header | [367:615](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-615) | 390 × 64 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H FIXED, scroll SCROLLS, pad 0/20/0/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 0 | Device=Mobile · 362:248 |
| ↳ Logo | [I367:615;362:249](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-615;362-249) | 68 × 45 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | Image FIT | AT / Brand / Logo · 360:166 |
| ↳ Actions | [I367:615;362:250](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-615;362-250) | 245 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Language switch | [I367:615;401:665](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-615;401-665) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 999.0 | Lang=VI, Size=Compact · 401:635 |
| ↳ ↳ Search trigger | [I367:615;362:251](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-615;362-251) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — · bo 999.0 | Style=Ghost, State=Default · 360:576 |
| ↳ ↳ Menu trigger | [I367:615;362:256](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-615;362-256) | 105 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF · viền #0B2D48 1.5 · bo 8.0 | Emphasis=Secondary, Size=SM, State=Default · 360:422 |


#### Hero

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Hero | [367:640](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-640) | 390 × 862 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 24/20/40/20, constraint LEFT/TOP | — |  |
| ↳ Hero copy | [367:641](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-641) | 350 × 440 | trục VERTICAL, wrap NO_WRAP, gap 16, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [367:642](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-642) | 281 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ H1 | [367:645](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-645) | 350 × 176 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 36 / 44 / -0.5 | Thiết bị thẩm mỹ chuẩn y khoa cho phòng khám chuyên nghiệp |
| ↳ ↳ Tra cứu công nghệ, thông số và dịch vụ đ | [367:646](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-646) | 350 × 84 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 400 / 18 / 28 / 0 | Tra cứu công nghệ, thông số và dịch vụ đi kèm; nhận báo giá hoặc đăng ký trải nghiệm máy cùng đội ngũ A&T. |
| ↳ ↳ Hero actions | [367:647](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-647) | 350 × 116 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Hero media | [367:664](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-664) | 350 × 334 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #F5F8FA · bo 16.0 |  |
| ↳ ↳ Image · Hestia | [367:665](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-665) | 318 × 240 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FIT · bo 12.0 |  |
| ↳ ↳ Caption | [367:666](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-666) | 318 × 50 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Device needs

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Device needs | [367:675](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-675) | 390 × 604 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading | [367:676](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-676) | 350 × 96 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [367:677](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-677) | 350 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Title | [367:680](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-680) | 350 × 68 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 26 / 34 / -0.3 | Chọn nhóm điều trị phù hợp với phòng khám |
| ↳ Need tiles | [367:681](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-681) | 350 × 388 | trục HORIZONTAL, wrap WRAP, gap 12, gap ngang trục 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Need · Trị sẹo – Trẻ hóa da | [367:682](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-682) | 350 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Xóa xăm – Điều trị sắc tố | [367:694](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-694) | 350 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Nâng cơ – Trẻ hóa | [367:706](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-706) | 350 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Triệt lông | [367:718](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-718) | 350 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |


#### Focus devices

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Focus devices | [367:730](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-730) | 390 × 2332 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | — |  |
| ↳ Heading row | [367:731](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-731) | 350 × 116 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:732](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-732) | 350 × 96 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · All devices | [367:737](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-737) | 154 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Product grid | [367:742](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-742) | 350 × 2096 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Product card · Hestia | [367:743](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-743) | 350 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Andy | [367:759](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-759) | 350 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Viola | [367:775](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-775) | 350 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · ZO Light | [367:791](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-791) | 350 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |


#### Partnership & handover

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Partnership & handover | [367:807](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-807) | 390 × 1252 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [367:808](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-808) | 350 × 116 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:809](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-809) | 350 × 96 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · Events | [367:814](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-814) | 176 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Activity grid | [367:819](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-819) | 350 × 928 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Event card · A.P.E.X 2026 – AMI Partner of Excellence | [367:820](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-820) | 350 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Workshop Laser Fractional CO₂ | [367:845](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-845) | 350 × 462 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ Partners | [367:870](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-870) | 350 × 64 | trục HORIZONTAL, wrap WRAP, gap 16, gap ngang trục 12, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Đối tác: | [367:871](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-871) | 56 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 600 / 14 / 20 / 0 | Đối tác: |
| ↳ ↳ AT / Partner tile | [367:872](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-872) | 120 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |
| ↳ ↳ AT / Partner tile | [367:874](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-874) | 120 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |


#### Services

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Services | [367:876](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-876) | 390 × 1072 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | — |  |
| ↳ Services layout | [367:877](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-877) | 350 × 976 | trục VERTICAL, wrap NO_WRAP, gap 24, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Image · Kỹ thuật | [367:878](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-878) | 350 × 220 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FILL · bo 16.0 |  |
| ↳ ↳ Services list | [367:879](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-879) | 350 × 732 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Knowledge

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Knowledge | [367:929](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-929) | 390 × 1070 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [367:930](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-930) | 350 × 82 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:931](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-931) | 350 × 62 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · News | [367:936](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-936) | 157 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Article grid | [367:941](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-941) | 350 × 868 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Article card · Tổng kết Workshop chuyên đề Laser Fractional CO₂ | [367:942](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-942) | 350 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · Hestia Night Beyond – cột mốc hợp tác chiến lược | [367:954](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-954) | 350 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |


#### Short inquiry

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Short inquiry | [367:966](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-966) | 390 × 1292 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 48/20/48/20, constraint LEFT/TOP | — |  |
| ↳ Intro | [367:967](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-967) | 350 × 164 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:968](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-968) | 350 × 164 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Form card | [367:974](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-974) | 350 × 1008 | trục VERTICAL, wrap NO_WRAP, W FILL, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 16.0 |  |
| ↳ ↳ Inquiry form · Tư vấn | [367:975](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-975) | 308 × 966 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Footer

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Footer | [367:1047](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-1047) | 390 × 737 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 48/20/32/20, constraint LEFT/TOP | #071F35 | Device=Mobile · 362:536 |
| ↳ Columns | [I367:1047;362:537](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-537) | 350 × 560 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Brand | [I367:1047;362:538](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-538) | 350 × 168 | trục VERTICAL, wrap NO_WRAP, gap 16, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link groups | [I367:1047;362:543](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-543) | 350 × 360 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Bottom bar | [I367:1047;362:565](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-565) | 350 × 65 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, pad 24/0/0/0, constraint LEFT/TOP | — · viền #174F73 1 |  |
| ↳ ↳ © 2026 Công ty TNHH A&T Medical | [I367:1047;362:566](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-566) | 243 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | © 2026 Công ty TNHH A&T Medical |
| ↳ ↳ Link · Privacy | [I367:1047;362:567](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1047;362-567) | 158 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | Chính sách xử lý dữ liệu |


#### Floating contact

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Floating contact | [367:1078](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-1078) | 52 × 52 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, position ABSOLUTE, scroll SCROLLS, constraint RIGHT/BOTTOM | — | Device=Mobile, State=Collapsed · 365:656 |
| ↳ Trigger | [I367:1078;365:657](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1078;365-657) | 52 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #0B2D48 · bo 999.0 |  |
| ↳ ↳ AT / Icon / message | [I367:1078;365:658](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-1078;365-658) | 20 × 20 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | AT / Icon / message · 360:143 |


### R01 / Home / Tablet 768 · [373:16200](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16200)

#### Header

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Header | [373:16201](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16201) | 768 × 64 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H FIXED, scroll SCROLLS, pad 0/20/0/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 0 | Device=Mobile · 362:248 |
| ↳ Logo | [I373:16201;362:249](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16201;362-249) | 68 × 45 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | Image FIT | AT / Brand / Logo · 360:166 |
| ↳ Actions | [I373:16201;362:250](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16201;362-250) | 245 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Language switch | [I373:16201;401:665](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16201;401-665) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 999.0 | Lang=VI, Size=Compact · 401:635 |
| ↳ ↳ Search trigger | [I373:16201;362:251](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16201;362-251) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — · bo 999.0 | Style=Ghost, State=Default · 360:576 |
| ↳ ↳ Menu trigger | [I373:16201;362:256](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16201;362-256) | 105 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #FFFFFF · viền #0B2D48 1.5 · bo 8.0 | Emphasis=Secondary, Size=SM, State=Default · 360:422 |


#### Hero

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Hero | [373:16202](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16202) | 768 × 746 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 24/24/40/24, constraint LEFT/TOP | — |  |
| ↳ Hero copy | [373:16203](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16203) | 720 × 324 | trục VERTICAL, wrap NO_WRAP, gap 16, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [373:16204](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16204) | 281 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ H1 | [373:16207](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16207) | 720 × 88 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 36 / 44 / -0.5 | Thiết bị thẩm mỹ chuẩn y khoa cho phòng khám chuyên nghiệp |
| ↳ ↳ Tra cứu công nghệ, thông số và dịch vụ đ | [373:16208](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16208) | 720 × 56 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 400 / 18 / 28 / 0 | Tra cứu công nghệ, thông số và dịch vụ đi kèm; nhận báo giá hoặc đăng ký trải nghiệm máy cùng đội ngũ A&T. |
| ↳ ↳ Hero actions | [373:16209](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16209) | 720 × 116 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Hero media | [373:16212](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16212) | 720 × 334 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, pad 16/16/16/16, constraint LEFT/TOP | #F5F8FA · bo 16.0 |  |
| ↳ ↳ Image · Hestia | [373:16213](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16213) | 688 × 240 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FIT · bo 12.0 |  |
| ↳ ↳ Caption | [373:16214](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16214) | 688 × 50 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Device needs

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Device needs | [373:16219](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16219) | 768 × 410 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading | [373:16220](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16220) | 720 × 62 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [373:16221](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16221) | 720 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Title | [373:16224](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16224) | 720 × 34 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 26 / 34 / -0.3 | Chọn nhóm điều trị phù hợp với phòng khám |
| ↳ Need tiles | [373:16225](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16225) | 720 × 188 | trục HORIZONTAL, wrap WRAP, gap 12, gap ngang trục 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Need · Trị sẹo – Trẻ hóa da | [373:16226](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16226) | 354 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Xóa xăm – Điều trị sắc tố | [373:16233](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16233) | 354 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Nâng cơ – Trẻ hóa | [373:16240](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16240) | 354 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Triệt lông | [373:16247](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16247) | 354 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |


#### Focus devices

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Focus devices | [373:16254](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16254) | 768 × 1278 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | — |  |
| ↳ Heading row | [373:16255](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16255) | 720 × 82 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:16256](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16256) | 720 × 62 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · All devices | [373:16261](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16261) | 154 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Product grid | [373:16262](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16262) | 720 × 1036 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Product card · Hestia | [373:16263](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16263) | 348 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Andy | [373:16264](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16264) | 348 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Viola | [373:16265](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16265) | 348 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · ZO Light | [373:16266](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16266) | 348 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |


#### Partnership & handover

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Partnership & handover | [373:16267](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16267) | 768 × 800 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [373:16268](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16268) | 720 × 82 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:16269](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16269) | 720 × 62 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · Events | [373:16274](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16274) | 176 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Activity grid | [373:16275](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16275) | 720 × 462 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Event card · A.P.E.X 2026 – AMI Partner of Excellence | [373:16276](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16276) | 348 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Workshop Laser Fractional CO₂ | [373:16277](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16277) | 348 × 462 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ Partners | [373:16278](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16278) | 720 × 64 | trục HORIZONTAL, wrap WRAP, gap 16, gap ngang trục 12, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Đối tác: | [373:16279](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16279) | 56 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 600 / 14 / 20 / 0 | Đối tác: |
| ↳ ↳ AT / Partner tile | [373:16280](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16280) | 120 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |
| ↳ ↳ AT / Partner tile | [373:16281](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16281) | 120 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |


#### Services

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Services | [373:16282](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16282) | 768 × 794 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | — |  |
| ↳ Services layout | [373:16283](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16283) | 720 × 666 | trục VERTICAL, wrap NO_WRAP, gap 24, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Image · Kỹ thuật | [373:16284](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16284) | 720 × 220 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FILL · bo 16.0 |  |
| ↳ ↳ Services list | [373:16285](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16285) | 720 × 422 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Knowledge

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Knowledge | [373:16297](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16297) | 768 × 664 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [373:16298](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16298) | 720 × 82 | trục VERTICAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:16299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16299) | 720 × 62 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · News | [373:16304](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16304) | 157 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Article grid | [373:16305](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16305) | 720 × 422 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Article card · Tổng kết Workshop chuyên đề Laser Fractional CO₂ | [373:16306](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16306) | 348 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · Hestia Night Beyond – cột mốc hợp tác chiến lược | [373:16307](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16307) | 348 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |


#### Short inquiry

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Short inquiry | [373:16308](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16308) | 768 × 1134 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, pad 64/24/64/24, constraint LEFT/TOP | — |  |
| ↳ Intro | [373:16309](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16309) | 720 × 102 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:16310](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16310) | 720 × 102 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Form card | [373:16316](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16316) | 720 × 880 | trục VERTICAL, wrap NO_WRAP, W FILL, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 16.0 |  |
| ↳ ↳ Inquiry form · Tư vấn | [373:16317](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16317) | 678 × 838 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Footer

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Footer | [373:16330](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16330) | 768 × 553 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, pad 48/20/32/20, constraint LEFT/TOP | #071F35 | Device=Mobile · 362:536 |
| ↳ Columns | [I373:16330;362:537](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-537) | 728 × 376 | trục VERTICAL, wrap NO_WRAP, gap 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Brand | [I373:16330;362:538](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-538) | 728 × 148 | trục VERTICAL, wrap NO_WRAP, gap 16, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link groups | [I373:16330;362:543](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-543) | 728 × 196 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Bottom bar | [I373:16330;362:565](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-565) | 728 × 65 | trục VERTICAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, pad 24/0/0/0, constraint LEFT/TOP | — · viền #174F73 1 |  |
| ↳ ↳ © 2026 Công ty TNHH A&T Medical | [I373:16330;362:566](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-566) | 243 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | © 2026 Công ty TNHH A&T Medical |
| ↳ ↳ Link · Privacy | [I373:16330;362:567](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16330;362-567) | 158 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | Chính sách xử lý dữ liệu |


#### Floating contact

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Floating contact | [373:16331](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-16331) | 52 × 52 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, position ABSOLUTE, scroll SCROLLS, constraint RIGHT/BOTTOM | — | Device=Mobile, State=Collapsed · 365:656 |
| ↳ Trigger | [I373:16331;365:657](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16331;365-657) | 52 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #0B2D48 · bo 999.0 |  |
| ↳ ↳ AT / Icon / message | [I373:16331;365:658](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-16331;365-658) | 20 × 20 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | AT / Icon / message · 360:143 |


### UI01 / Home / Desktop · [367:2](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-2)

#### Header

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Header | [401:17231](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=401-17231) | 1440 × 80 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H FIXED, scroll SCROLLS, pad 0/120/0/120, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 0 | Device=Desktop · 362:197 |
| ↳ Logo | [I401:17231;362:198](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-198) | 84 × 56 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | Image FIT | AT / Brand / Logo · 360:166 |
| ↳ Primary nav | [I401:17231;362:199](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-199) | 551 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 32, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Nav · Thiết bị | [I401:17231;362:200](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-200) | 81 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Về A&T | [I401:17231;362:207](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-207) | 60 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Sự kiện | [I401:17231;362:212](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-212) | 58 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Dịch vụ | [I401:17231;362:217](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-217) | 60 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Kiến thức | [I401:17231;362:222](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-222) | 74 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Liên hệ | [I401:17231;362:227](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-227) | 58 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ Actions | [I401:17231;362:232](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-232) | 275 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Language switch | [I401:17231;401:660](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;401-660) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 999.0 | Lang=VI, Size=Compact · 401:635 |
| ↳ ↳ Search trigger | [I401:17231;362:233](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-233) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — · bo 999.0 | Style=Ghost, State=Default · 360:576 |
| ↳ ↳ CTA consult | [I401:17231;362:238](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I401-17231;362-238) | 119 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #B99555 · bo 8.0 | Emphasis=Accent, Size=SM, State=Default · 360:320 |


#### Hero

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Hero | [367:64](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-64) | 1440 × 714 | trục HORIZONTAL, wrap NO_WRAP, gap 56, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, pad 64/120/80/120, constraint LEFT/TOP | — |  |
| ↳ Hero copy | [367:65](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-65) | 560 × 452 | trục VERTICAL, wrap NO_WRAP, gap 24, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [367:66](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-66) | 281 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ H1 | [367:69](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-69) | 560 × 256 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 56 / 64 / -1 | Thiết bị thẩm mỹ chuẩn y khoa cho phòng khám chuyên nghiệp |
| ↳ ↳ Tra cứu công nghệ, thông số và dịch vụ đ | [367:70](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-70) | 560 × 56 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 400 / 18 / 28 / 0 | Tra cứu công nghệ, thông số và dịch vụ đi kèm; nhận báo giá hoặc đăng ký trải nghiệm máy cùng đội ngũ A&T. |
| ↳ ↳ Hero actions | [367:71](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-71) | 420 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Hero media | [367:96](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-96) | 584 × 570 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #F5F8FA · bo 16.0 |  |
| ↳ ↳ Image · Hestia | [367:97](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-97) | 536 × 460 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FIT · bo 12.0 |  |
| ↳ ↳ Caption | [367:98](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-98) | 536 × 50 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Device needs

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Device needs | [367:109](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-109) | 1440 × 424 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading | [367:110](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-110) | 1200 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [367:111](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-111) | 1200 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Title | [367:114](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-114) | 820 × 44 | W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 36 / 44 / -0.5 | Chọn nhóm điều trị phù hợp với phòng khám |
| ↳ Need tiles | [367:115](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-115) | 1200 × 112 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Need · Trị sẹo – Trẻ hóa da | [367:116](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-116) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Xóa xăm – Điều trị sắc tố | [367:128](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-128) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Nâng cơ – Trẻ hóa | [367:140](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-140) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Triệt lông | [367:152](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-152) | 282 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |


#### Focus devices

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Focus devices | [367:164](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-164) | 1440 × 1348 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | — |  |
| ↳ Heading row | [367:165](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-165) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:166](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-166) | 1046 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · All devices | [367:171](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-171) | 154 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Product grid | [367:176](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-176) | 1200 × 1036 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Product card · Hestia | [367:177](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-177) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Andy | [367:198](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-198) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Dermaxel | [367:214](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-214) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Antige | [367:230](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-230) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Viola | [367:246](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-246) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · ZO Light | [367:262](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-262) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |


#### Partnership & handover

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Partnership & handover | [367:278](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-278) | 1440 × 866 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [367:279](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-279) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:280](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-280) | 1024 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · Events | [367:285](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-285) | 176 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Activity grid | [367:290](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-290) | 1200 × 442 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Event card · A.P.E.X 2026 – AMI Partner of Excellence | [367:291](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-291) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Workshop Laser Fractional CO₂ | [367:327](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-327) | 384 × 414 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Hestia Night Beyond | [367:352](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-352) | 384 × 414 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ Partners | [367:377](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-377) | 1200 × 64 | trục HORIZONTAL, wrap WRAP, gap 16, gap ngang trục 12, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Đối tác: | [367:378](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-378) | 56 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 600 / 14 / 20 / 0 | Đối tác: |
| ↳ ↳ AT / Partner tile | [367:379](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-379) | 180 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |
| ↳ ↳ AT / Partner tile | [367:381](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-381) | 180 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |


#### Services

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Services | [367:383](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-383) | 1440 × 624 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | — |  |
| ↳ Services layout | [367:384](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-384) | 1200 × 432 | trục HORIZONTAL, wrap NO_WRAP, gap 56, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Image · Kỹ thuật | [367:385](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-385) | 520 × 400 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FILL · bo 16.0 |  |
| ↳ ↳ Services list | [367:386](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-386) | 624 × 432 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Knowledge

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Knowledge | [367:439](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-439) | 1440 × 734 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [367:440](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-440) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:441](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-441) | 1043 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · News | [367:446](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-446) | 157 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Article grid | [367:451](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-451) | 1200 × 422 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Article card · Tổng kết Workshop chuyên đề Laser Fractional CO₂ | [367:452](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-452) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · Hestia Night Beyond – cột mốc hợp tác chiến lược | [367:468](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-468) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · A.P.E.X 2026 – AMI Partner of Excellence | [367:480](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-480) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |


#### Short inquiry

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Short inquiry | [367:492](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-492) | 1440 × 928 | trục HORIZONTAL, wrap NO_WRAP, gap 80, W FILL, H HUG, scroll SCROLLS, pad 96/120/96/120, constraint LEFT/TOP | — |  |
| ↳ Intro | [367:493](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-493) | 420 × 184 | trục VERTICAL, wrap NO_WRAP, gap 20, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [367:494](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-494) | 420 × 184 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Form card | [367:500](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-500) | 700 × 736 | trục VERTICAL, wrap NO_WRAP, W FILL, H HUG, scroll SCROLLS, pad 32/32/32/32, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 16.0 |  |
| ↳ ↳ Inquiry form · Tư vấn | [367:501](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-501) | 634 × 670 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Footer

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Footer | [367:575](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-575) | 1440 × 381 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 72/120/40/120, constraint LEFT/TOP | #071F35 | Device=Desktop · 362:504 |
| ↳ Columns | [I367:575;362:505](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-505) | 1200 × 176 | trục HORIZONTAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Brand | [I367:575;362:506](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-506) | 320 × 168 | trục VERTICAL, wrap NO_WRAP, gap 16, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link groups | [I367:575;362:511](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-511) | 832 × 176 | trục HORIZONTAL, wrap WRAP, gap 40, gap ngang trục 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Bottom bar | [I367:575;362:533](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-533) | 1200 × 45 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, pad 24/0/0/0, constraint LEFT/TOP | — · viền #174F73 1 |  |
| ↳ ↳ © 2026 Công ty TNHH A&T Medical | [I367:575;362:534](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-534) | 243 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | © 2026 Công ty TNHH A&T Medical |
| ↳ ↳ Link · Privacy | [I367:575;362:535](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-575;362-535) | 158 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | Chính sách xử lý dữ liệu |


#### Floating contact

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Floating contact | [367:606](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-606) | 164 × 48 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, position ABSOLUTE, scroll SCROLLS, constraint RIGHT/BOTTOM | — | Device=Desktop, State=Collapsed · 365:627 |
| ↳ Trigger | [I367:606;365:628](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-606;365-628) | 164 × 48 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 14/20/14/20, constraint LEFT/TOP | #0B2D48 · bo 999.0 |  |
| ↳ ↳ AT / Icon / message | [I367:606;365:629](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-606;365-629) | 20 × 20 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | AT / Icon / message · 360:143 |
| ↳ ↳ Liên hệ nhanh | [I367:606;365:632](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I367-606;365-632) | 96 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 600 / 14 / 20 / 0 | Liên hệ nhanh |


### R04 / Home / Wide 1920 · [373:17041](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17041)

#### Header

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Header | [373:17042](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17042) | 1920 × 80 | trục HORIZONTAL, wrap NO_WRAP, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H FIXED, scroll SCROLLS, pad 0/360/0/360, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 0 | Device=Desktop · 362:197 |
| ↳ Logo | [I373:17042;362:198](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-198) | 84 × 56 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | Image FIT | AT / Brand / Logo · 360:166 |
| ↳ Primary nav | [I373:17042;362:199](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-199) | 551 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 32, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Nav · Thiết bị | [I373:17042;362:200](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-200) | 81 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Về A&T | [I373:17042;362:207](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-207) | 60 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Sự kiện | [I373:17042;362:212](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-212) | 58 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Dịch vụ | [I373:17042;362:217](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-217) | 60 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Kiến thức | [I373:17042;362:222](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-222) | 74 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ ↳ Nav · Liên hệ | [I373:17042;362:227](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-227) | 58 × 80 | trục HORIZONTAL, wrap NO_WRAP, gap 4, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/4/0/4, constraint LEFT/TOP | — · viền #D9E2E8 0 | State=Default · 362:176 |
| ↳ Actions | [I373:17042;362:232](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-232) | 275 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Language switch | [I373:17042;401:660](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;401-660) | 88 × 38 | trục HORIZONTAL, wrap NO_WRAP, gap 2, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 2/2/2/2, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 999.0 | Lang=VI, Size=Compact · 401:635 |
| ↳ ↳ Search trigger | [I373:17042;362:233](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-233) | 44 × 44 | trục HORIZONTAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — · bo 999.0 | Style=Ghost, State=Default · 360:576 |
| ↳ ↳ CTA consult | [I373:17042;362:238](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17042;362-238) | 119 × 44 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H FIXED, scroll SCROLLS, pad 0/18/0/18, constraint LEFT/TOP | #B99555 · bo 8.0 | Emphasis=Accent, Size=SM, State=Default · 360:320 |


#### Hero

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Hero | [373:17043](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17043) | 1920 × 714 | trục HORIZONTAL, wrap NO_WRAP, gap 56, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, pad 64/360/80/360, constraint LEFT/TOP | — |  |
| ↳ Hero copy | [373:17044](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17044) | 560 × 452 | trục VERTICAL, wrap NO_WRAP, gap 24, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [373:17045](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17045) | 281 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ H1 | [373:17048](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17048) | 560 × 256 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 56 / 64 / -1 | Thiết bị thẩm mỹ chuẩn y khoa cho phòng khám chuyên nghiệp |
| ↳ ↳ Tra cứu công nghệ, thông số và dịch vụ đ | [373:17049](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17049) | 560 × 56 | W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 400 / 18 / 28 / 0 | Tra cứu công nghệ, thông số và dịch vụ đi kèm; nhận báo giá hoặc đăng ký trải nghiệm máy cùng đội ngũ A&T. |
| ↳ ↳ Hero actions | [373:17050](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17050) | 420 × 52 | trục HORIZONTAL, wrap NO_WRAP, gap 12, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Hero media | [373:17053](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17053) | 584 × 570 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, pad 24/24/24/24, constraint LEFT/TOP | #F5F8FA · bo 16.0 |  |
| ↳ ↳ Image · Hestia | [373:17054](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17054) | 536 × 460 | W FILL, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FIT · bo 12.0 |  |
| ↳ ↳ Caption | [373:17055](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17055) | 536 × 50 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Device needs

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Device needs | [373:17060](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17060) | 1920 × 424 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading | [373:17061](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17061) | 1200 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Overline | [373:17062](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17062) | 1200 × 16 | trục HORIZONTAL, wrap NO_WRAP, gap 10, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Title | [373:17065](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17065) | 820 × 44 | W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #182F41 · Be Vietnam Pro / 500 / 36 / 44 / -0.5 | Chọn nhóm điều trị phù hợp với phòng khám |
| ↳ Need tiles | [373:17066](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17066) | 1200 × 112 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Need · Trị sẹo – Trẻ hóa da | [373:17067](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17067) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Xóa xăm – Điều trị sắc tố | [373:17074](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17074) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Nâng cơ – Trẻ hóa | [373:17081](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17081) | 282 × 112 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |
| ↳ ↳ Need · Triệt lông | [373:17088](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17088) | 282 × 88 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn phụ CENTER, W FIXED, H HUG, scroll SCROLLS, pad 20/20/20/20, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 |  |


#### Focus devices

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Focus devices | [373:17095](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17095) | 1920 × 1348 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | — |  |
| ↳ Heading row | [373:17096](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17096) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:17097](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17097) | 1046 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · All devices | [373:17102](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17102) | 154 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Product grid | [373:17103](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17103) | 1200 × 1036 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Product card · Hestia | [373:17104](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17104) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Andy | [373:17105](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17105) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Dermaxel | [373:17106](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17106) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Antige | [373:17107](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17107) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · Viola | [373:17108](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17108) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |
| ↳ ↳ Product card · ZO Light | [373:17109](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17109) | 384 × 506 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | State=Default · 364:408 |


#### Partnership & handover

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Partnership & handover | [373:17110](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17110) | 1920 × 866 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [373:17111](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17111) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:17112](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17112) | 1024 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · Events | [373:17117](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17117) | 176 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Activity grid | [373:17118](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17118) | 1200 × 442 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Event card · A.P.E.X 2026 – AMI Partner of Excellence | [373:17119](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17119) | 384 × 442 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Workshop Laser Fractional CO₂ | [373:17120](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17120) | 384 × 414 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ ↳ Event card · Hestia Night Beyond | [373:17121](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17121) | 384 × 414 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | Status=Ended · 364:532 |
| ↳ Partners | [373:17122](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17122) | 1200 × 64 | trục HORIZONTAL, wrap WRAP, gap 16, gap ngang trục 12, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Đối tác: | [373:17123](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17123) | 56 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #526575 · Be Vietnam Pro / 600 / 14 / 20 / 0 | Đối tác: |
| ↳ ↳ AT / Partner tile | [373:17124](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17124) | 180 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |
| ↳ ↳ AT / Partner tile | [373:17125](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17125) | 180 × 64 | trục VERTICAL, wrap NO_WRAP, căn chính CENTER, căn phụ CENTER, W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 8.0 | AT / Partner tile · 364:612 |


#### Services

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Services | [373:17126](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17126) | 1920 × 624 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | — |  |
| ↳ Services layout | [373:17127](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17127) | 1200 × 432 | trục HORIZONTAL, wrap NO_WRAP, gap 56, căn phụ CENTER, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Image · Kỹ thuật | [373:17128](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17128) | 520 × 400 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | #F5F8FA, Image FILL · bo 16.0 |  |
| ↳ ↳ Services list | [373:17129](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17129) | 624 × 432 | trục VERTICAL, wrap NO_WRAP, gap 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Knowledge

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Knowledge | [373:17141](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17141) | 1920 × 734 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | #F5F8FA |  |
| ↳ Heading row | [373:17142](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17142) | 1200 × 72 | trục HORIZONTAL, wrap NO_WRAP, gap 16, căn chính SPACE_BETWEEN, căn phụ MAX, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:17143](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17143) | 1043 × 72 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link · News | [373:17148](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17148) | 157 × 20 | trục HORIZONTAL, wrap NO_WRAP, gap 6, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | — | State=Default · 360:622 |
| ↳ Article grid | [373:17149](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17149) | 1200 × 422 | trục HORIZONTAL, wrap WRAP, gap 24, gap ngang trục 24, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Article card · Tổng kết Workshop chuyên đề Laser Fractional CO₂ | [373:17150](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17150) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · Hestia Night Beyond – cột mốc hợp tác chiến lược | [373:17151](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17151) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |
| ↳ ↳ Article card · A.P.E.X 2026 – AMI Partner of Excellence | [373:17152](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17152) | 384 × 422 | trục VERTICAL, wrap NO_WRAP, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 12.0 | AT / Article card · 364:558 |


#### Short inquiry

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Short inquiry | [373:17153](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17153) | 1920 × 928 | trục HORIZONTAL, wrap NO_WRAP, gap 80, W FILL, H HUG, scroll SCROLLS, pad 96/360/96/360, constraint LEFT/TOP | — |  |
| ↳ Intro | [373:17154](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17154) | 420 × 184 | trục VERTICAL, wrap NO_WRAP, gap 20, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Heading | [373:17155](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17155) | 420 × 184 | trục VERTICAL, wrap NO_WRAP, gap 12, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Form card | [373:17161](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17161) | 700 × 736 | trục VERTICAL, wrap NO_WRAP, W FILL, H HUG, scroll SCROLLS, pad 32/32/32/32, constraint LEFT/TOP | #FFFFFF · viền #D9E2E8 1 · bo 16.0 |  |
| ↳ ↳ Inquiry form · Tư vấn | [373:17162](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17162) | 634 × 670 | trục VERTICAL, wrap NO_WRAP, gap 20, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |


#### Footer

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Footer | [373:17175](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17175) | 1920 × 381 | trục VERTICAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, pad 72/360/40/360, constraint LEFT/TOP | #071F35 | Device=Desktop · 362:504 |
| ↳ Columns | [I373:17175;362:505](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-505) | 1200 × 176 | trục HORIZONTAL, wrap NO_WRAP, gap 48, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Brand | [I373:17175;362:506](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-506) | 320 × 168 | trục VERTICAL, wrap NO_WRAP, gap 16, W FIXED, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ ↳ Link groups | [I373:17175;362:511](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-511) | 832 × 176 | trục HORIZONTAL, wrap WRAP, gap 40, gap ngang trục 32, W FILL, H HUG, scroll SCROLLS, constraint LEFT/TOP | — |  |
| ↳ Bottom bar | [I373:17175;362:533](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-533) | 1200 × 45 | trục HORIZONTAL, wrap NO_WRAP, gap 12, căn chính SPACE_BETWEEN, W FILL, H HUG, scroll SCROLLS, pad 24/0/0/0, constraint LEFT/TOP | — · viền #174F73 1 |  |
| ↳ ↳ © 2026 Công ty TNHH A&T Medical | [I373:17175;362:534](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-534) | 243 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | © 2026 Công ty TNHH A&T Medical |
| ↳ ↳ Link · Privacy | [I373:17175;362:535](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17175;362-535) | 158 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 400 / 14 / 20 / 0 | Chính sách xử lý dữ liệu |


#### Floating contact

| Layer | Node | W × H | Auto Layout | Fill / style | Text / component |
| --- | --- | --- | --- | --- | --- |
| Floating contact | [373:17176](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-17176) | 164 × 48 | trục VERTICAL, wrap NO_WRAP, gap 12, căn phụ MAX, W HUG, H HUG, position ABSOLUTE, scroll SCROLLS, constraint RIGHT/BOTTOM | — | Device=Desktop, State=Collapsed · 365:627 |
| ↳ Trigger | [I373:17176;365:628](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17176;365-628) | 164 × 48 | trục HORIZONTAL, wrap NO_WRAP, gap 8, căn chính CENTER, căn phụ CENTER, W HUG, H HUG, scroll SCROLLS, pad 14/20/14/20, constraint LEFT/TOP | #0B2D48 · bo 999.0 |  |
| ↳ ↳ AT / Icon / message | [I373:17176;365:629](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17176;365-629) | 20 × 20 | W FIXED, H FIXED, scroll SCROLLS, constraint LEFT/TOP | — | AT / Icon / message · 360:143 |
| ↳ ↳ Liên hệ nhanh | [I373:17176;365:632](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=I373-17176;365-632) | 96 × 20 | W HUG, H HUG, scroll SCROLLS, constraint LEFT/TOP | #FFFFFF · Be Vietnam Pro / 600 / 14 / 20 / 0 | Liên hệ nhanh |


## Asset dùng trên Homepage

Các dòng gộp cùng imageRef trên nhiều viewport. JSON chứa mã ảnh để đối chiếu với asset register, không chứa file ảnh.

| Layer | Viewport | Figma scale mode | ImageRef |
| --- | --- | --- | --- |
| Logo, AT / Brand / Logo | 390, 768, 1440, 1920 | FIT | dfd9f2a624e36addd6c0325455505155e584f7e4 |
| Image · Hestia, Image | 390, 768, 1440, 1920 | FIT | 0e29566009a59084cd60cae981254b0b0c4bc773 |
| Image | 390, 768, 1440, 1920 | FIT | 760ce1ee8c44f20640f5adb936370f7f5edb52b2 |
| Image | 390, 768, 1440, 1920 | FIT | 941eab1c1a89da82eb4990afb519f80393cac626 |
| Image | 390, 768, 1440, 1920 | FIT | 33c2a34c855669b15aaa11777e5ee8405cd0b8b1 |
| Image | 390, 768, 1440, 1920 | FILL | 9906646dc39cb56f2e7171edd45f6db00f6f18e8 |
| Image | 390, 768, 1440, 1920 | FILL | 1b246af44b256cb7cf8a35fbf748b25870a8ad15 |
| Image · Kỹ thuật | 390, 768, 1440, 1920 | FILL | e28bf7c6d453bb90db809e4dcb5e2a9d2b86185b |
| Image | 390, 768, 1440, 1920 | FILL | 88df9833c7f5c443743234d98bd496083b059fee |
| Image | 1440, 1920 | FIT | b4552b58048cde627e6027ef2f3a2353df95e396 |
| Image | 1440, 1920 | FIT | c85180ddfda2469430dfc9b195d21ca8d3720dbf |
| Image | 1440, 1920 | FILL | f4fa945cf9b54a1de74ccadac9d0e844b1381e5b |
