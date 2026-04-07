# API Integration

# Shop API Design

**Version:** 1.0.0  
**Base URL:** `/api/v1`  
**Auth:** Bearer Token (Laravel Sanctum PAT)  
**Interactive Docs:** `GET /api/documentation`

---

## Table of Contents

1. [Authentication & Response Format](#1-authentication--response-format)
2. [User — Auth](#2-user--auth)
3. [User — Catalog](#3-user--catalog)
4. [User — Cart](#4-user--cart)
5. [User — Wishlist](#5-user--wishlist)
6. [User — Addresses](#6-user--addresses)
7. [User — Orders](#7-user--orders)
8. [User — Reviews](#8-user--reviews)
9. [User — Coupons](#9-user--coupons)
10. [User — Notifications](#10-user--notifications)
11. [Admin — Auth](#11-admin--auth)
12. [Admin — Dashboard](#12-admin--dashboard)
13. [Admin — Categories](#13-admin--categories)
14. [Admin — Products](#14-admin--products)
15. [Admin — Orders](#15-admin--orders)
16. [Admin — Users](#16-admin--users)
17. [Admin — Employees](#17-admin--employees)
18. [Admin — Roles](#18-admin--roles)
19. [Admin — Coupons](#19-admin--coupons)
20. [Admin — Reviews](#20-admin--reviews)
21. [Admin — Notifications](#21-admin--notifications)
22. [Real-time Broadcasting (Pusher)](#22-real-time-broadcasting-pusher)
23. [Enumerations](#23-enumerations)
24. [Error Codes Reference](#24-error-codes-reference)

---

## 1. Authentication & Response Format

### Authentication

All protected endpoints require the header:

```
Authorization: Bearer <token>
```

Tokens are obtained from login responses. There is no expiry by default — tokens are revoked on logout.

### Standard Response Envelope

**Success (single resource):**
```json
{
  "success": true,
  "message": "Success",
  "data": { ... }
}
```

**Success (paginated collection):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "data": [ ... ],
    "links": {
      "first": "http://...",
      "last": "http://...",
      "prev": null,
      "next": "http://..."
    },
    "meta": {
      "current_page": 1,
      "from": 1,
      "last_page": 5,
      "per_page": 15,
      "to": 15,
      "total": 72
    }
  }
}
```

**Validation error (422):**
```json
{
  "success": false,
  "message": "The given data was invalid.",
  "errors": {
    "email": ["The email field is required."]
  }
}
```

**Generic error (401 / 403 / 404 / 500):**
```json
{
  "success": false,
  "message": "Unauthenticated."
}
```

---

## 2. User — Auth

### POST `/v1/auth/register`

Register a new customer account.

**Request Body:**
```json
{
  "name": "Nguyen Van A",
  "email": "user@example.com",
  "password": "password",
  "password_confirmation": "password",
  "phone": "0901234567"
}
```

| Field | Type | Rules |
|-------|------|-------|
| name | string | required, max:255 |
| email | string | required, email, unique |
| password | string | required, min:8, confirmed |
| phone | string\|null | optional |

**Response `201`:**
```json
{
  "success": true,
  "message": "Registration successful.",
  "data": {
    "user": {
      "id": 1,
      "name": "Nguyen Van A",
      "email": "user@example.com",
      "phone": "0901234567",
      "is_active": true,
      "created_at": "2024-01-01T00:00:00.000000Z"
    },
    "access_token": "1|abc123...",
    "token_type": "Bearer"
  }
}
```

---

### POST `/v1/auth/login`

Login with email and password.

**Request Body:**
```json
{
  "email": "user@shop.test",
  "password": "password"
}
```

**Response `200`:**
```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "user": { ... },
    "access_token": "2|xyz789...",
    "token_type": "Bearer"
  }
}
```

**Response `401`:**
```json
{
  "success": false,
  "message": "Invalid credentials."
}
```

---

### POST `/v1/auth/logout` 🔒

Revoke the current access token.

**Response `200`:**
```json
{
  "success": true,
  "message": "Logged out successfully."
}
```

---

### GET `/v1/auth/me` 🔒

Get the authenticated user's profile.

**Response `200`:**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "name": "Nguyen Van A",
    "email": "user@shop.test",
    "phone": "0901234567",
    "is_active": true,
    "created_at": "2024-01-01T00:00:00.000000Z"
  }
}
```

---

## 3. User — Catalog

### GET `/v1/categories`

List all active categories.

**Response `200`:**
```json
{
  "success": true,
  "message": "Success",
  "data": [
    {
      "id": 1,
      "name": "Điện thoại",
      "slug": "dien-thoai",
      "image": "https://cdn.example.com/categories/phone.jpg",
      "is_active": true,
      "sort_order": 1
    }
  ]
}
```

---

### GET `/v1/categories/{slug}`

Get a single category by slug.

**Response `200`:** Single Category object (same structure as above).  
**Response `404`:** Category not found.

---

### GET `/v1/products`

List products with filters and pagination.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| category_id | integer | Filter by category |
| search | string | Search name/description |
| min_price | number | Minimum variant price |
| max_price | number | Maximum variant price |
| sort_by | string | `price` or `created_at` (default: `created_at`) |
| sort_dir | string | `asc` or `desc` (default: `desc`) |
| per_page | integer | Items per page (default: 15) |

**Response `200`:** Paginated Product list.

Product object:
```json
{
  "id": 1,
  "name": "iPhone 15 Pro Max",
  "slug": "iphone-15-pro-max",
  "description": "...",
  "is_active": true,
  "category": {
    "id": 1,
    "name": "Điện thoại",
    "slug": "dien-thoai"
  },
  "variants": [
    {
      "id": 3,
      "sku": "IP15PM-128-BLK",
      "price": "29990000.00",
      "stock": 50,
      "is_active": true,
      "attribute_values": [
        { "id": 1, "value": "128GB", "attribute": { "id": 1, "name": "Storage" } }
      ]
    }
  ],
  "images": [
    { "id": 1, "image_url": "https://cdn.example.com/products/iphone.jpg", "is_primary": true, "sort_order": 1 }
  ],
  "created_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### GET `/v1/products/{slug}`

Get full product details by slug (includes all variants, images, attributes).

**Response `200`:** Single Product object.  
**Response `404`:** Product not found.

---

### GET `/v1/products/{product}/reviews`

Get approved reviews for a product (paginated).

| Parameter | Type | Description |
|-----------|------|-------------|
| per_page | integer | Items per page (default: 15) |

**Response `200`:** Paginated Review list.

Review object:
```json
{
  "id": 1,
  "rating": 5,
  "comment": "Great phone!",
  "is_approved": true,
  "user": { "id": 1, "name": "Nguyen Van A" },
  "product": { "id": 1, "name": "iPhone 15 Pro Max" },
  "created_at": "2024-01-15T10:00:00.000000Z"
}
```

---

## 4. User — Cart

All cart endpoints require authentication. 🔒

### GET `/v1/cart`

Get the current user's cart.

**Response `200`:**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "items": [
      {
        "id": 5,
        "quantity": 2,
        "unit_price": "29990000.00",
        "subtotal": "59980000.00",
        "product_variant": {
          "id": 3,
          "sku": "IP15PM-128-BLK",
          "price": "29990000.00",
          "stock": 50,
          "product": { "id": 1, "name": "iPhone 15 Pro Max", "slug": "iphone-15-pro-max" }
        }
      }
    ],
    "total": "59980000.00"
  }
}
```

---

### POST `/v1/cart/items`

Add a variant to cart (or increment quantity if already present).

**Request Body:**
```json
{
  "product_variant_id": 3,
  "quantity": 2
}
```

**Response `200`:** Updated Cart object.  
**Response `422`:** Insufficient stock or variant not found.

---

### PUT `/v1/cart/items/{item}`

Update quantity of a cart item.

**Request Body:**
```json
{ "quantity": 3 }
```

**Response `200`:** Updated Cart object.  
**Response `403`:** Cart item does not belong to user.  
**Response `422`:** Insufficient stock.

---

### DELETE `/v1/cart/items/{item}`

Remove an item from cart.

**Response `200`:** Updated Cart object.  
**Response `403`:** Cart item does not belong to user.

---

## 5. User — Wishlist

All wishlist endpoints require authentication. 🔒

### GET `/v1/wishlist`

Get paginated wishlist.

**Response `200`:** Paginated Wishlist list.

Wishlist item object:
```json
{
  "id": 1,
  "product": {
    "id": 5,
    "name": "Samsung Galaxy S24",
    "slug": "samsung-galaxy-s24"
  },
  "created_at": "2024-01-10T08:00:00.000000Z"
}
```

---

### POST `/v1/wishlist`

Add a product to wishlist.

**Request Body:**
```json
{ "product_id": 5 }
```

**Response `200`:** Single Wishlist item.  
**Response `422`:** Already in wishlist or product not found.

---

### DELETE `/v1/wishlist/{product}`

Remove a product from wishlist (by product ID).

**Response `200`:**
```json
{ "success": true, "message": "Removed from wishlist." }
```

**Response `404`:** Product not in wishlist.

---

## 6. User — Addresses

All address endpoints require authentication. 🔒

### GET `/v1/addresses`

List all saved addresses for the user.

**Response `200`:** Array of Address objects.

Address object:
```json
{
  "id": 1,
  "label": "Home",
  "receiver_name": "Nguyen Van A",
  "phone": "0901234567",
  "province": "Ho Chi Minh",
  "district": "Binh Thanh",
  "ward": "Ward 25",
  "address_detail": "123 Nguyen Xien",
  "is_default": true
}
```

---

### POST `/v1/addresses`

Create a new address.

**Request Body:**
```json
{
  "label": "Office",
  "receiver_name": "Nguyen Van A",
  "phone": "0901234567",
  "province": "Ha Noi",
  "district": "Cau Giay",
  "ward": "Dich Vong",
  "address_detail": "456 Tran Thai Tong",
  "is_default": false
}
```

| Field | Rules |
|-------|-------|
| label | optional, string |
| receiver_name | required |
| phone | required |
| province | required |
| district | required |
| ward | required |
| address_detail | required |
| is_default | optional, boolean |

**Response `201`:** Created Address object.

---

### PUT `/v1/addresses/{address}`

Update an existing address (user must own it).

**Request Body:** Same fields as create (all optional).

**Response `200`:** Updated Address object.  
**Response `403`:** Address does not belong to user.

---

### DELETE `/v1/addresses/{address}`

Delete an address.

**Response `200`:**
```json
{ "success": true, "message": "Address deleted." }
```

**Response `403`:** Address does not belong to user.

---

## 7. User — Orders

All order endpoints require authentication. 🔒

### GET `/v1/orders`

Get paginated order history.

**Response `200`:** Paginated Order list.

Order object:
```json
{
  "id": 1,
  "code": "ORD-20240101-ABCD",
  "order_status": "pending",
  "payment_method": "cod",
  "payment_status": "pending",
  "subtotal": "59980000.00",
  "discount_amount": "5998000.00",
  "total_amount": "53982000.00",
  "note": "Please call before delivery",
  "address": { ... },
  "coupon": { "code": "SAVE10" },
  "items": [
    {
      "id": 1,
      "quantity": 2,
      "unit_price": "29990000.00",
      "product_variant": { ... }
    }
  ],
  "payments": [
    {
      "id": 1,
      "method": "cod",
      "amount": "53982000.00",
      "transaction_id": null,
      "status": "success",
      "paid_at": "2024-01-01T12:00:00.000000Z",
      "created_at": "2024-01-01T00:00:00.000000Z"
    }
  ],
  "created_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### POST `/v1/orders`

Place a new order from the current cart.

> **Idempotency:** Include a unique `X-Idempotency-Key` header (UUID) to prevent duplicate submissions on network retry. Reusing the same key returns `409 Conflict`.

**Headers:**
```
X-Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
```

**Request Body:**
```json
{
  "address_id": 2,
  "payment_method": "cod",
  "coupon_code": "SAVE10",
  "note": "Giao hang gio hanh chinh"
}
```

| Field | Type | Rules |
|-------|------|-------|
| address_id | integer | required, must belong to user |
| payment_method | string | required, enum: `momo`, `vnpay`, `cod`, `stripe` |
| coupon_code | string\|null | optional, must be valid & active |
| note | string\|null | optional |

**Response `201`:** Created Order object.  
**Response `409`:** Duplicate idempotency key.  
**Response `422`:** Cart empty, address invalid, coupon invalid.

---

### GET `/v1/orders/{order}`

Get a single order (user must own it).

**Response `200`:** Order object.  
**Response `403`:** Order does not belong to user.

---

### POST `/v1/orders/{order}/cancel`

Cancel an order. Only allowed when `order_status` is `pending`.

**Response `200`:** Updated Order object.  
**Response `422`:** Order is not cancellable.

---

## 7b. User — Payments

All "create" endpoints require authentication. 🔒  
Webhook endpoint is public (verified by Stripe signature).

### POST `/v1/payments/momo/create` 🔒

Create MoMo payment URL for an existing order.

**Request Body:**
```json
{
  "order_id": 1
}
```

**Response `200`:**
```json
{
  "success": true,
  "message": "Payment URL created.",
  "data": {
    "pay_url": "https://test-payment.momo.vn/..."
  }
}
```

---

### POST `/v1/payments/vnpay/create` 🔒

Create VNPay payment URL for an existing order.

**Request Body:**
```json
{
  "order_id": 1
}
```

**Response `200`:**
```json
{
  "success": true,
  "message": "Payment URL created.",
  "data": {
    "pay_url": "https://sandbox.vnpayment.vn/..."
  }
}
```

---

### POST `/v1/payments/stripe/create` 🔒

Tạo Stripe Checkout Session. Trả về URL để redirect user sang trang thanh toán Stripe.

**Request Body:**
```json
{
  "order_id": 1
}
```

| Field | Type | Rules |
|-------|------|-------|
| order_id | integer | required, exists in orders |

**Response `200`:**
```json
{
  "success": true,
  "message": "Payment URL created.",
  "data": {
    "pay_url": "https://checkout.stripe.com/c/pay/cs_test_..."
  }
}
```

**Response `404`:** Order not found.  
**Response `422`:** Order payment method is not stripe / Order already paid.  
**Response `500`:** Failed to create Stripe session.

---

### GET `/v1/payments/stripe/verify` 🔒

Verify trạng thái thanh toán Stripe sau khi user redirect về frontend.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| session_id | string | Stripe Checkout Session ID (từ URL redirect) |

**Response `200`:**
```json
{
  "success": true,
  "message": "Payment status retrieved.",
  "data": {
    "order_id": 1,
    "order_number": "ORD-20260101-0001",
    "payment_status": "paid",
    "stripe_status": "paid"
  }
}
```

**Response `422`:** Session ID is required.  
**Response `404`:** Order not found.

---

### POST `/v1/payments/stripe/webhook`

Stripe Webhook endpoint (public). Stripe gửi events khi thanh toán hoàn tất hoặc hết hạn.

> **Xác thực:** Sử dụng Stripe Webhook Signature (header `Stripe-Signature`) — không cần Bearer token.

**Events được xử lý:**
- `checkout.session.completed` → Cập nhật payment thành công, order status → confirmed
- `checkout.session.expired` → Cập nhật payment thất bại

**Response `200`:**
```json
{
  "message": "Webhook processed."
}
```

**Response `400`:** Invalid signature hoặc xử lý thất bại.

---

### Payment Callbacks (MoMo & VNPay)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/payments/momo/ipn` | MoMo IPN callback (server-to-server) |
| GET | `/v1/payments/momo/return` | MoMo redirect user about frontend |
| GET | `/v1/payments/vnpay/ipn` | VNPay IPN callback |
| GET | `/v1/payments/vnpay/return` | VNPay redirect user about frontend |

---

## 8. User — Reviews

### POST `/v1/reviews` 🔒

Submit a product review (pending admin approval before it appears on storefront).

**Request Body:**
```json
{
  "product_id": 5,
  "rating": 4,
  "comment": "Really good quality."
}
```

| Field | Rules |
|-------|-------|
| product_id | required, exists in products |
| rating | required, integer, 1–5 |
| comment | optional |

**Response `201`:** Review object (with `is_approved: false`).  
**Response `422`:** Already reviewed this product.

---

## 9. User — Coupons

### POST `/v1/coupons/validate` 🔒

Validate a coupon code and calculate the discount for a given subtotal. Use this before placing an order to preview the discount.

**Request Body:**
```json
{
  "code": "SAVE10",
  "subtotal": 500000
}
```

**Response `200`:**
```json
{
  "success": true,
  "message": "Coupon applied.",
  "data": {
    "coupon": {
      "id": 1,
      "code": "SAVE10",
      "type": "percentage",
      "value": "10.00",
      "min_order_amount": "200000.00",
      "max_discount_amount": "100000.00",
      "is_active": true
    },
    "discount_amount": 50000
  }
}
```

**Response `422`:** Coupon not found, expired, usage limit reached, or subtotal below minimum.

---

## 10. User — Notifications

All notification endpoints require authentication. 🔒

### GET `/v1/notifications`

Get paginated notifications (Laravel database notifications).

**Response `200`:**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "data": [
      {
        "id": "uuid-string",
        "type": "App\\Notifications\\OrderStatusChanged",
        "data": { "order_id": 1, "status": "confirmed" },
        "read_at": null,
        "created_at": "2024-01-01T10:00:00.000000Z"
      }
    ],
    "links": { ... },
    "meta": { ... }
  }
}
```

---

### PUT `/v1/notifications/{id}/read`

Mark a single notification as read (`read_at` is set to now).

**Response `200`:**
```json
{ "success": true, "message": "Notification marked as read." }
```

---

### PUT `/v1/notifications/read-all`

Mark all unread notifications as read.

**Response `200`:**
```json
{ "success": true, "message": "All notifications marked as read." }
```

---

## 11. Admin — Auth

### POST `/v1/admin/auth/login`

Login for admin or employee accounts.

**Request Body:**
```json
{
  "email": "admin@shop.test",
  "password": "password"
}
```

**Response `200`:**
```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "admin": {
      "id": 1,
      "name": "Super Admin",
      "email": "admin@shop.test",
      "role": "admin",
      "is_active": true
    },
    "access_token": "3|admintoken...",
    "token_type": "Bearer"
  }
}
```

**Response `401`:** Invalid credentials.

---

### POST `/v1/admin/auth/logout` 🔒

Revoke admin token.

**Response `200`:**
```json
{ "success": true, "message": "Logged out successfully." }
```

---

### GET `/v1/admin/auth/me` 🔒

Get authenticated admin profile.

**Response `200`:** Admin object.

---

## 12. Admin — Dashboard

### GET `/v1/admin/dashboard` 🔒

Get overview statistics.

**Response `200`:**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "total_users": 1250,
    "total_orders": 840,
    "total_revenue": "2500000000.00",
    "pending_orders": 12,
    "total_products": 95,
    "low_stock_products": 8,
    "total_reviews_pending": 17
  }
}
```

---

## 13. Admin — Categories

All admin category endpoints require authentication. 🔒

### GET `/v1/admin/categories`

**Query Parameters:** `search`, `is_active` (boolean), `per_page`

**Response `200`:** Paginated Category list.

---

### POST `/v1/admin/categories`

**Request Body:**
```json
{
  "name": "Máy tính bảng",
  "slug": "may-tinh-bang",
  "image": "https://cdn.example.com/tablet.jpg",
  "is_active": true,
  "sort_order": 3
}
```

| Field | Rules |
|-------|-------|
| name | required |
| slug | required, unique in categories |
| image | optional, url |
| is_active | optional, boolean (default: true) |
| sort_order | optional, integer |

**Response `201`:** Created Category object.

---

### GET `/v1/admin/categories/{id}`

**Response `200`:** Category object. **`404`** if not found.

---

### PUT `/v1/admin/categories/{id}`

**Request Body:** Same fields as create, all optional.

**Response `200`:** Updated Category object.

---

### DELETE `/v1/admin/categories/{id}`

**Response `200`:** Deleted.  
**Response `422`:** Category has associated products — cannot delete.

---

## 14. Admin — Products

All admin product endpoints require authentication. 🔒

### GET `/v1/admin/products`

**Query Parameters:** `category_id`, `search`, `is_active` (boolean), `per_page`

**Response `200`:** Paginated Product list.

---

### POST `/v1/admin/products`

**Request Body:**
```json
{
  "category_id": 1,
  "name": "iPhone 15 Pro Max",
  "slug": "iphone-15-pro-max",
  "description": "Apple's flagship...",
  "is_active": true,
  "variants": [
    {
      "sku": "IP15PM-128-BLK",
      "price": 29990000,
      "stock": 50,
      "is_active": true,
      "attribute_value_ids": [1, 5]
    }
  ]
}
```

| Field | Rules |
|-------|-------|
| category_id | required, exists |
| name | required |
| slug | required, unique in products |
| variants | required, array, min:1 |
| variants.*.sku | required, unique in product_variants |
| variants.*.price | required, numeric, min:0 |
| variants.*.stock | required, integer, min:0 |
| variants.*.attribute_value_ids | optional, array of existing IDs |

**Response `201`:** Created Product object.

---

### GET `/v1/admin/products/{id}`

**Response `200`:** Product object. **`404`** if not found.

---

### PUT `/v1/admin/products/{id}`

Same body as create. Include `id` in each variant object to update an existing variant; omit `id` to create a new variant.

**Response `200`:** Updated Product object.

---

### DELETE `/v1/admin/products/{id}`

**Response `200`:** Deleted.

---

## 15. Admin — Orders

All admin order endpoints require authentication. 🔒

### GET `/v1/admin/orders`

**Query Parameters:** `order_status`, `payment_status`, `search` (order code or customer name), `per_page`

**Response `200`:** Paginated Order list.

---

### GET `/v1/admin/orders/{id}`

**Response `200`:** Full Order object (with items, user, address, coupon, payments).

Payment object:
```json
{
  "id": 1,
  "method": "cod",
  "amount": "29990000.00",
  "transaction_id": null,
  "status": "success",
  "paid_at": "2024-01-01T12:00:00.000000Z",
  "created_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### PUT `/v1/admin/orders/{id}/status`

**Request Body:**
```json
{ "order_status": "confirmed" }
```

| Value | Description |
|-------|-------------|
| `pending` | Awaiting confirmation |
| `confirmed` | Order confirmed |
| `shipping` | Out for delivery |
| `completed` | Delivered |
| `cancelled` | Cancelled |

**Response `200`:** Updated Order object.  
**Response `422`:** Invalid status transition.

---

## 16. Admin — Users

All admin user endpoints require authentication. 🔒

### GET `/v1/admin/users`

**Query Parameters:** `search` (name or email), `is_active` (boolean), `per_page`

**Response `200`:** Paginated User list.

---

### GET `/v1/admin/users/{id}`

**Response `200`:** User object. **`404`** if not found.

---

### PUT `/v1/admin/users/{id}/toggle-active`

Toggle the user's `is_active` status (block/unblock).

**Response `200`:** Updated User object.

---

## 17. Admin — Employees

All employee endpoints require authentication **and role `admin`**. 🔒👑

### GET `/v1/admin/employees`

List all admin & employee accounts.

**Query Parameters:** `per_page`

**Response `200`:** Paginated Admin list.

---

### POST `/v1/admin/employees`

**Request Body:**
```json
{
  "name": "Nguyen Thi B",
  "email": "employee@shop.test",
  "password": "password",
  "role": "employee"
}
```

| Field | Rules |
|-------|-------|
| name | required |
| email | required, email, unique in admins |
| password | required, min:8 |
| role | required, enum: `admin`, `employee` |

**Response `201`:** Created Admin object.

---

### GET `/v1/admin/employees/{id}`

**Response `200`:** Admin object. **`404`** if not found.

---

### PUT `/v1/admin/employees/{id}`

**Request Body:** Same fields as create, all optional. Omit `password` to keep existing.

**Response `200`:** Updated Admin object.

---

### DELETE `/v1/admin/employees/{id}`

**Response `200`:** Deleted.

---

## 18. Admin — Roles

All role endpoints require authentication and permission `manage-roles`. 🔒

### GET `/v1/admin/roles`

List all roles (paginated).

**Query Parameters:** `per_page`

**Response `200`:** Paginated Role list.

Role object:
```json
{
  "id": 1,
  "name": "admin",
  "guard_name": "admin",
  "permissions": ["manage-products", "manage-categories", "manage-orders"],
  "created_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### POST `/v1/admin/roles`

Create a new role with permissions.

**Request Body:**
```json
{
  "name": "editor",
  "permissions": ["manage-products", "manage-categories"]
}
```

| Field | Type | Rules |
|-------|------|-------|
| name | string | required, unique in roles |
| permissions | string[] | required, min:1, each must exist in permissions table |

**Response `201`:** Created Role object.

---

### GET `/v1/admin/roles/{id}`

**Response `200`:** Role object. **`404`** if not found.

---

### PUT `/v1/admin/roles/{id}`

Update a role's name and/or permissions.

**Request Body:** Same fields as create, all optional.

**Response `200`:** Updated Role object.

---

### DELETE `/v1/admin/roles/{id}`

**Response `200`:** Deleted.

---

## 19. Admin — Coupons

All admin coupon endpoints require authentication. 🔒

### GET `/v1/admin/coupons`

**Query Parameters:** `search`, `is_active`, `per_page`

**Response `200`:** Paginated Coupon list.

Coupon object:
```json
{
  "id": 1,
  "code": "SAVE10",
  "type": "percentage",
  "value": "10.00",
  "min_order_amount": "200000.00",
  "max_discount_amount": "100000.00",
  "usage_limit": 100,
  "usage_per_user": 1,
  "used_count": 23,
  "starts_at": "2024-01-01T00:00:00.000000Z",
  "expires_at": "2024-12-31T23:59:59.000000Z",
  "is_active": true
}
```

---

### POST `/v1/admin/coupons`

**Request Body:**
```json
{
  "code": "FLASH50",
  "type": "fixed_amount",
  "value": 50000,
  "min_order_amount": 300000,
  "max_discount_amount": null,
  "usage_limit": 200,
  "usage_per_user": 1,
  "starts_at": "2024-06-01T00:00:00Z",
  "expires_at": "2024-06-07T23:59:59Z",
  "is_active": true
}
```

| Field | Rules |
|-------|-------|
| code | required, unique |
| type | required, enum: `percentage`, `fixed_amount` |
| value | required, numeric, min:0 |
| min_order_amount | optional, numeric |
| max_discount_amount | optional, numeric |
| usage_limit | optional, integer |
| usage_per_user | optional, integer |
| starts_at | optional, date |
| expires_at | optional, date, after:starts_at |
| is_active | optional, boolean |

**Response `201`:** Created Coupon object.

---

### GET `/v1/admin/coupons/{id}`

**Response `200`:** Coupon object.

---

### PUT `/v1/admin/coupons/{id}`

**Request Body:** Same fields as create, all optional.

**Response `200`:** Updated Coupon object.

---

### DELETE `/v1/admin/coupons/{id}`

**Response `200`:** Deleted.

---

## 20. Admin — Reviews

All admin review endpoints require authentication. 🔒

### GET `/v1/admin/reviews`

**Query Parameters:** `is_approved` (true/false, omit for all), `per_page`

**Response `200`:** Paginated Review list.

---

### PUT `/v1/admin/reviews/{id}/approve`

Approve a review so it becomes visible on the storefront.

**Response `200`:** Review object with `is_approved: true`.

---

### PUT `/v1/admin/reviews/{id}/reject`

Reject a review (hides it from storefront).

**Response `200`:** Review object with `is_approved: false`.

---

## 21. Admin — Notifications

All admin notification endpoints require authentication and permission `manage-notifications`. 🔒

### GET `/v1/admin/notifications`

Get paginated notifications for the authenticated admin.

**Query Parameters:** `per_page`

**Response `200`:** Paginated Notification list (same structure as user notifications).

---

### PUT `/v1/admin/notifications/{id}/read`

Mark a single admin notification as read.

**Response `200`:**
```json
{ "success": true, "message": "Notification marked as read." }
```

**Response `404`:** Notification not found.

---

### PUT `/v1/admin/notifications/read-all`

Mark all unread admin notifications as read.

**Response `200`:**
```json
{ "success": true, "message": "All notifications marked as read." }
```

---

## 22. Real-time Broadcasting (Pusher)

The API uses **Pusher** to broadcast real-time events to connected frontend clients. Notifications are stored in the database **and** broadcast simultaneously.

### Configuration

| Key | Value |
|-----|-------|
| Driver | `pusher` |
| Cluster | `ap1` |
| Auth endpoint | `POST /broadcasting/auth` (requires Bearer token) |

### Channels

| Channel | Type | Audience | Description |
|---------|------|----------|-------------|
| `admin.notifications` | Public | Admin dashboard | All admin-targeted events |
| `user.{userId}` | Public | Specific user | User-targeted events |

### Events

#### `new.order` — Channel: `admin.notifications`

Fired when a user places a new order.

```json
{
  "order_id": 1,
  "order_number": "ORD-20240101-ABCD",
  "total": "29990000.00",
  "customer_name": "Nguyen Van A",
  "message": "New order #ORD-20240101-ABCD placed by Nguyen Van A."
}
```

#### `payment.received` — Channel: `admin.notifications`

Fired when a payment is successfully processed (MoMo/VNPay IPN).

```json
{
  "order_id": 1,
  "order_number": "ORD-20240101-ABCD",
  "total": "29990000.00",
  "payment_method": "momo",
  "customer_name": "Nguyen Van A",
  "message": "Payment received for order #ORD-20240101-ABCD (momo)."
}
```

#### `order.status.changed` — Channel: `user.{userId}`

Fired when an admin updates an order's status.

```json
{
  "order_id": 1,
  "order_number": "ORD-20240101-ABCD",
  "status": "confirmed",
  "message": "Your order #ORD-20240101-ABCD has been updated to confirmed."
}
```

#### `new.user.registered` — Channel: `admin.notifications`

Fired when a new customer registers (or first Google login).

```json
{
  "user_id": 1,
  "user_name": "Nguyen Van A",
  "user_email": "user@example.com",
  "message": "New customer registered: Nguyen Van A (user@example.com)."
}
```

### Frontend Integration Example

```javascript
// Using Laravel Echo + Pusher
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;
const echo = new Echo({
  broadcaster: 'pusher',
  key: 'f69270c57e7e465ddeac',
  cluster: 'ap1',
  forceTLS: true,
});

// Admin: listen for new orders
echo.channel('admin.notifications')
  .listen('.new.order', (e) => console.log(e))
  .listen('.payment.received', (e) => console.log(e))
  .listen('.new.user.registered', (e) => console.log(e));

// User: listen for order status changes
echo.channel(`user.${userId}`)
  .listen('.order.status.changed', (e) => console.log(e));
```

---

## 23. Enumerations

### Payment Method
| Value | Label |
|-------|-------|
| `momo` | MoMo e-wallet |
| `vnpay` | VNPay gateway |
| `cod` | Cash on delivery |
| `stripe` | Stripe (credit/debit card) |

### Order Status
| Value | Label |
|-------|-------|
| `pending` | Awaiting confirmation |
| `confirmed` | Confirmed by admin |
| `shipping` | In transit |
| `completed` | Delivered & completed |
| `cancelled` | Cancelled |

### Payment Status
| Value | Label |
|-------|-------|
| `pending` | Not yet paid |
| `paid` | Payment received |
| `failed` | Payment failed |
| `refunded` | Refunded |

### Coupon Type
| Value | Label |
|-------|-------|
| `percentage` | Percentage off (e.g. 10%) |
| `fixed_amount` | Fixed amount off (e.g. 50,000đ) |

### Admin Role
| Value | Label |
|-------|-------|
| `admin` | Super admin (full access) |
| `employee` | Employee (limited access, no employee management) |

---

## 24. Error Codes Reference

| HTTP Code | Meaning |
|-----------|---------|
| 200 | OK |
| 201 | Created |
| 401 | Unauthenticated (token missing or invalid) |
| 403 | Forbidden (authenticated but not authorized) |
| 404 | Resource not found |
| 409 | Conflict (e.g. duplicate idempotency key) |
| 422 | Unprocessable Entity (validation failed or business rule violation) |
| 500 | Internal Server Error |

---

## Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Customer | `user@shop.test` | `password` |
| Admin | `admin@shop.test` | `password` |


------------------------------------------------------

# Authentication

Sanctum API token