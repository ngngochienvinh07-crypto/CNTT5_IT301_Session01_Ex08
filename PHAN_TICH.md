# Phân tích lỗi - Bài 8

## 1. Tính tổng số trang (`total_pages`)
- Với 7 đơn và 3 đơn mỗi trang, `7 // 3` bằng `2` (phép chia lấy nguyên bỏ phần dư 1 đơn lẻ ở cuối).
- Công thức tính số trang làm tròn lên chỉ dùng phép tính số nguyên: `(n_orders + size - 1) // size` (nếu `n_orders <= 0` thì trả về `0`).
- Kiểm tra công thức:
  - 6 đơn: `(6 + 3 - 1) // 3 = 8 // 3 = 2` trang.
  - 7 đơn: `(7 + 3 - 1) // 3 = 9 // 3 = 3` trang.
  - 0 đơn: `(0 + 3 - 1) // 3 = 2 // 3 = 0` trang.

## 2. Lỗi vị trí bắt đầu (`start`) ở trang 1
- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = 1 * 3 = 3`.
- Trong danh sách đã đảo `newest_first`, đơn mới nhất nằm ở vị trí `0` (index `0`). Do tính `start = 3`, trang 1 đã bỏ qua 3 đơn mới nhất (index 0, 1, 2) và lấy từ index 3 trở đi.
- Công thức sửa lại: `start = (page - 1) * size`.

## 3. Lỗi hiển thị ở trang 0
- Khi `page = 0`, công thức cũ tính `start = 0 * 3 = 0`, nên `newest_first[0:3]` vô tình lấy ra đúng 3 đơn mới nhất của trang 1.
- Trước khi lấy đơn, cần kiểm tra điều kiện trang hợp lệ: nếu `page < 1` hoặc `size <= 0` (hoặc `start >= len(orders)`) thì trả về list rỗng `[]`.

## 4. Bộ nhớ phụ của lát cắt `orders[::-1]`
- Với khách có 50.000 đơn, lát cắt `orders[::-1]` tạo ra một list mới chứa thêm **50.000 phần tử**.
- Bộ nhớ phụ của hàm `get_page` hiện tại là `O(n)`.

## 5. Cách lấy trực tiếp `size` phần tử từ `orders` và chạy tay
- Do `orders` xếp từ cũ đến mới (`n = len(orders)`), đơn mới nhất nằm ở cuối (`n - 1`). Trang `page` đã đi qua `(page - 1) * size` đơn mới hơn, nên đơn mới nhất của trang `page` nằm ở vị trí:
  `first = n - 1 - (page - 1) * size`
- Các đơn tiếp theo của trang đó giảm dần chỉ số từ `first` về phía đầu danh sách (lấy tối đa `size` đơn, dừng lại nếu chỉ số nhỏ hơn `0`).
- **Chạy tay với trang 2** (`n = 7`, `page = 2`, `size = 3`):
  - `first = 7 - 1 - (2 - 1) * 3 = 6 - 3 = 3`.
  - Lần lượt lấy các phần tử tại chỉ số `3`, `2`, `1` của `orders`:
    - `orders[3]` -> `"DH8004"`
    - `orders[2]` -> `"DH8003"`
    - `orders[1]` -> `"DH8002"`
  - Kết quả thu được: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng so sánh độ phức tạp của `get_page`

| Phiên bản | Thời gian (Big-O) | Bộ nhớ phụ (Big-O) |
| --- | --- | --- |
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |