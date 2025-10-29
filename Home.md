**# Báo cáo những gì đã học được**

# **08/09/2025 - Setup Source & Docker**
- Mục tiêu: Chạy được app lên trang chủ (PHP + MySQL + phpMyAdmin)
- Các file thực hiện: docker-compose.yml, docker/php/Dockerfile, src/config/web.php, src/config/db.php.
  - docker-compose.yml: Cấu hình 3 dịch vụ PHP, MySQL và phpMyAdmin
  - Dockerfile: Cài phiên bản PHP-cli 7.4
   - db.php: Cấu hình DSN, username, password cho database của dự án
  - web.php: Cấu hình chính của yii2 trong project

# **09/09/2025 - Auth Controller - Login/Logout**
- Mục tiêu: Cấu hình user session, loginUrl, triển khai chức năng đăng nhập/ đăng xuất.
- Các file thực hiện: src/config/web.php, src/controllers/AuthController.php, src/models/forms/LoginForm.php, src/views/auth/login.php
- src/config/web.php
  - user: identityClass=app\models\User, loginUrl=['auth/login']: Khi truy cập action yêu cầu đăng nhập mà chưa có phiên đăng nhập sẽ chuyển về url auth/login này.
- src/controllers/AuthController.php
  - Kế thừa yii\rest\Controller nhưng set `Response::FORMAT_HTML` để render view.
  - actionLogin: tạo LoginForm, gọi login, thành công thì redirect sang trang quản lý (/admin/users), thất bại thì render lại view kèm lỗi.
  - actionLogout: Logout rồi redirect về /auth/login.
- src/models/forms/LoginForm.php
  - Tách ra LoginForm là để tránh logic AuthController trở nên phức tạp.
  - Tận dụng rules để tự động hiển thị lỗi theo field trong ActiveForm.
- src/views/auth/login.php
  - Dùng widget ActiveForm để bind dữ liệu kết hợp LoginForm hiển thị lỗi theo trường.
  - Dùng Url::to(['/auth/login']) để sinh URL action theo urlManager.

# **10/09/2025 - Auth Controller - Register**
- Mục tiêu: Triển khai chức năng đăng ký.
- Các file thực hiện: src/controllers/AuthController.php, src/views/auth/register.php, model User xử lý mã hoá mật khẩu.
- src/controllers/AuthController.php
  - actionRegister: Tận dụng action create trong user model để triển khai chức năng đăng ký. Nếu thành công thì redirect về /auth/login
- src/views/auth/register.php
  - Dùng widget ActiveForm để bind dữ liệu kết hợp rules trong User hiển thị lỗi theo trường.
  - Dùng Url::to(['/auth/register']) để sinh URL action theo urlManager.
- model User xử lý Encryption mật khẩu
  - Viết thêm hàm beforeSave để trước khi lưu dữ liệu xuống sẽ mã hoá password.

# **11/09/2025 - UserController**
- Mục tiêu: CRUD  quản lý người dùng (extends ActiveController).
- Các file thực hiện: src/controllers/UserController.php, src/config/web.php
- src/controllers/UserController.php
  - Viết REST API theo actions của PHP.
  - Tuỳ chỉnh lại action index để có phân trang, sắp xếp và lọc theo các fields.
- src/config/web.php
  - Cấu hình URL Manager cho REST API
  - urlManager.rules REST: `yii\rest\UrlRule` cho controller `user`, tokens `{id}` = số.

# **12/09/2025 - UserWebController**
- Mục tiêu: CRUD quản lý người dùng (extends Controller).
- Các file thực hiện: src/controllers/UserWebController.php, src/config/web.php
- src/controllers/UserWebController.php
  - Dùng behaviors yêu cầu đăng nhập cho toàn bộ action.
  - actionIndex(): khởi tạo UserSearch, gọi $searchModel->search(queryParams) trả ActiveDataProvider cho GridView.
  - actionView($id): hiển thị chi tiết user.
  - actionCreate(): tạo User (scenario create), Sau khi tạo user xong thì redirect sang view để xem thông tin chi tiết
  - actionUpdate($id): Tương tự với tạo User
  - actionDelete($id): Xoá user xong thì redirect sang index
- src/config/web.php
  - urlManager.rules:
  - admin/users → user-web/index
  - admin/users/create → user-web/create
  - admin/users/<id:\d+> → user-web/view
  - admin/users/<id:\d+>/update → user-web/update
  - admin/users/<id:\d+>/delete → user-web/delete

# **13/09/2025 - User UI**
- Mục tiêu: Hoàn thành giao diện quản lý người dùng.
- Các file thực hiện: src/views/user-web/*
- src/views/user-web/*
  - index: Dùng widget GridView để hiển thị bảng dữ liệu từ dataProvider với ActionColumn (View, Update, Delete) và Nút Create User.
  - _form: Tạo form để dùng chung cho create và update.
  - create/ update: render _form để dùng
  - view: Dùng widget DetailView để hiện thị chi tiết thông tin người dùng

# **15/09/2025 - Viết báo cáo cho ngày 8-13**
- Mục tiêu: Hoàn thành viết báo cáo cho ngày 8-13.

# **16/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về framework Yii2 (Gii,...)
- Kết quả: Đã tìm hiểu phần Application Structure, Handling Request, Key Concept

# **17/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về Working With Databases, Getting Data Form Users
- Kết quả: 
  - Đã tìm hiểu phần Working With Databases (Database Access Object, Query Builder, Active Record,Migrations)
  - Đã tìm hiểu phần Getting Data Form Users (Creating Forms, Validating Input)

# **18/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về Getting Data Form, Security và Caching
- Kết quả: 
  - Đã tìm hiểu phần Getting Data Form Users (Uploading Files, Getting Data for Multiple Models)
  - Đã tìm hiểu phần Security (Authentication, Authorization, Auth Clients, Best Practices)
  - Đã tìm hiểu phần Caching (Caching Overview, Data Caching, Fragment Caching, Page Caching)

# **19/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về RESTful Web Services, Widgets
- Kết quả: 
  - Đã tìm hiểu phần RESTful Web Services (Controller, Routing, Authentication, Error Handling)
  - Đã tìm hiểu phần Widgets (GridView, ListView, DetailView, ActiveForm)

# **20/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về  Widgets, Testing, Anh Nguyên Training quy trình làm việc
- Kết quả:
  - Đã tìm hiểu phần Widgets (Menu, LinkPager, LinkSorter)
  - Đã tìm hiểu phần Testing (Unit Tests, Fixtures)
  - Note lại quy trình làm việc được anh Nguyên hướng dẫn

# **22/09/2025 - Setup dự án & Tìm hiểu source code**
- Công việc: Setup dự án và chạy dự án thành công

# **23/09/2025 - Tìm hiểu source code**
- Công việc: Đọc file config/web.php và xem router các module. 

# **24/09/2025 - Tìm hiểu source code**
- Công việc: Học cách sử dụng DomainConst.php kết hợp i18n.

# **25/09/2025 - Xin nghỉ** 

# **26/09/2025 - Tìm hiểu source code**
- Công việc: Đọc các model report AccountMoneyDailyReportModel, AccountMoneyDetailReportModel, AnalyticAccountingReportModel) 

# **27/09/2025 - Tìm hiểu source code**
- Công việc: Tìm hiểu ReportModel hoạt động như nào

# **29/09/2025 - Tìm hiểu source code**
- Công việc: Đọc hai model report AnalyticElectronicLedgerReportMobileModel, AnalyticElectronicLedgerReportModel

# **30/09/2025 - Tìm hiểu source code**
- Công việc: 
  - Tiếp tục đọc AnalyticElectronicLedgerReportMobileModel 
  - AdminRoles: quyền theo vai trò (ROLES_CONFIRM_ARRAY), 
  - UI mobile, i18n, tìm hiểu ledger.

# **01/10/2025 - Tìm hiểu source code**
- Công việc:
  - Tiếp tục đọc AnalyticElectronicLedgerReportMobileModel 
  - Nắm cách dùng các hằng số (trạng thái, phân loại bệnh nhân, summary, trạng thái xác nhận) 
  - Các thuộc tính đáng chú ý, cấu hình nhãn i18n 
  - Bộ khóa lọc và dữ liệu filter

# **02/10/2025 - Tìm hiểu source code**
- Công việc:
  - Tiếp tục đọc AnalyticElectronicLedgerReportMobileModel 
  - Đọc về phần DataProvider và xem dữ liệu trả như thế nào 
  - Xem tổng hợp theo ngày và tháng

# **03/10/2025 - Tìm hiểu source code**
- Công việc: Thực hành viết lại report theo ngày và tháng

# **04/10/2025 - Xin nghỉ**

# **06/10/2025 - Xin nghỉ**

# **07/10/2025 - Tìm hiểu source code**
- Công việc: Xem thêm về các dạng report khác

# **08/10/2025 - Đọc todo issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02

# **09/10/2025 - issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Coding

# **10/10/2025 - issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Coding

# **11/10/2025 - issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Coding

# **13/10/2025 - issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lại theo review

# **14/10/2025 - issue 3421**
- Công việc: #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lỗi docker, local

# **15/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lại theo review
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Đọc ToDo

# **16/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lại theo review
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Đọc ToDo

# **17/10/2025 - issue 3421**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lại theo review

# **18/10/2025 - issue 3421**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lỗi mirgrate dữ liệu

# **20/10/2025 - issue 3421**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lỗi mirgrate dữ liệu

# **21/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Đợi Review
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **22/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Sửa lại theo review
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **23/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Fix Conflict
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding


# **24/10/2025 - issue 3421,3422**
- Công việc: 
  - #3421 - [cod][erp][nkvm] P0901 - Report 1.02 - Hoàn thành
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **25/10/2025 - issue 3422**
- Công việc: 
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **27/10/2025 - issue 3422**
- Công việc: 
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **28/10/2025 - issue 3422**
- Công việc: 
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding

# **29/10/2025 - issue 3422**
- Công việc: 
  - #3422 - [cod][erp][nkvm] P0901 - Report 1.03 - Coding