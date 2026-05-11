Phần 1 - Phân tích: Tại sao spring-boot-starter-web được gọi là một "Starter"?
1. Khái niệm "Starter":
   Trong Spring Boot, Starter là một tập hợp các mô-tả phụ thuộc (dependency descriptors) tiện lợi. Thay vì phải đi tìm và copy-paste hàng chục dòng cấu hình thư viện vào file build.gradle, ní chỉ cần khai báo một "Starter" duy nhất. Nó đóng vai trò như một "Combo trọn gói", giúp tự động kéo về tất cả các thư viện cần thiết để chạy một loại ứng dụng cụ thể.

2. Nó giúp chúng ta không phải khai báo những thư viện nhỏ lẻ nào?
   Nếu không có spring-boot-starter-web, ní sẽ phải tự tay quản lý phiên bản và khai báo các thư viện "cốt cán" sau:

Spring MVC: Các thư viện nền tảng như spring-web và spring-webmvc để xử lý các request HTTP.

Embedded Tomcat: Thư viện tomcat-embed-core để ứng dụng có thể tự chạy như một file JAR mà không cần cài thêm Web Server rời.

Jackson: Thư viện jackson-databind để tự động chuyển đổi dữ liệu qua lại giữa Java Object và JSON (rất quan trọng cho RESTful API).

Validation: Các thư viện kiểm tra dữ liệu đầu vào.

Logging: Mặc định đi kèm spring-boot-starter-logging để ghi log hệ thống.