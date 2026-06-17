# Phân tích bảo mật SmartRetail Hub

## Phần 1: Giải thích tại sao endpoint `/products` có thể truy cập không cần đăng nhập

### 1. Nguyên nhân gốc rễ

Trong ứng dụng Spring Boot hiện tại, endpoint `/products` có thể truy cập công khai vì các lý do sau:

#### a) Thiếu dependency Spring Security
- Project hiện tại **không có** dependency `spring-boot-starter-security` trong `build.gradle`
- Spring Boot mặc định không áp dụng bất kỳ cơ chế bảo mật nào khi không có Security starter
- Không có security filter chain nào được cấu hình để chặn hoặc kiểm soát request

#### b) Không có Security Filter Chain
- Spring Security hoạt động dựa trên chuỗi các Filter (Security Filter Chain)
- Khi không có Spring Security, request đi trực tiếp từ DispatcherServlet đến Controller mà không qua bước xác thực
- Không có `AuthenticationManager` để kiểm tra thông tin đăng nhập

#### c) Thiếu cấu hình authorization
- Không có quy tắc nào định nghĩa endpoint nào cần bảo vệ
- Không có phân quyền (authorization) cho các URL pattern

### 2. Luồng request hiện tại

```
Client Request → DispatcherServlet → ProductController → Response
```

→ Không có bước xác thực (authentication) nào được thực hiện.

### 3. Giải pháp

Cần tích hợp Spring Security để:
- Thêm `spring-boot-starter-security` dependency
- Cấu hình Security Filter Chain yêu cầu authentication cho các endpoint
- Cấu hình user và password trong `application.properties`
