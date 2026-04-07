# System Architecture

> Project: **Ecommerce Website**
> Stack: **Laravel 8.x + MySQL + Redis**

---

## Tổng quan hệ thống

| Phần | Mô tả |
|------|--------|
| User Storefront | Trang mua hàng cho khách |
| Admin Dashboard | Trang quản trị cho admin/employee |

Frontend (ReactJS) gọi API từ backend (Laravel).

---

## Architecture Pattern

```
Client → Controller → Service → Repository → Model → Database
```

| Layer | Trách nhiệm |
|-------|-------------|
| **Controller** | Authenticate, validate, gọi service, return response. Không chứa business logic |
| **Service** | Xử lý business logic |
| **Repository** | Xử lý query DB |
| **Model** | Chỉ chứa: relationship, scope, accessor/mutator |

---

## Folder Structure

```
app/
 ├── Http/
 │    ├── Controllers/
 │    │    ├── Api/V1/Admin/
 │    │    └── Api/V1/User/
 │    ├── Requests/          # FormRequest validation
 │    └── Resources/         # API Resource (response format)
 ├── Services/               # Business logic
 ├── Repositories/           # DB query layer
 ├── DTO/                    # Data Transfer Objects (tự viết tay)
 ├── Exceptions/             # Global exception handler
 ├── Traits/
 ├── Jobs/                   # Queue jobs
 ├── Listeners/
 ├── Events/
 ├── Helper/
 └── Policies/               # Authorization policies
```

---

## Infrastructure

| Component | Technology | Ghi chú |
|-----------|-----------|---------|
| Database | MySQL | — |
| Cache | Redis | — |
| Storage | S3 | Dùng `MediaService` để xử lý ảnh, video, file |
| Queue | Redis | Supervisor manage workers |

---

## Queue Jobs

| Job | Mô tả |
|-----|-------|
| Email sending | Gửi email xác nhận, notification |
| Notification | Push notification cho user |
| Warehouse sync | Đồng bộ kho hàng |
| Activity log | Ghi log hoạt động |

---

<!-- Deployment stack:
- Docker
- CI/CD -->