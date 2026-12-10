# UI01 · Trang chủ — Homepage V3 duy nhất

Đọc [Foundations](../foundations.md), [Components](../components.md) và [ghi chú bàn giao](../handoff.md). Nguồn và phiên bản ở [mục lục](../figma-spec.md).

## Chuẩn duy nhất: Homepage V3 hoàn thiện (Desktop 1440)

Đối chiếu Figma ngày 10/12/2026. Trang chủ dùng frame [A&T Medical · Homepage v3 (theo feedback KH) · 960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674), kích thước **1440 × 6378**, có nhãn cam “Bản Update” [960:3063](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-3063) đặt phía trên. Frame nằm trong section `New update (5/12)` [733:15684](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=733-15684) trên page `🗄 Homepage khách mong muốn (19/11)` [0:1](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=0-1). Dù page mang tên archive và Readme cũ ghi page này chỉ để tham khảo, quyết định hiện hành là lấy V3 bản Update làm **chuẩn duy nhất cho một Trang chủ**; không triển khai thêm bản Trang chủ nào khác.

Không dùng các frame sau làm chuẩn Trang chủ:

- Frame trùng tên `A&T Medical · Homepage v3 (theo feedback KH)` [724:13299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13299), 1440 × 6576: bản V3 còn lại, không có nhãn “Bản Update”.
- `HP26 / Homepage / Desktop 1440` [578:18742](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=578-18742), 1440 × 6396: bản cũ đang khóa.
- Hệ UI01 cũ [367:2](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=367-2) và các frame Mobile/Tablet/Wide liên quan: không dùng cho Trang chủ, không giữ đặc tả song song trong repo.

### Phạm vi viewport của V3

V3 hiện chỉ có **Desktop 1440**. Tìm kiếm toàn file theo “v3” không cho frame Tablet 768, Mobile 375/390 hay Wide 1920 của V3. Không suy diễn responsive V3 từ UI01, HP26, R01 hay R04. Khi triển khai các viewport khác, cần thiết kế V3 tương ứng hoặc quy tắc responsive được duyệt riêng; phần chưa có thiết kế ghi **NOT VERIFIED**.

### Đối chiếu ảnh Trang chủ người dùng gửi ngày 10/12/2026

Ảnh khớp frame V3 bản Update theo đúng thứ tự: Header (Công nghệ, Thương hiệu, Sự kiện, Kiến thức, Tuyển dụng, VI/EN, tìm kiếm) → hero AMI “Y Khoa Đa Tầng Từ Hàn Quốc” → khối tối Laser Fractional CO2 HESTIA với số liệu 1.000+ / 20+ / 7 / 5 → Đối tác phân phối độc quyền (AMI, SENBITEC, JTS Industry, Dr.Ceuracle, Elan de Bella) → Sản phẩm nổi bật với Andy ở giữa → Khách hàng của A&T Medical dạng marquee hai hàng → Khách hàng nói gì về chúng tôi → Sự kiện và tin tức → Footer tối giản. Floating Zalo/Social nằm ở cạnh phải. Không thêm section, form, FAQ hay CTA ngoài ảnh/frame này cho Trang chủ.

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
