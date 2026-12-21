# TRA_LOI.md

## Bảng tính toán màu chân trang

| Nội dung | Kết quả |
|---|---|
| Kiểu tính toán bản cũ | Màu chữ và màu nền ban đầu |
| Mã HEX đã viết | Màu chữ `#555555`, màu nền `#FFFFFF` |
| Kiểu tính toán bản mới | Tính độ sáng tương đối (Relative Luminance) theo công thức WCAG |
| Tỷ lệ tương phản màu chân trang | 7.46:1 |
| Kết luận | Đạt WCAG AA và AAA đối với văn bản thông thường |

## Giải thích

Tỷ lệ tương phản được tính theo công thức:

Contrast Ratio = (L1 + 0.05) / (L2 + 0.05)

Trong đó:
- L1: độ sáng tương đối của màu sáng hơn.
- L2: độ sáng tương đối của màu tối hơn.

Với màu chữ `#555555` trên nền `#FFFFFF`, tỷ lệ tương phản khoảng **7.46:1**.

Kết quả đáp ứng:
- WCAG AA: tối thiểu 4.5:1.
- WCAG AAA: tối thiểu 7:1.
