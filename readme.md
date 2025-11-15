// Hệ thống đặt vé tàu trực tuyến (bao gồm admin + user)
1. Use case diagram: Quản lý tàu (Admin) 
(ảnh 1)
2. Use case description: Quản lý tàu 
a. UC R1.1: Quản lý thông tin tàu
Tiêu chí
Nội dung
ID
R1.1
Tên ca sử dụng
Quản lý thông tin tàu
Mô tả
Cho phép admin thêm, sửa, xóa, tìm kiếm và xem chi tiết tàu.
Tác nhân
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin mở trang Quản lý tàu hoặc thực hiện thao tác thêm/sửa/xóa.
Điều kiện trước
Admin đã đăng nhập và có quyền quản lý tàu.
Điều kiện sau
Thông tin tàu được cập nhật chính xác trong hệ thống; danh sách tàu hiển thị đúng dữ liệu.
Luồng chính
1. Admin mở trang Quản lý tàu.
2. Hệ thống hiển thị danh sách tàu.
3. Admin chọn thêm/sửa/xóa/tìm kiếm tàu.
4. Hệ thống thực hiện thao tác và hiển thị kết quả.
Luồng thay thế
1a. Admin tìm kiếm tàu không tồn tại → hệ thống hiển thị thông báo “Không tìm thấy”.
Luồng ngoại lệ
3a. Hệ thống không kết nối được cơ sở dữ liệu → hiển thị thông báo lỗi.
Quy tắc nghiệp vụ
- Mã tàu phải là duy nhất.
- Trạng thái tàu chỉ có 2 giá trị: Hoạt động / Ngừng hoạt động.
- Tên tàu không được để trống.
Yêu cầu phi chức năng
- Thời gian phản hồi < 2s cho thao tác CRUD.
- Bảo mật thông tin admin và dữ liệu tàu.

b. UC R1.2: Quản lý toa tàu

Tiêu chí
Nội dung
ID
R1.2
Tên ca sử dụng
Quản lý toa tàu
Mô tả
Cho phép admin thêm, sửa, xóa, tìm kiếm và xem chi tiết các toa thuộc một tàu cụ thể. Hỗ trợ quản lý thời gian xuất hiện/ẩn của các toa.
Tác nhân
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin bấm xem trên một tàu trong danh sách tàu.
Điều kiện trước
Admin đã chọn một tàu hợp lệ và có quyền quản lý toa.
Điều kiện sau
Danh sách toa được cập nhật, thông tin toa chính xác, thời gian xuất hiện/ẩn được lưu nếu có.
Luồng chính
1. Admin truy cập trang Quản lý toa tàu đã chọn.
2. Hệ thống hiển thị danh sách toa.
3. Admin chọn thêm/sửa/xóa/tìm kiếm toa.
4. Admin có thể cấu hình thời gian hiệu lực (tùy chọn).
5. Hệ thống lưu thông tin và cập nhật hiển thị.
Luồng thay thế
3a. Admin tìm kiếm toa không tồn tại → hệ thống hiển thị thông báo “Không tìm thấy”.
Luồng ngoại lệ
3b. Hệ thống không kết nối được cơ sở dữ liệu → hiển thị thông báo lỗi.
Quy tắc nghiệp vụ
- Mã toa phải duy nhất trong tàu.
- Trạng thái toa: Hoạt động / Ngừng hoạt động.
- Số lượng toa có thể thay đổi theo thời gian.
- Thời gian xuất hiện/ẩn của toa phải hợp lệ.
Yêu cầu phi chức năng
- Thao tác CRUD thời gian phản hồi < 2s.
- Dữ liệu được đồng bộ và bảo mật.

c. UC R1.3: Quản lý ghế toa

Tiêu chí
Nội dung
ID
R1.3
Tên ca sử dụng
Quản lý ghế của toa
Mô tả
Cho phép admin quản lý ghế của một toa cụ thể: thêm, sửa, xóa, xem sơ đồ ghế, đồng thời quản lý thời gian xuất hiện/ẩn của từng ghế.
Tác nhân
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin bấm xem trên một toa trong danh sách toa.
Điều kiện trước
Admin đã chọn một toa hợp lệ và có quyền quản lý ghế.
Điều kiện sau
Danh sách ghế được cập nhật, sơ đồ ghế hiển thị chính xác, thời gian xuất/ẩn của ghế được lưu.
Luồng chính
1. Admin truy cập trang Quản lý ghế toa đã chọn.
2. Hệ thống hiển thị sơ đồ ghế.
3. Admin thêm/sửa/xóa ghế.
4. Admin có thể kéo/thêm ghế vào sơ đồ.
5. Admin có thể cấu hình thời gian xuất hiện/ẩn ghế (tùy chọn).
6. Hệ thống lưu thông tin và cập nhật sơ đồ.
Luồng thay thế
3a. Admin tìm kiếm ghế không tồn tại → hệ thống hiển thị thông báo “Không tìm thấy”.
Luồng ngoại lệ
3b. Hệ thống không kết nối được cơ sở dữ liệu → hiển thị thông báo lỗi.
Quy tắc nghiệp vụ
- Mã ghế phải duy nhất trong toa.
- Trạng thái ghế: Hoạt động / Ngừng hoạt động.
- Vị trí ghế phải hợp lệ trong sơ đồ.
- Thời gian xuất hiện/ẩn ghế phải hợp lệ.
Yêu cầu phi chức năng
- Thao tác CRUD thời gian phản hồi < 2s.
- Dữ liệu đồng bộ, bảo mật.









UC-  R2.1. Thêm lịch trình tàu

ID
UC- R.2.
Tên ca sử dụng
Thêm lịch trình tàu
Mô tả 
Cho phép Admin nhập mới lịch trình cho các chuyến tàu. Admin nhập các thông tin bao gồm: mã tàu, ga khởi hành, ga đến, thời gian đi – đến, các ga trung gian và tần suất chạy trong ngày.
Hệ thống kiểm tra dữ liệu, lưu thông tin vào cơ sở dữ liệu và hiển thị trong danh sách lịch trình tàu.
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Quản lý lịch trình” → “Thêm lịch trình tàu”.
Điều kiện trước
Admin đã đăng nhập hợp lệ.
Dữ liệu tàu (mã tàu, tuyến, ga) đã tồn tại.


Điều kiện sau
Lịch trình tàu mới được thêm thành công vào hệ thống.
Dữ liệu hiển thị trong danh sách lịch trình.


Luồng chính
Admin chọn chức năng “Thêm lịch trình tàu”.


Hệ thống hiển thị form nhập thông tin.


Admin nhập các trường thông tin cần thiết.


Admin chọn “Lưu”.


Hệ thống kiểm tra tính hợp lệ dữ liệu.


Nếu hợp lệ, hệ thống lưu và hiển thị thông báo “Thêm lịch trình thành công”.


Luồng thay thế
N/A


Luồng ngoại lệ 
Nếu thông tin nhập vào bị thiếu hoặc không hợp lệ:
- Hệ thống hiển thị thông báo “Thông tin chuyến tàu không hợp lệ”


Quy tắc nghiệp vụ
Chỉ Admin có quyền thêm mới lịch trình.
Mã tàu phải tồn tại và hợp lệ.


Yêu cầu phi chức năng
Thời gian lưu dữ liệu ≤ 5 giây.
Kiểm tra tính hợp lệ dữ liệu tự động.
Giao diện thân thiện, hỗ trợ nhập nhanh.




UC- R2.2 Xem và tìm kiếm lịch trình tàu

ID
UC- R.2.2
Tên ca sử dụng
Xem và tìm kiếm lịch trình tàu
Mô tả 
Cho phép Admin xem danh sách các lịch trình tàu và tìm kiếm theo tiêu chí như mã tàu, ga, ngày giờ khởi hành, hoặc trạng thái hoạt động.
Tác nhân: 
Admin
Độ ưu tiên
Trung bình
Kích hoạt
Admin chọn “Quản lý lịch trình” → “Xem/Tìm kiếm lịch trình”.
Điều kiện trước
Admin đã đăng nhập hợp lệ.
Dữ liệu lịch trình tồn tại trong hệ thống.


Điều kiện sau
Danh sách lịch trình hoặc kết quả tìm kiếm được hiển thị
Luồng chính
Admin chọn chức năng “Xem/Tìm kiếm lịch trình”.
Hệ thống hiển thị danh sách lịch trình hiện có.
Admin chọn tiêu chí tìm kiếm (ga, thời gian, mã tàu...).
Hệ thống lọc dữ liệu và hiển thị kết quả.




Luồng thay thế
N/A
Luồng ngoại lệ 
E1: Không có dữ liệu phù hợp → Thông báo “Không tìm thấy lịch trình phù hợp.


Quy tắc nghiệp vụ
Chỉ Admin có quyền xem và tìm kiếm lịch trình.
Kết quả hiển thị phải chính xác và đầy đủ.
Yêu cầu phi chức năng
Thời gian phản hồi tìm kiếm ≤ 3 giây.
Giao diện hỗ trợ lọc nâng cao và phân trang.
Đảm bảo tính toàn vẹn và bảo mật dữ liệu.





UC R2.3. Sửa lịch trình tàu

ID
UC- R.2.3
Tên ca sử dụng
Sửa lịch trình tàu
Mô tả 
Cho phép Admin cập nhật thông tin lịch trình khi có thay đổi như thời gian khởi hành, ga đi, ga đến hoặc ga trung gian.
Hệ thống kiểm tra và ghi nhận thay đổi, đảm bảo dữ liệu lịch trình luôn chính xác.
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Sửa lịch trình” từ danh sách hiện có
Điều kiện trước
Admin đã đăng nhập hợp lệ.
Lịch trình cần chỉnh sửa đã tồn tại.
Điều kiện sau
Lịch trình được cập nhật thành công trong cơ sở dữ liệu.
Luồng chính
Admin truy cập danh sách lịch trình.
Admin chọn lịch trình cần sửa.
Hệ thống hiển thị thông tin chi tiết.
Admin chỉnh sửa các trường cần thay đổi.
Admin nhấn “Lưu thay đổi”.
Hệ thống kiểm tra dữ liệu và lưu kết quả.
Hệ thống hiển thị thông báo “Cập nhật thành công”.


Luồng thay thế
N/A
Luồng ngoại lệ 
E1: Lịch trình không tồn tại → Hệ thống hiển thị “Không tìm thấy lịch trình.”
E2: Dữ liệu nhập không hợp lệ → Thông báo lỗi và yêu cầu nhập lại
Quy tắc nghiệp vụ
Chỉ Admin được phép chỉnh sửa lịch trình.
Mọi thay đổi đều được ghi log (thời gian, người thực hiện).
Yêu cầu phi chức năng
Thời gian cập nhật ≤ 5 giây.
Giao diện hiển thị rõ ràng, có xác nhận trước khi lưu.


UC R2.4 Xóa lịch trình tàu

ID
UC- R.2.4
Tên ca sử dụng
Xóa lịch trình tàu
Mô tả 
Cho phép Admin xóa các lịch trình chuyến tàu đã bị hủy hoặc không còn hoạt động.
Hệ thống xác nhận thao tác và đảm bảo rằng các lịch trình đã có vé đặt sẽ không bị xóa trực tiếp mà chuyển sang trạng thái “ngừng hoạt động”.
Tác nhân: 
Admin
Độ ưu tiên
Trung bình
Kích hoạt
Admin chọn chức năng “Xóa lịch trình tàu” từ danh sách lịch trình.
Điều kiện trước
Admin đã đăng nhập hợp lệ.
Lịch trình tồn tại trong hệ thống
Điều kiện sau
Lịch trình được xóa hoặc chuyển trạng thái “ngừng hoạt động”.


Luồng chính
Admin truy cập danh sách lịch trình.


Admin chọn lịch trình cần xóa.


Hệ thống yêu cầu xác nhận thao tác.


Admin xác nhận “Đồng ý xóa”.


Hệ thống xóa hoặc chuyển trạng thái lịch trình.


Hệ thống hiển thị thông báo “Xóa thành công



Luồng thay thế
N/A
Luồng ngoại lệ 
E1: Lịch trình đang có vé được đặt → Hệ thống không cho phép xóa, thông báo “Không thể xóa lịch trình đang hoạt động.”


Quy tắc nghiệp vụ
Chỉ Admin có quyền xóa lịch trình
Các lịch trình có vé đặt phải được chuyển sang trạng thái “ngừng hoạt động”, không xóa trực tiếp.
Yêu cầu phi chức năng
Thời gian xử lý ≤ 3 giây.
Hệ thống ghi log thao tác xóa (người thực hiện, thời gian, lý do).
Giao diện hiển thị xác nhận rõ ràng để tránh thao tác nhầm.


R3: Quản lý vé tàu (Admin)



R3.1: Xem danh sách vé
ID
UC R3.1
Tên ca sử dụng 
Xem danh sách vé 
Mô tả 
Quản trị viên xem toàn bộ danh sách vé đã mua trên hệ thống
Tác nhân
Quản trị viên hệ thống (Admin)
Độ ưu tiên 
Cao
Kích hoạt
Admin truy cập module Quản lý vé tàu đã mua và chọn mục Xem danh sách vé
Điều kiện trước
- Dữ liệu vé đã mua đã được tồn tại trong hệ thống
Điều kiện sau
Hệ thống hiển thị danh sách vé đã đặt mua hiển thị trên hệ thống 
Luồng chính
1. Admin chọn chức năng Xem danh sách vé trên giao diện Quản lý vé tàu
2. Hệ thống tải danh sách vé theo mặc định
Luồng thay thế
2a. Admin chọn lọc danh sách theo khoảng thời gian hoặc trạng thái vé → Hệ thống chỉ hiển thị các vé phù hợp.
Luồng ngoại lệ
2b.Không có dữ liệu vé → Hệ thống hiển thị thông báo “Không có vé nào trong cơ sở dữ liệu”.
Quy tắc nghiệp vụ
- Dữ liệu vé phải hiển thị chính xác theo trạng thái mới nhất.
- Không hiển thị các vé đã bị xóa vĩnh viễn.
Yêu cầu phi chức năng
- Thời gian tải danh sách ban đầu < 2 giây.
- Giao diện hiển thị ổn định, hỗ trợ phân trang và sắp xếp nhanh.


R3.2: Tìm kiếm vé
ID
UC R3.2
Tên ca sử dụng 
Tìm kiếm vé
Mô tả 
Admin có thể tìm kiếm vé theo theo mã đặt chỗ, tên khách hàng, ngày đặt, số điện thoại và gmail.
Tác nhân
Quản trị viên hệ thống (Admin)
Độ ưu tiên 
Cao
Kích hoạt
Admin truy cập module Quản lý vé tàu và chọn vào thanh tìm kiếm trên giao diện
Điều kiện trước
Dữ liệu vé đã đặt mua tồn tại trong hệ thống
Điều kiện sau
Danh sách hiển thị chỉ gồm các vé thỏa mãn tiêu chí tìm kiếm.
Luồng chính
1. Hệ thống hiển thị giao diện Tìm kiếm 
2. Admin nhập thông tin cần tìm (mã đặt chỗ/tên khách hàng/ngày đặt/số điện thoại/gmail).
3. Admin bấm Tìm kiếm.
4. Hệ thống lọc dữ liệu theo từ khóa 
5. Hệ thống trả về danh sách kết quả tìm kiếm
Luồng thay thế
N/A
Luồng ngoại lệ
(5a) Không có kết quả → thông báo “Không tìm thấy vé phù hợp”
Quy tắc nghiệp vụ
- Cho phép tìm kiếm đồng thời theo nhiều tiêu chí.
- Mã vé là duy nhất và có độ ưu tiên cao nhất khi tìm kiếm.
- Mọi truy vấn tìm kiếm được ghi lại phục vụ kiểm soát và truy vết.
Yêu cầu phi chức năng
- Thời gian trả kết quả < 1 giây
- Giao diện tìm kiếm thân thiện


R3.3: Hủy vé
ID
UC R3.3
Tên ca sử dụng 
Hủy vé
Mô tả 
Admin có quyền hủy vé khi có yêu cầu từ khách hàng. Hệ thống sau đó tự động hoàn ghế về trạng thái trống, xử lý hoàn tiền
Tác nhân
Quản trị viên hệ thống (Admin)
Độ ưu tiên 
Cao
Kích hoạt
Admin Admin chọn vé cần hủy từ danh sách hiển thị và nhấn nút “Hủy vé”
Điều kiện trước
- Vé tồn tại trong cơ sở dữ liệu và đang ở trạng thái “Chờ xác nhận hủy”.
Điều kiện sau
- Vé chuyển sang trạng thái Đã hủy.
- Ghế tương ứng được giải phóng, sẵn sàng bán lại.
- Hệ thống xử lý hoàn tiền và gửi thông báo kết quả đến Admin.
Luồng chính
1. Admin truy cập vào chức năng Quản lý vé tàu.


2. Hệ thống hiển thị giao diện quản lý vé tàu.


3. Admin chọn chức năng “Hủy vé tàu”.


4. Hệ thống hiển thị danh sách các vé chờ xác nhận hủy.


5. Admin chọn vé cần xử lý hủy.


6. Hệ thống hiển thị thông tin chi tiết vé và lý do hủy vé.


7. Admin xem xét lý do và chọn thao tác.
8. Hệ thống thực hiện: Cập nhật trạng thái vé thành “Đã hủy”, hoàn ghế về trạng thái trống, xử lý hoàn tiền (nếu có).
9. Hệ thống hiển thị thông báo “Hủy vé thành công” cho Admin.
10. Admin nhận thông báo kết quả và kết thúc quy trình.
Luồng thay thế
(7a) Admin chọn “Không chấp nhận hủy” hoặc vé không hợp lệ -> Hệ thống hiển thị thông báo “Từ chối hủy vé thành công” và cập nhật trạng thái vé “Không thể hủy”.
Luồng ngoại lệ
Lỗi kết nối CSDL hoặc hệ thống -> Hệ thống hiển thị thông báo lỗi: “Không thể hủy vé, vui lòng thử lại sau.”
Quy tắc nghiệp vụ
- Vé chỉ được hủy trước giờ khởi hành tối thiểu 4 giờ.
- Hủy vé phải giải phóng ghế ngay lập tức để bán lại.
- Ghi lại và lưu thông tin thời điểm hủy vé và lý do hủy phục vụ kiểm soát và truy vết.
Yêu cầu phi chức năng
- Thời gian trả kết quả danh sách vé < 1 giây
- Giao diện tìm kiếm thân thiện


Activity Diagram (bên dưới)

Mô đun: Xem danh sách vé đã mua dành cho Admin



Mô đun: Tìm kiếm vé đã mua dành cho Admin


Mô đun: Hủy vé đã mua dành cho Admin





Use Case Description
UC R5.1. Tạo báo cáo doanh thu

ID
UC- R5.1
Tên ca sử dụng
Tạo báo cáo 
Mô tả 
Cho phép Admin tạo các báo cáo thống kê theo nhiều tiêu chí khác nhau như doanh thu, số lượng vé bán, vé hủy, chuyến tàu hoạt động, tần suất đặt vé theo tuyến. Hệ thống tự động tổng hợp dữ liệu từ các bảng vé, chuyến tàu và thanh toán để tạo báo cáo theo khoảng thời gian (ngày, tháng, năm hoặc tùy chọn).
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Báo cáo – Thống kê” → “Tạo báo cáo” trong giao diện quản trị.
Điều kiện trước
-  Admin đã đăng nhập hợp lệ.
- Dữ liệu vé, chuyến tàu, thanh toán tồn tại trong hệ thống.
- Các giao dịch đã được xác nhận thanh toán hợp lệ.
Điều kiện sau

- Báo cáo được hệ thống tổng hợp và hiển thị thành công.
- Dữ liệu gốc không bị thay đổi.
Luồng chính
1. Admin truy cập chức năng “Tạo báo cáo”.
2. Admin chọn loại báo cáo cần tạo (doanh thu, vé bán, vé hủy, tần suất đặt vé...).
3. Admin chọn thời gian thống kê (ngày, tháng, năm hoặc tùy chọn).
4. Hệ thống truy xuất và tổng hợp dữ liệu từ cơ sở dữ liệu.
5. Hệ thống hiển thị bảng thống kê và biểu đồ tương ứng.
6. Admin có thể chọn “Xuất báo cáo” → chọn định dạng PDF hoặc XLSX.
7. Hệ thống tạo và tải file về máy người dùng.
8. Hệ thống hiển thị thông báo “Báo cáo đã được tạo và xuất thành công.”
Luồng thay thế
2a. Admin không chọn loại báo cáo → Hệ thống yêu cầu chọn loại báo cáo.
3a. Admin không chọn thời gian → Hệ thống yêu cầu nhập khoảng thời gian hợp lệ.
Luồng ngoại lệ 
E1: Không có dữ liệu → Hệ thống hiển thị “Không có dữ liệu trong khoảng thời gian đã chọn.”
E2: Lỗi kết nối cơ sở dữ liệu → Hệ thống hiển thị “Không thể truy cập dữ liệu, vui lòng thử lại sau.”
E3: Lỗi tạo file → Hệ thống hiển thị “Xuất báo cáo thất bại.”
Quy tắc nghiệp vụ
- Chỉ Admin có quyền truy cập chức năng này.
- Báo cáo phải phản ánh chính xác số liệu thanh toán thực tế, đã xác nhận.
- Các thao tác truy xuất, xuất báo cáo đều được ghi log (thời gian, người thực hiện).
Yêu cầu phi chức năng
- Thời gian hiển thị báo cáo ≤ 5 giây.
- Thời gian xuất file ≤ 10 giây.
- Báo cáo phải đảm bảo tính toàn vẹn và bảo mật dữ liệu.
- Giao diện thân thiện, hỗ trợ lọc dữ liệu nâng cao.


UC R5.2. Xem báo cáo

ID
UC- R5.2
Tên ca sử dụng
Xem báo cáo
Mô tả 
Cho phép Admin xem và tải xuống các báo cáo thống kê đã được hệ thống tạo ra. Báo cáo hiển thị dưới dạng bảng và biểu đồ, giúp đánh giá tình hình hoạt động, doanh thu, và tần suất đặt vé. Hệ thống hỗ trợ xuất các báo cáo ra định dạng PDF hoặc Excel để lưu trữ, phân tích và đối chiếu dữ liệu.
Tác nhân: 
Admin
Độ ưu tiên
Trung bình - Cao
Kích hoạt
Admin chọn chức năng “Báo cáo – Thống kê” → “Xem báo cáo” trong giao diện quản trị.
Điều kiện trước
-  Admin đã đăng nhập hợp lệ.
- Đã tồn tại các báo cáo được tạo trong hệ thống.
Điều kiện sau
- Báo cáo được hiển thị hoặc tải xuống thành công.
- Không làm thay đổi dữ liệu gốc.
Luồng chính
1. Admin truy cập chức năng “Xem báo cáo”.
2. Hệ thống hiển thị danh sách các báo cáo có sẵn.
3. Admin chọn báo cáo muốn xem (doanh thu, vé bán, vé hủy…).
4. Hệ thống hiển thị nội dung báo cáo dưới dạng bảng và biểu đồ.
5. Admin có thể chọn “Tải xuống báo cáo” → chọn định dạng PDF hoặc XLSX.
6. Hệ thống tạo và tải file về máy người dùng.
7. Hệ thống hiển thị thông báo “Tải báo cáo thành công.”
Luồng thay thế
2a. Không có báo cáo nào tồn tại → Hệ thống hiển thị “Chưa có báo cáo được tạo.”
5a. Admin chọn “Hủy tải xuống” → Hệ thống quay lại màn hình xem báo cáo.
Luồng ngoại lệ 
-E1: Lỗi truy xuất dữ liệu → Hệ thống hiển thị “Không thể tải nội dung báo cáo.”
- E2: Lỗi kết nối cơ sở dữ liệu → “Lỗi hệ thống, vui lòng thử lại.”
- E3: Lỗi khi xuất file → “Xuất file thất bại.”
Quy tắc nghiệp vụ
- Chỉ Admin có quyền xem và tải báo cáo.
- Báo cáo hiển thị đúng theo dữ liệu đã được tạo, không cho phép chỉnh sửa.
- Hệ thống ghi log thao tác xem/tải báo cáo.
Yêu cầu phi chức năng
- Thời gian tải và hiển thị báo cáo ≤ 5 giây.
- Giao diện trực quan, dễ tra cứu và lọc dữ liệu.
- Dữ liệu báo cáo đảm bảo chính xác, toàn vẹn và bảo mật.
- File xuất tuân thủ định dạng chuẩn (PDF, XLSX).


Use Case đặt vé 



Use case description

ID
R.7
Tên ca sử dụng 
Đặt vé
Mô tả
Khách hàng tìm kiếm chuyến tàu, chọn chỗ ngồi, thêm vé vào giỏ, nhập thông tin, chọn phương thức thanh toán và thanh toán trực tuyến để hoàn tất việc đặt vé. Hệ thống kiểm tra dữ liệu, giữ chỗ tạm thời, xác nhận thanh toán và tạo mã đặt chỗ.
Tác nhân
Khách hàng
Độ ưu tiên 
Cao
Kích hoạt
Khi khách hàng đã mở website
Điều kiện trước
Khách hàng đã truy cập website.
Điều kiện sau
- Nếu thành công: Vé được đặt và thanh toán thành công, hệ thống tạo mã đặt chỗ và gửi thông báo xác nhận.
- Nếu thất bại: Vé không được giữ chỗ hoặc thanh toán bị hủy.
Luồng chính
1. Khách hàng mở giao diện trang chủ.
2. Hệ thống hiển thị giao diện trang chủ.
3. Khách hàng nhập thông tin hành trình (ga đi, ga đến, ngày đi).
4. Hệ thống hiển thị danh sách chuyến tàu phù hợp.
5. Khách hàng chọn chuyến tàu mong muốn.
6. Hệ thống hiển thị thông tin chi tiết chuyến tàu và sơ đồ chỗ ngồi.
7. Khách hàng chọn vé và thêm vào giỏ hàng.
8. Khách hàng tiến hành đặt chỗ.
9. Hệ thống kiểm tra tính khả dụng của vé.
10. Khách hàng chọn phương thức thanh toán và thanh toán trực tuyến.
11. Hệ thống xác nhận thanh toán thành công và hiển thị thông tin vé.
Luồng thay thế
(7a). Khách hàng có thể chọn huỷ chỗ
Luồng ngoại lệ
(11a) Mất kết nối khi gửi yêu cầu thanh toán → Hệ thống hủy giao dịch và giải phóng ghế.
Quy tắc nghiệp vụ
1. Mỗi chỗ chỉ được đặt bởi một khách hàng tại cùng thời điểm.
2. Vé chỉ được xác nhận sau khi thanh toán thành công.
3. Giỏ hàng sẽ tự động xóa sau 15 phút nếu không đặt chỗ.
Yêu cầu phi chức năng
1. Kết quả tìm kiếm hiển thị trong ≤ 3 giây.
2. Giao diện trực quan, hỗ trợ cả desktop và mobile.



Use Case Description – Chức năng R8: Quản lý vé đã mua (User)

UC R8.1 – Xem danh sách vé đã mua
ID
UC–R8.1
Tên ca sử dụng
Xem danh sách vé đã mua
Mô tả
Cho phép người dùng xem toàn bộ vé đã đặt, bao gồm trạng thái (Đã thanh toán, Chờ thanh toán, Đã hủy, Đang hoàn tiền), thông tin chuyến tàu, ghế, và ngày giờ khởi hành.
Tác nhân
Người dùng
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn chức năng “Quản lý vé đã mua” từ giao diện chính.
Điều kiện trước
- Người dùng đã đăng nhập.
 - Có ít nhất một vé trong hệ thống (đã thanh toán).
Điều kiện sau
Danh sách vé được hiển thị, người dùng có thể chọn từng vé để xem chi tiết, tải hoặc yêu cầu trả vé.
Luồng chính
1. Người dùng mở chức năng “Quản lý vé đã mua”.
 2. Hệ thống truy xuất danh sách vé thuộc tài khoản người dùng.
 3. Hệ thống hiển thị thông tin vé: mã đặt chỗ, chuyến tàu, ghế, thời gian, trạng thái, số tiền.
 4. Người dùng chọn vé cần xem chi tiết.
 5. Hệ thống hiển thị thông tin chi tiết vé.
Luồng thay thế
2a. Không có vé nào → Hệ thống hiển thị thông báo “Bạn chưa có vé nào trong hệ thống”.
Luồng ngoại lệ
3a. Lỗi kết nối đến máy chủ cơ sở dữ liệu → Hệ thống hiển thị thông báo “Không thể truy xuất dữ liệu vé. Vui lòng kiểm tra kết nối mạng và thử lại.”
3b. Lỗi phiên đăng nhập hết hạn → Hệ thống yêu cầu người dùng đăng nhập lại để đảm bảo bảo mật.
Quy tắc nghiệp vụ
- Chỉ hiển thị các vé thuộc tài khoản đăng nhập hiện tại.
Yêu cầu phi chức năng
- Thời gian phản hồi khi truy xuất ≤ 3 giây.
 - Giao diện hiển thị trực quan, cho phép lọc theo ngày hoặc trạng thái vé.

UC R8.2 – In/Tải vé điện tử
ID
UC–R8.2
Tên ca sử dụng
In/Tải vé điện tử
Mô tả
Cho phép người dùng tải vé điện tử (e-ticket) sau khi thanh toán thành công. Vé được xuất dưới dạng file PDF.
Tác nhân
Người dùng
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn nút “Tải vé” trong phần chi tiết vé.
Điều kiện trước
- Vé ở trạng thái “Đã thanh toán”.
 - Hệ thống có dữ liệu e-ticket hợp lệ.
Điều kiện sau
- Vé được tải thành công.
 - Hệ thống ghi nhật ký thao tác tải vé của người dùng.
Luồng chính
1. Người dùng mở chi tiết vé đã thanh toán.
 2. Chọn chức năng “In vé”.
 3. Hệ thống tạo file PDF chứa thông tin vé (mã đặt chỗ, chuyến, ghế, QR code).
 4. File vé được hiển thị.
5. Người dùng chọn nút “Tải về.”
6. Hệ thống tải file PDF vé điện tử về máy người dùng.
Luồng thay thế
N/A
Luồng ngoại lệ
3a. Lỗi tạo file PDF → Hệ thống hiển thị thông báo “Không thể tạo vé điện tử. Vui lòng thử lại sau hoặc liên hệ hỗ trợ.”, đồng thời ghi nhận lỗi trong nhật ký hệ thống.
3b. Lỗi mất kết nối mạng hoặc gián đoạn tải file → Hệ thống dừng quá trình tải, hiển thị thông báo “Kết nối bị gián đoạn, vui lòng kiểm tra mạng và thử lại.”
Quy tắc nghiệp vụ
- Vé chỉ được in hoặc tải khi trạng thái là “Đã thanh toán”.
 - Mã vé phải là duy nhất và hợp lệ khi kiểm tra tại ga.
 - Tất cả lần tải/in được ghi nhận để phục vụ đối soát.
Yêu cầu phi chức năng
- Thời gian tạo e-ticket ≤ 10 giây.
 - File PDF hiển thị đúng định dạng, có thể in rõ mã QR.

UC R8.3 – Trả vé
ID
UC–R8.3
Tên ca sử dụng
Trả vé
Mô tả
Cho phép người dùng gửi yêu cầu trả lại vé đã mua. Hệ thống tự động kiểm tra điều kiện trả vé (thời hạn, chính sách hoàn tiền) và nếu hợp lệ, tiến hành hoàn tiền qua cùng phương thức thanh toán ban đầu.
Tác nhân
Người dùng
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn chức năng “Trả vé” trong phần chi tiết vé.
Điều kiện trước
- Vé ở trạng thái “Đã thanh toán”.
 - Thời gian còn lại trước giờ khởi hành đáp ứng quy định (trước ít nhất 4 giờ).
 - Người dùng đăng nhập hợp lệ.
Điều kiện sau
- Nếu hợp lệ: vé được cập nhật trạng thái “Chờ hoàn tiền” hoặc “Đã hoàn tiền”, đồng thời người dùng nhận thông báo qua Email/SMS.
- Nếu không hợp lệ: hệ thống hiển thị lý do từ chối và giữ nguyên trạng thái vé.
Luồng chính
1. Người dùng chọn mục “Vé đã mua”.
2. Chọn vé cần trả và nhấn “Trả vé”.
3. Hệ thống kiểm tra điều kiện trả vé (thời gian, chính sách, trạng thái, phí khấu trừ).
4. Nếu vé đủ điều kiện, hệ thống hiển thị chi tiết hoàn tiền và chi phí khấu trừ (nếu có).
5. Người dùng xác nhận yêu cầu trả vé.
6. Hệ thống tự động hoàn tiền qua cổng thanh toán hoặc ví điện tử.
7. Hệ thống cập nhật trạng thái vé thành “Đã hoàn tiền” và gửi thông báo chi tiết trả vé qua Email/SMS.
Luồng thay thế
3a. Vé không đủ điều kiện trả → Hệ thống hiển thị thông báo “Vé này không được trả do đã quá hạn hoặc không thuộc chính sách hoàn”.
 5a. Người dùng hủy thao tác trước khi xác nhận → Hệ thống giữ nguyên trạng thái vé.
Luồng ngoại lệ
3a. Lỗi khi kiểm tra điều kiện trả vé → Hệ thống hiển thị thông báo: “Không thể kiểm tra điều kiện trả vé. Vui lòng thử lại sau.”
6a. Lỗi kết nối đến cổng thanh toán → Hệ thống lưu yêu cầu ở trạng thái “Chờ hoàn tiền” và hiển thị thông báo: “Hiện tại không thể hoàn tiền ngay do lỗi kết nối.”
Quy tắc nghiệp vụ
- Chỉ chấp nhận trả vé trước giờ khởi hành tối thiểu 4 giờ.
 - Phí hoàn hoặc phí hủy được tính tự động theo chính sách hiện hành.
 - Hoàn tiền phải diễn ra qua cùng phương thức thanh toán ban đầu.
Yêu cầu phi chức năng
- Thời gian kiểm tra điều kiện ≤ 3 giây.
 - Thông báo phải rõ ràng và hướng dẫn người dùng cụ thể nếu từ chối.
 - Đảm bảo tính toàn vẹn dữ liệu và bảo mật thông tin tài chính của người dùng.

 

Use Case Description
UC R5.1. Đăng nhập

ID
UC- R5.1
Tên ca sử dụng
Đăng nhập
Mô tả 
Cho phép người dùng truy cập vào hệ thống bằng tên đăng nhập/email và mật khẩu hợp lệ.
Tác nhân: 
Người dùng
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn chức năng “Đăng nhập” từ giao diện chính
Điều kiện trước
Người dùng đã có tài khoản hợp lệ trong hệ thống.
Điều kiện sau
Người dùng đăng nhập thành công và được chuyển đến trang chính của hệ thống.
Luồng chính
1. Người dùng truy cập giao diện đăng nhập.
2. Nhập tên đăng nhập/email và mật khẩu.
3. Hệ thống kiểm tra thông tin đăng nhập.
4. Nếu hợp lệ, hệ thống cho phép truy cập và hiển thị trang chính.
Luồng thay thế
3a. Nếu thông tin không hợp lệ → Hệ thống thông báo lỗi và yêu cầu nhập lại.
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
Hệ thống phải xác thực chính xác tên đăng nhập và mật khẩu trước khi cho phép truy cập.
Yêu cầu phi chức năng
Thời gian xác thực ≤ 3 giây; giao diện thân thiện, thông báo lỗi rõ ràng, an toàn bảo mật thông tin người dùng.




UC R5.2. Đăng ký

ID
UC- R5.2
Tên ca sử dụng
Đăng ký
Mô tả 
Người dùng mới tạo tài khoản bằng cách nhập thông tin cá nhân để sử dụng hệ thống.
Tác nhân: 
Người dùng mới
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn chức năng “Đăng ký” từ giao diện chính
Điều kiện trước
Người dùng chưa có tài khoản trên hệ thống.
Điều kiện sau
Tài khoản được tạo và kích hoạt thành công, người dùng có thể đăng nhập.
Luồng chính
1. Người dùng truy cập giao diện đăng ký.
2. Nhập thông tin cá nhân (họ tên, email, số điện thoại, mật khẩu).
3. Hệ thống kiểm tra thông tin hợp lệ và trùng lặp.
4. Hệ thống lưu trữ thông tin và kích hoạt tài khoản.
5. Hiển thị thông báo đăng ký thành công.
Luồng thay thế
3a. Email hoặc số điện thoại đã tồn tại → Hệ thống thông báo lỗi.
3b. Thông tin không hợp lệ → Yêu cầu nhập lại.
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
Email và số điện thoại phải là duy nhất; mật khẩu tối thiểu 8 ký tự, bao gồm ký tự đặc biệt.
Yêu cầu phi chức năng
Bảo mật thông tin cá nhân bằng mã hóa; phản hồi đăng ký trong vòng 5 giây.




UC R5.3. Đăng xuất

ID
UC- R5.3
Tên ca sử dụng
Đăng xuất
Mô tả 
Cho phép người dùng thoát khỏi hệ thống an toàn, kết thúc phiên làm việc.
Tác nhân: 
Người dùng
Độ ưu tiên
Cao
Kích hoạt
Người dùng chọn chức năng “Đăng xuất” trong giao diện hệ thống.
Điều kiện trước
Người dùng đang đăng nhập trong hệ thống.
Điều kiện sau
Phiên làm việc kết thúc, người dùng trở về giao diện đăng nhập.
Luồng chính
1. Người dùng chọn “Đăng xuất”.
2. Hệ thống xác nhận yêu cầu.
3. Hệ thống chấm dứt phiên làm việc và hiển thị màn hình trang chủ công khai.
Luồng thay thế
N/A
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
Mọi phiên hoạt động phải được chấm dứt hoàn toàn khi đăng xuất để tránh rò rỉ dữ liệu.
Yêu cầu phi chức năng
Hệ thống đảm bảo an toàn thông tin, thời gian phản hồi ≤ 2 giây.






Use Case Description
UC R6.1. Xem tài khoản người dùng

ID
UC- R6.1
Tên ca sử dụng
Xem tài khoản người dùng
Mô tả 
Cho phép Admin xem danh sách toàn bộ tài khoản người dùng trong hệ thống.
Thông tin hiển thị bao gồm các dữ liệu cơ bản như: mã người dùng, họ tên, email, số điện thoại, và trạng thái hoạt động của tài khoản (đang hoạt động, bị khóa, đã xóa,...).
Tính năng giúp Admin dễ dàng giám sát và quản lý người dùng hiệu quả.
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Xem danh sách người dùng” trong giao diện quản lý hệ thống.
Điều kiện trước
- Admin đã đăng nhập hợp lệ vào hệ thống.
- Dữ liệu người dùng tồn tại trong cơ sở dữ liệu.
Điều kiện sau
Danh sách tài khoản tìm được được hiển thị hoặc hệ thống thông báo không tìm thấy tài khoản.


Admin có thể chọn xem chi tiết tài khoản nếu tồn tại.


Luồng chính
Admin chọn chức năng Quản lý người dùng.
Hệ thống hiển thị giao diện danh sách người dùng.
Admin nhập thông tin tài khoản cần tìm (mã, tên hoặc số điện thoại).
Hệ thống thực hiện kiểm tra và tìm kiếm thông tin người dùng.
Hệ thống hiển thị danh sách kết quả tìm kiếm.
Admin chọn một tài khoản cụ thể trong danh sách.
Hệ thống hiển thị thông tin chi tiết tài khoản.
Luồng thay thế
Nếu không tìm thấy thông tin tài khoản → Hệ thống hiển thị thông báo “Tài khoản không tồn tại.” và kết thúc ca sử dụng.
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
Chỉ Admin mới có quyền tra cứu và xem thông tin người dùng.
Hệ thống không hiển thị thông tin nhạy cảm như mật khẩu hoặc mã xác thực.
Mọi thao tác truy vấn thông tin người dùng đều phải được ghi log phục vụ kiểm tra và bảo mật.
Yêu cầu phi chức năng
Thời gian phản hồi khi tìm kiếm tài khoản ≤ 3 giây.
Giao diện hiển thị dễ quan sát và thuận tiện thao tác.
Dữ liệu truyền tải phải đảm bảo bảo mật, không rò rỉ hoặc thay đổi trong quá trình xử lý.


UC R6.2. Xóa tài khoản người dùng

ID
UC- R6.2
Tên ca sử dụng
Xóa tài khoản người dùng
Mô tả 
Cho phép Admin thực hiện xóa tài khoản người dùng trong các trường hợp: người dùng vi phạm quy định, tài khoản không còn hoạt động, hoặc khi người dùng gửi yêu cầu xóa tài khoản.
Hệ thống sẽ đảm bảo việc xóa tài khoản tuân thủ quy định về bảo mật và lưu trữ dữ liệu.
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Xóa tài khoản” trong giao diện quản lý người dùng.
Điều kiện trước
- Admin đã đăng nhập hợp lệ.
- Tài khoản người dùng tồn tại trong hệ thống.
Điều kiện sau
- Tài khoản bị xóa khỏi hệ thống, không thể đăng nhập hoặc truy cập dữ liệu.
- Dữ liệu liên quan được xử lý hoặc ẩn theo chính sách bảo mật.
Luồng chính
Admin mở danh sách người dùng.
Admin chọn tài khoản cần xóa.
Hệ thống hiển thị thông tin chi tiết và yêu cầu xác nhận.
Admin xác nhận “Xóa tài khoản”.
Hệ thống thực hiện xóa tài khoản và thông báo “Xóa thành công”.
Luồng thay thế
3a. Admin chọn “Hủy thao tác” → Hệ thống quay lại danh sách người dùng, không thay đổi dữ liệu.
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
- Chỉ Admin có quyền xóa tài khoản người dùng.
- Mọi thao tác xóa phải được ghi log trong hệ thống.
- Tài khoản bị xóa không thể khôi phục nếu không có bản sao lưu dữ liệu.
Yêu cầu phi chức năng
- Hệ thống đảm bảo tính toàn vẹn dữ liệu khi xóa.
- Thời gian phản hồi ≤ 5 giây.
- Mọi dữ liệu cá nhân phải được xử lý theo quy định bảo mật (VD: ẩn danh, xóa vĩnh viễn hoặc lưu trữ tạm thời).


UC R6.3. Khóa/ Mở tài khoản người dùng

ID
UC- R6.3
Tên ca sử dụng
Khóa/Mở tài khoản người dùng
Mô tả 
Cho phép Admin tạm thời khóa tài khoản của người dùng khi phát hiện hành vi gian lận, vi phạm chính sách, hoặc theo yêu cầu từ bộ phận quản lý.
Khi người dùng đã khắc phục vi phạm hoặc được chấp thuận, Admin có thể mở khóa để khôi phục quyền truy cập của tài khoản.
Tác nhân: 
Admin
Độ ưu tiên
Cao
Kích hoạt
Admin chọn chức năng “Khóa/Mở tài khoản” trong giao diện quản lý người dùng.
Điều kiện trước
Admin đã đăng nhập.
Tài khoản người dùng tồn tại trong hệ thống.
Điều kiện sau
Trạng thái tài khoản được cập nhật thành “Khóa” hoặc “Hoạt động” tùy theo thao tác.
Luồng chính
Admin mở danh sách người dùng.
Admin chọn tài khoản cần thay đổi trạng thái.
Hệ thống hiển thị trạng thái hiện tại và các tùy chọn “Khóa” hoặc “Mở khóa”.
Admin chọn thao tác mong muốn.
Hệ thống cập nhật trạng thái tài khoản và thông báo “Thành công”.
Luồng thay thế
2a. Admin chọn “Hủy” → Hệ thống giữ nguyên trạng thái tài khoản.
Luồng ngoại lệ 
N/A
Quy tắc nghiệp vụ
- Chỉ Admin mới có quyền khóa hoặc mở khóa tài khoản người dùng.
- Khi tài khoản bị khóa, người dùng không thể đăng nhập hoặc thực hiện giao dịch.
Yêu cầu phi chức năng
- Thời gian cập nhật trạng thái ≤ 2 giây.
- Hệ thống đảm bảo không mất mát hoặc sai lệch dữ liệu khi thay đổi trạng thái.
- Đảm bảo an toàn truy cập và bảo mật tài khoản người dùng.


