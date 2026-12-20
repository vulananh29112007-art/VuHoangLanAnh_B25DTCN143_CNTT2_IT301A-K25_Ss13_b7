# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | groups sau chuyến |
|---|---|
| `("CX101", "Ba Đình")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng`: đều là `['CX101']` (cùng 1 list `L1`) |
| `("CX102", "Cầu Giấy")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng`: đều là `['CX101', 'CX102']` (`L1`) |
| `("CX103", "Ba Đình")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng`: đều là `['CX101', 'CX102', 'CX103']` (`L1`) |
| `("CX104", "Long Biên")` | 3 quận theo dõi: `['CX101', 'CX102', 'CX103']` (`L1`); `"Khác"`: `['CX104']` (list mới `L2`) |
| `("CX105", "Cầu Giấy")` | 3 quận theo dõi: `['CX101', 'CX102', 'CX103', 'CX105']` (`L1`); `"Khác"`: `['CX104']` (`L2`) |
| `("CX106", "Ba Đình")` | 3 quận theo dõi: `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']` (`L1`); `"Khác"`: `['CX104']` (`L2`) |
| `("CX107", "Gia Lâm")` | 3 quận theo dõi: `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']` (`L1`); `"Khác"`: `['CX107']` (list mới `L3`, ghi đè `L2`) |

- Số đối tượng `list` khác nhau trong `groups` sau khi chạy xong: **2** (3 quận theo dõi dùng chung 1 list, khóa `"Khác"` dùng 1 list riêng).
- Kiểm chứng bằng `len({id(v) for v in groups.values()})` sẽ trả về `2` (trong đó `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])`).

## 2. Vì sao các quận dùng chung list

- `dict.fromkeys(districts, [])` chỉ đánh giá biểu thức `[]` **một lần duy nhất**, rồi gán cùng tham chiếu của list đó cho mọi khóa trong `districts`. Do đó, `.append()` qua bất kỳ quận nào cũng làm thay đổi tất cả các quận còn lại.
- Cách sửa để mỗi quận có một list riêng: dùng dict comprehension `groups = {district: [] for district in districts}`.

## 3. Lỗi của khóa "Khác"

- Dòng gây lỗi: `groups["Khác"] = [code]`. Mỗi khi gặp chuyến ở quận ngoài danh sách, dòng này tạo một list mới chỉ có `[code]` và **ghi đè** mất list cũ của `"Khác"`.
- Cách sửa bằng `setdefault`: `groups.setdefault("Khác", []).append(code)`.
- Cách sửa bằng `if`:
  ```python
  if "Khác" not in groups:
      groups["Khác"] = []
  groups["Khác"].append(code)