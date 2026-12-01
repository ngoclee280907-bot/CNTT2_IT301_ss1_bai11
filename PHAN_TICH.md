# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào | Trả về | Trường hợp đặc biệt |
|---|---|---|---|
| discounted_price | int, int | int | Giá tối thiểu 1000, ValueError |
| apply_discount_in_place | list, int | None | ValueError |
| discounted_copy | list, int | List mới | [], ValueError |
| total_after_discount | list, int | int | 0, ValueError |

ValueError xảy ra khi percent ngoài khoảng 1 đến 90

## 2. Công thức làm tròn xuống đến nghìn đồng
- Tính giá sau giảm: price * (100 - percent) // 100
- Làm tròn xuống: new_price // 1000 * 1000
- Nếu giá nhỏ hơn 1000 thì trả về 1000

| Giá gốc | Giảm 15% | Sau làm tròn và áp dụng giá sàn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm
- apply_discount_in_place:
  prices --> [220000, 84000]
- discounted_copy:
  prices --> [259000, 99000]
  result --> [220000, 84000]
- total_after_discount:
  prices --> [259000, 99000]
  total = 304000
## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| discounted_price | O(1) | O(1) |
| apply_discount_in_place | O(n) | O(1) |
| discounted_copy | O(n) | O(n) |
| total_after_discount | O(n) | O(1) |

Không dùng discounted_copy rồi gán đè vì tốn thêm bộ nhớ và không cập nhật trực tiếp list gốc

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không
- Kiểm tra 200.000 lần trong discounted_price và 1 lần ở đầu hàm, tổng là 200.001 lần
- Độ phức tạp vẫn là O(n)
- List không bị giảm giá dở dang vì percent được kiểm tra trước khi giảm giá