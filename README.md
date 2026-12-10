# Project VD1 — Đăng Nhập Cơ Bản Với Spring Security 7, MapStruct & Thymeleaf Thuần

> **Phạm vi bài tập (Ví dụ 1):** Xây dựng chức năng đăng nhập cơ bản bằng Email, phân quyền `ADMIN` / `USER`, hiển thị thông tin người dùng tại `header.html` bằng Thymeleaf thuần (`th:fragment`, `th:replace`), **không sử dụng** `thymeleaf-layout-dialect`. Kết nối SQL Server database `webst4`.

---

## 1. Thiết Kế Cơ Sở Dữ Liệu (`webst4` — SQL Server)

### Sơ đồ quan hệ (ER Diagram)
```mermaid
erDiagram
    ROLES ||--o{ USERS : "has"
    ROLES {
        bigint id PK "IDENTITY"
        varchar name UK "NOT NULL (USER, ADMIN)"
    }
    USERS {
        bigint id PK "IDENTITY"
        varchar email UK "NOT NULL"
        varchar password "NOT NULL (BCrypt)"
        nvarchar full_name "NOT NULL"
        bit enabled "NOT NULL"
        datetime2 created_at "NOT NULL"
        bigint role_id FK "NOT NULL -> roles(id)"
    }
```

### Chi tiết các bảng

#### Bảng `roles`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã định danh vai trò |
| `name` | `VARCHAR(30)` | `NOT NULL`, `UNIQUE` | Tên vai trò (`USER`, `ADMIN`) |

#### Bảng `users`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã định danh người dùng |
| `email` | `VARCHAR(120)` | `NOT NULL`, `UNIQUE` | Email dùng để đăng nhập |
| `password` | `VARCHAR(150)` | `NOT NULL` | Mật khẩu đã mã hóa bằng `BCryptPasswordEncoder` |
| `full_name` | `NVARCHAR(120)` | `NOT NULL` | Họ và tên hiển thị |
| `enabled` | `BIT` | `NOT NULL` | Trạng thái kích hoạt tài khoản (`true` / `false`) |
| `created_at` | `DATETIME2` | `NOT NULL` | Thời điểm tạo tài khoản |
| `role_id` | `BIGINT` | `FOREIGN KEY` -> `roles(id)`, `NOT NULL` | Khóa ngoại tham chiếu vai trò (`@ManyToOne`) |

---

## 2. Cấu Trúc Thư Mục

```text
project-vd1/
├── .env                                    # Biến môi trường kết nối DB webst4 & SERVER_PORT
├── .gitignore                              # Loại trừ .env, target/, IDE files
├── pom.xml                                 # Maven: Spring Boot 4.2.0 (Java 21 LTS), MapStruct 1.6.3, Lombok
├── README.md                               # Báo cáo thiết kế & checklist chức năng
└── src/main/
    ├── java/vn/iotstar/
    │   ├── ProjectVd1Application.java        # Entry point Spring Boot
    │   ├── config/
    │   │   ├── BrowserLauncher.java        # Tự động mở trình duyệt khi app khởi động xong
    │   │   ├── DataInitializer.java        # CommandLineRunner seed roles & admin mẫu
    │   │   ├── EncodingConfig.java         # CharacterEncodingFilter UTF-8
    │   │   └── SecurityConfig.java         # Cấu hình Spring Security 7 (BCrypt, formLogin, logout)
    │   ├── controller/
    │   │   ├── AuthController.java         # GET /login, GET /access-denied
    │   │   └── HomeController.java         # GET /, GET /dashboard
    │   ├── dto/
    │   │   ├── LoginDTO.java               # DTO form đăng nhập (email, password)
    │   │   └── UserDTO.java                # DTO người dùng
    │   ├── entity/
    │   │   ├── Role.java                   # Entity bảng roles
    │   │   └── User.java                   # Entity bảng users
    │   ├── mapper/
    │   │   └── UserMapper.java             # MapStruct mapper User <-> UserDTO
    │   ├── repository/
    │   │   ├── RoleRepository.java         # Truy vấn bảng roles
    │   │   └── UserRepository.java         # Truy vấn bảng users (findByEmailWithRole)
    │   └── security/
    │       └── CustomUserDetailsService.java # Xác thực người dùng qua Email + Role
    └── resources/
        ├── application.properties          # Nạp .env, cấu hình JPA, Thymeleaf, UTF-8
        ├── static/css/
        │   └── app.css                     # CSS giao diện trang login & trang chủ
        └── templates/
            ├── auth/
            │   ├── access-denied.html      # Trang thông báo 403
            │   └── login.html              # Trang đăng nhập bằng Email
            ├── fragments/
            │   └── header.html             # Header hiển thị email đang đăng nhập & nút Logout
            ├── layouts/
            │   └── layout.html             # Fragment head(title) bằng Thymeleaf thuần
            └── home.html                   # Trang chủ / Dashboard
```

---

## 3. Tài Khoản Mẫu & Cách Chạy

### Tài khoản được seed tự động (`DataInitializer`)
- **Roles:** `USER`, `ADMIN`
- **Tài khoản Admin:** `trungnh@hcmute.edu.vn` / `123456` (`enabled = true`, role `ADMIN`)

### Cấu hình `.env` & Khởi chạy
1. Kết nối tới SQL Server Instance `MSI\MSSQLSERVER01` (hoặc `localhost` nếu dùng default instance), database **`webst4`**. Cập nhật thông tin đăng nhập SQL Server (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, hoặc `integratedSecurity=true`) trong `project-vd1/.env`.
2. Chạy ứng dụng:
   ```bash
   mvn spring-boot:run
   ```
3. Trình duyệt mặc định sẽ **tự động mở** tại `http://localhost:8080/login` ngay sau khi ứng dụng khởi động xong (thông qua `BrowserLauncher`).

---

## 4. Checklist Chức Năng Đã Hoàn Thành

- [x] Khởi tạo project Maven độc lập (`project-vd1`), package gốc `vn.iotstar`, MapStruct `1.6.3`, Lombok + `lombok-mapstruct-binding` `0.2.0`.
- [x] Cấu hình kết nối SQL Server database `webst4` qua `.env` (`SERVER_PORT=8080`, `ddl-auto=update`) và `.gitignore`.
- [x] Cấu hình `EncodingConfig` (`CharacterEncodingFilter` UTF-8) đảm bảo hiển thị tiếng Việt chuẩn.
- [x] Thiết kế Entity `Role` (`id`, `name`), `User` (`id`, `email`, `password`, `fullName`, `enabled`, `createdAt`, `role_id`).
- [x] Tạo `UserDTO`, `LoginDTO` và `UserMapper` (MapStruct 2 chiều `toDto` / `toEntity`).
- [x] Cấu hình `CustomUserDetailsService` tải thông tin user theo Email (`findByEmailWithRole`).
- [x] Cấu hình `SecurityConfig` với `BCryptPasswordEncoder`, `usernameParameter("email")`, `defaultSuccessUrl("/dashboard", true)`, `logout` và `accessDeniedPage("/access-denied")`.
- [x] Tạo `DataInitializer` (`CommandLineRunner`) tự động khởi tạo role `USER`, `ADMIN` và tài khoản mẫu `trungnh@hcmute.edu.vn` / `123456`.
- [x] Xây dựng views (`layouts/layout.html`, `fragments/header.html`, `auth/login.html`, `home.html`, `static/css/app.css`) bằng **Thymeleaf thuần** (`th:fragment`, `th:replace`), **không dùng** `thymeleaf-layout-dialect`.
- [x] Biên dịch thành công với `mvn clean compile`.
