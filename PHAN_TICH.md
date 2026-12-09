# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Chọn 1 (str) | Danh sách dạng stt. mã, trạng thái, tiền và dòng Tổng: n đơn | Danh sách rỗng: Chưa có đơn nào. |
| 2. Nhận đơn | Mã đơn, số tiền (str) | Đã nhận (mã) ((tiền)). | Sai mã: Lỗi: Mã đơn phải có dạng PC và 4 chữ số. Sai tiền: Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | Mã đơn (str) | Đã hủy (k) đơn. | Không có đơn đang chờ hoặc đã hủy: Lỗi: Không có đơn (mã) đang chờ |
| 4a. Bỏ đơn hủy | Chọn 4 rồi 1 (str) | Đã bỏ (k) đơn hủy. Còn (n) đơn. | Giữ nguyên thứ tự đơn MOI; rỗng hoặc không có đơn hủy bỏ 0; 200000 đơn dưới 2 giây |
| 4b. Gộp đơn trùng liền nhau | Chọn 4 rồi 2 (str) | Đã gộp (k) đơn trùng. Còn (n) đơn. | Chỉ gộp đơn liền nhau (A, B, A không gộp); rỗng hoặc 1 đơn bỏ 0 |
| 4c. Đảo thứ tự | Chọn 4 rồi 3 (str) | Đã đảo thứ tự danh sách. | Rỗng hoặc 1 đơn giữ nguyên không lỗi |
| 5. Thoát | Chọn 5 (str) | Đã chốt danh sách đơn. Tạm biệt! | Không có |
| Chọn menu sai | Lựa chọn ngoài phạm vi (str) | Không có | Menu phụ: Lựa chọn không hợp lệ. Menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo danh sách 9 đơn mẫu bằng make_orders().
2. Lặp vô hạn: in menu chính và đọc lựa chọn từ 1 đến 5.
3. Chọn 1: gọi show_orders() in danh sách đơn hoặc báo chưa có đơn nào.
4. Chọn 2: nhập mã và số tiền, gọi add_order() kiểm tra và thêm đơn MOI vào cuối danh sách.
5. Chọn 3: nhập mã đơn, gọi cancel_order() chuyển mọi đơn mã đó đang MOI sang HUY và in số đơn đã hủy.
6. Chọn 4: gọi clean_menu() vào menu phụ 1 bỏ đơn hủy, 2 gộp đơn trùng liền nhau, 3 đảo thứ tự tại chỗ.
7. Chọn 5: in lời chào và thoát. Mọi ValueError được bắt để in Lỗi: kèm thông báo rồi quay lại menu.

## 3. Chạy tay compact

Chạy tay trên 9 đơn mẫu (ghi 4 chữ số cuối của mã để gọn; đơn HUY là 1002 và 1004):

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (1001 MOI) | 1 | [1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006] | 0 |
| 1 (1002 HUY) | 1 | [1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006] | 0 |
| 2 (1003 MOI) | 2 | [1001, 1003, 1002, 1003, 1004, 1005, 1005, 1005, 1006] | 2 |
| 3 (1003 MOI) | 3 | [1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006] | 4 |
| 4 (1004 HUY) | 3 | [1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006] | 4 |
| 5 (1005 MOI) | 4 | [1001, 1003, 1003, 1005, 1004, 1002, 1005, 1005, 1006] | 6 |
| 6 (1005 MOI) | 5 | [1001, 1003, 1003, 1005, 1005, 1002, 1004, 1005, 1006] | 8 |
| 7 (1005 MOI) | 6 | [1001, 1003, 1003, 1005, 1005, 1005, 1004, 1002, 1006] | 10 |
| 8 (1006 MOI) | 7 | [1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002, 1004] | 12 |

Kết thúc: trả về (7, 12), giữ nguyên thứ tự 7 đơn MOI ở đầu và đẩy 2 đơn HUY (1002, 1004) về cuối.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa dịch trung bình khoảng n / 2 phần tử; với k đơn hủy (k tỉ lệ với n) tổng dịch tỉ lệ n^2 | Thời gian O(n^2), bộ nhớ phụ O(1) |
| Dồn tại chỗ | Duyệt 1 lượt, mỗi đơn MOI khác vị trí hoán đổi đúng 1 lần (tối đa 2n lần gán) | Thời gian O(n), bộ nhớ phụ O(1) |

Vì sao del orders[k:] ở cuối chỉ chạy một lần là chấp nhận được: cắt bỏ phần đuôi không phải dịch bất kỳ phần tử còn lại nào sang trái, chỉ giải phóng tham chiếu của n - k phần tử thừa ở cuối và cập nhật độ dài list, tốn O(n - k) (tối đa O(n)). Chạy một lần sau vòng lặp O(n) nên tổng thời gian vẫn là O(n), giữ nguyên đối tượng list và xử lý 200000 đơn rất nhanh dưới 2 giây.
