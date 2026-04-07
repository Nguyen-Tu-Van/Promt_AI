# Frontend Routes

> Route definitions cho React Router v6.

---

## User Routes (Public)

| Route | Page Component | Guard | Description |
|-------|---------------|-------|-------------|
| `/` | HomePage | — | Trang chủ |
| `/products` | ProductListPage | — | Danh sách sản phẩm (filter, search, sort) |
| `/products/:slug` | ProductDetailPage | — | Chi tiết sản phẩm |
| `/login` | LoginPage | — (redirect if authenticated) | Đăng nhập |
| `/register` | RegisterPage | — (redirect if authenticated) | Đăng ký |

## User Routes (Authenticated)

| Route | Page Component | Guard | Description |
|-------|---------------|-------|-------------|
| `/cart` | CartPage | RequireAuth | Giỏ hàng |
| `/checkout` | CheckoutPage | RequireAuth | Thanh toán |
| `/orders` | OrderListPage | RequireAuth | Lịch sử đơn hàng |
| `/orders/:id` | OrderDetailPage | RequireAuth | Chi tiết đơn hàng |
| `/wishlist` | WishlistPage | RequireAuth | Danh sách yêu thích |
| `/address` | AddressPage | RequireAuth | Quản lý địa chỉ |
| `/notifications` | NotificationPage | RequireAuth | Thông báo |
| `/profile` | ProfilePage | RequireAuth | Thông tin cá nhân |

## Admin Routes

| Route | Page Component | Guard | Description |
|-------|---------------|-------|-------------|
| `/admin/dashboard` | DashboardPage | RequireAdmin | Tổng quan |
| `/admin/products` | ProductManagePage | RequireAdmin | Quản lý sản phẩm |
| `/admin/categories` | CategoryManagePage | RequireAdmin | Quản lý danh mục |
| `/admin/orders` | OrderManagePage | RequireAdmin | Quản lý đơn hàng |
| `/admin/orders/:id` | OrderDetailManagePage | RequireAdmin | Chi tiết đơn hàng |
| `/admin/users` | UserManagePage | RequireAdmin | Quản lý khách hàng |
| `/admin/employees` | EmployeeManagePage | RequireAdmin (role=admin) | Quản lý nhân viên |
| `/admin/coupons` | CouponManagePage | RequireAdmin | Quản lý mã giảm giá |
| `/admin/reviews` | ReviewManagePage | RequireAdmin | Quản lý đánh giá |