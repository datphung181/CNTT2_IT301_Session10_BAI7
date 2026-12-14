# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| `desk = SupportDesk()` | `[]` | — |
| `desk.add("YC01")` | `['YC01']` | — |
| `desk.add("YC02")` | `['YC01', 'YC02']` | — |
| `desk.add("YC03")` | `['YC01', 'YC02', 'YC03']` | — |
| `desk.add_urgent("GAP1")` | `['YC01', 'YC02', 'YC03', 'GAP1']` | — |
| `desk.serve()` (lượt 1) | `['YC01', 'YC02', 'YC03']` | `'GAP1'` |
| `desk.serve()` (lượt 2) | `['YC01', 'YC02']` | `'YC03'` |
| `desk.serve()` (lượt 3) | `['YC01']` | `'YC02'` |
| `desk.add("YC04")` | `['YC01', 'YC04']` | — |
| `desk.serve()` (lượt 4) | `['YC01']` | `'YC04'` |
| `desk.serve()` (lượt 5) | `[]` | `'YC01'` |
| `desk.serve()` (lượt 6) | `[]` | Lỗi `IndexError: pop from an empty deque` |

ADT đang hoạt động: **Stack (Ngăn xếp — LIFO: Last In, First Out)**, vì cả `add`, `add_urgent` đều thêm vào cuối (`append`) và `serve` cũng lấy ra ở cuối (`pop`). (Lưu ý: trong kịch bản gốc, dòng `print("Phục vụ:", desk.serve(), desk.serve(), desk.serve())` gọi cả 3 lần `serve()` trước khi in nên sập ở lượt 6 trước khi kịp hiển thị kết quả lượt 4 và 5).

## 2. Vì sao GAP1 vẫn ra đầu tiên

- Ở mã hiện tại, `add_urgent("GAP1")` gọi `self.waiting.append("GAP1")` nên `"GAP1"` bị đẩy xuống **cuối hàng** (bên phải), giống hệt yêu cầu thường. Ngay sau đó `serve()` gọi `self.waiting.pop()` để lấy phần tử ở **cuối hàng** (bên phải). Do `"GAP1"` vừa được thêm vào sau cùng ngay trước khi phục vụ, nó tình cờ được lấy ra đầu tiên.
- Nếu thêm một yêu cầu thường sau `"GAP1"` (ví dụ `desk.add("YC04")` trước khi gọi `serve()`), `waiting` thành `['YC01', 'YC02', 'YC03', 'GAP1', 'YC04']`, khi đó `serve()` sẽ lấy `"YC04"` trước và `"GAP1"` phải chờ sau.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- Sửa `add_urgent(code)` từ `self.waiting.append(code)` sang `self.waiting.appendleft(code)` để đưa yêu cầu gấp lên đầu hàng (bên trái).
- Sửa `serve()` từ `self.waiting.pop()` sang `self.waiting.popleft()` để luôn phục vụ người đứng ở đầu hàng (bên trái).
- Với hai yêu cầu gấp `G1` rồi `G2` (`add_urgent("G1")`, tiếp theo `add_urgent("G2")`):
  - Sau `add_urgent("G1")`: `G1` nằm ở đầu hàng (`['G1', ...]`).
  - Sau `add_urgent("G2")`: `G2` được `appendleft` lên trước `G1` (`['G2', 'G1', ...]`).
  - Khi gọi `serve()` (`popleft()`), **`G2` được phục vụ trước**, sau đó mới đến `G1`.
- Hành vi này **đúng đặc tả** ("yêu cầu gấp lên đầu hàng (nhiều yêu cầu gấp thì cái đến sau đứng trước)").

## 4. Hàng rỗng

- Khi hàng chờ rỗng (`not self.waiting`), gọi `popleft()` sẽ ném `IndexError: pop from an empty deque`. Vì vậy cần kiểm tra `if not self.waiting: return None` ở đầu `serve()`.
- **Không nên** ghi `None` vào `self.recent`: danh sách `recent` dùng để trưởng ca kiểm tra 3 yêu cầu thực sự đã phục vụ gần nhất. Nếu ghi `None` vào sẽ làm sai lệch lịch sử và đẩy mất mã yêu cầu hợp lệ đã phục vụ trước đó.

## 5. recent với maxlen

- `self.recent = deque(maxlen=3)` dùng `appendleft(code)` luôn chèn mã mới nhất vào đầu bên trái và dồn các mã cũ sang bên phải. Khi đã đủ 3 mã mà gọi `appendleft` thêm mã mới, phần tử ở **bên phải (tức mã cũ nhất)** sẽ tự động bị đẩy bỏ.
- Nếu đổi sang dùng `self.recent.append(code)` (thêm mới vào bên phải, tự đẩy bỏ mã cũ nhất ở bên trái), thứ tự lưu trong `self.recent` sẽ là từ cũ nhất đến mới nhất. Khi đó, để `recent_list()` vẫn trả về **mới nhất trước**, cần đổi thành `return list(reversed(self.recent))`.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **1. Hàng rỗng:** `serve()`, `serve()`, `recent_list()` | `serve()` trả `[None, None]`; `recent_list()` trả `[]` | `[None, None]`, `[]` (đạt) |
| **2. Chỉ có yêu cầu gấp:** `add_urgent("G1")`, `add_urgent("G2")`, `add_urgent("G3")`, `serve()` 3 lần, `recent_list()` | Phục vụ `['G3', 'G2', 'G1']`; `recent_list()` là `['G1', 'G2', 'G3']` | `['G3', 'G2', 'G1']`, `['G1', 'G2', 'G3']` (đạt) |
| **3. Phục vụ 5 lượt rồi xem gần nhất:** `add("A".."E")`, `serve()` 5 lần, `recent_list()` | Phục vụ `['A', 'B', 'C', 'D', 'E']`; `recent_list()` là `['E', 'D', 'C']` | `['A', 'B', 'C', 'D', 'E']`, `['E', 'D', 'C']` (đạt) |
| **4. Xen kẽ thêm và phục vụ:** `add("YC01")`, `add("YC02")`, `add_urgent("GAP1")`, `serve()`, `add("YC03")`, `add_urgent("GAP2")`, `serve()` 4 lần, `recent_list()` | Phục vụ `['GAP1', 'GAP2', 'YC01', 'YC02', 'YC03']`; `recent_list()` là `['YC03', 'YC02', 'YC01']` | `['GAP1', 'GAP2', 'YC01', 'YC02', 'YC03']`, `['YC03', 'YC02', 'YC01']` (đạt) |

## 7. Độ phức tạp (Big-O) sau khi sửa

- `add(code)`: $O(1)$ — `deque.append()` thêm vào cuối bên phải.
- `add_urgent(code)`: $O(1)$ — `deque.appendleft()` thêm vào đầu bên trái.
- `serve()`: $O(1)$ — kiểm tra rỗng $O(1)$, `deque.popleft()` lấy ở đầu bên trái $O(1)$, `deque.appendleft()` cập nhật `recent` $O(1)$.
- `recent_list()`: $O(1)$ — chuyển `deque(maxlen=3)` (tối đa 3 phần tử cố định) sang `list`.
