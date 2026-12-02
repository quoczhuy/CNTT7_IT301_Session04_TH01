# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Lựa chọn `"1"` (`str`) | Từng hóa đơn `<stt>. <tiền>`, sau cùng in `Điểm: <p> - Hạng: <hạng>` | - **Bẫy 1 (lịch sử rỗng)**: in `Chưa có hóa đơn nào.`<br>- **Bẫy 2 (hóa đơn < 10.000đ)**: tính `0` điểm; đúng `10.000đ` được `1` điểm |
| 2. Thêm hóa đơn | - Lựa chọn `"2"` (`str`)<br>- Số tiền `amount_text` (`str`, số nguyên từ `1.000` đến `5.000.000`) | Thêm vào cuối `bills` và in:<br>`Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | **Bẫy 3 (số tiền sai)**: in `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` (giữ nguyên `bills`) |
| 3. Đếm hóa đơn lớn | - Lựa chọn `"3"` (`str`)<br>- Ngưỡng `threshold_text` (`str`, số nguyên dương) | In `Có <k> hóa đơn từ <ngưỡng> trở lên.` (bằng ngưỡng cũng tính) | - **Bẫy 1 (lịch sử rỗng)**: đếm ra `0`<br>- **Bẫy 3 (ngưỡng sai)**: in `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4. Hóa đơn lớn nhất | Lựa chọn `"4"` (`str`) | In `Hóa đơn lớn nhất: <tiền>` | **Bẫy 1 (lịch sử rỗng)**: `largest([])` trả `None`, màn hình in `Chưa có hóa đơn nào.` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | In `Cảm ơn quý khách. Hẹn gặp lại!` và kết thúc | **Bẫy 4 (menu sai)**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
1. Khởi tạo bills <- make_bills()
2. LẶP VÔ HẠN:
   a. In menu chính (show_menu)
   b. Đọc choice <- input("Chọn chức năng (1-5): ").strip()
   c. NẾU choice == "1": gọi show_history(bills)
      NGƯỢC LẠI NẾU choice == "2": đọc số tiền -> gọi add_bill(bills, amount_text); nếu ValueError in "Lỗi: ...", ngược lại in điểm mới
      NGƯỢC LẠI NẾU choice == "3": gọi count_menu(bills)
      NGƯỢC LẠI NẾU choice == "4": gọi max_bill <- largest(bills); nếu None in "Chưa có hóa đơn nào.", ngược lại in "Hóa đơn lớn nhất: <tiền>"
      NGƯỢC LẠI NẾU choice == "5": in "Cảm ơn quý khách. Hẹn gặp lại!" và THOÁT
      NGƯỢC LẠI: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | `bills` rỗng (`not bills`) → trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi cắt bỏ phần tử đầu (`len` giảm đi `1`), với list hữu hạn chắc chắn chạm list rỗng `[]` |
| `count_big(bills, threshold)` | `bills` rỗng (`not bills`) → trả về `0` | `(1 nếu bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi `len(bills)` giảm đi `1`, luôn tiến về list rỗng `[]` |
| `largest(bills)` | - `bills` rỗng → trả về `None`<br>- `len(bills) == 1` → trả về `bills[0]` | `rest = largest(bills[1:])`; trả về `bills[0]` nếu `bills[0] >= rest` ngược lại `rest` | Mỗi lần gọi `len(bills)` giảm đi `1`, luôn tiến về trường hợp 1 phần tử |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
  = (45000 // 10000) + total_points([120000, 59000])
  = 4 + (120000 // 10000) + total_points([59000])
  = 4 + 12 + (59000 // 10000) + total_points([])
  = 4 + 12 + 5 + 0
  = 21
```

## 4. Hội viên có 5.000 hóa đơn

Nếu một hội viên có **5.000 hóa đơn**, cả ba hàm đệ quy (`total_points`, `count_big`, `largest`) đều sẽ **sập với lỗi `RecursionError: maximum recursion depth exceeded`**.
- **Nguyên nhân:** Mỗi lần gọi đệ quy xử lý 1 hóa đơn sẽ tạo thêm 1 khung hàm (stack frame) trên call stack. Với 5.000 hóa đơn, chương trình cần khoảng 5.000 tầng call stack, vượt quá giới hạn đệ quy mặc định của Python (`sys.getrecursionlimit() == 1000`). Ngoài ra, việc cắt lát `bills[1:]` ở mỗi tầng còn tạo bản sao danh sách mới, tốn thêm bộ nhớ và thời gian $O(n^2)$.
- **Hướng khắc phục thực tế:** Khi dữ liệu lớn (hàng nghìn hóa đơn trở lên), cần viết lại bằng vòng lặp (`for`/`while`) để chạy với $O(n)$ thời gian và $O(1)$ bộ nhớ phụ, không phụ thuộc giới hạn call stack.
