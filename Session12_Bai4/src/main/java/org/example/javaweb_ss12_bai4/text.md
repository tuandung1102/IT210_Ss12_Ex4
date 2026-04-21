# Phân tích cấu hình mặc định trong Spring Boot

## 1. Spring Boot quản lý cấu hình mặc định như thế nào?

Spring Boot sử dụng cơ chế **Auto-configuration** để tự động cấu hình các giá trị mặc định (default properties) cho ứng dụng.

Các cấu hình này được load theo thứ tự ưu tiên:

1. application.properties / application.yml
2. Environment variables
3. Default configuration của Spring Boot

Spring Boot sẽ tự động áp dụng các giá trị mặc định nếu chúng ta không cấu hình lại.

## 2. Có thể tìm danh sách cấu hình ở đâu?

Danh sách đầy đủ các cấu hình có thể tìm tại:

- Tài liệu chính thức của Spring Boot:
  https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html

- Hoặc trong IDE (IntelliJ):
  gõ "server." sẽ gợi ý các cấu hình có sẵn

## 3. Kết luận

=> Spring Boot giúp lập trình viên không cần cấu hình thủ công,
nhưng vẫn cho phép override dễ dàng thông qua application.properties.