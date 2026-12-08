# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Input | Output khi thành công | Trường hợp sai / biên |
|---|---|---|---|
| Xem danh sách | Danh sách đơn hiện tại | Mỗi dòng `<i>. <mã> | <trạng thái> | <tiền>`, sau đó `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| Nhận đơn | Mã đơn, số tiền dạng chuỗi | Thêm `[mã chuẩn hóa, MOI, số tiền nguyên]` cuối danh sách; báo `Đã nhận đơn <mã>.` | Mã sai: `Mã đơn phải có dạng PC và 4 chữ số`; tiền không phải số nguyên dương: `Số tiền phải là số nguyên dương`. Bỏ khoảng trắng đầu/cuối và chuẩn hóa mã thành chữ hoa. |
| Hủy đơn | Mã đơn | Đổi mọi đơn trùng mã đang `MOI` thành `HUY`; báo số đơn hủy | Nếu không có đơn `MOI`: `Không có đơn <MÃ> đang chờ`. Đơn đã `HUY` không bị tính lại. |
| Dọn: bỏ hủy | Không có input thêm | Bỏ các đơn `HUY`; báo số đã bỏ và số còn | Danh sách rỗng hoặc không có đơn hủy: bỏ 0, không lỗi. |
| Dọn: gộp trùng | Không có input thêm | Giữ đơn đầu của từng nhóm mã lặp liền nhau; báo số đã gộp | Chỉ gộp liền kề; `A, B, A` giữ nguyên. Danh sách rỗng hợp lệ. |
| Dọn: đảo thứ tự | Không có input thêm | Đảo tại chỗ; báo `Đã đảo thứ tự danh sách.` | Rỗng và một đơn đều hợp lệ, không đổi lỗi. |
| Menu chính / phụ | Lựa chọn dạng chuỗi | Thực hiện mục đã chọn | Sai mục phụ: `Lựa chọn không hợp lệ.` Sai mục chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Lặp menu, không dừng chương trình. |

## 2. Luồng chương trình

1. Tạo danh sách độc lập bằng `make_orders()`.
2. In menu chính, đọc lựa chọn. Mục 1 hiển thị; mục 2 nhận và kiểm tra mã/tiền; mục 3 hủy các đơn phù hợp; mục 4 mở menu dọn; mục 5 in lời chào và kết thúc.
3. Mọi `ValueError` của nghiệp vụ được bắt tại CLI và in `Lỗi: <thông báo>`, sau đó quay lại menu.
4. Menu dọn gọi lần lượt `drop_cancelled`, `merge_duplicates` hoặc `reverse_in_place`. Các hàm nghiệp vụ chỉ xử lý dữ liệu, không gọi `input()`/`print()`.

## 3. Chạy tay `compact`

Chỉ số bắt đầu từ 0. Mỗi hoán đổi giữa hai ô của `orders` tính là 2 phép gán phần tử; ô đã đúng vị trí không cần gán. Đơn `MOI` được đổi với đơn `HUY` nằm ở vị trí ghi tiếp theo, nên thứ tự các đơn `MOI` được giữ và các đơn bị đổi dồn về cuối.

| Bước / chỉ số đọc | Chỉ số ghi sau bước | Danh sách mã sau bước | Số lần gán tích lũy |
|---|---:|---|---:|
| Khởi tạo | 0 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| đọc 0: MOI | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| đọc 1: HUY | 1 | như trên | 0 |
| đọc 2: MOI, đổi chỗ với ô 1 | 2 | PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| đọc 3: MOI, đổi chỗ với ô 2 | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| đọc 4: HUY | 3 | như trên | 4 |
| đọc 5: MOI, đổi chỗ với ô 3 | 4 | PC1001, PC1003, PC1003, PC1005, PC1002, PC1005, PC1005, PC1005, PC1006 | 6 |
| đọc 6: MOI, đổi chỗ với ô 4 | 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1005, PC1005, PC1006 | 8 |
| đọc 7: MOI, đổi chỗ với ô 5 | 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1002, PC1005, PC1006 | 10 |
| đọc 8: MOI, đổi chỗ với ô 6 | 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1005, PC1002 | 12 |

Kết quả: `(7, 12)`. Bảy đơn `MOI` giữ nguyên thứ tự; hai đơn `HUY` ở cuối.

## 4. `remove` trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` từng đơn hủy khi duyệt | Mỗi lần xóa dịch các phần tử phía sau; xấu nhất với n/2 phần tử hủy là Θ(n²) lần dịch | O(n²) thời gian, O(1) bộ nhớ phụ |
| Dồn bằng chỉ số đọc/ghi, rồi cắt đuôi | Mỗi phần tử được đọc tối đa một lần và được chép tối đa một lần: O(n) công việc; phần đuôi cắt một lần | O(n) thời gian, O(1) bộ nhớ phụ |

`del orders[k:]` ở cuối chấp nhận được vì chỉ cắt phần đuôi đúng một lần sau khi dồn xong. Nó không dịch phần tử nào phía sau vùng xóa (vì không có phần tử phía sau), khác với xóa từng phần tử ở giữa danh sách.
