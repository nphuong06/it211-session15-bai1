# Phân tích logic

## Câu hỏi

Mặc dù đã có Spring Security, tại sao tài khoản `user` (không phải ADMIN) vẫn có thể truy cập được `/admin/orders` sau
khi đăng nhập?

## Nguyên nhân gốc rễ

Nguyên nhân không nằm ở quá trình Authentication (xác thực đăng nhập), mà nằm ở phần Authorization (phân quyền truy
cập).

Trong cấu hình `SecurityFilterChain` hiện tại, endpoint `/admin/orders` chưa được cấu hình yêu cầu quyền `ADMIN`, hoặc
đang bị cho phép truy cập bởi mọi người dùng đã đăng nhập.

Ví dụ cấu hình sai:

```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/login", "/register").permitAll()
    .anyRequest().authenticated()
);
```

Với cấu hình trên:

- Người dùng chỉ cần đăng nhập thành công là có thể truy cập mọi endpoint.
- Spring Security chỉ kiểm tra người dùng đã được xác thực hay chưa.
- Không kiểm tra vai trò (Role) của người dùng.
- Do đó tài khoản `user` vẫn truy cập được `/admin/orders`.

## Cách cấu hình đúng

Cần chỉ định rõ endpoint dành cho ADMIN:

```java
http.authorizeHttpRequests(auth ->auth
        .

requestMatchers("/admin/**").

hasRole("ADMIN")
    .

requestMatchers("/login","/register").

permitAll()
    .

anyRequest().

authenticated()
);
```

Hoặc:

```java
.requestMatchers("/admin/orders").hasRole("ADMIN")
```

## Kết luận

Tài khoản `user` vẫn truy cập được `/admin/orders` vì cấu hình `SecurityFilterChain` hiện tại chỉ yêu cầu người dùng
đăng nhập (`authenticated()`), nhưng chưa áp dụng cơ chế phân quyền (`hasRole("ADMIN")`) cho endpoint quản trị. Do đó
Spring Security xác thực thành công và cho phép truy cập mà không kiểm tra vai trò ADMIN.