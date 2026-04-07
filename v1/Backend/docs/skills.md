# Skills

Tài liệu tổng hợp coding rules và AI workflow cho dự án.

---

# Phần 1: Coding Rules

## Framework & Auth

Backend framework: Laravel 8.x

### Authentication (Sanctum)

Dùng Laravel Sanctum.

**SPA cùng domain hoặc cùng subdomain → Cookie HttpOnly (stateful SPA auth)**
- Cấu hình `SESSION_DOMAIN=.example.com` để share cookie giữa các subdomain
- `SANCTUM_STATEFUL_DOMAINS=shop.example.com`
- CORS: `supports_credentials=true`
- Browser tự gửi cookie qua header, không cần gửi token thủ công

**Hoàn toàn khác domain → Token-based (Bearer token)**
- Token lưu ở client (localStorage/memory)
- Gửi qua header: `Authorization: Bearer {token}`

**Guards:**
- Guard "web"/"sanctum" → bảng users (Storefront)
- Guard "admin" → bảng admins (Admin Dashboard)

---

## RESTful API

Use versioning: `/api/v1/`

Use proper methods: GET, POST, PUT, DELETE

---

## Controller Rules

Controller chỉ:
- Authenticate
- Validate request
- Gọi service
- Return response

Không viết business logic.

---

## Form Request

Luôn validate bằng FormRequest.

Không validate trực tiếp trong controller.

---

## DTO

Use DTO để tránh sai field.

DTO giúp:
- Code rõ ràng
- Tách data layer

---

## API Resource

Dùng để:
- Format response
- Hide sensitive field
- Maintain response structure

---

## Transaction

Khi thao tác nhiều bảng:

Use: `DB::transaction()`

---

## Idempotent API

Tránh tạo order trùng khi client retry.

Use:
- Unique key
- Idempotency key

---

## RBAC

Use Spatie permission.

**Roles:** admin, staff, user

**Permissions:** manage-product, manage-order

Tách routes: Admin routes / User routes

Sử dụng thêm Policy.

---

## Caching

Cache các data: Product list, Category tree, Homepage data

Use: Redis, `Cache::remember()`

---

## Query Optimization

Phải biết: composite index, explain, eager loading, withCount

Tránh: N+1 queries

---

## Paginate

- Ít data → `paginate()` (offset pagination)
- Nhiều data → `cursorPaginate()` (cursor pagination)

---

## Clean Code

Rules:
- Function < 50 lines (có thể hơn nhưng không nên)
- Không magic numbers
- Không return nhiều kiểu
- Dùng Enum khi có thể
- Tách constants

---

## Testing

Không cần 100% coverage nhưng phải có:

**Unit test:** ...(càng nhiều càng tốt)

**Feature test:**
- Create product
- Create order
- Permission
- ...(càng nhiều càng tốt)

Use: `RefreshDatabase`

---

# Phần 2: AI Agent Workflow

AI agent phải tuân thủ workflow sau khi code.

---

## Khi tạo API mới

1. Update OpenAPI contract
2. Create FormRequest
3. Create DTO
4. Create Service
5. Create Repository
6. Create API Resource
7. Create Feature Test

---

## Khi sửa API

1. Update contract
2. Update service
3. Update resource
4. Update tests

---

## Khi code DB logic

Always check:
- Transaction
- Index
- Eager loading
- N+1 problem

---

## Khi code ecommerce logic

Always check:
- Order lifecycle
- Inventory locking
- Payment abstraction

---

## Khi code async task

Use: Event → Listener → Queue → Job

Examples: send email, push notification, log activity, sync warehouse

---

## Khi build response

Always use API Resource.

**Success response:**
```json
{
    "status": true,
    "message": "...",
    "data": {}
}
```

**Error response:**
```json
{
    "status": false,
    "message": "Dữ liệu không hợp lệ",
    "errors": {
        "email": ["Email là bắt buộc."],
        "password": ["Mật khẩu là bắt buộc."]
    }
}
```

---

## Error Handling (rất quan trọng)

```json
{
    "status": false,
    "message": "Validation error",
    "errors": {
        "email": ["Email is required"]
    }
}
```

---

## Logging

Phải log các event quan trọng.

Use: `Log::info()`, `Log::warning()`, `Log::error()`

Log các case: payment, order create, auth failure, system error

---

## Rate Limiting

API cần chống spam.

Laravel support: `Route::middleware('throttle:60,1')`

Ví dụ: login, register, otp, password reset

---

## Soft Deletes

Laravel: `use SoftDeletes;`

Ví dụ: users, orders, products
