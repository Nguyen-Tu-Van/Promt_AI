# Project Context

> Tổng quan dự án Ecommerce Shop — context đầy đủ từ backend để frontend dev hiểu và làm việc.

---

## Project Overview

- **Tên dự án:** Ecommerce Shop
- **Backend:** Laravel 10 (PHP 8.1+)
- **Frontend:** React (Vite) + Redux Toolkit + TailwindCSS
- **Auth:** Laravel Sanctum (Bearer Token)
- **Base API URL:** `/api/v1`
- **API Docs:** `GET /api/documentation` (Swagger UI)
- **Database:** MySQL

---

## User Roles

| Role | Guard | Capabilities |
|------|-------|-------------|
| **Customer** (User) | `users` table | Browse, cart, order, review, wishlist |
| **Admin** | `admins` table | Full dashboard access, manage everything |
| **Employee** | `admins` table (role=employee) | Dashboard access, no employee management |

### Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Customer | `user@shop.test` | `password` |
| Admin | `admin@shop.test` | `password` |

---

## Database Schema Overview

### User Management

| Table | Key Columns | Notes |
|-------|------------|-------|
| `users` | id, name, email, password, phone, avatar, google_id, is_active | Soft deletes |
| `admins` | id, name, email, password, is_active | Soft deletes |
| `roles` | id, name, guard_name | RBAC: admin, employee |
| `permissions` | id, name, guard_name | Granular permissions |
| `admin_has_roles` | admin_id, role_id | Pivot |
| `admin_has_permissions` | admin_id, permission_id | Pivot |
| `role_has_permissions` | role_id, permission_id | Pivot |
| `user_addresses` | id, user_id, label, receiver_name, phone, province, district, ward, address_detail, is_default | Multiple addresses per user |

### Product Catalog

| Table | Key Columns | Notes |
|-------|------------|-------|
| `categories` | id, name, slug, image, is_active, sort_order | Flat hierarchy |
| `products` | id, category_id, name, slug, description, is_active | Soft deletes |
| `product_variants` | id, product_id, sku, price(12,2), stock, is_active | Mỗi product ≥ 1 variant |
| `product_attributes` | id, name | VD: "Storage", "Color" |
| `product_attribute_values` | id, product_attribute_id, value | VD: "128GB", "Black" |
| `product_variant_attribute_values` | variant_id, attribute_value_id | Pivot |
| `product_images` | id, product_id, product_variant_id, image_path, sort_order | Variant-level optional |

### Shopping & Orders

| Table | Key Columns | Notes |
|-------|------------|-------|
| `carts` | id, user_id (unique) | 1 cart per user |
| `cart_items` | id, cart_id, product_variant_id, quantity | Unique [cart, variant] |
| `orders` | id, order_number, user_id, coupon_id, receiver_*, shipping_*, subtotal, discount_amount, shipping_fee, total, order_status, payment_status, payment_method, note | Soft deletes |
| `order_items` | id, order_id, product_variant_id, product_name, variant_attributes, price, quantity, subtotal | Snapshot at purchase time |
| `payments` | id, order_id, method, amount, transaction_id, status, raw_response, paid_at | Payment records |

### Coupons

| Table | Key Columns | Notes |
|-------|------------|-------|
| `coupons` | id, code, type, value, min_order_amount, max_discount_amount, usage_limit, usage_per_user, used_count, starts_at, expires_at, is_active | Type: percentage / fixed_amount |
| `coupon_usages` | id, coupon_id, user_id, order_id | Track usage per user |

### User Interactions

| Table | Key Columns | Notes |
|-------|------------|-------|
| `reviews` | id, user_id, product_id, rating(1-5), comment, is_approved | Unique [user, product], cần admin approve |
| `wishlists` | id, user_id, product_id | Unique [user, product] |

### Admin & Audit

| Table | Key Columns | Notes |
|-------|------------|-------|
| `activity_logs` | id, admin_id, action, target_type, target_id, data(JSON) | Admin activity tracking |
| `idempotency_keys` | id, key, endpoint, user_type, user_id, status, response_code, response_body, expires_at | Prevent duplicate order submissions |

---

## Model Relationships

```
User
├── HasMany: addresses (UserAddress)
├── HasOne: cart (Cart)
├── HasMany: orders (Order)
├── HasMany: reviews (Review)
└── HasMany: wishlists (Wishlist)

Product
├── BelongsTo: category (Category)
├── HasMany: variants (ProductVariant)
├── HasMany: images (ProductImage)
├── HasMany: reviews (Review)
└── HasMany: wishlists (Wishlist)

ProductVariant
├── BelongsTo: product (Product)
├── BelongsToMany: attributeValues (ProductAttributeValue)
└── HasMany: images (ProductImage)

Order
├── BelongsTo: user (User)
├── BelongsTo: coupon (Coupon, nullable)
├── HasMany: items (OrderItem)
└── HasMany: payments (Payment)

Admin
├── BelongsToMany: roles (Role)
├── BelongsToMany: permissions (Permission)
└── HasMany: activityLogs (ActivityLog)
```

---

## Enumerations (Backend Enums)

### Order Status

| Value | Label (VI) | Transitions To |
|-------|-----------|---------------|
| `pending` | Chờ xác nhận | confirmed, cancelled |
| `confirmed` | Đã xác nhận | shipping, cancelled |
| `shipping` | Đang giao hàng | completed |
| `completed` | Hoàn thành | _(terminal)_ |
| `cancelled` | Đã hủy | _(terminal)_ |

### Payment Status

| Value | Description |
|-------|-------------|
| `unpaid` | Chưa thanh toán (initial) |
| `paid` | Đã thanh toán |
| `refunded` | Đã hoàn tiền |
| `failed` | Thanh toán thất bại |

### Payment Method

| Value | Description |
|-------|-------------|
| `momo` | Ví MoMo |
| `vnpay` | Cổng VNPay |
| `cod` | Thanh toán khi nhận hàng |

### Coupon Type

| Value | Description |
|-------|-------------|
| `percentage` | Giảm theo % (VD: 10%) |
| `fixed_amount` | Giảm số tiền cố định (VD: 50,000đ) |

### Admin Roles

| Value | Description |
|-------|-------------|
| `admin` | Super admin — full access |
| `employee` | Employee — limited, no employee management |

---

## Key Business Flows

### Order Creation Flow

```
1. User thêm items vào cart (POST /v1/cart/items)
2. User vào checkout page
3. User chọn address, payment method, nhập coupon (optional)
4. Frontend validate coupon trước (POST /v1/coupons/validate)
5. Frontend gửi POST /v1/orders với X-Idempotency-Key header
6. Backend (trong DB transaction):
   ├── Lấy cart items
   ├── Lock ProductVariant (pessimistic locking)
   ├── Validate stock cho từng item
   ├── Trừ stock
   ├── Validate & apply coupon (nếu có)
   ├── Tạo Order (status=pending, payment_status=unpaid)
   ├── Tạo OrderItems (snapshot product_name, variant_attributes, price)
   ├── Tạo Payment record
   └── Clear cart items
7. Response: 201 with Order object
```

### Coupon Validation Logic

```
1. Check coupon is_active = true
2. Check starts_at (nếu set): not future
3. Check expires_at (nếu set): not past
4. Check usage_limit (nếu set): used_count < usage_limit
5. Check usage_per_user: user chưa dùng quá limit

Discount calculation:
- If subtotal < min_order_amount → discount = 0
- If type = percentage → discount = subtotal × (value / 100)
  - If max_discount_amount set → cap at max
- If type = fixed_amount → discount = value
- Final: min(discount, subtotal)
```

### Cart Management

```
- 1 cart per user (unique constraint)
- Add item: create or increment quantity (validate stock)
- Update: change quantity (validate stock)
- Remove: delete cart item
- All operations in DB transactions
```

### Review System

```
- User submit review → is_approved = false
- Admin approve/reject review
- Chỉ approved reviews hiển thị trên storefront
- Unique [user, product] — mỗi user chỉ review 1 lần per product
```

---

## API Response Format

### Success (single resource)
```json
{
  "success": true,
  "message": "Success",
  "data": { ... }
}
```

### Success (paginated collection)
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "data": [ ... ],
    "links": { "first": "...", "last": "...", "prev": null, "next": "..." },
    "meta": { "current_page": 1, "from": 1, "last_page": 5, "per_page": 15, "to": 15, "total": 72 }
  }
}
```

### Error (validation — 422)
```json
{
  "success": false,
  "message": "The given data was invalid.",
  "errors": { "email": ["The email field is required."] }
}
```

### Error (generic — 401/403/404/500)
```json
{
  "success": false,
  "message": "Unauthenticated."
}
```

---

## Error Codes

| HTTP Code | Meaning |
|-----------|---------|
| 200 | OK |
| 201 | Created |
| 401 | Unauthenticated (token missing/invalid) |
| 403 | Forbidden (authenticated but not authorized) |
| 404 | Resource not found |
| 409 | Conflict (duplicate idempotency key) |
| 422 | Validation failed / business rule violation |
| 500 | Internal Server Error |

---

## Notifications

- Laravel database notifications
- Realtime via Laravel Echo + Pusher
- Use cases: order status changes, admin actions
- Endpoints: list, mark read, mark all read
