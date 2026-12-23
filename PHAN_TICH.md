# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| Trước vòng 1 | `[("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]` | `[("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512") <= ("07:05", "V108")` (False vì `"V512" > "V108"`) | `["V108"]` |
| Vòng 2 | `[("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512") <= ("07:40", "V220")` (True) | `["V108", "V512"]` |
| Vòng 3 | `[("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:20", "V430") <= ("07:40", "V220")` (True) | `["V108", "V512", "V430"]` |
| Vòng 4 | `[("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("08:00", "V601") <= ("07:40", "V220")` (False) | `["V108", "V512", "V430", "V220"]` |
| Vòng 5 | `[("08:00", "V601")]` | `[("09:10", "V305")]` | `("08:00", "V601") <= ("09:10", "V305")` (True) | `["V108", "V512", "V430", "V220", "V601"]` |
| Thoát while | `[]` | `[("09:10", "V305")]` | Không so sánh (`app` rỗng) | `["V108", "V512", "V430", "V220", "V601"]` |
| `for` cuối 1 (`app`) | `[]` | `[("09:10", "V305")]` | Duyệt `app` (rỗng, 0 vòng) | `["V108", "V512", "V430", "V220", "V601"]` |
| `for` cuối 2 (`app`) | `[]` | `[("09:10", "V305")]` | Duyệt `app` (rỗng, 0 vòng) | `["V108", "V512", "V430", "V220", "V601"]` |

## 2. Lỗi cùng giờ đặt

- **Nguyên nhân:** Biểu thức `if app[0] <= counter[0]:` so sánh cả hai tuple `(giờ đặt, mã vé)`. Python so sánh phần tử đầu tiên (giờ đặt) trước; khi giờ đặt bằng nhau (`"07:05" == "07:05"`), Python tiếp tục so sánh phần tử thứ hai là mã vé. Vì `"V512" > "V108"` theo thứ tự từ điển, điều kiện trả về `False`, dẫn đến `V108` (quầy) được lấy trước `V512` (ứng dụng).
- **Cách sửa:** Chỉ so sánh phần tử giờ đặt ở chỉ số `0`: `if app[i][0] <= counter[j][0]:`.

## 3. Lỗi bỏ sót khách

- **Dòng gây lỗi:** Vòng lặp `for` thứ hai ở cuối hàm bị lặp lại `for time, code in app:` thay vì `for time, code in counter:`.
- **Hệ quả:** Khi `app` hết trước, phần tử còn lại trong `counter` là `("09:10", "V305")` không bao giờ được nối vào `result`.
- **Lý do không lộ ra khi quầy hết vé trước ứng dụng:** Nếu `counter` rỗng trước và `app` còn dư, vòng `for` đầu tiên đã thêm hết phần còn lại của `app` vào `result`, còn `counter` không có phần tử nào để bị bỏ sót (thậm chí còn bị duyệt `app` lần hai nếu `app` không bị `pop(0)`).

## 4. Lỗi sửa list vào và cách dùng chỉ số

- **Nguyên nhân `len(app) == 0` và `len(counter) == 1`:** Hàm cũ dùng `app.pop(0)` và `counter.pop(0)`, rút trực tiếp phần tử khỏi hai list truyền vào. Khi kết thúc vòng `while`, cả 3 vé của `app` đã bị xóa (`len(app) == 0`), 2 vé đầu của `counter` (`V108`, `V220`) đã bị xóa, chỉ còn lại vé cuối `("09:10", "V305")` (`len(counter) == 1`).
- **Viết lại bằng hai chỉ số `i`, `j`:**
  ```python
  i = 0
  j = 0
  while i < len(app) and j < len(counter):
      if app[i][0] <= counter[j][0]:
          result.append(app[i][1])
          i += 1
      else:
          result.append(counter[j][1])
          j += 1
  while i < len(app):
      result.append(app[i][1])
      i += 1
  while j < len(counter):
      result.append(counter[j][1])
      j += 1