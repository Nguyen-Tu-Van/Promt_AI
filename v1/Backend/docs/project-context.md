# Project Context

Project: Ecommerce Website

Bao gồm:

User side
Admin dashboard

---

# User features

- Auth (login email/password, login Google)
- Product browsing (có biến thể: size, color, ...)
- Category browsing (1 cấp)
- Cart (thêm/sửa/xóa variant vào giỏ)
- Checkout (chọn địa chỉ từ sổ địa chỉ, áp mã giảm giá)
- Payment (Momo, VNPay, COD)
- Wishlist
- Review (1 review/user/product, admin duyệt)
- Order history
- Address book (lưu nhiều địa chỉ giao hàng)
- Notification (xem danh sách, đánh dấu đã đọc)

---

# Admin features

- Dashboard analytics
- Manage products (bao gồm variants, attributes, images)
- Manage categories (1 cấp)
- Manage orders (xem, cập nhật status)
- Manage users (xem, ban/unban)
- Manage employee (tạo/sửa/xóa tài khoản employee, phân quyền)
- Manage inventory (stock theo variant)
- Manage coupons (tạo/sửa/xóa mã giảm giá)
- Manage reviews (duyệt/ẩn review)

---

# User vs Employee vs Admin

Hệ thống có 3 loại tài khoản, tách biệt hoàn toàn:

## User (Khách hàng)
- Đăng ký/Đăng nhập tại trang Storefront (cho phép login Google)
- Chỉ mua hàng, xem order, review, wishlist
- Không truy cập được Admin Dashboard
- Bảng: users

## Employee (Nhân viên)
- Đăng nhập tại trang Admin Dashboard (trang login riêng)
- Được admin tạo tài khoản, không tự đăng ký
- Có quyền hạn chế theo role (staff): xử lý đơn hàng, quản lý sản phẩm, quản lý kho...
- Bảng: admins (dùng chung bảng với admin, phân biệt bằng Spatie role)

## Admin
- Đăng nhập tại trang Admin Dashboard (cùng trang login với employee)
- Full quyền: quản lý employee, cấu hình hệ thống, xem analytics
- Bảng: admins

Auth guards tách riêng:
- Guard "web" / "sanctum" → users (Storefront)
- Guard "admin" → admins (Admin Dashboard)

Lưu ý: User KHÔNG BAO GIỜ truy cập được Admin Dashboard và ngược lại

---

# Product Variants

Sản phẩm có biến thể (variant). Mỗi variant có **giá riêng** và **stock riêng**.

Cấu trúc:
- **Product** → sản phẩm gốc (tên, mô tả, category)
- **Product Attribute** → loại thuộc tính (Size, Color, Material)
- **Product Attribute Value** → giá trị cụ thể (S, M, L, Red, Blue)
- **Product Variant** → 1 tổ hợp cụ thể = 1 SKU (có price + stock)

Ví dụ: "Áo thun" có variant "Size M + Color Red" → SKU: AT-RED-M, price: 150.000đ, stock: 50

Giỏ hàng và order đều thao tác ở cấp **variant**, không phải cấp product.

---

# Coupon / Mã giảm giá

Hệ thống hỗ trợ mã giảm giá (coupon) khi checkout.

Loại giảm giá:
- **percentage** — giảm theo % (VD: SALE10 giảm 10%)
- **fixed_amount** — giảm số tiền cố định (VD: GIAM50K giảm 50.000đ)

Điều kiện:
- Đơn hàng tối thiểu (`min_order_amount`)
- Giới hạn giảm tối đa cho percentage (`max_discount_amount`)
- Giới hạn tổng lượt dùng (`usage_limit`)
- Giới hạn lượt dùng mỗi user (`usage_per_user`)
- Thời gian hiệu lực (`starts_at`, `expires_at`)

Admin quản lý: tạo, sửa, bật/tắt coupon.

---

# Address Book (Sổ địa chỉ)

User có thể lưu nhiều địa chỉ giao hàng.

Mỗi địa chỉ gồm:
- Label ("Nhà", "Công ty")
- Tên người nhận + SĐT
- Tỉnh / Quận / Phường / Địa chỉ chi tiết
- Đánh dấu địa chỉ mặc định

Khi checkout:
- User chọn từ sổ địa chỉ hoặc nhập mới
- Địa chỉ được **snapshot** vào order (không reference, vì user có thể sửa/xóa sau)
---

# Order lifecycle

Order status
pending
confirmed
shipping
completed
cancelled

Payment status
unpaid
paid
refunded
failed

Không dùng nhiều if else.

Prefer:

State pattern
hoặc
Enum logic.

---

# Payment system

Payment abstraction:

PaymentInterface

Implementations:

MomoService
VNPayService
CODService (thanh toán khi nhận hàng)

---

# Notification System

Khi order status thay đổi → thông báo cho user.

Flow:

Order status changed → Fire OrderStatusChanged Event → Listener dispatch:
1. Push notification (database notification / broadcast via Pusher hoặc Laravel Reverb)
2. Email notification

Các trường hợp gửi notification:

| Order status | Notification |
|---|---|
| confirmed | Email + Push: "Đơn hàng đã được xác nhận" |
| shipping | Email + Push: "Đơn hàng đang được giao" |
| completed | Email + Push: "Đơn hàng đã hoàn thành" |
| cancelled | Email + Push: "Đơn hàng đã bị hủy" |
| refunded | Email + Push: "Đơn hàng đã được hoàn tiền" |

Payment notification:

| Payment status | Notification |
|---|---|
| paid | Email: "Thanh toán thành công" |
| failed | Email + Push: "Thanh toán thất bại" |

Implementation:
- Dùng Laravel Notification (mail + database channel)
- Queue tất cả notification (không gửi sync)
- User có API xem danh sách notification, đánh dấu đã đọc
- Admin Dashboard: không cần push notification cho admin (chỉ hiển thị trên dashboard)