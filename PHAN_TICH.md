# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |Không cần nhập |Danh sách sách và tổng số lượng, giá trị tồn |Kho sách đang trống |
| 2 |Mã, tên (str), giá và số lượng (str) |Thêm sách mới hoặc cộng số lượng sách cũ |Mã trùng, mã/tên rỗng, giá hoặc số lượng không hợp lệ |
| 3 |Mã sách (str), số lượng (str) |Thông báo bán thành công và số lượng còn lại |Không tìm thấy mã, số lượng sai hoặc không đủ sách |
| 4 |Không cần nhập |Hiển thị 3 sách có số lượng tồn cao nhất |Kho sách đang trống |
| Menu |Lựa chọn (str) |Chuyển đến chức năng tương ứng hoặc thoát |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình
Khởi tạo kho sách bằng make_books()
Hiển thị menu và nhận lựa chọn từ người dùng
Gọi chức năng tương ứng từ 1 đến 4
Nếu chọn 5 thì kết thúc chương trình
Nếu nhập sai thì thông báo và quay lại menu
## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
Dùng sorted() để sắp xếp bản sao danh sách theo số lượng tồn giảm dần, sau đó lấy 3 sách đầu tiên. Cách này không làm thay đổi thứ tự kho ban đầu. Tuy nhiên, cần thêm bộ nhớ phụ O(n) để tạo danh sách mới
## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|Xem kho |O(n) |Duyệt qua toàn bộ danh sách sách |
|Nhập sách |O(n) |Tìm mã sách và kiểm tra trùng mã |
|Bán sách |O(n) |Tìm sách theo mã trong danh sách |
|Top 3 |O(n log n) |Sắp xếp danh sách theo số lượng tồn |
