# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Phí Anh Minh
- **Lớp:** CNTT4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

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
| 390px | Chưa đo bằng DevTools | Chưa đo | Chưa đo |
| 768px | Chưa đo bằng DevTools | Chưa đo | Chưa đo |
| 1280px | Chưa đo bằng DevTools | Chưa đo | Chưa đo |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở 390px, CSS mobile-first hiển thị một thẻ mỗi hàng; từ 768px hiển thị hai thẻ và từ 1024px hiển thị ba thẻ mỗi hàng. Cần mở DevTools để xác nhận số đo thực tế và tình trạng cuộn ngang trên trình duyệt.
