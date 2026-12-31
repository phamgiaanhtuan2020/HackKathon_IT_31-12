# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Pham Gia Anh Tuan
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng (390, 768, 1280px), ảnh của 3 thẻ thường bị cố định cao 300px nên méo, kéo dãn theo chiều dọc. Ảnh featured không bị vì đã có `height: auto`. | `img { max-width: 100%; height: auto; }` |
| 2 | `.header-inner { flex-direction: row; align-items: stretch; }` ở quy tắc gốc và `flex-direction: column; align-items: center;` trong `@media` 768 | Bị viết ngược. Ở 320–390px, logo, menu, mạng xã hội bị ép trên một hàng, chữ xuống dòng, có thể cuộn ngang. Sau khi sửa lỗi 3, từ 768px header lại xếp dọc. | Quy tắc gốc: `column` và `stretch`. Từ 768px: `row` và `center`. |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua cả khối. Ở 768–1023px mỗi hàng vẫn chỉ có 1 thẻ thay vì 2. | `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 1 | 691,2 | Không |
| 1280px | 1 | 1152 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo không khác yêu cầu: hàng đầu chỉ có 1 thẻ vì thẻ .card.featured luôn rộng hết hàng. Các thẻ còn lại xếp 1 thẻ mỗi hàng ở 390px, 2 thẻ ở 768px và 3 thẻ ở 1280px.
https://claude.ai/share/d00fb0fb-f271-4694-bde4-526eb1eae522
