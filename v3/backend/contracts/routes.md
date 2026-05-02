# Route Control Source (Generated)
Cap nhat lan cuoi: 2026-05-02 09:37:58
Tong endpoint: 73
Tong module(tag): 21


### Addresses

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/addresses | Yes | List all addresses for the authenticated user |
| POST | /v1/addresses | Yes | Create a new address |
| PUT | /v1/addresses/{address} | Yes | Update an address |
| DELETE | /v1/addresses/{address} | Yes | Delete an address |

### Admin Auth

| Method | Path | Auth | Summary |
|---|---|---|---|
| POST | /v1/admin/auth/login | No | Admin / Employee login |
| POST | /v1/admin/auth/logout | Yes | Admin logout (revoke current access token) |
| GET | /v1/admin/auth/me | Yes | Get authenticated admin profile |

### Admin Categories

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/categories | Yes | List all categories (paginated, admin) |
| POST | /v1/admin/categories | Yes | Create a new category |
| GET | /v1/admin/categories/{id} | Yes | Get a category by ID |
| PUT | /v1/admin/categories/{id} | Yes | Update a category |
| DELETE | /v1/admin/categories/{id} | Yes | Delete a category (fails if it has associated products) |

### Admin Coupons

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/coupons | Yes | List all coupons (paginated) |
| POST | /v1/admin/coupons | Yes | Create a new coupon |
| GET | /v1/admin/coupons/{id} | Yes | Get coupon by ID |
| PUT | /v1/admin/coupons/{id} | Yes | Update a coupon |
| DELETE | /v1/admin/coupons/{id} | Yes | Delete a coupon |

### Admin Dashboard

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/dashboard | Yes | Get dashboard statistics |

### Admin Employees

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/employees | Yes | List all admin/employee accounts (role:admin only) |
| POST | /v1/admin/employees | Yes | Create a new employee account (role:admin only) |
| GET | /v1/admin/employees/{id} | Yes | Get employee by ID (role:admin only) |
| PUT | /v1/admin/employees/{id} | Yes | Update an employee account (role:admin only) |
| DELETE | /v1/admin/employees/{id} | Yes | Delete an employee account (role:admin only) |

### Admin Notifications

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/notifications | Yes | List admin notifications (paginated) |
| PUT | /v1/admin/notifications/{id}/read | Yes | Mark a single admin notification as read |
| PUT | /v1/admin/notifications/read-all | Yes | Mark all admin notifications as read |

### Admin Orders

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/orders | Yes | List all orders (paginated, admin) with filters |
| GET | /v1/admin/orders/{id} | Yes | Get order details by ID |
| PUT | /v1/admin/orders/{id}/status | Yes | Update order status |

### Admin Products

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/products | Yes | List all products (paginated, admin) |
| POST | /v1/admin/products | Yes | Create a new product with variants |
| GET | /v1/admin/products/{id} | Yes | Get product by ID |
| PUT | /v1/admin/products/{id} | Yes | Update a product and its variants |
| DELETE | /v1/admin/products/{id} | Yes | Delete a product |

### Admin Reviews

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/reviews | Yes | List all product reviews with optional approval filter |
| PUT | /v1/admin/reviews/{id}/approve | Yes | Approve a review (makes it visible on storefront) |
| PUT | /v1/admin/reviews/{id}/reject | Yes | Reject a review (hides it from storefront) |

### Admin Roles

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/roles | Yes | List all roles (paginated) |
| POST | /v1/admin/roles | Yes | Create a new role |
| GET | /v1/admin/roles/{id} | Yes | Get role by ID |
| PUT | /v1/admin/roles/{id} | Yes | Update a role |
| DELETE | /v1/admin/roles/{id} | Yes | Delete a role |

### Admin Users

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/admin/users | Yes | List all customers (paginated) with optional filters |
| GET | /v1/admin/users/{id} | Yes | Get customer details by ID |
| PUT | /v1/admin/users/{id}/toggle-active | Yes | Toggle a customer's active status |

### Cart

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/cart | Yes | Get the authenticated user's cart |
| POST | /v1/cart/items | Yes | Add a product variant to the cart |
| PUT | /v1/cart/items/{item} | Yes | Update quantity of a cart item |
| DELETE | /v1/cart/items/{item} | Yes | Remove an item from the cart |

### Catalog

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/categories | No | List all active categories |
| GET | /v1/categories/{slug} | No | Get category by slug |
| GET | /v1/products | No | List products (storefront) with filters & pagination |
| GET | /v1/products/{product}/reviews | No | List approved reviews for a product |
| GET | /v1/products/{slug} | No | Get product details by slug (includes variants, images, category) |

### Coupons

| Method | Path | Auth | Summary |
|---|---|---|---|
| POST | /v1/coupons/validate | Yes | Validate a coupon code and calculate discount |

### Notifications

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/notifications | Yes | List notifications for the authenticated user (paginated) |
| PUT | /v1/notifications/{id}/read | Yes | Mark a single notification as read |
| PUT | /v1/notifications/read-all | Yes | Mark all notifications as read |

### Orders

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/orders | Yes | List orders for the authenticated user (paginated) |
| POST | /v1/orders | Yes | Place a new order from current cart |
| GET | /v1/orders/{order} | Yes | Get order details |
| POST | /v1/orders/{order}/cancel | Yes | Cancel order (only if status is pending) |

### Payments

| Method | Path | Auth | Summary |
|---|---|---|---|
| POST | /v1/payments/stripe/create | Yes | Create Stripe Checkout Session |
| GET | /v1/payments/stripe/verify | Yes | Verify Stripe payment status |
| POST | /v1/payments/stripe/webhook | No | Stripe Webhook |

### Reviews

| Method | Path | Auth | Summary |
|---|---|---|---|
| POST | /v1/reviews | Yes | Submit a review for a purchased product |

### User Auth

| Method | Path | Auth | Summary |
|---|---|---|---|
| POST | /v1/auth/login | No | User login |
| POST | /v1/auth/logout | Yes | User logout revokes current token |
| GET | /v1/auth/me | Yes | Get current authenticated user profile |
| POST | /v1/auth/register | No | Register new user |

### Wishlist

| Method | Path | Auth | Summary |
|---|---|---|---|
| GET | /v1/wishlist | Yes | Get the authenticated user's wishlist (paginated) |
| POST | /v1/wishlist | Yes | Add a product to wishlist |
| DELETE | /v1/wishlist/{product} | Yes | Remove a product from wishlist |
