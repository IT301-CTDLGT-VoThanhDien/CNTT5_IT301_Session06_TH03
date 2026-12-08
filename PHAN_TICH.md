# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Trường hợp biên và dữ liệu sai |
|---|---|---|---|
| 1. Xem danh sách | Lựa chọn `1` (chuỗi) | In từng dòng theo mẫu `<i>. <mã> \| <trạng thái> \| <tiền>`, đánh số từ 1. Dòng cuối là `Tổng: <n> đơn`. | Danh sách rỗng in `Chưa có đơn nào.`. Danh sách một đơn in một dòng và tổng. |
| 2. Nhận đơn | Mã và số tiền (hai chuỗi) | Bỏ khoảng trắng hai đầu và chuyển mã sang chữ hoa. Thêm `[mã, "MOI", số tiền]` vào cuối danh sách, với số tiền kiểu `int`. In `Đã nhận đơn <MÃ>.`. | Mã sai dạng in `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`. Tiền rỗng, bằng 0, âm hoặc sai dạng in `Lỗi: Số tiền phải là số nguyên dương`. Cả hai lỗi đều giữ nguyên danh sách. |
| 3. Hủy đơn | Mã đơn (chuỗi) | Chuẩn hóa mã giống khi nhận đơn. Chuyển mọi đơn cùng mã đang `MOI` sang `HUY`, rồi in `Đã hủy <k> đơn.`. | Mã vắng mặt hoặc mọi đơn cùng mã đã hủy in `Lỗi: Không có đơn <MÃ> đang chờ`. Quy tắc này cũng áp dụng cho danh sách rỗng. |
| 4.1. Bỏ đơn hủy | Lựa chọn `1` trong menu phụ (chuỗi) | In `Đã bỏ <k> đơn hủy. Còn <n> đơn.`. Giữ thứ tự hiện tại của các đơn `MOI`. | Danh sách rỗng hoặc chỉ có đơn `MOI` cho `k = 0`. Nếu tất cả đơn đã hủy thì `n = 0`. Với 200.000 đơn và 100.000 đơn hủy, kết quả là `k = n = 100.000`, trong giới hạn 2 giây của bộ kiểm tra. |
| 4.2. Gộp đơn trùng liền nhau | Lựa chọn `2` trong menu phụ (chuỗi) | Giữ nguyên đơn đầu mỗi nhóm cùng mã liền nhau. In `Đã gộp <k> đơn trùng. Còn <n> đơn.`. | `A, B, A`, danh sách rỗng và danh sách một đơn đều cho `k = 0`. |
| 4.3. Đảo thứ tự | Lựa chọn `3` trong menu phụ (chuỗi) | Đảo danh sách hiện tại bằng hai chỉ số. In `Đã đảo thứ tự danh sách.`. | Danh sách rỗng hoặc một đơn thực hiện 0 lần hoán đổi và vẫn in thông báo thành công. |
| 5. Thoát | Lựa chọn `5` (chuỗi) | In `Đã chốt danh sách đơn. Tạm biệt!` rồi kết thúc. | Hết đầu vào cũng kết thúc với cùng thông báo. |
| Menu chính hoặc menu phụ sai | Chuỗi ngoài các lựa chọn của menu đang mở | Quay về menu chính. | Menu chính in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`. Menu phụ in `Lựa chọn không hợp lệ.`. |

`compact(orders)` nhận danh sách đơn và trả về `(số đơn MOI, số lần gán vào phần tử danh sách)`. Độ dài danh sách giữ nguyên và các đơn `HUY` nằm ở cuối. Danh sách rỗng trả `(0, 0)`, một đơn `MOI` trả `(1, 0)`, và một đơn `HUY` trả `(0, 0)`.

## 2. Luồng chương trình

1. Khởi tạo danh sách một lần bằng `make_orders()`.
2. In menu chính và đọc lựa chọn sau khi bỏ khoảng trắng hai đầu.
3. Với lựa chọn `1`, duyệt và in các đơn. Với `2` hoặc `3`, đọc dữ liệu, gọi hàm nghiệp vụ và in kết quả. Nếu hàm báo `ValueError`, in thông báo với tiền tố `Lỗi: `.
4. Với lựa chọn `4`, đọc một lựa chọn ở menu phụ và thực hiện thao tác tương ứng. Bỏ đơn hủy dùng `compact` rồi xóa phần đuôi. Gộp đơn dùng chỉ số ghi để giữ đơn đầu mỗi nhóm và xóa phần đuôi sau khi duyệt. Đảo thứ tự đổi chỗ từng cặp từ hai đầu.
5. Quay lại bước 2 sau mỗi thao tác hoặc khi nhập sai. Khi chọn `5` hoặc hết đầu vào, in lời chào và dừng.

## 3. Chạy tay compact

Các chỉ số bắt đầu từ 0. Bảng viết mã `PC1001` thành `1001` và đánh dấu đơn hủy bằng `(H)`. Trước mỗi bước, đoạn đứng trước chỉ số ghi chứa các đơn `MOI` đã gặp theo đúng thứ tự. Khi đọc một đơn `MOI`, nếu hai chỉ số khác nhau thì hoán đổi hai phần tử và tính hai lần gán. Sau đó tăng chỉ số ghi. Khi đọc một đơn `HUY`, giữ chỉ số ghi.

| Chỉ số đọc | Chỉ số ghi trước → sau | Danh sách mã sau bước | Gán ở bước này | Gán cộng dồn |
|---|---|---|---:|---:|
| Khởi tạo | 0 | 1001, 1002(H), 1003, 1003, 1004(H), 1005, 1005, 1005, 1006 | 0 | 0 |
| 0 | 0 → 1 | 1001, 1002(H), 1003, 1003, 1004(H), 1005, 1005, 1005, 1006 | 0 | 0 |
| 1 | 1 → 1 | 1001, 1002(H), 1003, 1003, 1004(H), 1005, 1005, 1005, 1006 | 0 | 0 |
| 2 | 1 → 2 | 1001, 1003, 1002(H), 1003, 1004(H), 1005, 1005, 1005, 1006 | 2 | 2 |
| 3 | 2 → 3 | 1001, 1003, 1003, 1002(H), 1004(H), 1005, 1005, 1005, 1006 | 2 | 4 |
| 4 | 3 → 3 | 1001, 1003, 1003, 1002(H), 1004(H), 1005, 1005, 1005, 1006 | 0 | 4 |
| 5 | 3 → 4 | 1001, 1003, 1003, 1005, 1004(H), 1002(H), 1005, 1005, 1006 | 2 | 6 |
| 6 | 4 → 5 | 1001, 1003, 1003, 1005, 1005, 1002(H), 1004(H), 1005, 1006 | 2 | 8 |
| 7 | 5 → 6 | 1001, 1003, 1003, 1005, 1005, 1005, 1004(H), 1002(H), 1006 | 2 | 10 |
| 8 | 6 → 7 | 1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002(H), 1004(H) | 2 | 12 |

Hàm trả về `(7, 12)`.

## 4. remove trong vòng lặp và dồn tại chỗ

Gọi `n` là số đơn ban đầu, `h` là số đơn hủy và `k = n - h` là số đơn giữ lại.

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| Xóa từng đơn bằng `remove` | Mỗi lần xóa ở chỉ số `i` của danh sách đang dài `m`, có `m - i - 1` phần tử phía sau dịch trái. Với mẫu 9 đơn, xóa `PC1002` dịch 7 phần tử, rồi xóa `PC1004` dịch 4, tổng 11. | `O(n + nh)` gồm lượt duyệt và các lần tìm, xóa. Tệ nhất `O(n²)` khi số đơn hủy tỉ lệ với `n`. |
| Dồn tại chỗ rồi cắt đuôi | Mỗi lần hoán đổi gán 2 vị trí. Mỗi đơn `MOI` được đưa vào tiền tố tối đa một lần, nên có tối đa `2k` lần gán. Mẫu có 12 lần gán. Xóa đuôi làm dịch 0 phần tử đứng trước nó. | `O(n)` cho lượt dồn và cắt đuôi. Lượt dồn dùng `O(1)` bộ nhớ phụ. |

Với 200.000 đơn xen kẽ `MOI` và `HUY`, xóa từng đơn hủy theo thứ tự phải dịch tổng cộng `199.998 + 199.996 + … + 0 = 9.999.900.000` vị trí. Dồn bằng hai chỉ số thực hiện 199.998 lần gán trên cùng dữ liệu.

Sau khi dồn, mọi đơn cần bỏ đã nằm trong đoạn đuôi. Lệnh `del orders[k:]` xử lý đoạn đó một lần với chi phí `O(h)` cho các phần tử bị xóa. Tiền tố dài `k` giữ nguyên vị trí. Cộng với lượt dồn `O(n)`, tổng thời gian vẫn là `O(n)` vì `h ≤ n`.
