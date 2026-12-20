# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | `groups` sau chuyến |
|---|---|
| Khởi tạo | `Ba Đình: []`, `Cầu Giấy: []`, `Hai Bà Trưng: []` (cả 3 trỏ chung 1 đối tượng `list` gọi là `L1`) |
| `("CX101", "Ba Đình")` | `Ba Đình: ['CX101']`, `Cầu Giấy: ['CX101']`, `Hai Bà Trưng: ['CX101']` |
| `("CX102", "Cầu Giấy")` | `Ba Đình: ['CX101', 'CX102']`, `Cầu Giấy: ['CX101', 'CX102']`, `Hai Bà Trưng: ['CX101', 'CX102']` |
| `("CX103", "Ba Đình")` | `Ba Đình: ['CX101', 'CX102', 'CX103']`, `Cầu Giấy: ['CX101', 'CX102', 'CX103']`, `Hai Bà Trưng: ['CX101', 'CX102', 'CX103']` |
| `("CX104", "Long Biên")` | 3 quận trên vẫn chung `L1` (`['CX101', 'CX102', 'CX103']`); thêm `Khác: ['CX104']` (`L2`) |
| `("CX105", "Cầu Giấy")` | 3 quận trên chung `L1` (`['CX101', 'CX102', 'CX103', 'CX105']`); `Khác: ['CX104']` (`L2`) |
| `("CX106", "Ba Đình")` | 3 quận trên chung `L1` (`['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`); `Khác: ['CX104']` (`L2`) |
| `("CX107", "Gia Lâm")` | 3 quận trên chung `L1` (`['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`); `Khác: ['CX107']` (`L3` ghi đè `L2`) |

Trong `groups` thực tế chỉ có **2 đối tượng `list` khác nhau**: một list dùng chung cho cả 3 quận theo dõi (`Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` có cùng `id(...)`) và một list cho khóa `"Khác"`.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` chỉ đánh giá biểu thức `[]` **một lần duy nhất** rồi gán cùng tham chiếu (địa chỉ bộ nhớ) của đối tượng `list` đó cho mọi khóa trong `districts`. Vì vậy, khi gọi `.append(code)` trên `groups[district]`, mọi khóa khác trỏ vào cùng `list` đều thấy phần tử mới.

Cách khởi tạo lại để mỗi quận có một list riêng:
```python
groups = {district: [] for district in districts}