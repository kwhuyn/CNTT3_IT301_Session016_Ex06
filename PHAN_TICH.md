# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

List ban đầu: [259, 99, 149, 389, 129, 99, 459, 75, 199]

| Lượt | min_index | List sau lượt |
|---|---|---|
| 1 (i = 0) | 7 (giá 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 (i = 1) | 1 (giá 99) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 3 (i = 2) | 5 (giá 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

- Vì sao kết quả [75, 99, 99] đúng mà trang shop vẫn bị lỗi?
  Lát cắt prices[:3] lấy đúng 3 phần tử nhỏ nhất ở đầu list, nhưng quá trình sắp xếp tại chỗ (in-place) đã hoán đổi trực tiếp các phần tử trên list prices gốc (đẩy 259 về cuối, đổi chỗ 149 và 99), làm xáo trộn thứ tự đăng bán ban đầu của trang shop.

## 2. Lỗi đổi list gốc

- Dòng gây lỗi: prices[i], prices[min_index] = prices[min_index], prices[i] (thao tác hoán đổi trực tiếp trên tham chiếu prices được truyền vào).
- Cách sửa: Tạo một bản sao của prices trước khi chạy vòng lặp (arr = prices.copy()), thực hiện toàn bộ thuật toán Selection sort trên arr rồi trả về lát cắt arr[:limit].

## 3. Lỗi với k âm

- Với k = -2, vòng for i in range(-2): chạy 0 lượt (vì range(-2) rỗng).
- prices[:-2] trả về lát cắt gồm toàn bộ phần tử trừ 2 phần tử cuối cùng (trong kịch bản là 7 giá: [75, 99, 99, 389, 129, 149, 459]).
- Vì sao k = 0 lại tình cờ đúng? Với k = 0, vòng for cũng chạy 0 lượt, nhưng lát cắt prices[:0] trong Python trả về list rỗng [] — vô tình trùng khớp với yêu cầu tắt dải Giá tốt.

## 4. Lỗi khi k lớn hơn số món

- Với list 4 món (chỉ số hợp lệ từ 0 đến 3) và k = 10, lỗi xảy ra ở lượt thứ 5 (i = 4), tại dòng prices[i], prices[min_index] = prices[min_index], prices[i].
- Nguyên nhân: Khi i = 4, vòng for j in range(5, 4) không chạy nên min_index giữ nguyên giá trị 4. Đến dòng hoán đổi, việc truy cập prices[4] vượt quá chỉ số lớn nhất của list (3), gây ra IndexError: list index out of range.

## 5. Số phép so sánh của k lượt

- Chạy k lượt Selection sort (với k <= n) trên n món tốn:
  (n - 1) + (n - 2) + ... + (n - k) = k * n - k * (k + 1) / 2
- Với n = 2.000 và k = 5:
  1999 + 1998 + 1997 + 1996 + 1995 = 9.985 phép so sánh
- So với xếp cả list (n = 2.000):
  2.000 * 1.999 / 2 = 1.999.000 phép so sánh
  Chạy k = 5 lượt tiết kiệm hơn khoảng 200 lần (chỉ tốn ~0,5% số phép so sánh so với xếp toàn bộ list).

## 6. Khi nào chạy k lượt

- Nên chạy k lượt khi k nhỏ hơn rất nhiều so với n (k << n), vì độ phức tạp chỉ là O(k * n) thay vì O(n^2).
- Khi nào hai cách tốn như nhau? Khi k >= n - 1 (chẳng hạn k = n - 1 hoặc k >= n), chạy k lượt (đã giới hạn theo n) vẫn phải thực hiện gần như đầy đủ n * (n - 1) / 2 phép so sánh, tức O(n^2) tương đương xếp cả list.

## 7. Bộ nhớ phụ

- Bộ nhớ phụ sau khi sửa: O(n) do tạo bản sao arr = prices.copy() gồm n phần tử để giữ nguyên list gốc.
- Ý tưởng giữ list gốc mà không chép cả list: Duy trì một list kết quả (hoặc Max-Heap) kích thước tối đa k khi duyệt qua prices, hoặc lưu lại một tập hợp (set) chứa tối đa k chỉ số đã chọn ở các lượt trước để bỏ qua khi tìm giá nhỏ nhất tiếp theo. Cách này chỉ tốn O(k) bộ nhớ phụ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| prices = [], k = 3 (list rỗng) | [] | [] |
| prices = [259, 99, 149], k = 0 (k = 0) | [] | [] |
| prices = [259, 99, 149], k = -2 (k âm) | [] | [] |
| prices = [120, 80, 95, 60], k = 10 (k > n) | [60, 80, 95, 120] | [60, 80, 95, 120] |
| prices = [99, 75, 99, 75, 120], k = 3 (giá trùng nhau) | [75, 75, 99] | [75, 75, 99] |