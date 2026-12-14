FISH FARM – HỆ THỐNG QUẢN LÝ NUÔI THỦY SẢN

1. Giới thiệu dự án

Tên dự án: Fish Farm – Hệ thống quản lý nuôi thủy sản.

Mục tiêu: Xây dựng hệ thống quản lý hoạt động nuôi thủy sản thông qua Website và ứng dụng Android, sử dụng chung một Backend và cơ sở dữ liệu MongoDB.

Công nghệ sử dụng:

Backend: NodeJS, ExpressJS.

Cơ sở dữ liệu: MongoDB.

Giao tiếp dữ liệu: RESTful API.

Website: HTML, CSS, JavaScript (sẽ xác định framework phù hợp khi triển khai).

Android: React Native (Expo).

Công cụ kiểm thử API: Postman.

Quản lý mã nguồn: GitHub.

2. Mô tả bài toán

2.1. Vấn đề thực tế

Trong hoạt động nuôi thủy sản, người quản lý cần theo dõi nhiều thông tin như ao nuôi, đàn giống, lượng thức ăn, chất lượng môi trường nước, sự cố và sản lượng thu hoạch.

Nếu quản lý bằng sổ sách hoặc ghi chép riêng lẻ, việc tổng hợp dữ liệu, theo dõi tình trạng ao và kiểm soát quá trình nuôi sẽ gặp nhiều khó khăn.

Vì vậy, dự án Fish Farm được xây dựng nhằm hỗ trợ số hóa và quản lý tập trung các hoạt động nuôi thủy sản.

2.2. Đối tượng sử dụng

Người quản trị: Quản lý tài khoản và phân quyền sử dụng hệ thống.

Người quản lý trang trại: Quản lý ao nuôi, đàn giống, thức ăn, theo dõi nhật ký và thu hoạch.

Nhân viên: Ghi nhận số liệu môi trường, lượng thức ăn, sự cố và sản lượng thu hoạch thông qua ứng dụng Android.

2.3. Lợi ích

Quản lý thông tin ao nuôi tập trung.

Theo dõi tình trạng đàn thủy sản.

Kiểm soát lượng thức ăn sử dụng.

Lưu trữ lịch sử đo môi trường nước.

Ghi nhận và theo dõi sự cố.

Quản lý quá trình thu hoạch.

Giúp người quản lý theo dõi hoạt động trang trại thuận tiện hơn.

3. Xác định vai trò người dùng

3.1. Người quản trị (Admin)

Đăng nhập hệ thống.

Quản lý tài khoản người dùng.

Phân quyền người dùng.

Quản lý thông tin chung của hệ thống.

3.2. Người quản lý (Manager)

Xem bảng điều khiển tổng quan.

Thêm, sửa, xóa và xem thông tin ao nuôi.

Quản lý đàn giống.

Quản lý loại thức ăn và kho thức ăn.

Theo dõi nhật ký cho ăn.

Xem nhật ký môi trường nước.

Theo dõi sự cố tại ao.

Quản lý hoạt động thu hoạch.

Xem báo cáo và thống kê.

3.3. Nhân viên (Staff)

Đăng nhập ứng dụng Android.

Xem danh sách ao được phân công.

Ghi nhận số đo môi trường nước.

Ghi nhận lượng thức ăn đã sử dụng.

Báo cáo sự cố.

Ghi nhận sản lượng thu hoạch.

Xem lại lịch sử ghi nhận của bản thân.

4. Mô tả luồng hoạt động của hệ thống

4.1. Luồng quản lý ao nuôi

Người quản lý đăng nhập Website.

Người quản lý tạo thông tin ao nuôi.

Backend tiếp nhận và kiểm tra dữ liệu.

MongoDB lưu thông tin ao.

Website hiển thị danh sách ao nuôi.

4.2. Luồng ghi nhận môi trường

Nhân viên đăng nhập ứng dụng Android.

Nhân viên chọn ao nuôi được phân công.

Nhân viên nhập nhiệt độ, pH và oxy hòa tan.

Android gửi dữ liệu đến REST API.

Backend kiểm tra và lưu dữ liệu vào MongoDB.

Người quản lý xem nhật ký môi trường trên Website.

4.3. Luồng ghi nhận thức ăn

Nhân viên chọn ao nuôi.

Nhân viên chọn loại thức ăn.

Nhập số lượng thức ăn đã sử dụng.

Android gửi dữ liệu đến Backend.

Backend lưu nhật ký cho ăn.

Người quản lý theo dõi lượng thức ăn trên Website.

4.4. Luồng báo cáo sự cố

Nhân viên phát hiện sự cố tại ao.

Nhân viên nhập nội dung, mức độ và hình ảnh minh chứng nếu có.

Backend tiếp nhận và lưu báo cáo.

Người quản lý xem thông tin sự cố trên Website.

Người quản lý cập nhật trạng thái xử lý.

4.5. Luồng thu hoạch

Nhân viên ghi nhận hoạt động thu hoạch tại ao.

Nhân viên nhập ngày thu hoạch, sản lượng và ghi chú.

Backend kiểm tra và lưu thông tin.

Người quản lý xem và quản lý dữ liệu thu hoạch trên Website.

5. Xác định chức năng hệ thống

5.1. Chức năng Website

STT

Chức năng

Mô tả

1

Đăng nhập

Xác thực tài khoản

2

Dashboard

Thống kê tổng quan trang trại

3

Quản lý ao nuôi

Thêm, sửa, xóa, xem ao

4

Quản lý đàn giống

Theo dõi loài, số lượng và ngày thả

5

Quản lý thức ăn

Quản lý loại thức ăn và tồn kho

6

Nhật ký cho ăn

Theo dõi lượng thức ăn

7

Nhật ký môi trường

Xem các chỉ số môi trường

8

Quản lý sự cố

Xem và cập nhật trạng thái xử lý

9

Quản lý thu hoạch

Theo dõi sản lượng thu hoạch

10

Báo cáo thống kê

Tổng hợp dữ liệu hoạt động

11

Quản lý nhân viên

Quản lý tài khoản và phân công ao

5.2. Chức năng Android

STT

Chức năng

Mô tả

1

Đăng nhập

Nhân viên đăng nhập

2

Danh sách ao

Xem các ao được phân công

3

Chi tiết ao

Xem thông tin ao nuôi

4

Ghi nhận môi trường

Nhập các chỉ số đo thủ công

5

Ghi nhận thức ăn

Nhập loại và lượng thức ăn

6

Báo cáo sự cố

Gửi thông tin sự cố

7

Ghi nhận thu hoạch

Nhập sản lượng thu hoạch

8

Lịch sử ghi nhận

Xem các dữ liệu đã gửi

9

Tài khoản

Xem thông tin cá nhân và đăng xuất

Hai ứng dụng có chức năng bổ trợ nhau. Website phục vụ công tác quản lý và thống kê, Android phục vụ việc ghi nhận dữ liệu trực tiếp tại ao nuôi.
