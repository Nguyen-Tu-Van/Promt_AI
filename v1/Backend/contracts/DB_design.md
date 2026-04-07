# Database Design

> Project: **Ecommerce Website**
> Database: **MySQL**
> Charset: **utf8mb4**

---

## Tổng quan

| Nhóm | Bảng |
|------|------|
| Auth & Users | `users`, `admins`, `personal_access_tokens` |
| RBAC (Spatie) | `roles`, `permissions`, `admin_has_roles`, `admin_has_permissions`, `role_has_permissions` |
| Catalog | `categories`, `products`, `product_attributes`, `product_attribute_values`, `product_variants`, `product_variant_attribute_values`, `product_images` |
| Shopping | `carts`, `cart_items`, `wishlists` |
| User Data | `user_addresses`, `reviews` |
| Order | `orders`, `order_items`, `payments`, `coupons`, `coupon_usages` |
| Idempotency | `idempotency_keys` |
| System | `notifications`, `activity_logs` |

---

## 1. Auth & Users

### users (Khách hàng - Storefront)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) | — |
| email | VARCHAR(255) UNIQUE | — |
| email_verified_at | TIMESTAMP NULL | — |
| password | VARCHAR(255) NULL | NULL nếu login Google |
| google_id | VARCHAR(255) NULL UNIQUE | Social login |
| avatar | VARCHAR(500) NULL | URL avatar |
| phone | VARCHAR(20) NULL | — |
| is_active | TINYINT(1) DEFAULT 1 | Admin có thể ban user |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |
| deleted_at | TIMESTAMP NULL | Soft delete |

### admins (Admin + Employee - Admin Dashboard)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) | — |
| email | VARCHAR(255) UNIQUE | — |
| password | VARCHAR(255) | — |
| is_active | TINYINT(1) DEFAULT 1 | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |
| deleted_at | TIMESTAMP NULL | Soft delete |

> Phân biệt admin/employee bằng Spatie role: `admin`, `staff`

### personal_access_tokens (Sanctum)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| tokenable_type | VARCHAR(255) | Polymorphic |
| tokenable_id | BIGINT UNSIGNED | Polymorphic |
| name | VARCHAR(255) | — |
| token | VARCHAR(64) UNIQUE | SHA-256 hash |
| abilities | TEXT NULL | — |
| last_used_at | TIMESTAMP NULL | — |
| expires_at | TIMESTAMP NULL | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

---

## 2. RBAC

> Chỉ admin/employee dùng role/permission → không cần polymorphic (model_*). FK trực tiếp đến `admins.id`.
>
> Cần custom lại migration của Spatie hoặc tự tạo migration theo schema bên dưới.

### roles

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) UNIQUE | admin, staff |
| guard_name | VARCHAR(255) | admin |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### permissions

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) UNIQUE | manage-product, manage-order, ... |
| guard_name | VARCHAR(255) | admin |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### admin_has_roles (admin ↔ role)

| Column | Type | Note |
|--------|------|------|
| admin_id | BIGINT UNSIGNED FK | → admins.id |
| role_id | BIGINT UNSIGNED FK | → roles.id |

> PK: (admin_id, role_id)

### admin_has_permissions (admin ↔ permission trực tiếp, nếu cần)

| Column | Type | Note |
|--------|------|------|
| admin_id | BIGINT UNSIGNED FK | → admins.id |
| permission_id | BIGINT UNSIGNED FK | → permissions.id |

> PK: (admin_id, permission_id)

### role_has_permissions

| Column | Type | Note |
|--------|------|------|
| permission_id | BIGINT UNSIGNED FK | → permissions.id |
| role_id | BIGINT UNSIGNED FK | → roles.id |

> PK: (permission_id, role_id)

---

## 3. Catalog

### categories (1 cấp, không phân tầng)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) | — |
| slug | VARCHAR(255) UNIQUE | URL-friendly |
| image | VARCHAR(500) NULL | — |
| is_active | TINYINT(1) DEFAULT 1 | — |
| sort_order | INT DEFAULT 0 | Thứ tự hiển thị |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### products

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| category_id | BIGINT UNSIGNED FK | → categories.id |
| name | VARCHAR(255) | — |
| slug | VARCHAR(255) UNIQUE | URL-friendly |
| description | TEXT NULL | Mô tả chi tiết |
| is_active | TINYINT(1) DEFAULT 1 | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |
| deleted_at | TIMESTAMP NULL | Soft delete |

> Giá và stock nằm ở `product_variants`, không nằm ở bảng products.

### product_attributes (Loại thuộc tính: Size, Color, ...)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| name | VARCHAR(255) | "Size", "Color", "Material" |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### product_attribute_values (Giá trị: S, M, L, Red, Blue, ...)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| product_attribute_id | BIGINT UNSIGNED FK | → product_attributes.id |
| value | VARCHAR(255) | "S", "M", "Red" |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### product_variants (Biến thể = 1 SKU cụ thể, có giá + stock riêng)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| product_id | BIGINT UNSIGNED FK | → products.id |
| sku | VARCHAR(100) UNIQUE | Mã SKU |
| price | DECIMAL(12,2) | Giá bán |
| stock | INT UNSIGNED DEFAULT 0 | Số lượng tồn kho |
| is_active | TINYINT(1) DEFAULT 1 | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

> Ví dụ: Áo thun đỏ size M → 1 row trong product_variants (sku: "AT-RED-M", price: 150000, stock: 50)

### product_variant_attribute_values (Pivot: biến thể có những attribute value nào)

| Column | Type | Note |
|--------|------|------|
| product_variant_id | BIGINT UNSIGNED FK | → product_variants.id |
| product_attribute_value_id | BIGINT UNSIGNED FK | → product_attribute_values.id |

> PK: (product_variant_id, product_attribute_value_id)
>
> Ví dụ: Variant "AT-RED-M" → 2 row: (Color=Red) + (Size=M)

### product_images

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| product_id | BIGINT UNSIGNED FK | → products.id |
| product_variant_id | BIGINT UNSIGNED FK NULL | NULL = ảnh chung product |
| image_path | VARCHAR(500) | S3 path |
| sort_order | INT DEFAULT 0 | Thứ tự |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

---

## 4. User Data

### user_addresses (Sổ địa chỉ - user lưu nhiều địa chỉ)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| user_id | BIGINT UNSIGNED FK | → users.id |
| label | VARCHAR(100) NULL | "Nhà", "Công ty" |
| receiver_name | VARCHAR(255) | Tên người nhận |
| phone | VARCHAR(20) | SĐT người nhận |
| province | VARCHAR(100) | Tỉnh/Thành phố |
| district | VARCHAR(100) | Quận/Huyện |
| ward | VARCHAR(100) | Phường/Xã |
| address_detail | VARCHAR(500) | Số nhà, tên đường |
| is_default | TINYINT(1) DEFAULT 0 | Địa chỉ mặc định |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### reviews

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| user_id | BIGINT UNSIGNED FK | → users.id |
| product_id | BIGINT UNSIGNED FK | → products.id |
| rating | TINYINT UNSIGNED | 1-5 |
| comment | TEXT NULL | — |
| is_approved | TINYINT(1) DEFAULT 0 | Admin duyệt |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

> UNIQUE INDEX: (user_id, product_id) — mỗi user chỉ review 1 lần / sản phẩm

### wishlists

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| user_id | BIGINT UNSIGNED FK | → users.id |
| product_id | BIGINT UNSIGNED FK | → products.id |
| created_at | TIMESTAMP | — |

> UNIQUE INDEX: (user_id, product_id)

---

## 5. Shopping

### carts

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| user_id | BIGINT UNSIGNED FK UNIQUE | → users.id (1 user = 1 cart) |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### cart_items

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| cart_id | BIGINT UNSIGNED FK | → carts.id |
| product_variant_id | BIGINT UNSIGNED FK | → product_variants.id |
| quantity | INT UNSIGNED | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

> UNIQUE INDEX: (cart_id, product_variant_id) — không trùng variant trong 1 cart

---

## 6. Coupons

### coupons

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| code | VARCHAR(50) UNIQUE | Mã coupon (VD: "SALE10") |
| type | ENUM('percentage','fixed_amount') | Loại giảm giá |
| value | DECIMAL(12,2) | Giá trị (10 = 10% hoặc 10000đ) |
| min_order_amount | DECIMAL(12,2) NULL | Đơn tối thiểu để áp dụng |
| max_discount_amount | DECIMAL(12,2) NULL | Giới hạn giảm tối đa (cho %) |
| usage_limit | INT UNSIGNED NULL | Tổng số lần dùng tối đa |
| usage_per_user | INT UNSIGNED DEFAULT 1 | Số lần mỗi user được dùng |
| used_count | INT UNSIGNED DEFAULT 0 | Đã dùng bao nhiêu lần |
| starts_at | TIMESTAMP NULL | Thời gian bắt đầu |
| expires_at | TIMESTAMP NULL | Thời gian hết hạn |
| is_active | TINYINT(1) DEFAULT 1 | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### coupon_usages (Tracking user đã dùng coupon bao nhiêu lần)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| coupon_id | BIGINT UNSIGNED FK | → coupons.id |
| user_id | BIGINT UNSIGNED FK | → users.id |
| order_id | BIGINT UNSIGNED FK | → orders.id |
| created_at | TIMESTAMP | — |

> INDEX: (coupon_id, user_id) — query nhanh số lần user đã dùng

---

## 7. Orders

### orders

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| order_number | VARCHAR(50) UNIQUE | Mã đơn hiển thị (VD: "ORD-20260321-0001") |
| user_id | BIGINT UNSIGNED FK | → users.id |
| coupon_id | BIGINT UNSIGNED FK NULL | → coupons.id |
| receiver_name | VARCHAR(255) | Snapshot tên người nhận |
| receiver_phone | VARCHAR(20) | Snapshot SĐT |
| shipping_province | VARCHAR(100) | Snapshot tỉnh |
| shipping_district | VARCHAR(100) | Snapshot quận |
| shipping_ward | VARCHAR(100) | Snapshot phường |
| shipping_address_detail | VARCHAR(500) | Snapshot địa chỉ chi tiết |
| subtotal | DECIMAL(12,2) | Tổng tiền hàng |
| discount_amount | DECIMAL(12,2) DEFAULT 0 | Tiền giảm giá |
| shipping_fee | DECIMAL(12,2) DEFAULT 0 | Phí ship |
| total | DECIMAL(12,2) | = subtotal - discount + shipping |
| order_status | ENUM('pending','confirmed','shipping','completed','cancelled') DEFAULT 'pending' | — |
| payment_status | ENUM('unpaid','paid','refunded','failed') DEFAULT 'unpaid' | — |
| payment_method | ENUM('momo','vnpay','cod') | — |
| note | TEXT NULL | Ghi chú khách hàng |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |
| deleted_at | TIMESTAMP NULL | Soft delete |

> Địa chỉ giao hàng snapshot trực tiếp vào order, KHÔNG reference tới user_addresses (vì user có thể sửa/xóa địa chỉ sau).
>
> Idempotency được xử lý bởi bảng `idempotency_keys` riêng (xem section 10).

### order_items

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| order_id | BIGINT UNSIGNED FK | → orders.id |
| product_variant_id | BIGINT UNSIGNED FK | → product_variants.id |
| product_name | VARCHAR(255) | Snapshot tên sản phẩm |
| variant_attributes | VARCHAR(500) | Snapshot attributes (VD: "Size: M, Color: Red") |
| price | DECIMAL(12,2) | Snapshot giá tại thời điểm mua |
| quantity | INT UNSIGNED | — |
| subtotal | DECIMAL(12,2) | = price × quantity |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

> Snapshot toàn bộ thông tin sản phẩm → không bị ảnh hưởng khi admin sửa product sau.

---

## 8. Payments

### payments

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| order_id | BIGINT UNSIGNED FK | → orders.id |
| method | ENUM('momo','vnpay','cod') | — |
| amount | DECIMAL(12,2) | Số tiền |
| transaction_id | VARCHAR(255) NULL | Mã giao dịch từ payment gateway |
| status | ENUM('pending','success','failed','refunded') DEFAULT 'pending' | — |
| raw_response | JSON NULL | Response gốc từ gateway (debug) |
| paid_at | TIMESTAMP NULL | Thời điểm thanh toán thành công |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

---

## 9. System

### notifications (Laravel Notification)

| Column | Type | Note |
|--------|------|------|
| id | CHAR(36) PK | UUID |
| type | VARCHAR(255) | Notification class |
| notifiable_type | VARCHAR(255) | Polymorphic |
| notifiable_id | BIGINT UNSIGNED | Polymorphic |
| data | TEXT | JSON data |
| read_at | TIMESTAMP NULL | — |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

### activity_logs

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| admin_id | BIGINT UNSIGNED FK NULL | → admins.id (ai thực hiện) |
| action | VARCHAR(100) | "create_product", "update_order", ... |
| target_type | VARCHAR(255) NULL | Polymorphic (Model class) |
| target_id | BIGINT UNSIGNED NULL | Polymorphic (Model id) |
| data | JSON NULL | Chi tiết thay đổi |
| created_at | TIMESTAMP | — |

---

## 10. Idempotency

### idempotency_keys (Chống duplicate request toàn hệ thống)

| Column | Type | Note |
|--------|------|------|
| id | BIGINT UNSIGNED PK AI | — |
| key | VARCHAR(255) UNIQUE | UUID do client gửi qua header `X-Idempotency-Key` |
| endpoint | VARCHAR(255) | Route/action (để phân biệt cùng key khác endpoint) |
| user_type | VARCHAR(50) | "user" hoặc "admin" |
| user_id | BIGINT UNSIGNED | ID người gửi request |
| status | ENUM('processing','done','failed') DEFAULT 'processing' | Trạng thái xử lý |
| response_code | SMALLINT UNSIGNED NULL | HTTP status code của response đã trả |
| response_body | JSON NULL | Response body đã trả (cache lại để return cho retry) |
| expires_at | TIMESTAMP | Thời điểm hết hạn (VD: +24h) |
| created_at | TIMESTAMP | — |

> **Flow:**
> 1. Client gửi request kèm header `X-Idempotency-Key: <uuid>`
> 2. Middleware check key trong DB:
>    - Chưa có → tạo row (status=processing), tiếp tục xử lý, lưu response vào row
>    - Đã có + status=done → trả lại `response_body` luôn (không xử lý lại)
>    - Đã có + status=processing → trả 409 Conflict
> 3. Cleanup: xóa các row đã `expires_at` bằng scheduled command
>
> Reusable cho mọi API: create order, payment, ... không chỉ riêng order.

---

## Quan hệ chính (ERD Summary)

```
users ─────────┬── user_addresses (1:N)
               ├── carts ── cart_items (1:1:N)
               ├── orders ── order_items (1:N:N)
               ├── reviews (1:N)
               ├── wishlists (1:N)
               └── coupon_usages (1:N)

admins ────────┬── admin_has_roles (N:N roles)
               ├── admin_has_permissions (N:N permissions)
               └── activity_logs (1:N)

categories ────── products (1:N)

products ──────┬── product_variants ── product_variant_attribute_values (1:N:N)
               ├── product_images (1:N)
               ├── reviews (1:N)
               └── wishlists (1:N)

product_attributes ── product_attribute_values (1:N)

orders ────────┬── order_items (1:N)
               ├── payments (1:N)
               └── coupon_usages (N:1 coupon)

coupons ───────── coupon_usages (1:N)
```

---

## Indexes quan trọng

| Bảng | Index | Lý do |
|------|-------|-------|
| products | (category_id, is_active) | Filter product theo category |
| products | (slug) UNIQUE | URL lookup |
| product_variants | (product_id, is_active) | Lấy variants của product |
| product_variants | (sku) UNIQUE | SKU lookup |
| orders | (user_id, created_at) | Order history |
| orders | (order_status) | Admin filter |
| idempotency_keys | (key) UNIQUE | Lookup idempotency key |
| idempotency_keys | (expires_at) | Cleanup expired keys |
| order_items | (order_id) | Lấy items của order |
| reviews | (product_id, is_approved) | Show approved reviews |
| reviews | (user_id, product_id) UNIQUE | 1 review / user / product |
| cart_items | (cart_id, product_variant_id) UNIQUE | Không trùng variant |
| coupons | (code) UNIQUE | Lookup coupon |
| coupon_usages | (coupon_id, user_id) | Đếm usage per user |
| user_addresses | (user_id) | Lấy addresses của user |
| wishlists | (user_id, product_id) UNIQUE | Không trùng wishlist |
| notifications | (notifiable_type, notifiable_id) | Lấy notifications của user |
