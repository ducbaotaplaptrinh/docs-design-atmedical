# A&T Medical · Mục lục đặc tả Figma

Snapshot REST `2424480365962291905`, cập nhật 2026-11-22T05:24:51Z. Thiết kế ở trạng thái Internal review. Link gốc mở [page Desktop 1440](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=358-1074).

## Đối chiếu Figma ngày 10/12/2026

- **Trang chủ chỉ dùng Homepage V3 hoàn thiện bản Update** [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674), 1440 × 6378, trong section `New update (5/12)` trên page archive [0:1](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=0-1). Đặc tả chuẩn nằm ở [UI01 · Trang chủ](pages/ui01-home.md#chuẩn-duy-nhất-homepage-v3-hoàn-thiện-desktop-1440). Frame V3 trùng tên [724:13299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13299), HP26 [578:18742](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=578-18742) và hệ UI01 cũ không còn là chuẩn Trang chủ.
- V3 hiện chỉ có Desktop 1440; chưa có Tablet/Mobile/Wide V3 trong file. Không lấy responsive UI01/HP26/R01/R04 thay cho V3.
- [UI05–UI12](pages/ui05-hestia.md#bố-cục-sản-phẩm-v2) dùng bố cục sản phẩm v2 theo ghi chú mới của Figma.
- [UI19](pages/ui19-media-social.md#trạng-thái-ra-mắt) có quyết định nội bộ tạm hoãn ở bản ra mắt.
- Cấu trúc section và kích thước chính của [UI02](pages/ui02-about.md) khớp ở 1440 và 390 px. Bảng token màu, font và khoảng cách của hệ cũ tiếp tục tham chiếu snapshot REST; ngoại lệ V3 ghi tại file Trang chủ và Foundations/Components.

### Page “Homepage khách mong muốn” — trạng thái tích hợp vào repo

Kiểm kê lại ngày 10/12/2026, section `New update (5/12)` [733:15684](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=733-15684) và ghi chú thay đổi [724:12807](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-12807):

| Frame thay đổi | Node | Trạng thái trong repo |
| --- | --- | --- |
| Homepage V3 bản Update | [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674) | Đã tích hợp đầy đủ ở [UI01 · Trang chủ](pages/ui01-home.md), chuẩn duy nhất |
| Social / Trạng thái mở (v3) | [724:13733](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13733) | Đã ghi ở UI01 và [Components](components.md) |
| Component V3: Site Header/Footer, Floating Contact, Device/Partner/Stat Card, Client Logo | 728:3008, 728:3014, 728:3026, 724:13862, 724:13728, 724:13739, 724:13752 | Đã ghi ở [Components](components.md) |
| Công nghệ / Laser Nd:YAG (v3) | [724:13754](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13754) | Đã tích hợp ở [UI04](pages/ui04-device-category.md) |
| UI05 / Product / Hestia / Desktop (bản trong New update) | [724:13163](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13163) | Đã tích hợp ở [UI05](pages/ui05-hestia.md); bố cục v2/snapshot cũ giữ tham chiếu |
| UI20 / Contact & Showroom / Desktop (bản trong New update) | [724:13259](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13259) | Đã tích hợp ở [UI20](pages/ui20-contact-showroom.md) |
| Homepage V3 trùng tên, không nhãn Bản Update | [724:13299](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13299) | Không dùng, chỉ ghi để tránh nhầm |
| Old option | [860:3019](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=860-3019) | Không dùng làm chuẩn, chưa tích hợp |

## Dùng với Codex

1. Đọc [quy tắc triển khai giao diện public](foundations.md#quy-tắc-triển-khai-giao-diện-public) và file trang đang triển khai.
2. Tra [Components](components.md) khi cần variant, overlay hoặc prototype. Xem [bàn giao](handoff.md) để biết nội dung cần duyệt.
3. Dùng Markdown làm nguồn tham chiếu trước. Chỉ gọi Figma MCP khi thiết kế thay đổi, rồi cập nhật file trang hoặc quy tắc liên quan.

Mỗi mã UI có một file. Các frame loading, lỗi, form và prototype nằm trong file màn hình tương ứng. Thông số Auto Layout ghi padding trên / phải / dưới / trái. Typography ghi font / weight / size / line height / tracking. Snapshot chứa mã ảnh để đối chiếu với tài nguyên dự án.

## Các màn hình


| File trang | Frame chính | Số frame trong snapshot | Trạng thái tài liệu |
| --- | --- | --- | --- |
| [UI01 · Home](pages/ui01-home.md) | [960:2674](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=960-2674) (1440 × 6378) | 1 frame V3 Desktop | Chuẩn duy nhất cho một Trang chủ |
| [UI02 · About](pages/ui02-about.md) | [371:5340](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=371-5340) (1440 × 3316) | 2 | Đặc tả hiện có |
| [UI03 · All devices](pages/ui03-all-devices.md) | [368:758](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=368-758) (1440 × 2695) | 12 | Trích xuất từ snapshot |
| [UI04 · Device category](pages/ui04-device-category.md) | [724:13754](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13754) (1440 × 2237) | 1 frame v3 Desktop | Chuẩn Công nghệ/Laser Nd:YAG v3; snapshot cũ giữ tham chiếu |
| [UI05 · Product / Hestia](pages/ui05-hestia.md) | [724:13163](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13163) (1440 × 4502) | 1 frame New update Desktop | Chuẩn New update; v2/snapshot cũ giữ tham chiếu |
| [UI06 · Product / Andy](pages/ui06-andy.md) | [369:3043](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-3043) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI07 · Product / Q Master Plus](pages/ui07-q-master-plus.md) | [369:3787](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-3787) (1440 × 4905) | 2 | Trích xuất từ snapshot |
| [UI08 · Product / Dermaxel](pages/ui08-dermaxel.md) | [369:4537](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-4537) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI09 · Product / Antige](pages/ui09-antige.md) | [369:5281](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-5281) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI10 · Product / Viola](pages/ui10-viola.md) | [369:6025](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-6025) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI11 · Product / Trisis Plus](pages/ui11-trisis-plus.md) | [369:6769](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-6769) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI12 · Product / ZO Light](pages/ui12-zo-light.md) | [369:7513](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=369-7513) (1440 × 4893) | 2 | Trích xuất từ snapshot |
| [UI13 · Events & Handover](pages/ui13-events-handover.md) | [372:5327](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=372-5327) (1440 × 2410) | 2 | Trích xuất từ snapshot |
| [UI14 · Event detail](pages/ui14-event-detail.md) | [372:5575](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=372-5575) (1440 × 1813) | 12 | Trích xuất từ snapshot |
| [UI15 · Handover detail](pages/ui15-handover-detail.md) | [372:5727](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=372-5727) (1440 × 1869) | 2 | Trích xuất từ snapshot |
| [UI16 · Services & After-sales](pages/ui16-services.md) | [371:5145](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=371-5145) (1440 × 2208) | 2 | Trích xuất từ snapshot |
| [UI17 · Knowledge & News](pages/ui17-knowledge-news.md) | [373:6342](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-6342) (1440 × 1315) | 2 | Trích xuất từ snapshot |
| [UI18 · Article detail](pages/ui18-article-detail.md) | [373:6523](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-6523) (1440 × 3073) | 6 | Trích xuất từ snapshot |
| [UI19 · Media & Social](pages/ui19-media-social.md) | [373:6692](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-6692) (1440 × 2218) | 2 | Trích xuất từ snapshot |
| [UI20 · Contact & Showroom](pages/ui20-contact-showroom.md) | [724:13259](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=724-13259) (1440 × 1182) | 1 frame New update Desktop | Chuẩn New update; snapshot cũ giữ tham chiếu |
| [UI21 · Inquiry / Desktop](pages/ui21-inquiry.md) | [370:2859](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=370-2859) (1440 × 1637) | 19 | Trích xuất từ snapshot |
| [UI22 · Search results](pages/ui22-search-results.md) | [373:11831](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-11831) (1440 × 1273) | 8 | Trích xuất từ snapshot |
| [UI23 · 404 & errors](pages/ui23-errors.md) | [373:11970](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-11970) (1440 × 1033) | 4 | Trích xuất từ snapshot |
| [UI24 · Privacy policy (draft layout)](pages/ui24-privacy-policy.md) | [373:6810](https://www.figma.com/design/uYPcN6opDF68E7Bs7dQT0X/AT-Medical-%E2%80%93-Homepage?node-id=373-6810) (1440 × 1357) | 2 | Trích xuất từ snapshot |

Chi tiết đầy đủ ảnh, card sản phẩm, hiệu ứng và CSS của toàn page “Homepage khách mong muốn”: [customer-page-detail-spec.md](customer-page-detail-spec.md).
