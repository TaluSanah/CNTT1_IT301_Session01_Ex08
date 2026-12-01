# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang


| Số đơn | `n_orders // size` | Số trang đúng |
| --------- | ------------------ | ---------------- |
| 6         | 2                  | 2                |
| 7         | 2                  | 3                |
| 0         | 0                  | 0                |

Công thức làm tròn lên:

## 2. start của trang 1 và công thức đúng

start = page \* size, khi page = 1, size = 3 thì start = 3. Khi đó newest\_first[3:6] bỏ qua 3 đơn mới nhất ở chỉ số 0, 1, 2 (DH8007, DH8006, DH8005) và trả về nhầm đơn của trang 2 (DH8004, DH8003, DH8002).

Công thức đúng:

  if page < 1 or size <= 0 or (page - 1) * size >= len(orders):
return []

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Nguyên nhân:

- start = page \* size và page = 0, ta có start = 0, nên newest\_first[0:3] trả về đúng 3 đơn mới nhất của trang 1 thay vì [ ].

Điều kiện cần kiểm tra:
if page < 1 or size <= 0 or (page - 1) \* size >= len(orders):
return [ ]

## 4. Bộ nhớ phụ của orders[::-1]

orders[::-1] tạo ra một list mới đảo ngược toàn bộ n = len(orders) phần tử, nên tốn bộ nhớ phụ O(n) (và thời gian O(n) để sao chép cả danh sách, dù chỉ cần hiển thị tối đa size đơn).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2




| Lượt | `i` | Đơn thêm vào kết quả |
| ------ | --- | -------------------------- |
| 1      | 3   | `"DH8004"`                 |
| 2      | 2   | `"DH8003"`                 |
| 3      | 1   | `"DH8002"`                 |

## 6. Bảng độ phức tạp




|                  | Thời gian                                          | Bộ nhớ phụ                                                             |
| ---------------- | --------------------------------------------------- | ------------------------------------------------------------------------- |
| Trước khi sửa | `O(n)` (sao chép đảo ngược toàn bộ `orders`) | `O(n)` (tạo `newest_first` dài `n` phần tử)                           |
| Sau khi sửa     | `O(min(size, n))` (tối đa `size` phần tử)       | `O(1)` ngoài list kết quả (`O(min(size, n))` tính cả list kết quả) |
