# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit` (`int`, số nguyên dương $\ge 1$) | Khởi tạo đối tượng với `deque(maxlen=limit)` rỗng, lưu sản phẩm mới nhất ở đầu trái. | - **Bẫy 3 (`limit = 1`):** Chỉ giữ đúng 1 sản phẩm mới xem nhất.<br>- **Bẫy 5 (`0`, `-1`, `2.5`, `"3"`, `True`):** Báo `ValueError("Giới hạn phải là số nguyên dương")`. |
| `view(product)` | `product` (`str`, mã sản phẩm) | Trả về `None`. Chuẩn hóa mã (`strip().upper()`), đưa mã lên đầu trái; nếu đầy `limit`, tự loại phần tử cũ nhất ở đầu phải. | - **Bẫy 1 (xem lại mã đã có):** Xóa bản cũ rồi đưa lên đầu trái, độ dài không đổi, không trùng mã.<br>- **Bẫy 2 (chuẩn hóa):** `"sp01"`, `" SP01 "` quy về `"SP01"`; `""` và `"   "` bị bỏ qua.<br>- **Bẫy 3 (`limit = 1`):** Sản phẩm mới thay thế ngay sản phẩm cũ. |
| `items()` | Không có | Trả về `list[str]` chứa các mã sản phẩm theo thứ tự **mới nhất trước**. | Khi mới khởi tạo hoặc ngay sau khi gọi `clear()`, trả về `[]`. |
| `set_limit`, `clear` | `set_limit(limit)`: `limit` (`int >= 1`)<br>`clear()`: không có | `set_limit`: cập nhật giới hạn mới (`None`).<br>`clear`: xóa sạch lịch sử, giữ nguyên giới hạn hiện tại (`None`). | - **Bẫy 4 (đổi giới hạn):** Giảm giới hạn giữ lại các sản phẩm mới nhất; tăng giới hạn giữ nguyên danh sách hiện có và cho phép mở rộng ở các lượt xem sau.<br>- **Bẫy 5 (`set_limit` sai):** Báo `ValueError("Giới hạn phải là số nguyên dương")` và **giữ nguyên danh sách cũ**.<br>- Sau `clear()`: `items()` là `[]`, xem tiếp vẫn theo giới hạn cũ. |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Chọn đầu mới nhất:** Chọn **đầu bên trái** của `deque` là sản phẩm mới nhất (chỉ số `0`), đầu bên phải là sản phẩm cũ nhất. Khi gọi `items()`, chỉ cần `list(self._items)` là ra đúng thứ tự mới nhất trước mà không cần đảo ngược.
- **Cơ chế `maxlen` khi đầy:** Khi `deque` đã đủ `limit` phần tử và ta gọi `appendleft(code)` (thêm vào đầu trái), `deque` tự động bỏ phần tử ở **đầu phải** — tức đúng là sản phẩm cũ nhất.
- **Tránh lỗi thêm nhầm phía (Lesson 04, mục 4.2):** Nếu thêm sản phẩm mới bằng `append(code)` (đầu phải) trong khi đầu trái là mới nhất, `deque` sẽ tự đẩy bỏ phần tử ở đầu trái — làm mất nhầm sản phẩm mới xem nhất. Do đó luôn dùng `appendleft`.
- **So sánh với `list` và `insert(0, ...)`:**
  - Dùng `list` với `insert(0, x)` phải dời toàn bộ $N$ phần tử sang phải tốn $O(N)$ mỗi lượt xem, đồng thời phải tự kiểm tra và `pop()` phần tử cuối khi vượt giới hạn.
  - Dùng `deque(maxlen=N)` thì `appendleft(x)` kết hợp tự bỏ phần tử cũ nhất ở đầu phải chỉ tốn $O(1)$ và không cần dời bộ nhớ. Vì vậy Lesson 04 khuyên dùng `deque` cho danh sách cần thêm/xóa ở đầu hoặc có giới hạn kích thước cố định.

## 3. Các bước của view; chạy tay

**Các bước của `view(product)`:**
1. Chuẩn hóa mã: `code = product.strip().upper()`.
2. Nếu `code == ""` thì dừng ngay, không thay đổi danh sách.
3. Nếu sản phẩm **đã có** trong danh sách (`if code in self._items:`): gọi `self._items.remove(code)` để xóa bản cũ, tránh trùng lặp.
4. Gọi `self._items.appendleft(code)` để đưa `code` lên đầu trái (mới nhất). Nếu là sản phẩm mới và danh sách đã đầy `limit`, `deque` tự bỏ sản phẩm cũ nhất ở đầu phải.

**Chạy tay ví dụ mục 2.3 (giới hạn `limit = 3`):**

| Lượt xem | Danh sách sau lượt |
|---|---|
| Khởi tạo `RecentlyViewed(3)` | `[]` |
| `view("SP01")` | `['SP01']` |
| `view("sp02")` | `['SP02', 'SP01']` |
| `view(" SP03 ")` | `['SP03', 'SP02', 'SP01']` |
| `view("SP04")` | `['SP04', 'SP03', 'SP02']` *(đầy 3, `'SP01'` cũ nhất ở đầu phải bị bỏ)* |
| `view("SP02")` | `['SP02', 'SP04', 'SP03']` *(xóa `'SP02'` cũ, thêm lại đầu trái, độ dài vẫn là 3)* |

## 4. set_limit

Vì thuộc tính `maxlen` của `deque` là chỉ đọc (không gán trực tiếp lại được sau khi tạo), `set_limit(limit)` làm theo 2 bước:

1. Kiểm tra `limit`: nếu `type(limit) is not int or limit < 1` thì báo `ValueError("Giới hạn phải là số nguyên dương")` ngay trước khi đụng vào `self._items`, giúp danh sách cũ không bị thay đổi.
2. Tạo `deque` mới với `maxlen=limit` và chỉ lấy tối đa `limit` phần tử đầu tiên (từ bên trái — các sản phẩm mới nhất) bằng `itertools.islice`:
   ```python
   self._items = deque(islice(self._items, limit), maxlen=limit)
   ```

*(Không dùng `deque(self._items, maxlen=limit)` trực tiếp vì khi giảm giới hạn, `deque` nạp từ trái sang phải rồi sẽ giữ nhầm các phần tử cũ nhất ở bên phải.)*

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `limit=3`, xem `("A", "B", "C", "D")` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| **Bẫy 1:** `limit=3`, xem `("A", "B", "C", "A")` | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| **Bẫy 2:** `limit=3`, xem `("sp01", " SP01 ", "   ", "")` | `['SP01']` | `['SP01']` |
| **Bẫy 3:** `limit=1`, xem `"A"`, xem `"B"` | `['B']` | `['B']` |
| **Bẫy 4:** `limit=4`, xem `"A","B","C","D"`, `set_limit(2)` rồi `set_limit(3)`, xem `"E","F"` | Sau giảm: `['D', 'C']`; sau tăng và xem thêm: `['F', 'E', 'D']` | Sau giảm: `['D', 'C']`; sau tăng và xem thêm: `['F', 'E', 'D']` |
| **Bẫy 5a:** `RecentlyViewed(0)`, `-1`, `2.5`, `"3"` và `set_limit(0)` khi đang có `['SP02', 'SP01']` | Đều báo `ValueError("Giới hạn phải là số nguyên dương")`; danh sách vẫn là `['SP02', 'SP01']` | Đều báo `ValueError`; danh sách giữ nguyên `['SP02', 'SP01']` |
| **Bẫy 5b:** `limit=20`, 200.000 lượt `view(f"SP{k % 50}")`, lấy `items()[:2]` | `['SP49', 'SP48']` trong `< 2s` | `['SP49', 'SP48']` trong `~0.27s` |

## 6. Độ phức tạp

Gọi $N$ là giới hạn (`limit`) số sản phẩm tối đa được lưu trong `deque`:

- **Kiểm tra "sản phẩm đã có" trên `deque`:** Phép `code in self._items` duyệt tuần tự nên tốn tối đa **$N$ phép so sánh** (nếu tìm thấy, `remove(code)` duyệt thêm tối đa $N$ bước để xóa).
- **Big-O thời gian theo $N$:**
  - `view(product)`: **$O(N)$** (do kiểm tra `in` và xóa `remove`; riêng `appendleft` là $O(1)$).
  - `items()`: **$O(N)$** (tạo `list` gồm tối đa $N$ phần tử).
  - `set_limit(limit)`: **$O(\min(\text{len}, \text{limit}))$**, tối đa **$O(N)$** (chép các phần tử mới nhất sang `deque` mới).
  - `clear()`: **$O(N)$**.
- **Vì sao chấp nhận được khi $N$ nhỏ và vì sao test dùng giới hạn 20 cho 200.000 lượt xem:**
  - Trên ứng dụng di động, danh sách "Đã xem gần đây" chỉ lưu một số lượng nhỏ sản phẩm (mặc định $N = 20$). Khi $N$ nhỏ và cố định, $O(N)$ chỉ tốn tối đa vài chục phép so sánh con trỏ trong C-implementation của `deque`, tốc độ thực tế gần như tức thì.
  - Test dùng $N = 20$ với $200.000$ lượt xem để mô phỏng tải thực tế: khách có thể lướt rất nhiều lượt ($M = 200.000$), nhưng tổng thời gian là $O(M \cdot N)$ với $N = 20$ nhỏ nên chạy xong trong khoảng `0.27s` (dưới ngưỡng `2s`), hoàn toàn mượt mà khi mở trang sản phẩm.