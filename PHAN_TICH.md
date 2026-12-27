# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ cập bến | Không có (chọn `1`) | Danh sách từng tàu dạng `<mã> \| <số container> container` | Chưa có tàu nào: `Lỗi: Chưa có tàu nào` |
| 2. Thêm tàu | Mã tàu (`str`, dạng `GMD` + 2 chữ số), số container (`str` số nguyên 1–5000) | `Đã thêm <mã>` (thêm vào cuối danh sách) | Sai mã: `Lỗi: Mã tàu phải có dạng GMD và 2 chữ số`<br>Trùng mã: `Lỗi: Mã tàu đã có: <mã>`<br>Sai số container: `Lỗi: Số container phải là số nguyên từ 1 đến 5000` |
| 3. Chọn giải pháp | `1` hoặc `2` (`str`) | `Đang dùng giải pháp <1 hoặc 2>` | Khác 1, 2: `Lỗi: Giải pháp phải là 1 hoặc 2` |
| 4. Tìm tốc độ nhỏ nhất | Số giờ cho phép (`str` số nguyên 1–10000) | Số giờ từng tàu `<mã> \| <cont> container \| <h> giờ`;<br>`Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ`;<br>`Giải pháp <g>: <k> lần kiểm tra` | Sai số giờ: `Lỗi: Số giờ phải là số nguyên từ 1 đến 10000`<br>Không kịp (T < số tàu): `Lỗi: Không thể xong <n> tàu trong <T> giờ`<br>Danh sách rỗng: `Lỗi: Chưa có tàu nào` |
| 5. Đo so sánh hai giải pháp | Không có (chọn `5`) | Bảng so sánh cho `n = 100, 200, 400` với `T = 3n` (ms và số lần kiểm tra) | — |
| 6. Thoát | Không có (chọn `6`) | `Tạm biệt!` và kết thúc chương trình | — |
| Nhập menu chính sai | Chuỗi bất kỳ khác `1`–`6` | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `ships = make_ships()`, đặt giải pháp mặc định `algo_num = "2"`, `finder = choose("2")`.
2. Lặp vô hạn:
   - In menu chính (`show_menu()`).
   - Đọc lựa chọn `choice` từ người dùng (loại bỏ khoảng trắng hai đầu).
   - Nếu `choice == "1"`: in danh sách tàu (hoặc báo lỗi nếu rỗng).
   - Nếu `choice == "2"`: đọc mã tàu, số container; gọi `add_ship(...)` trong khối `try...except ValueError`.
   - Nếu `choice == "3"`: in menu phụ, đọc `which`; gọi `choose(which)` trong khối `try...except ValueError`, cập nhật `finder` và `algo_num`.
   - Nếu `choice == "4"`: đọc số giờ; gọi `check_hours(...)` và `finder(ships, hours)` trong khối `try...except ValueError`; in chi tiết giờ từng tàu, tổng giờ và số lần kiểm tra.
   - Nếu `choice == "5"`: gọi `benchmark()` và in bảng kết quả.
   - Nếu `choice == "6"`: in `Tạm biệt!` và `break`.
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả

### Bảng `hours_needed` trên dữ liệu mẫu `[340, 125, 610, 90, 455]`

| Tốc độ `s` (cont/giờ) | 1 | 50 | 80 | 89 | 90 | 100 | 300 | 610 |
|---|---|---|---|---|---|---|---|---|
| `hours_needed(ships, s)` | 1620 | 35 | 23 | 21 | 20 | 19 | 9 | 5 |

- **Tính đơn điệu:** Khi tốc độ `s` tăng lên thì `ceil(c / s)` của mỗi tàu không tăng, do đó tổng số giờ `hours_needed(ships, s)` **giảm dần (không tăng)**.
- **Đoạn tìm kiếm `[1, max(container)]`:**
  - Tốc độ nhỏ nhất có nghĩa là `1` container/giờ.
  - Khi `s = max(container)`, mọi tàu đều có `c <= s` nên cần đúng `1` giờ/tàu, tổng số giờ bằng số tàu (`n`) — đây là số giờ tối thiểu có thể đạt được. Tăng `s` lớn hơn nữa không làm giảm thêm số giờ.

### Giải pháp 1: Thử lần lượt (`min_speed_v1`)
- **Ý tưởng:** Bắt đầu từ `speed = 1`, tăng dần từng đơn vị cho đến khi `hours_needed(ships, speed) <= hours`.
- **Mã giả:**
```text
kiem_tra_kha_thi(ships, hours)
speed = 1
checks = 0
lặp:
    checks += 1
    nếu hours_needed(ships, speed) <= hours:
        trả về (speed, checks)
    speed += 1
```

### Giải pháp 2: Tìm nhị phân trên tốc độ (`min_speed_v2`)
- **Ý tưởng:** Nhờ tính đơn điệu của `hours_needed`, dùng tìm kiếm nhị phân trên đoạn `[1, max_count]` để tìm tốc độ nhỏ nhất thỏa mãn `hours_needed(ships, s) <= hours`.
- **Mã giả:**
```text
kiem_tra_kha_thi(ships, hours)
lo = 1
hi = max(count trong ships)
best = hi
checks = 0
trong khi lo <= hi:
    mid = (lo + hi) // 2
    checks += 1
    nếu hours_needed(ships, mid) <= hours:
        best = mid
        hi = mid - 1
    ngược lại:
        lo = mid + 1
trả về (best, checks)
```

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ

- **Bất biến vòng lặp:** Trước và sau mỗi lần lặp, `best` luôn là tốc độ **kịp** (`hours_needed(ships, best) <= hours`) nhỏ nhất đã biết, và nếu tồn tại tốc độ nhỏ hơn `best` mà vẫn kịp thì nó nằm trong đoạn `[lo, hi]`.
- **Chạy tay** với `ships = [340, 125, 610, 90, 455]`, `hours = 20`:
  - Khởi tạo: `lo = 1`, `hi = 610`, `best = 610`.
  - Lần 1: `mid = 305`, `hours_needed = 7 <= 20` -> `best = 305`, `hi = 304`.
  - Lần 2: `mid = 152`, `hours_needed = 12 <= 20` -> `best = 152`, `hi = 151`.
  - Lần 3: `mid = 76`, `hours_needed = 24 > 20` -> `lo = 77`.
  - Lần 4: `mid = 114`, `hours_needed = 16 <= 20` -> `best = 114`, `hi = 113`.
  - Lần 5: `mid = 95`, `hours_needed = 19 <= 20` -> `best = 95`, `hi = 94`.
  - Lần 6: `mid = 85`, `hours_needed = 22 > 20` -> `lo = 86`.
  - Lần 7: `mid = 90`, `hours_needed = 20 <= 20` -> `best = 90`, `hi = 89`.
  - Lần 8: `mid = 87`, `hours_needed = 21 > 20` -> `lo = 88`.
  - Lần 9: `mid = 88`, `hours_needed = 21 > 20` -> `lo = 89`.
  - Lần 10: `mid = 89`, `hours_needed = 21 > 20` -> `lo = 90`.
  - Kết thúc vì `lo (90) > hi (89)`. Trả về `(best=90, checks=10)`.

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 (Thử lần lượt) | Giải pháp 2 (Tìm nhị phân) |
|---|---|---|
| Tốc độ (Big-O) | Chậm: `O(M * n)` với `M = max(container)` | Rất nhanh: `O(n * log M)` |
| Bộ nhớ phụ | `O(1)` | `O(1)` |
| Độ dễ đọc | Rất dễ hiểu, trực quan | Dễ hiểu nếu nắm tìm kiếm nhị phân |
| Dễ bảo trì | Dễ sửa, ít bẫy biên | Cần giữ đúng bất biến `lo`, `hi`, `best` |
| Phù hợp bối cảnh | Chỉ hợp khi dữ liệu nhỏ | Rất phù hợp cảng lớn, số lượng tàu/container cao |

**Số đo thực tế (chức năng 5, hạt giống 20):**

| n | giải pháp 1 (ms) | giải pháp 2 (ms) | kiểm tra 1 | kiểm tra 2 |
|---|---|---|---|---|
| 100 | 13.9 | 0.2 | 894 | 13 |
| 200 | 29.0 | 0.4 | 934 | 12 |
| 400 | 52.8 | 0.7 | 962 | 12 |

Phiên bản Python, máy đo: Python 3.10.16, Linux-4.19.0-gvisor-x86_64-with-glibc2.36.

## 6. Lựa chọn

Chọn **Giải pháp 2 (Tìm nhị phân trên tốc độ)** làm giải pháp mặc định vì cả hai đều cho cùng kết quả chính xác và tốn bộ nhớ `O(1)`, nhưng giải pháp 2 chỉ cần tối đa `ceil(log2(5000)) = 13` lần gọi `hours_needed`, nhanh hơn hàng chục đến hàng trăm lần so với giải pháp 1 khi quy mô dữ liệu lớn (đạt yêu cầu 100.000 tàu trong dưới 3 giây).
