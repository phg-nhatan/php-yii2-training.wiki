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
  - Đã tìm hiểu phần Working With Databases:
  + Database Access Object
  + Query Builder
  + Active Record
  + Migrations
  - Getting Data Form Users:
  + Database Access Object
  + Query Builder
  + Active Record
  + Migrations 

# **16/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về framework Yii2 (Gii,...)
- Kết quả: Đã tìm hiểu phần Application Structure, Handling Request, Key Concept

# **16/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về framework Yii2 (Gii,...)
- Kết quả: Đã tìm hiểu phần Application Structure, Handling Request, Key Concept

# **16/09/2025 - Framework Yii2**
- Mục tiêu: Tìm hiểu thêm về framework Yii2 (Gii,...)
- Kết quả: Đã tìm hiểu phần Application Structure, Handling Request, Key Concept
