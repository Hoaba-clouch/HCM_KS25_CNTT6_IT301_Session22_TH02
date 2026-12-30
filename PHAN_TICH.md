# Phân tích và thiết kế: số vé theo khoảng ngày Galaxy Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số vé từng ngày | Không có | Từng dòng `Ngày <d>: <số> vé` (`d` từ 1), cuối cùng `Có <n> ngày` | Không có |
| 2. Tổng vé trong khoảng ngày | `Từ ngày`, `Đến ngày` (`str` -> `int` từ `1..n`) | `Ngày <a> đến <b>: <tổng> vé` | Ngày `<= 0`, `> n` hoặc không phải số -> `Lỗi: Ngày phải là số nguyên từ 1 đến <n>`. `a > b` -> `Lỗi: Khoảng ngày không hợp lệ: <a> - <b>` |
| 3. Trung bình trong khoảng ngày | `Từ ngày`, `Đến ngày` (`str` -> `int` từ `1..n`) | `Trung bình ngày <a> đến <b>: <x> vé/ngày` (1 chữ số thập phân) | Tương tự chức năng 2 |
| 4. Thêm ngày mới | Số vé ngày mới (`str` -> `int` từ `0..100000`) | `Đã thêm ngày <d>: <số> vé` (cập nhật `sales` và `prefix` ngay) | Âm, `> 100000`, chữ, rỗng -> `Lỗi: Số vé phải là số nguyên từ 0 đến 100000` (không thêm gì) |
| 5. Thoát | Chọn `"5"` | `Tổng <t> vé trong <n> ngày. Tạm biệt!` và thoát | Chọn ngoài `1..5` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

- Khởi tạo `sales = make_sales()` và dựng `prefix = build_prefix(sales)` **một lần duy nhất** khi bắt đầu.
- Lặp vô hạn `while True`: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
- Rẽ nhánh theo `choice`:
  - `"1"`: duyệt `sales` in từng ngày và tổng số ngày.
  - `"2"`: bọc `try...except ValueError`, gọi `ask_range(len(sales))` -> `tickets_between(prefix, first, last)`, in tổng vé.
  - `"3"`: bọc `try...except ValueError`, gọi `ask_range(len(sales))` -> `average_between(prefix, first, last)`, in trung bình `:.1f`.
  - `"4"`: bọc `try...except ValueError`, gọi `add_day(sales, prefix, ...)`, in ngày vừa thêm.
  - `"5"`: in tổng vé `prefix[-1]` trong `len(sales)` ngày và `break`.
  - Khác: in thông báo lựa chọn không hợp lệ.
- Khi gặp `ValueError as e`, chương trình in `Lỗi: {e}` và tiếp tục vòng lặp, không bị dừng đột ngột.

## 3. Mảng cộng dồn của 14 ngày mẫu; công thức và chạy tay

Dữ liệu mẫu 14 ngày: `[120, 95, 80, 150, 210, 340, 310, 130, 90, 85, 160, 230, 360, 330]`.

| Ngày (`i`) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `sales` | — | 120 | 95 | 80 | 150 | 210 | 340 | 310 | 130 | 90 | 85 | 160 | 230 | 360 | 330 |
| `prefix` | 0 | 120 | 215 | 295 | 445 | 655 | 995 | 1305 | 1435 | 1525 | 1610 | 1770 | 2000 | 2360 | 2690 |

- **Công thức tổng vé từ ngày `a` đến ngày `b` (gồm cả hai đầu):**
  $$\text{tickets\_between}(a, b) = \text{prefix}[b] - \text{prefix}[a - 1]$$
- **Vì sao trừ `prefix[a - 1]` chứ không phải `prefix[a]`:** `prefix[b]` là tổng từ ngày `1` đến ngày `b`, còn `prefix[a]` đã bao gồm cả ngày `a`. Nếu trừ `prefix[a]` thì vé của ngày `a` bị trừ mất khỏi kết quả; trừ `prefix[a - 1]` chỉ bỏ phần từ ngày `1` đến ngày `a - 1`, giữ lại trọn vẹn từ ngày `a` đến ngày `b`.
- **Chạy tay:**
  - Ngày `5` đến `7`: `prefix[7] - prefix[4] = 1305 - 445 = 860` vé (đúng bằng `210 + 340 + 310`).
  - Ngày `7` đến `7`: `prefix[7] - prefix[6] = 1305 - 995 = 310` vé (đúng bằng số vé ngày 7).

## 4. Thêm ngày mới; sửa ngày cũ

- **Thêm ngày mới (`add_day`):** Vì phần tổng của các ngày `1..n` không đổi, tổng mới của `n + 1` ngày chỉ bằng `prefix[-1] + tickets`, nên chỉ cần **một lần** `prefix.append(prefix[-1] + tickets)` ($O(1)$) mà không phải dựng lại cả mảng.
- **Nếu sửa số vé của một ngày cũ `k`:** Mọi ô `prefix[i]` với $i \ge k$ đều bị lệch theo hiệu mới - cũ, nên phải cập nhật lại các ô từ `k` đến cuối (tốn $O(n)$) hoặc dựng lại `prefix` (nếu sửa nhiều ngày liên tiếp nên dùng cấu trúc như Fenwick Tree / Segment Tree nếu cần cập nhật nhanh $O(\log n)$).

## 5. Số phép cộng và Big-O

Với $n = 300.000$ ngày và $q = 200.000$ câu hỏi:
- **Bản cũ (cộng từng ngày cho mỗi câu hỏi):** trường hợp xấu nhất mỗi câu hỏi cộng khoảng $300.000$ ngày, tốn tối đa $200.000 \times 299.999 \approx 6 \times 10^{10}$ phép cộng.
- **Bản mới (mảng cộng dồn):** dựng `prefix` một lần tốn $300.000$ phép cộng, mỗi câu hỏi tốn đúng **1 phép trừ**, tổng cộng $300.000 + 200.000 = 500.000$ phép tính (nhanh hơn khoảng 120.000 lần).
- **Big-O:**
  - Dựng mảng `build_prefix`: thời gian $O(n)$, bộ nhớ phụ $O(n)$.
  - Mỗi câu hỏi `tickets_between` / `average_between`: thời gian $O(1)$, bộ nhớ phụ $O(1)$.
  - Thêm ngày mới `add_day`: thời gian $O(1)$ khấu hao, bộ nhớ phụ $O(1)$.
