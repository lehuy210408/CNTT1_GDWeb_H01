# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Vũ Lê Huy
- **Lớp:**CNTT 1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/uH0NUdPKju85

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)


| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `@media (min-width: 768)` (dòng 19) | Mọi bề rộng (đặc biệt từ `768px` trở lên): media query không hợp lệ do thiếu đơn vị nên `.hero` không chuyển sang hàng ngang, `.hero-img` không thu về `45%`, `.card` không đổi hướng | Sửa thành `@media (min-width: 768px)` |
| 2 | `.hero { flex-direction: column; }` (dòng 7) và `.card { flex-direction: column; }` (dòng 15) | Mọi bề rộng: thiếu `display: flex;` nên `flex-direction` và `flex-basis: 50%` (từ `1024px`) không có tác dụng bố cục flex như kỳ vọng | Thêm `display: flex;` vào `.hero` và `.card` |
| 3 | `height: 300px;` trong `img` (dòng 4) | Mọi bề rộng (khi co giãn theo `width: 100%` hoặc `45%`): ảnh dễ bị méo/vỡ tỷ lệ hoặc tràn khung nếu không kiểm soát tỷ lệ | Đổi sang `height: auto;` (hoặc giữ khung cố định kèm `object-fit: cover;`) |


## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 1 | 691px | Không |
| 1280px | 1 | 1140px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở 1280px, số thẻ trên hàng đầu vẫn là 1 thẻ (chiều rộng 1140px) thay vì 2 thẻ như yêu cầu vì `.card` đang đặt `flex-basis: 50%` trong khi `.card-list` có `gap: 1.25rem` (20px), làm tổng chiều rộng 2 thẻ + khoảng cách vượt quá 100% nên thẻ thứ hai bị rớt xuống dòng. Cần sửa thành `flex-basis: calc(50% - 0.625rem);` để hiển thị đúng 2 thẻ trên một hàng.