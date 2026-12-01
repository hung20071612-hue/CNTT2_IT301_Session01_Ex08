# Phân tích lỗi - Bài 8: Lỗi phân trang lịch sử đơn hàng trên Shopee

## 1. Công thức tính tổng số trang làm tròn lên
- Với `7` đơn và `3` đơn mỗi trang, `7 // 3 = 2` (chia nguyên làm mất trang lẻ cuối).
- Công thức số trang làm tròn lên chỉ dùng phép tính số nguyên: `(n_orders + size - 1) // size` (khi `n_orders > 0`).
- Kiểm tra:
  - `6` đơn (`size = 3`): `(6 + 3 - 1) // 3 = 8 // 3 = 2` trang.
  - `7` đơn (`size = 3`): `(7 + 3 - 1) // 3 = 9 // 3 = 3` trang.
  - `0` đơn: trả về `0` trang.

## 2. Lỗi tính chỉ số bắt đầu `start` ở trang 1
- Với trang `1`, mã hiện tại tính `start = 1 * 3 = 3`, nên bỏ qua 3 đơn đầu (`0, 1, 2`) và lấy từ `DH8004`.
- Đơn mới nhất (`DH8007`) nằm ở vị trí đầu tiên (`index = 0`) trong `newest_first`.
- Do số trang tính từ `1`, công thức đúng phải là `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện ra ba đơn và điều kiện cần kiểm tra
- Với `page = 0`, `start = 0 * 3 = 0`, nên lát cắt `[0:3]` lấy luôn 3 đơn đầu tiên thay vì báo rỗng.
- Trước khi lấy đơn, cần kiểm tra: `if size <= 0 or page < 1 or page > total_pages(len(orders), size): return []`.

## 4. Bộ nhớ phụ của lát cắt `orders[::-1]`
- Với khách có `50.000` đơn, `orders[::-1]` sao chép toàn bộ danh sách, tạo thêm một list mới gồm `50.000` phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)`.

## 5. Viết lại `get_page` chỉ tạo list `size` phần tử và chạy tay trang 2
- Trong `orders` (xếp từ cũ đến mới, độ dài `n`), đơn mới nhất của trang `page` nằm ở vị trí `start_idx = n - 1 - (page - 1) * size`, sau đó lấy lùi tối đa `size` phần tử về đầu danh sách.
- **Chạy tay trang 2** (`n = 7`, `size = 3`):
  - `start_idx = 7 - 1 - (2 - 1) * 3 = 3` (`orders[3] = "DH8004"`).
  - Duyệt lùi `3` phần tử ở các vị trí `3, 2, 1` -> kết quả `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp thời gian và bộ nhớ phụ của `get_page`

| Phiên bản | Thời gian (Big-O) | Bộ nhớ phụ (Big-O) |
| :--- | :---: | :---: |
| Trước khi sửa | `O(n)` | `O(n)` |
| Sau khi sửa | `O(size)` | `O(size)` |