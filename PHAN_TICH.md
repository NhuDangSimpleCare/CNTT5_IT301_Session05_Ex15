# Phản biện mã do AI viết: mảng động lưu đơn giao ghép

## 1. Các bộ dữ liệu thử

| Bộ | Dữ liệu | Phương thức | Kết quả đúng | Kết quả của mã AI | Đúng / Sai | Sau khi sửa |
|---|---|---|---|---|---|---|
| 1 | Mảng có `['GF00']`, thêm lô 10 đơn `['GF01'..'GF10']` | `extend` | `items() == ['GF00'..'GF10']`, `len == 11` | Lỗi `IndexError: list assignment index out of range` | Sai | Đúng (`len == 11`, `_capacity == 16`) |
| 2 | Mảng rỗng `[]`, thêm lô 3 đơn `['GF01', 'GF02', 'GF03']` | `extend` | `items() == ['GF01', 'GF02', 'GF03']` | Lỗi `IndexError: list assignment index out of range` | Sai | Đúng (`['GF01', 'GF02', 'GF03']`, `_capacity == 4`) |
| 3 | Mảng `['GF01', 'GF02']`, tìm `'GF99'` | `index_of('GF99')` | Ném ngoại lệ `ValueError` | Trả về `-1` | Sai | Đúng (ném `ValueError`) |
| 4 | Mảng `['GF01', 'GF02', 'GF02', 'GF03']`, xóa `'GF02'` | `remove_all('GF02')` | Trả `2`, còn `['GF01', 'GF03']` | Trả `1`, còn `['GF01', 'GF02', 'GF03']` (bỏ sót 1 đơn) | Sai | Đúng (`2`, còn `['GF01', 'GF03']`) |
| 5 | Mảng `['GF01', 'GF02', 'GF02', 'GF02']`, xóa `'GF02'` (trùng liền nhau ở cuối) | `remove_all('GF02')` | Trả `3`, còn `['GF01']` | Trả `2`, còn `['GF01', 'GF02']` (bỏ sót 1 đơn) | Sai | Đúng (`3`, còn `['GF01']`; `remove_all_fast` cũng trả `3`, đuôi toàn `None`) |
| 6 | Mảng 40.000 đơn (`'DEL'` xen kẽ `'GF{i}'`, 20.000 đơn `'DEL'`) | `remove_all('DEL')` / `remove_all_fast('DEL')` | Trả `20000`, còn `20000` đơn, chạy nhanh $O(n)$ | Trả `20000` nhưng dịch `400.000.000` lần, mất **20,20 giây** (lập luận $O(n)$ sai) | Sai (hiệu năng $O(n^2)$) | `remove_all` (sửa lỗi bỏ sót, vẫn dùng `pop`): đúng kết quả, vẫn $O(n^2)$; `remove_all_fast`: `20000` đơn, `20.000` phép dịch, **0,0024 giây** |

## 2. Các lỗi tìm được

| Lỗi | Bộ dữ liệu làm lộ lỗi | Dòng lệnh gây lỗi | Nguyên nhân |
|---|---|---|---|
| 1 | Bộ 1, Bộ 2 (thêm lô vượt quá `2 * _capacity`) | Dòng 44–45 trong `extend`: `if self._size + len(values) > self._capacity: self._resize(2 * self._capacity)` | Chỉ nhân đôi `_capacity` **một lần duy nhất**, không kiểm tra xem `2 * self._capacity` đã đủ lớn bằng `self._size + len(values)` chưa. Khi lô đơn lớn hơn `2 * _capacity - _size`, vòng `for` ghi vượt chỉ số mảng `_data` gây `IndexError`. |
| 2 | Bộ 3 (tìm mã không tồn tại `'GF99'`) | Dòng 55 trong `index_of`: `return -1` | Vi phạm đặc tả (phải ném `ValueError` giống `list.index`). Trong Python, `-1` là chỉ số hợp lệ trỏ tới **phần tử cuối**, nên nếu nơi gọi dùng thẳng chỉ số trả về sẽ đọc/xóa nhầm đơn cuối thay vì phát hiện không tìm thấy. |
| 3 | Bộ 4, Bộ 5 (mã trùng đứng liền nhau) | Dòng 65 trong `remove_all`: `j += 1` đặt ngoài nhánh `else` (luôn chạy cả sau khi `self.pop(j)`) | Khi `self.pop(j)` xóa phần tử tại `j`, phần tử ở `j + 1` dồn sang vị trí `j`. Việc vẫn tăng `j += 1` ngay sau đó làm vòng lặp nhảy cóc qua phần tử vừa dồn về, bỏ sót mọi phần tử trùng đứng liền kề. |

### Chạy tay lỗi 1

Bộ dữ liệu nhỏ nhất làm lộ lỗi: mảng rỗng, gọi `extend(['GF01', 'GF02', 'GF03'])` (cần 3 ô, trong khi `_capacity = 1` và `2 * _capacity = 2 < 3`).

| Bước | Hành động | `_size` | `_capacity` | `_data` |
|---|---|---|---|---|
| Khởi tạo | `OrderArray()` | 0 | 1 | `[None]` |
| Kiểm tra mở rộng | `0 + 3 > 1` → `_resize(2 * 1 = 2)` | 0 | 2 | `[None, None]` |
| Vòng `for`, `value = 'GF01'` | `_data[0] = 'GF01'`, `_size = 1` | 1 | 2 | `['GF01', None]` |
| Vòng `for`, `value = 'GF02'` | `_data[1] = 'GF02'`, `_size = 2` | 2 | 2 | `['GF01', 'GF02']` |
| Vòng `for`, `value = 'GF03'` | `_data[2] = 'GF03'` → **Lỗi `IndexError`** | 2 | 2 | `['GF01', 'GF02']` (chỉ có chỉ số 0, 1) |

### Chạy tay lỗi 2

Bộ dữ liệu nhỏ nhất làm lộ lỗi: mảng `['GF01']` (`_size = 1, _capacity = 1`), gọi `index_of('GF99')`.

| Bước | Chỉ số `j` | So sánh `_data[j] == 'GF99'` | `_size` | `_capacity` | `_data` | Kết quả |
|---|---|---|---|---|---|---|
| 1 | `j = 0` | `'GF01' == 'GF99'` → `False` | 1 | 1 | `['GF01']` | Tiếp tục |
| 2 | Hết vòng `for` | Thực thi `return -1` | 1 | 1 | `['GF01']` | Trả `-1` (**Sai đặc tả**, đúng phải là `raise ValueError`) |

### Chạy tay lỗi 3

Bộ dữ liệu nhỏ nhất làm lộ lỗi: mảng `['GF02', 'GF02']` (`_size = 2, _capacity = 2`), gọi `remove_all('GF02')`.

| Bước | Chỉ số `j` | `_data[j] == 'GF02'` | Hành động | `_size` | `_capacity` | `_data` | `removed` |
|---|---|---|---|---|---|---|---|
| Khởi tạo | `0` | - | Bắt đầu `while j < _size` (`0 < 2`) | 2 | 2 | `['GF02', 'GF02']` | 0 |
| 1 | `0` | `True` | `pop(0)` dồn `'GF02'` ở ô 1 về ô 0; `removed = 1`; sau đó **vẫn chạy `j += 1` → `j = 1`** | 1 | 2 | `['GF02', None]` | 1 |
| 2 | `1` | - | Kiểm tra `j < _size` (`1 < 1`) → `False`, thoát vòng lặp! | 1 | 2 | `['GF02', None]` | 1 |

Kết quả sai: trả `1` và còn sót `['GF02']` ở vị trí 0.

## 3. Độ phức tạp thật của `remove_all`

Số tham chiếu phải dịch khi xóa $m$ đơn trong $n$ đơn:

- Mỗi lần gọi `self.pop(j)` phải chạy vòng lặp `for` dịch toàn bộ các phần tử đứng sau `j` sang trái 1 vị trí, tốn `self._size - 1 - j` phép dịch.
- **Trường hợp xấu nhất** (xóa $m$ đơn nằm ở đầu mảng, ví dụ $m = n/2$ đơn đầu tiên): lần `pop(0)` thứ nhất dịch $n - 1$ phần tử, lần thứ hai dịch $n - 2$, ..., lần thứ $m$ dịch $n - m$. Tổng số phép dịch là:
  $$\sum_{i=1}^{m} (n - i) = m \cdot n - \frac{m(m + 1)}{2}$$
  Khi $m = n / 2$, tổng số phép dịch là $\frac{3}{8}n^2 - \frac{n}{4} = \Theta(n^2)$.
- **Trường hợp xen kẽ 50%** (Bộ 6: $n = 40.000$ đơn, $m = 20.000$ đơn `'DEL'` ở các chỉ số chẵn ban đầu): ở lần xóa thứ $k$ ($k = 0, 1, \dots, m - 1$), phần tử bị xóa nằm ở vị trí $j = k$ và kích thước hiện tại là $n - k$, nên số phép dịch là $(n - k) - 1 - k = n - 1 - 2k$. Tổng số phép dịch là:
  $$\sum_{k=0}^{m-1} (n - 1 - 2k) = \sum_{k=0}^{19999} (39999 - 2k) = m^2 = 20.000^2 = 400.000.000$$
- Do đó lời giải thích *"duyệt một lượt nên $O(n)$"* của AI là **sai**: `remove_all` có độ phức tạp thời gian là **$O(m \cdot n)$**, trong trường hợp xấu nhất ($m = \Theta(n)$) là **$O(n^2)$**.

Big-O: **$O(n^2)$** (chính xác hơn là $O(m \cdot n)$); thời gian đo với 40.000 đơn (20.000 đơn xóa xen kẽ): **20,20 giây** (`400.000.000` phép dịch, Python 3.14.6, Windows 11).

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần trong mã của AI | Quyết định (giữ / sửa / loại bỏ) | Lý do |
|---|---|---|
| Điều kiện mở rộng trong `extend` | **Giữ** (kết hợp tách biến `needed = self._size + len(values)`) | Điều kiện `self._size + len(values) > self._capacity` kiểm tra đúng thời điểm cần mở rộng mảng. |
| `self._resize(2 * self._capacity)` | **Sửa** | Nhân đôi một lần không đủ khi thêm lô lớn. Sửa thành vòng `while new_capacity < needed: new_capacity *= 2` rồi gọi `self._resize(new_capacity)` để luôn đủ chỗ và giữ chiến lược nhân đôi. |
| `return -1` trong `index_of` | **Loại bỏ / Sửa** | Trái đặc tả và dễ gây lỗi ngầm với chỉ số âm của Python. Thay bằng `raise ValueError(...)`. |
| `j += 1` sau khi `pop` trong `remove_all` | **Sửa** | Luôn tăng `j` sau `pop(j)` làm bỏ sót phần tử trùng đứng liền nhau. Chuyển `j += 1` vào nhánh `else` (chỉ tăng khi không xóa). |
| Lời giải thích "duyệt một lượt nên O(n)" | **Loại bỏ** | Sai về mặt thuật toán vì bỏ qua chi phí $O(n)$ bên trong mỗi lần gọi `self.pop(j)`; độ phức tạp thật là $O(m \cdot n) = O(n^2)$. |

## 5. Giải pháp thứ hai

**Ý tưởng (`remove_all_fast`):**
Dùng kỹ thuật **hai chỉ số đọc / ghi tại chỗ** (`read_idx` và `write_idx`), không gọi `pop`:
- Duyệt `read_idx` từ `0` đến `_size - 1`.
- Mỗi phần tử `_data[read_idx]` **khác** `value` được ghi dồn về `_data[write_idx]` (chỉ ghi nếu `write_idx != read_idx`), rồi tăng `write_idx += 1`.
- Sau vòng lặp, số đơn đã xóa là `_size - write_idx`. Gán toàn bộ các ô thừa từ `write_idx` đến `_size - 1` về `None` để giải phóng tham chiếu, rồi cập nhật `_size = write_idx`.

**Mã giả:**

```text
function remove_all_fast(value):
    write_idx <- 0
    for read_idx from 0 to _size - 1:
        if _data[read_idx] != value:
            if write_idx != read_idx:
                _data[write_idx] <- _data[read_idx]
                moves <- moves + 1
            write_idx <- write_idx + 1
    removed <- _size - write_idx
    for k from write_idx to _size - 1:
        _data[k] <- None
    _size <- write_idx
    return removed
```

**Bảng so sánh hai giải pháp:**

| Tiêu chí | `remove_all` (đã sửa, dùng `pop`) | `remove_all_fast` (hai con trỏ, không dùng `pop`) |
|---|---|---|
| Thời gian (Big-O) | $O(m \cdot n)$, xấu nhất $O(n^2)$ | $O(n)$ trong mọi trường hợp |
| Bộ nhớ phụ (Big-O) | $O(1)$ | $O(1)$ |
| Thời gian đo (40.000 đơn, 20.000 đơn xóa) | **20,20 giây** (`400.000.000` phép dịch) | **0,0024 giây** (`20.000` phép dịch — nhanh hơn ~8.400 lần); với 200.000 đơn chỉ mất **0,0113 giây** |
| Dễ đọc | Ngắn gọn, tái sử dụng `pop`, nhưng dễ mắc bẫy chỉ số `j` khi sửa mảng đang duyệt | Rõ ràng, chuẩn mẫu hai con trỏ đọc/ghi, dễ chứng minh tính đúng đắn |
| Phù hợp với 5 đơn / 200.000 đơn | Chấp nhận được với 5 đơn (vài micro-giây), **hoàn toàn không dùng được** với 200.000 đơn (ước tính > 8 phút!) | Phù hợp xuất sắc cho **cả** 5 đơn lẫn 200.000 đơn (chỉ ~11 ms) |

**Giải pháp chọn và lý do:**
Chọn **`remove_all_fast`** làm giải pháp chính trong hệ thống. Cả hai cách đều có độ phức tạp bộ nhớ phụ $O(1)$ và sửa mảng tại chỗ, nhưng `remove_all_fast` đạt thời gian tuyến tính $O(n)$, xử lý 200.000 đơn trong ~0,01 giây (so với hàng phút của `remove_all`), đồng thời code vẫn ngắn gọn, không phụ thuộc `pop` và dọn sạch tham chiếu thừa ở đuôi về `None`.
