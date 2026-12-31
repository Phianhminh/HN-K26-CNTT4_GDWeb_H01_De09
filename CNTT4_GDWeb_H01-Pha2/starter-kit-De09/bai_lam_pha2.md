# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Phí Anh Minh
- **Lớp:** CNTT4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn (`max-width: 100%; height: auto`)
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng (1 thẻ dưới 768px, 2 thẻ từ 768px, 3 thẻ từ 1024px)
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { height: 300px; }` | Mọi ảnh bị ép cao 300px ở mọi bề rộng, méo ảnh do chiều rộng thay đổi | Dùng `height: auto; max-width: 100%;` |
| 2 | `.header-inner { flex-direction: row; }` ở ngoài media query và `column` trong `min-width: 768` | Header nằm ngang trên mobile, nhưng lại xếp dọc từ 768px trở lên; ngược yêu cầu | Mặc định `column`; trong `@media (min-width: 768px)` chuyển thành `row` |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị `px`, điều kiện media query không hợp lệ nên quy tắc bên trong không chạy | Viết `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 (theo CSS) | khoảng 358 | Chưa xác minh bằng DevTools |
| 768px | 2 (theo CSS) | khoảng 360 | Chưa xác minh bằng DevTools |
| 1280px | 3 (theo CSS) | khoảng 363 | Chưa xác minh bằng DevTools |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

CSS đã được thiết lập theo mobile-first: 390px hiển thị một thẻ mỗi hàng; 768px hiển thị hai thẻ; 1280px hiển thị ba thẻ. Chiều rộng thẻ trong bảng là giá trị ước tính từ chiều rộng container và khoảng cách flex, không phải số đo DevTools. Cần mở `tu_kiem_tra.html` bằng Live Server để kiểm tra không cuộn ngang ở 390px, sau đó dùng DevTools đo lại ba kích thước trước khi nộp.
