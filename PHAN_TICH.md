# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

Ký hiệu: `n` là số giờ có dữ liệu (mẫu: 24), `k` là số giờ của khung. Khung bắt đầu ở giờ `s` gồm các giờ `s` đến `s + k - 1`.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem từng giờ | Không có | `<giờ>h: <số> chuyến`, cuối cùng `Có <n> giờ` | Không có |
| 2. Đông nhất | `k` (chuỗi, đổi sang số nguyên) | `Đông nhất: <khung>, <tổng> chuyến` | `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 3. Vắng nhất | `k` | `Vắng nhất: <khung>, <tổng> chuyến` | Như trên |
| 4. Trung bình trượt | `k` | `Trung bình trượt <k> giờ (<m> khung): ...` | Như trên |
| 5. Thoát | Không có | `Tạm biệt!` | Không có |
| Menu | Lựa chọn (chuỗi) | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Các bẫy dữ liệu:

| Bẫy | Input ví dụ | Output |
|---|---|---|
| 1. Bằng nhau | `k = 1`, giờ 8 và 18 cùng 510 | `Đông nhất: 8h-8h, 510 chuyến` |
| 2. Khung một giờ / cả ngày | `k = 1` / `k = 24` | 24 khung / một khung `0h-23h` |
| 3. `k` không hợp lệ | `0`, `25`, `abc` | Chương trình báo lỗi; `window_sums`, `moving_average` trả `[]`; `busiest`, `quietest` trả `None` |
| 4. Dữ liệu gốc | Mọi chức năng | List `trips` không đổi (chỉ đọc) |
| 5. Dữ liệu lớn | `n = 300.000`, `k = 100.000` | Xong trong 2 giây nhờ cửa sổ trượt |

## 2. Luồng chương trình

```
trips = make_trips()
lặp:
    in menu, đọc lựa chọn
    "1": in từng giờ, in "Có n giờ"
    "2", "3", "4": đọc k, kiểm tra bằng check_window
         "2": busiest(trips, k)        in khung đông nhất
         "3": quietest(trips, k)       in khung vắng nhất
         "4": moving_average(trips, k) in các giá trị
    "5": in "Tạm biệt!", thoát
    khác: báo lựa chọn không hợp lệ
    gặp ValueError: in "Lỗi: ..." rồi quay lại menu
```

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

- **B1:** Lấy `n = len(trips)`. Nếu `k < 1` hoặc `k > n` thì trả `[]`.
- **B2:** Tính `tong` của `k` giờ đầu tiên, đặt `sums = [tong]`.
- **B3:** Cho `i = k`.
- **B4:** Nếu `i >= n` thì sang B7.
- **B5:** `tong = tong + trips[i] - trips[i - k]`, thêm `tong` vào `sums`.
- **B6:** Tăng `i` thêm 1, quay lại B4.
- **B7:** Trả `sums`.

```mermaid
flowchart TD
    A([Bắt đầu: trips, k]) --> B{k < 1 hoặc k > n?}
    B -- Đúng --> C([Trả list rỗng])
    B -- Sai --> D[tong = tổng k giờ đầu<br>sums = chứa tong<br>i = k]
    D --> E{i < n?}
    E -- Đúng --> F[tong = tong + trips i - trips i-k<br>thêm tong vào sums]
    F --> G[i = i + 1]
    G --> E
    E -- Sai --> H([Trả sums])
```

Chạy tay với `k = 3`:

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| 0h-2h | 0h, 1h, 2h (40 + 25 + 15) | Không có | 80 |
| 1h-3h | 3h (+10) | 0h (-40) | 80 + 10 - 40 = 50 |
| 2h-4h | 4h (+20) | 1h (-25) | 50 + 20 - 25 = 45 |
| 3h-5h | 5h (+60) | 2h (-15) | 45 + 60 - 15 = 90 |
| 4h-6h | 6h (+180) | 3h (-10) | 90 + 180 - 10 = 260 |

## 4. Số khung; dấu so sánh trong busiest

**Số khung:** giờ bắt đầu `s` phải thỏa `s + k - 1 <= n - 1`, tức `0 <= s <= n - k`. Vậy có **`n - k + 1`** khung. Ví dụ `n = 24`: `k = 3` có 22 khung, `k = 24` có 1 khung.

Nếu `k > n` thì `n - k < 0`, không có giờ bắt đầu nào đủ `k` giờ liên tiếp, nên không có khung nào.

**Dấu so sánh:** dùng `>`. Các khung được duyệt từ sớm đến muộn, chỉ đổi kết quả khi gặp tổng **lớn hơn hẳn**.

Với `k = 1`: đến giờ 8, kết quả là (8, 510). Đến giờ 18, `510 > 510` sai nên vẫn giữ giờ 8. Nếu dùng `>=` thì `510 >= 510` đúng, kết quả bị đổi thành giờ 18 (đúng lỗi của bản cũ). `quietest` dùng `<` vì cùng lý do.

## 5. Số phép cộng và Big-O

Với `n = 300.000`, `k = 100.000`, số khung là `n - k + 1 = 200.001`.

| Cách làm | Số phép tính | Big-O |
|---|---|---|
| Bản cũ: cộng lại từng khung | 200.001 × 100.000 = **20.000.100.000** phép cộng | O((n - k + 1) × k), xấu nhất O(n²) khi `k` khoảng `n / 2` |
| Cửa sổ trượt | 100.000 (khung đầu) + 200.000 = **300.000** phép cộng, thêm 200.000 phép trừ | O(n) |

`busiest` và `quietest` duyệt thêm một lần qua các tổng nên vẫn là O(n). Bộ nhớ cho list tổng là O(n - k + 1).
