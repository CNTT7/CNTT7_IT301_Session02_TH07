# Phân tích và thiết kế: đối soát VNPAY

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem tóm tắt hai sổ | Chọn `1` trên menu chính | Mỗi sổ một dòng: số giao dịch và tổng tiền | Không có lỗi dữ liệu |
| Thêm giao dịch | Chọn `2`; chọn `1` sổ hệ thống hoặc `2` sao kê; nhập mã và số tiền dạng chuỗi | `Đã thêm VPxxxx <tiền>đ. Sổ có <n> giao dịch.` | Sổ giữ nguyên với mã sai, mã trùng hoặc số tiền không nguyên dương |
| Đối soát | Chọn `3`; chọn giải pháp `1` hoặc `2` | Ba dòng: chỉ có ở hệ thống, chỉ có ở ngân hàng, lệch số tiền; mã xếp tăng dần | Sổ rỗng hoặc một sổ rỗng; nhóm rỗng in `(không có)` |
| Đo so sánh | Chọn `4` | Bảng `n`, thời gian giải pháp 1 và giải pháp 2; từ n thứ hai có tỉ lệ nhân đôi | `n` luôn lấy mặc định 1000, 2000, 4000 |
| Thoát | Chọn `5` | `Đã lưu biên bản đối soát. Tạm biệt!` | Lựa chọn ngoài 1-5 in lỗi menu chính |

Các bẫy cụ thể:

- Hai sổ có thể khác thứ tự; tra cứu theo mã, không theo vị trí.
- Hai sổ rỗng hoặc một sổ rỗng: chỉ liệt kê giao dịch thuộc sổ còn dữ liệu.
- Mã hợp lệ gồm `VP` và ít nhất 4 chữ số, ví dụ `VP1007`; chữ thường được chuẩn hóa thành chữ hoa.
- Mã trùng trong sổ được chọn, mã sai dạng và số tiền `0`, âm, thập phân hoặc rỗng đều bị từ chối.
- Đối soát không thay đổi bản gốc; kết quả luôn có ba danh sách/cặp đã sắp xếp.

## 2. Luồng chương trình

Tạo hai sổ bằng make_books()
Lặp:
    In menu chính
    Đọc lựa chọn
    1: tính summary(system), summary(bank), in hai dòng
    2: chọn sổ; đọc mã và số tiền; thử add_tx; in thông báo thành công hoặc "Lỗi: ..."
    3: chọn giải pháp; gọi reconcile_v1 hoặc reconcile_v2; in ba nhóm
    4: benchmark(SIZES), in bảng thời gian
    5: in lời tạm biệt và kết thúc
    Khác: in thông báo menu sai


## 3. Hai giải pháp đối soát

### Giải pháp 1

So từng giao dịch với danh sách bên kia bằng hai vòng lặp.

**Ví dụ dữ liệu mẫu:**

Hệ thống: VP1001, VP1002, VP1003, VP1005, VP1006
Ngân hàng: VP1006, VP1001, VP1003, VP1004, VP1002
VP1005 không tìm thấy trong ngân hàng -> chỉ có ở hệ thống
VP1004 không tìm thấy trong hệ thống -> chỉ có ở ngân hàng
VP1003 có ở cả hai nhưng 89.000 != 98.000 -> lệch số tiền


**Mã giả:**

Với mỗi (code, amount) trong system:
    tìm code trong bank bằng vòng lặp
    nếu không thấy: thêm code vào system_only
    nếu amount khác amount ở bank: thêm (code, amount, bank_amount)
Với mỗi code trong bank:
    tìm code trong system bằng vòng lặp
    nếu không thấy: thêm code vào bank_only
Sắp xếp ba kết quả theo mã


### Giải pháp 2

Dùng map từ điển với khóa là mã giao dịch để tra cứu trực tiếp.

**Ví dụ dữ liệu mẫu:**


system_map = {VP1001:150000, VP1002:2300000, VP1003:89000, VP1005:560000, VP1006:1200000}
bank_map   = {VP1006:1200000, VP1001:150000, VP1003:98000, VP1004:45000, VP1002:2300000}
system_map.keys - bank_map.keys = {VP1005}
bank_map.keys - system_map.keys = {VP1004}
giao điểm có VP1003 và số tiền khác nhau


**Mã giả:**

system_map <- ánh xạ mã đến số tiền của system
bank_map <- ánh xạ mã đến số tiền của bank
system_only <- khóa của system_map không có trong bank_map
bank_only <- khóa của bank_map không có trong system_map
for code trong giao điểm của hai tập khóa:
    nếu số tiền khác nhau:
        thêm (code, system_map[code], bank_map[code])
Sắp xếp ba kết quả theo mã

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n*m) so sánh; 1000: 22.9 ms, 2000: 88.6 ms, 4000: 380.9 ms | O(n+m) trung bình để xây map và tra cứu; 1000: 0.39 ms, 2000: 0.88 ms, 4000: 1.49 ms |
| Bộ nhớ phụ | O(k) cho ba danh sách kết quả | O(n+m) cho hai map và tập khóa |
| Độ dễ đọc | Trực tiếp và gần ý tưởng đối soát thủ công | Rõ ràng nhờ map/tập hợp, nhưng cần hiểu cấu trúc dữ liệu |
| Dễ bảo trì | Phải kiểm tra hai vòng lặp riêng, dễ thêm sai lệch logic | Tách rõ khóa thiếu và khóa lệch tiền, ít vòng lặp lồng nhau |
| Phù hợp ngày sale | Không phù hợp với 100.000 giao dịch | Phù hợp: xử lý nhanh và bộ nhớ đường tính |

Phiên bản Python, máy đo: Python 3.14.5 trên máy môi trường bài làm.

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 22.9 | 0.39 |
| 2.000 | 88.6 (x3.9) | 0.88 (x2.2) |
| 4.000 | 380.9 (x4.3) | 1.49 (x1.7) |

Lựa chọn và lý do:

Chọn giải pháp 2 cho ngày sale. Map theo mã làm mỗi tra cứu trung bình O(1), nên tổng thời gian gần O(n+m) thay vì tăng O(n*m). Số đo trên máy cho thấy giải pháp 2 khoảng 256 lần nhanh hơn ở n=4000. Dung lượng map tuyến tính vẫn hoàn toàn chấp nhận được khi xử lý 100.000 giao dịch.
