# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:*Đặng Minh Huyền *
- **Lớp:CNTT1**
- **Link repository:https://github.com/huyenminhmeomeo-077/HN_K26_CNTT1_GDWeb_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first
https://share.gemini.google/2ytGXnXpvPRO

> Chấm trực tiếp trên file banhxe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px


## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)
https://share.gemini.google/3esk7VvKq3YR

Lỗi	Dòng mã gây lỗi	Hậu quả (ở bề rộng nào, thấy gì)	Cách sửa
1	img { width: 100%; height: 300px; } (dòng 2–5)	Ở mọi bề rộng (từ 320px đến 1400px), ảnh bị ép chiều cao cố định 300px nên bị kéo giãn/bóp méo, không giữ đúng tỉ lệ gốc; ảnh nhỏ hơn khung chứa còn bị phóng to làm vỡ nét.	Đổi thành max-width: 100%; height: auto;
2	.card { flex-basis: 33.33%; } trong @media (min-width: 1024px) (dòng 24–26)	Ở bề rộng từ 1024px trở lên, 3 thẻ chiếm 99.99% chiều rộng; khi có khoảng cách (gap) giữa các thẻ thì tổng chiều rộng vượt quá 100%, khiến thẻ thứ 3 bị rớt xuống hàng dưới (không hiển thị đủ 3 thẻ/hàng).	Đổi thành flex-basis: 31%;
3	Đặt khối @media (min-width: 1024px) (dòng 15–27) trước @media (min-width: 768px) (dòng 29–33)	Ở bề rộng từ 1024px trở lên, cả hai điều kiện đều đúng; do min-width: 768px viết sau nên ghi đè flex-basis: 48% lên quy tắc của 1024px, làm trang chỉ hiển thị 2 thẻ mỗi hàng thay vì 3 thẻ.	Đảo thứ tự: đặt @media (min-width: 768px) lên trước @media (min-width: 1024px)

## 4.9. Kiểm chứng bằng DevTools
### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)
https://share.gemini.google/FR17UzKOMUqf

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | [điền số đo width] | Không |
| 768px | 2 | [điền số đo width] | Không |
| 1280px | 3 | [điền số đo width] | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch (hoặc ghi rõ nếu bị sai: ví dụ "Ở 768px chỉ hiện 1 thẻ / bị cuộn ngang vì chưa trừ gap trong `flex-basis` hoặc đặt sai thứ tự `@media`").


Dưới đây là 3 lỗi trong file `banhxe/ai_goi_y.css` so với yêu cầu ở Mục 4.7. Bạn có thể chép trực tiếp bảng này vào mục `## 4.8` trong file `bai_lam_pha2.md`:

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng (từ 320px đến 1400px), ảnh bị ép chiều cao cố định `300px` nên bị kéo giãn/bóp méo, không giữ đúng tỉ lệ gốc; ảnh nhỏ hơn khung chứa còn bị phóng to làm vỡ nét. | Đổi thành `max-width: 100%; height: auto;` |
| 2 | `.card { flex-basis: 33.33%; }` trong `@media (min-width: 1024px)` (dòng 24–26) | Ở bề rộng từ `1024px` trở lên, 3 thẻ chiếm `99.99%` chiều rộng; khi có khoảng cách (`gap`) giữa các thẻ thì tổng chiều rộng vượt quá `100%`, khiến thẻ thứ 3 bị rớt xuống hàng dưới (không hiển thị đủ 3 thẻ/hàng). | Đổi thành `flex-basis: 31%;` |
| 3 | Đặt khối `@media (min-width: 1024px)` (dòng 15–27) trước `@media (min-width: 768px)` (dòng 29–33) | Ở bề rộng từ `1024px` trở lên, cả hai điều kiện đều đúng; do `min-width: 768px` viết sau nên ghi đè `flex-basis: 48%` lên quy tắc của `1024px`, làm trang chỉ hiển thị 2 thẻ mỗi hàng thay vì 3 thẻ. | Đảo thứ tự: đặt `@media (min-width: 768px)` lên trước `@media (min-width: 1024px)`[cite: 1, 2] |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)


```

