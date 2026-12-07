# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | `orders` (`list[tuple[str, str]]`): danh sách các bộ `(mã, trạng thái)` | `int`: số đơn đã hủy bị xóa; sửa **tại chỗ** `orders` chỉ còn các đơn chưa hủy theo đúng thứ tự ban đầu. | **Bẫy 1 (hủy liền nhau)**: không bỏ sót đơn nào.<br>**Bẫy 2**: không có đơn hủy → trả `0`, `orders` giữ nguyên; toàn bộ đều hủy → trả `len(orders)`, `orders` thành `[]`; list rỗng `[]` → trả `0`, `orders` là `[]`.<br>**Bẫy 4**: giữ nguyên đối tượng list (`same is orders` là `True`).<br>**Bẫy 5**: 200.000 đơn chạy một lượt $O(n)$, không gọi `remove`/`pop`/`insert`. |
| `keep_last` | `orders` (`list`), `k` (`int`): số đơn mới nhất cần giữ ở cuối list | `int`: số đơn cũ ở đầu đã bị bỏ (`n - k`); sửa **tại chỗ** `orders` còn đúng `k` phần tử cuối theo đúng thứ tự. | **Bẫy 3 (`k` ở biên)**: `k >= len(orders)` → trả `0`, `orders` giữ nguyên; `k <= 0` (bằng `0` hoặc âm) → trả `len(orders)`, `orders` thành `[]`.<br>**Bẫy 4**: giữ nguyên đối tượng list (`same is orders` là `True`).<br>**Bẫy 5**: chỉ dời tối đa `k` phần tử và cắt đuôi, không gọi `remove`/`pop`/`insert`. |
| `cleanup_message` | `orders` (`list[tuple[str, str]]`), `k` (`int`) | `str`: `"Đã xóa <r> đơn hủy, bỏ <d> đơn cũ, còn <c> đơn."` (sửa `orders` tại chỗ qua `remove_cancelled` rồi `keep_last`). | Kết hợp đủ cả 5 bẫy: với 200.000 đơn (`k = 1000`) chạy trong ~`63 ms` (< 1 giây), trả `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."` và `orders[0][0] == "GF198500"`. |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Bản cũ dùng vòng lặp `for o in orders:` và gọi `orders.remove(o)` khi gặp đơn hủy.

**Chạy tay trên ví dụ 7 đơn:**
`orders = [GF1(DONE), GF2(CANCELLED), GF3(cancelled), GF4(DONE), GF5(PENDING), GF6(Cancelled), GF7(DONE)]`

1. Bộ lặp ở chỉ số ngầm `idx = 0`: đọc `GF1` (`DONE`) → giữ nguyên.
2. Bộ lặp ở `idx = 1`: đọc `GF2` (`CANCELLED`) → gọi `orders.remove(GF2)`:
   - Tìm từ đầu: duyệt `GF1`, khớp `GF2` tại vị trí `1`.
   - Xóa tại vị trí `1`, dồn trái 5 phần tử sau nó (`GF3, GF4, GF5, GF6, GF7` sang `1..5`) → **dịch 5 tham chiếu**.
   - List lúc này: `[GF1, GF3, GF4, GF5, GF6, GF7]`.
3. Bộ lặp tự tăng `idx = 2`: đọc phần tử ở vị trí `2` là `GF4` (`DONE`) → **`GF3` (đang nằm ở vị trí `1`) bị nhảy cóc và bỏ sót hoàn toàn!**
4. Bộ lặp ở `idx = 3`: đọc `GF5` (`PENDING`) → giữ nguyên.
5. Bộ lặp ở `idx = 4`: đọc `GF6` (`Cancelled`) → gọi `orders.remove(GF6)`:
   - Tìm từ đầu qua `GF1, GF3, GF4, GF5`, khớp `GF6` tại vị trí `4`.
   - Xóa tại vị trí `4`, dồn trái `GF7` sang `4` → **dịch 1 tham chiếu**.
   - List lúc này: `[GF1, GF3, GF4, GF5, GF7]`.
6. Bộ lặp tăng `idx = 5` (hết list) → kết thúc.

- **Nguyên nhân bỏ sót:** Khi xóa phần tử tại vị trí `idx`, mọi phần tử phía sau bị dồn trái 1 ô (phần tử kế tiếp lùi về đúng vị trí `idx`), nhưng bộ lặp vẫn tăng `idx` sang `idx + 1`, khiến đơn hủy đứng ngay sau bị bỏ qua.
- **Số tham chiếu phải dịch:** Trong ví dụ trên bản cũ dịch `5 + 1 = 6` tham chiếu (dù đã bỏ sót `GF3`; nếu sửa để không bỏ sót thì xóa 3 đơn hủy tại các vị trí `1, 1, 3` phải dịch `5 + 4 + 1 = 10` tham chiếu). Với $n$ đơn và $m$ đơn hủy, mỗi lệnh `remove` tốn $O(n)$ (tìm tuyến tính từ đầu + dồn trái phần sau), tổng lên tới $O(n \cdot m) = O(n^2)$ — với 200.000 đơn (~66.667 đơn hủy) tốn hàng tỉ phép dịch, vượt xa giới hạn 1 giây.

## 3. Cách dọn một lượt; chạy tay ví dụ

**Cách dọn tại chỗ một lượt (`remove_cancelled`):**
- Dùng hai biến chỉ số:
  - `read_idx` (chỉ số đọc): chạy từ `0` đến `n - 1`, xét đúng mỗi đơn một lần.
  - `write_idx` (chỉ số ghi): khởi tạo `0`, đánh dấu vị trí tiếp theo để ghi đơn **không bị hủy**.
- Ở mỗi bước `read_idx`:
  - Nếu `not is_cancelled(orders[read_idx][1])`: ghi `orders[write_idx] = orders[read_idx]` và tăng `write_idx += 1`.
  - Nếu là đơn hủy: bỏ qua, không tăng `write_idx`.
- Sau vòng lặp, các đơn giữ lại nằm gọn ở `orders[0 : write_idx]`; xóa phần thừa ở đuôi tại chỗ bằng `del orders[write_idx:]`. Trả về `n - write_idx`.

**Chạy tay trên ví dụ 7 đơn** (viết tắt mã đơn):

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| Ban đầu | — | `0` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| Đọc `GF1` (DONE) | `0` | `0 → 1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| Đọc `GF2` (CANCELLED) | `1` | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| Đọc `GF3` ( cancelled ) | `2` | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| Đọc `GF4` (DONE) | `3` | `1 → 2` | `[GF1, GF4, GF3, GF4, GF5, GF6, GF7]` |
| Đọc `GF5` (PENDING) | `4` | `2 → 3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| Đọc `GF6` (Cancelled) | `5` | `3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| Đọc `GF7` (DONE) | `6` | `3 → 4` | `[GF1, GF4, GF5, GF7, GF5, GF6, GF7]` |
| Cắt đuôi `del orders[4:]` | — | `4` | `[GF1, GF4, GF5, GF7]` (trả về `7 - 4 = 3`) |

**Về đề xuất `orders = [o for o in orders if not is_cancelled(o[1])]`:**
- **Không đáp ứng yêu cầu sửa tại chỗ.** Phép gán `orders = [...]` bên trong hàm chỉ tạo một đối tượng `list` mới và đổi tham chiếu của biến cục bộ `orders` sang list mới đó. Biến bên ngoài (ví dụ `same`, màn hình và bộ đếm doanh thu) vẫn trỏ tới list cũ chưa hề thay đổi.
- Kiểm chứng bằng `is`:
  ```python
  same = orders
  # Nếu bên trong hàm viết: orders = [o for o in orders if not is_cancelled(o[1])]
  # Bên trong hàm: same is orders -> False
  # Bên ngoài hàm: same vẫn giữ nguyên toàn bộ 7 đơn cũ (kể cả đơn hủy)!
  ```
- *(Ghi chú: kể cả dùng `orders[:] = [...]` để sửa tại chỗ thì vẫn phải cấp phát list tạm tốn $O(n)$ bộ nhớ phụ, kém hơn kỹ thuật hai chỉ số chỉ tốn $O(1)$ bộ nhớ phụ.)*

**Chi phí lệnh cắt đuôi `del orders[write_idx:]`:**
- Vì cắt ở **cuối list**, không có phần tử nào phía sau cần dịch trái (**0 lượt dịch tham chiếu**). Python chỉ cần giảm bộ đếm tham chiếu của $r = n - \text{write\_idx}$ phần tử thừa bị xóa và cập nhật độ dài mới của list (tốn $O(r)$ thao tác).
- Do $r \le n$ và vòng lặp duyệt trước đó đã tốn $\Theta(n)$, tổng chi phí là $\Theta(n) + O(r) = \mathbf{O(n)}$, nên **không làm thay đổi Big-O** của cả hàm.

## 4. keep_last có ghi đè không

Trong `keep_last(orders, k)`, khi `0 < k < n`, ta đặt `drop_count = n - k` (với `drop_count >= 1`) và chạy `write_idx` tăng dần từ `0` đến `k - 1`:

```python
orders[write_idx] = orders[drop_count + write_idx]
```

**Không bao giờ bị ghi đè đơn chưa kịp dời.** Lý do:
- Tại mọi bước `write_idx`, chỉ số đọc là `read_idx = drop_count + write_idx`. Vì `drop_count = n - k >= 1`, ta luôn có **`write_idx < read_idx`**.
- Do `write_idx` tăng dần từ trái sang phải (`0 → k - 1`), tại thời điểm ghi vào ô `write_idx`, tất cả các đơn chưa được dời đều nằm ở các chỉ số `>= drop_count + write_idx > write_idx` (tức hoàn toàn nằm bên phải vị trí đang ghi).
- Ngay cả khi vùng đích `[0 .. k - 1]` và vùng nguồn `[n - k .. n - 1]` chồng lên nhau (khi $k > n / 2$), mọi phần tử ở vị trí $j \in [n - k, k - 1]$ đã được đọc và chép sang vị trí $j - \text{drop\_count}$ ở bước trước đó rồi mới bị ghi đè ở bước $j$.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (đơn hủy liền nhau):** `remove_cancelled(ORDERS)` với `GF2`, `GF3` cùng hủy liền nhau | Trả `3`; list còn `['GF1', 'GF4', 'GF5', 'GF7']` | Đạt (`3`, `['GF1', 'GF4', 'GF5', 'GF7']`) |
| **Bẫy 2a (không có đơn hủy / list rỗng):** `remove_cancelled([("A", "DONE")])` và `remove_cancelled([])` | Trả `0`, giữ `[("A", "DONE")]`; và trả `0`, `[]` | Đạt (`0`, `[("A", "DONE")]`; `0`, `[]`) |
| **Bẫy 2b (toàn bộ đều hủy):** `remove_cancelled([("A", "CANCELLED"), ("B", "cancelled")])` | Trả `2`; list thành `[]` | Đạt (`2`, `[]`) |
| **Bẫy 3 (`k` ở biên):** `keep_last([1,2,3], 5)`, `keep_last([1,2,3], 1)`, `keep_last([3], 0)`, `keep_last([1,2], -4)` | Trả `0` (`[1,2,3]`); `2` (`[3]`); `1` (`[]`); `2` (`[]`) | Đạt (`0`, `2`, `1`, `2` khớp toàn bộ) |
| **Bẫy 4 (sửa tại chỗ `is`):** `same = o; remove_cancelled(o); keep_last(o, 2)` | `same is o == True`, mã còn `['GF5', 'GF7']` | Đạt (`True`, `['GF5', 'GF7']`) |
| **Bẫy 5 (200.000 đơn, `k = 1000`):** `cleanup_message(big, 1000)` | `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."`, đơn đầu `GF198500`, đơn cuối `GF199999`, `< 1s` | Đạt (đúng thông báo, `GF198500`, `GF199999`, chạy trong **`63.26 ms`**) |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ (duyệt + `remove`) | $O(n^2)$ (mỗi lần `remove` tốn $O(n)$, lặp tối đa $n$ lần) | $O(1)$ |
| `remove_cancelled` | $O(n)$ (duyệt 1 lượt $n$ đơn + cắt đuôi không dịch chuyển) | $O(1)$ (chỉ dùng biến chỉ số `read_idx`, `write_idx`, `total_before`) |
| `keep_last` | $O(n)$ trong trường hợp tổng quát ($O(k)$ lượt gán + $O(n - k)$ giải phóng tham chiếu ở `del orders[k:]`; khi $k \ge n$ là $O(1)$) | $O(1)$ (chỉ dùng biến chỉ số `write_idx`, `drop_count`, `total_before`) |
