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

- Số đối tượng `list` khác nhau trong `groups` sau khi chạy xong: **2** (3 quận theo dõi dùng chung 1 list `L1`, khóa `"Khác"` trỏ tới list `L3`).
- Kiểm chứng bằng `len({id(v) for v in groups.values()})` trả về `2`, trong đó `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])`.

## 2. Vì sao các quận dùng chung list

- `dict.fromkeys(districts, [])` chỉ tạo đối tượng `[]` **một lần duy nhất**, rồi gán cùng một tham chiếu của list đó cho tất cả các khóa trong `districts`. Vì vậy khi `.append(code)` qua một quận, mọi quận còn lại cũng thấy phần tử mới.
- Viết lại phần khởi tạo để mỗi quận có list riêng:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

- Dòng gây lỗi: `groups["Khác"] = [code]`. Mỗi khi gặp chuyến ở quận ngoài danh sách, dòng này tạo một list mới chỉ chứa `[code]` và ghi đè mất list cũ của `"Khác"`, nên cuối cùng chỉ còn chuyến cuối (`CX107`).
- Cách sửa bằng `setdefault`:

```python
groups.setdefault("Khác", []).append(code)
```

- Cách sửa bằng `if`:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

- Hai cách có **cùng độ phức tạp** trung bình O(1) cho mỗi lần xử lý một chuyến (đều băm khóa `"Khác"`, lấy/tạo list rồi `append` vào cuối).

## 4. max(groups, key=len) so sánh gì

- Khi truyền một `dict` vào `max()`, Python duyệt qua các **khóa** (tên quận), không phải giá trị (list chuyến). Do đó `max(groups, key=len)` gọi `len(tên_quận)` để so sánh **độ dài chuỗi tên quận**.
- Trong kịch bản, `"Hai Bà Trưng"` có độ dài 12 ký tự (lớn hơn `"Cầu Giấy"` 8, `"Ba Đình"` 7, `"Khác"` 4) nên bị chọn làm quận đông nhất dù thực tế không có chuyến nào.
- Viết lại `busiest` bằng một vòng lặp, đúng quy tắc bằng nhau thì lấy quận đứng trước:

```python
def busiest(groups):
    if not groups:
        return None
    best_district = None
    max_count = -1
    for district, codes in groups.items():
        if len(codes) > max_count:
            max_count = len(codes)
            best_district = district
    return best_district
```

## 5. Quy tắc khi bằng nhau

- Nếu đổi điều kiện trong `busiest` từ `>` sang `>=`, khi hai quận có cùng số chuyến nhiều nhất, biến `best_district` sẽ bị cập nhật đè nên hàm trả về **quận đứng sau** (cuối cùng trong các quận đồng hạng).
- Đặc tả cần quy tắc rõ ràng cho trường hợp bằng nhau để kết quả nhất quán, kiểm thử tự động có một đáp án duy nhất và tránh mỗi người cài đặt trả về một quận khác nhau.

## 6. Độ phức tạp

- Với `n` chuyến và `k` quận theo dõi:
  - Khởi tạo `groups = {district: [] for district in districts}` tốn O(k).
  - Vòng lặp duyệt `n` chuyến: mỗi lần kiểm tra `district in groups` và `append` / `setdefault` tốn trung bình O(1), nên cả vòng lặp tốn trung bình O(n).
  - Tổng độ phức tạp của `group_by_district` sau khi sửa là trung bình **O(n + k)**.
- Kiểm tra `district in groups` tốn trung bình **O(1)** vì `groups` là `dict` (bảng băm). Không kiểm tra `district in districts` vì `districts` là `list`, mỗi lần tìm phải duyệt tuần tự tốn O(k), khiến cả vòng lặp tăng lên O(n · k).

## 7. Thứ tự khóa

- Thứ tự khóa trong `dict` trả về sau khi sửa: các quận trong `districts` theo đúng thứ tự ban đầu, sau đó là `"Khác"` (chỉ có mặt khi tồn tại ít nhất một chuyến ngoài danh sách).
- `"Khác"` luôn đứng cuối mà không cần sắp xếp vì từ Python 3.7+, `dict` giữ nguyên thứ tự chèn khóa: toàn bộ các quận trong `districts` được chèn trước ở bước khởi tạo, còn khóa `"Khác"` chỉ được chèn sau đó trong vòng lặp duyệt `trips`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `trips=[]`, `districts=["Ba Đình", "Cầu Giấy"]` | `groups={"Ba Đình": [], "Cầu Giấy": []}`, `busiest="Ba Đình"` | Đạt |
| Mọi chuyến đều ở quận ngoài danh sách: `trips=[("CX1", "Gia Lâm"), ("CX2", "Long Biên")]`, `districts=["Ba Đình"]` | `groups={"Ba Đình": [], "Khác": ["CX1", "CX2"]}`, `busiest="Khác"` | Đạt |
| Danh sách quận rỗng: `trips=[("CX1", "Ba Đình")]`, `districts=[]` (nếu `trips=[]` luôn thì `groups={}`, `busiest=None`) | `groups={"Khác": ["CX1"]}`, `busiest="Khác"` | Đạt |
| Hai quận bằng số chuyến: `trips=[("CX1", "Ba Đình"), ("CX2", "Cầu Giấy")]`, `districts=["Ba Đình", "Cầu Giấy"]` | `groups={"Ba Đình": ["CX1"], "Cầu Giấy": ["CX2"]}`, `busiest="Ba Đình"` | Đạt |
| Quận có tên dài nhất nhưng ít chuyến nhất: `trips=[("CX1", "Ba Đình"), ("CX2", "Ba Đình")]`, `districts=["Ba Đình", "Hai Bà Trưng"]` | `groups={"Ba Đình": ["CX1", "CX2"], "Hai Bà Trưng": []}`, `busiest="Ba Đình"` | Đạt |