# Nhật ký soát css/style.css

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `main { width: 90%; margin: 0 auto; }` (dòng 37-40) | Giữ | Đúng ý 3: rộng 90%, căn giữa | Computed ở 1280 px: `width: 1152px`, lề 64px |
| `header` (dòng 11-18) | Giữ | Đúng ý 5: dính mép trên khi cuộn | Cuộn ở 390 px, 1280 px vẫn bám `top: 0` |
| `.price` (dòng 86-90) | Giữ | Đúng ý 1: giá đỏ gạch, chữ đậm | Computed: `#a5361a` trên nền `#ffffff` |
| `.product-card` thiếu `box-sizing: border-box` (dòng 62-70) | Sửa | Thẻ rộng `100%` + padding + viền bị phình thêm 52px, tràn mép phải điện thoại làm khách phải kéo ngang. Thêm `* { box-sizing: border-box; }` đầu tệp | Chế độ 390 px: `scrollWidth = 390`, `main` và thẻ cùng rộng `351px`, hết kéo ngang |
| `font-size` dùng `px` ở `body` (5), `.site-name` (23), `h1` (50), `h2` (54), `h3` (59), `.badge` (80), `footer` (94) | Sửa | Khách lớn tuổi chỉnh chữ to lên thì chữ `px` đứng im. Đổi hết sang `rem`: `1.0625rem`, `1.5rem`, `2rem`, `1.5rem`, `1.25rem`, `0.875rem`, `0.875rem` | Chỉnh cỡ chữ gốc 20px (Lớn): `body` lên `21.25px`, `h1` lên `40px` |
| `z-index: 9999;` ở `.badge` (dòng 76) | Loại bỏ | Quá 100 và cao hơn `header` (`z-index: 1`) nên nhãn "Mới" đè lên menu khi cuộn | Cuộn cho `.badge` chạm `header`, Kiểm tra tại điểm giao: `header` nằm trên |

*Lưu ý: W3C Validator (`validator.w3.org/nu/` và `jigsaw.w3.org/css-validator/`) đang lỗi hệ thống (`status.w3.org/incidents/rldclvrkyfxb`), chưa nộp kiểm được.*
