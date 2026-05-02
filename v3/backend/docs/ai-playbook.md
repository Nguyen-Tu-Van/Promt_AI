# AI Playbook for Vibe Coding (Laravel Backend)

Muc tieu: file huong dan ngan gon de AI code nhanh, dung huong, it sai lech.

## 1) Source Of Truth Va Thu Tu Uu Tien

Neu co xung dot, uu tien theo thu tu:
1. contracts/openapi.json (API contract)
2. contracts/DB_diagram.dbml (DB schema contract)
3. docs/ai-playbook.md (rules + workflow)
4. docs/task.md (task hien tai)

Nguyen tac:
- Khong tu y doi API/DB behavior neu chua cap nhat contract.
- Moi thay doi API/DB phai di kem update contract + test lien quan.

## 2) Scope Hệ Thống

Mục tiêu scope:
- Xác định rõ hệ thống backend cần phục vụ những gì, ai được sử dụng, và giới hạn trách nhiệm đến đâu.

Miền nghiệp vụ trong phạm vi (in-scope):
- User Storefront: luồng khách hàng từ xem sản phẩm đến đặt hàng/thanh toán/theo dõi đơn.
- Admin Dashboard: luồng vận hành nội bộ cho admin/staff để quản trị catalog, tồn kho, đơn hàng, người dùng, phân quyền.

Actor và quyền truy cập:
- Guest: xem catalog, xem chi tiết sản phẩm, tìm kiếm/lọc, đăng ký/đăng nhập.
- User (guard: users): quản lý cart, checkout, đơn hàng, địa chỉ, wishlist, review, thông báo của chính mình.
- Staff (guard: admins): thực hiện nghiệp vụ được cấp role/permission (không toàn quyền).
- Admin (guard: admins): toàn quyền trong dashboard theo RBAC và policy.

Tài khoản và guard:
- users: khách hàng (sanctum/web).
- admins: admin + staff (admin guard).

Nguyên tắc phân tách hệ thống:
- User API và Admin API tách route rõ ràng, tách middleware và policy.
- User không truy cập admin dashboard.
- Employee do admin tạo, không tự đăng ký.
- Mọi hành động admin nhạy cảm phải có permission tương ứng.

Phạm vi tính năng User Storefront:
- Auth: register/login/logout/refresh token, forgot/reset password (nếu task hiện tại yêu cầu).
- Catalog: category, product, product_variant, search, filter, sort, pagination.
- Cart: thêm/sửa/xóa item theo product_variant, cập nhật số lượng, validate tồn kho.
- Checkout: chọn địa chỉ, áp coupon, tính phí, chọn payment method, tạo order.
- Payment: Momo, VNPay, COD, Stripe theo PaymentInterface.
- Order: lịch sử đơn, chi tiết đơn, hủy đơn theo rule trạng thái.
- Profile: addresses, thông tin cơ bản, avatar/media.
- User features: wishlist, review, notifications.

Phạm vi tính năng Admin Dashboard:
- Dashboard: metric tổng quan doanh thu/đơn hàng/user.
- Catalog management: category, product, product_variant, media, inventory.
- Order management: xem/tìm/lọc, cập nhật trạng thái theo workflow.
- User management: danh sách user, khóa/mở khóa theo policy (nếu có).
- Employee management: tạo staff, gán role/permission.
- Coupon management: tạo/sửa/ngưng coupon, quản lý usage.
- Review moderation: ẩn/hiện/duyệt review.

Phạm vi tích hợp ngoài:
- Payment gateway: Momo, VNPay, Stripe; COD nội bộ.
- Media storage: S3 (+ CDN nếu có).
- Cache/queue/realtime: Redis + queue worker + broadcasting.

Boundary dữ liệu và ownership:
- Product thông tin chung ở products; giá/tồn kho ở product_variants.
- Cart và order item đều trỏ tới product_variant_id.
- Địa chỉ giao hàng được snapshot vào order, không phụ thuộc bản ghi address sau này.
- Coupon usage phải ghi nhận theo user + order để truy vết và tránh vượt hạn mức.

## 3) Business Rules Bắt Buộc

Mục tiêu:
- Chốt các quy tắc nghiệp vụ có tính ràng buộc. Tất cả implement phải follow; nếu cần đổi, phải đổi contract + test.

### 3.1 Product, Variant, Price, Inventory
- Cart/order thao tác trên product_variant, không thao tác trực tiếp trên product.
- Giá bán và tồn kho nằm ở product_variants.
- Product có thể có nhiều variant; variant có SKU riêng, giá riêng, tồn kho riêng.
- Variant ngưng kinh doanh/hết hàng thì không được thêm mới vào cart (có thể giữ item cũ để user xử lý).

### 3.2 Cart Rules
- 1 user có 1 active cart (hoặc merge theo strategy khi login nếu có guest cart).
- Cart item uniqueness theo (cart_id, product_variant_id).
- Số lượng thêm/sửa phải > 0 và không vượt tồn kho khả dụng tại thời điểm cập nhật.
- Mọi thay đổi cart phải recalculate subtotal/tạm tính tổng tiền.
- Không cache cart hiện tại theo TTL dài; ưu tiên đọc dữ liệu live.

### 3.3 Checkout Rules
- Checkout bắt buộc snapshot địa chỉ vào order (receiver_name, phone, address_line, ward/district/province, note nếu có).
- Checkout phải chạy trong DB::transaction() khi có nhiều write liên quan.
- Trừ tồn kho phải dùng lockForUpdate để tránh oversell.
- Trường hợp hết hàng giữa checkout phải fail với error_code rõ ràng (ví dụ: INVENTORY_INSUFFICIENT_STOCK).
- Tổng tiền checkout phải tính lại từ dữ liệu authoritative (giá variant + coupon + shipping + fee), không tin payload từ client.

### 3.4 Coupon Rules
- Loại coupon: percentage hoặc fixed_amount.
- Validate coupon với các điều kiện: min_order_amount, usage_limit, usage_per_user, starts_at, expires_at.
- Coupon có thể không stack (mặc định 1 order 1 coupon) trừ khi contract ghi rõ cho stack.
- Giá trị giảm không được làm order total < 0.
- Coupon usage phải ghi nhận theo transaction với order để tránh race condition vượt limit.

### 3.5 Order Rules
- Trạng thái order chuẩn: pending, confirmed, shipping, completed, cancelled.
- Cấm nhảy cóc trạng thái trái workflow (ví dụ completed -> pending).
- Transition đề xuất:
  - pending -> confirmed|cancelled
  - confirmed -> shipping|cancelled
  - shipping -> completed
  - completed -> (terminal)
  - cancelled -> (terminal)
- Hủy đơn:
  - User chỉ được hủy khi order chưa vào shipping (hoặc theo contract cụ thể).
  - Khi hủy hợp lệ, phải rollback tồn kho theo đúng variant quantity.

### 3.6 Payment Rules
- Payment status: unpaid, paid, refunded, failed.
- Payment abstraction bắt buộc: PaymentInterface + MomoService + VNPayService + CODService + StripeService.
- 1 order chỉ có 1 kết quả thanh toán thành công cuối cùng; callback duplicate phải idempotent.
- Không cho phép thanh toán lại order đã paid (trả PAYMENT_ALREADY_PAID).
- Refund chỉ hợp lệ với order/payment đã paid và theo policy của từng payment method.

### 3.7 Idempotency Rules
- Create order/create payment bắt buộc hỗ trợ X-Idempotency-Key.
- Lưu key + request fingerprint + status(processing/done/failed) + cached response + TTL.
- Nếu cùng key đang processing: trả conflict (ví dụ ORDER_DUPLICATE_IDEMPOTENCY_KEY).
- Nếu cùng key đã done: trả lại cached response, không tạo bản ghi mới.

### 3.8 Event, Queue, Notification Rules
- Mọi thay đổi order status phải phát domain event.
- Event/listener/job xử lý qua queue, không gửi sync trong request.
- Payload event tối giản, không chứa thông tin nhạy cảm.
- Notification gửi theo đúng actor nhận (user/admin channel tách riêng).

### 3.9 Validation, Error, Audit Rules
- Ưu tiên enum/state pattern, tránh if-else dài và hard-code transition.
- Mọi lỗi nghiệp vụ phải map ra error_code ổn định, UPPER_SNAKE_CASE, có domain prefix.
- Tất cả endpoint ghi dữ liệu quan trọng (checkout, payment, status update) phải có log tối thiểu để truy vết.
- Rule nào thay đổi behavior API/DB phải update openapi/dbml + test liên quan trong cùng PR.

## 4) Architecture Va Cau Truc Code

Pattern bat buoc:
Client -> Controller -> Service -> Repository -> Model -> Database

Trach nhiem:
- Controller: authz/authn, validate, goi service, tra response.
- Service: business logic.
- Repository: query DB.
- Model: relation/scope/cast, han che business logic.

Thu muc de nghi:
- app/Http/Controllers/Api/V1/Admin
- app/Http/Controllers/Api/V1/User
- app/Http/Requests
- app/Http/Resources
- app/Services
- app/Repositories
- app/DTO
- app/Events
- app/Listeners
- app/Jobs
- app/Policies
- app/Exceptions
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

## 5) API Conventions

REST:
- Versioning: /api/v1
- HTTP methods: GET, POST, PUT, DELETE

Success response:
```json
{
  "success": true,
  "message": "Success",
  "data": {}
}
```

Error response standard (tat ca loi deu co error_code):
```json
{
  "success": false,
  "message": "Human readable error message",
  "error_code": "DOMAIN_SPECIFIC_CODE",
  "errors": null
}
```

Validation error (422):
```json
{
  "success": false,
  "message": "The given data was invalid.",
  "error_code": "VALIDATION_ERROR",
  "errors": {
    "field": ["..."]
  }
}
```

Quy uoc error_code:
- Format: UPPER_SNAKE_CASE.
- Prefix theo domain: AUTH_, CART_, COUPON_, ORDER_, PAYMENT_, INVENTORY_, REVIEW_, ADDRESS_, NOTIFICATION_.
- 1 nghiep vu 1 ma on dinh; doi ma phai update contract + release note.

Vi du error_code:
- AUTH_INVALID_CREDENTIALS
- AUTH_UNAUTHENTICATED
- AUTH_FORBIDDEN
- CART_ITEM_NOT_FOUND
- INVENTORY_INSUFFICIENT_STOCK
- COUPON_EXPIRED
- ORDER_INVALID_STATUS_TRANSITION
- ORDER_DUPLICATE_IDEMPOTENCY_KEY
- PAYMENT_METHOD_NOT_SUPPORTED
- PAYMENT_ALREADY_PAID

Bat buoc OpenAPI:
- Moi response loi can co example error_code trong schema/example.

## 6) Security Va RBAC

- Dung Sanctum (stateful cookie hoac bearer token tuy context).
- RBAC bang Spatie permission, roles: admin, staff.
- Tach route Admin/User ro rang.
- Kiem tra role/permission truoc admin actions; dung Policy khi can authorize theo resource.

Security checklist:
- Khong raw SQL voi user input.
- Validate input, khong expose sensitive fields.
- CSRF cho stateful flows.
- Rate limit cho login/register/otp/reset.

## 7) Data, Concurrency, Performance

Database va concurrency:
- Nhieu DB writes trong 1 flow phai dung DB::transaction().
- Checkout phai lockForUpdate de tranh oversell.
- Tranh read-then-write stock.

Idempotency:
- Order/payment create bat buoc ho tro X-Idempotency-Key.
- Luu key + status + cached response + TTL.
- key processing -> conflict; key done -> tra cached response.

Query optimization:
- Tranh N+1 (eager loading with()).
- Dung index cho filter/sort/join.
- Uu tien withCount cho aggregate.

## 8) Storage S3 Cho File/Image

Nguyen tac:
- Production luu media tren S3, khong luu local disk.
- DB chi luu object key, khong luu full URL domain.
- Dung disk s3 de upload/delete/get URL.

Path convention goi y:
- categories/{category_id}/{ulid}.webp
- products/{product_id}/images/{ulid}.webp
- users/{user_id}/avatars/{ulid}.webp

Upload rules:
- mime: jpg, jpeg, png, webp
- max size theo config (vd: avatar 2MB, product image 5MB)

Access model:
- Public media: CDN URL (S3/CloudFront).
- Private media: temporary signed URL.
- Xoa/chuyen doi image cu nen dua vao Queue Job.

## 9) Redis Caching Strategy

Nguyen tac:
- Production dung Redis cache store.
- Key format: shop:{domain}:{resource}:{params_hash}

TTL goi y:
- Catalog product list: 300s
- Product detail: 300s
- Category tree/list: 1800s
- Home blocks: 300s
- Admin dashboard stats: 30-120s
- Role/permission lookup: 600s

Khong cache:
- cart hien tai
- checkout total live
- inventory write path
- payment status dang xu ly

Invalidation bat buoc:
- update product/category -> clear cache catalog lien quan
- update coupon -> clear cache coupon validate/list
- update role/permission -> clear cache authz

## 10) Realtime (Pusher + Laravel Broadcasting)

- Broadcast driver: pusher.
- Frontend: Laravel Echo + pusher-js.
- Event realtime implement ShouldBroadcast (ShouldBroadcastNow chi dung khi that su can).
- Uu tien queue cho broadcasting, khong xu ly sync tren request path.

Channel naming goi y:
- private-user.{userId} (order update, user notification)
- private-admin (admin alerts)
- presence-admin.dashboard (dashboard realtime)

Rules:
- Auth channel qua Broadcast::channel + policy/guard.
- Payload toi gian, khong gui secret/PII.
- Event quan trong nen co idempotent consumer key de tranh duplicate UI updates.

## 11) Logging Va Observability

Logging bat buoc:
- payment flow
- order create/update
- auth failure
- system errors

Muc log:
- info: business flow thanh cong
- warning: case bat thuong co the phuc hoi
- error: failure can can thiep

## 12) Testing Strategy

Muc toi thieu truoc merge:
- Feature tests: happy path + validation + permission
- Unit tests: pricing/coupon/inventory + business rules quan trong

Thu tu uu tien:
1. Auth user/admin
2. Catalog/products
3. Cart + checkout
4. Order lifecycle
5. Coupon
6. Admin permissions

Khuyen nghi:
- Dung RefreshDatabase
- Khong can 100% coverage, nhung luong cot loi bat buoc co test

## 13) Workflow Cho AI Coding

Khi tao API moi:
1. Update contracts/openapi.json
2. Create FormRequest
3. Create DTO (neu can)
4. Create Service
5. Create Repository
6. Create API Resource
7. Create Feature Test

Khi sua API:
1. Update contracts/openapi.json
2. Update service/repository/resource
3. Update tests lien quan

Khi sua DB:
1. Update contracts/DB_diagram.dbml
2. Tao/chinh migrations
3. Update model relations/indexes
4. Update tests lien quan

Khi code upload media:
- Upload qua Service layer, luu vao S3, DB chi luu object key.
- Update OpenAPI cho field image/URL.
- Them test upload validation + delete/replace flow.

Khi code realtime:
- Tao Event + channel auth + queue listener.
- Chot event name + payload contract voi frontend.
- Them test authorization cho private/presence channel.

## 14) Deploy Checklist

Environment:
- APP_ENV=production
- APP_DEBUG=false
- FILESYSTEM_DISK=s3
- CACHE_STORE=redis
- QUEUE_CONNECTION=redis
- BROADCAST_CONNECTION=pusher
- PUSHER_APP_ID, PUSHER_APP_KEY, PUSHER_APP_SECRET, PUSHER_APP_CLUSTER
- AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_DEFAULT_REGION, AWS_BUCKET

Build/cache:
- php artisan config:cache
- php artisan route:cache
- php artisan view:cache

Infra checks:
- Redis worker running
- Supervisor running
- S3 bucket policy/CORS ok
- Neu dung CloudFront: check invalidation policy
- Pusher credentials + channel auth ok

Security/perf checks:
- Debug disabled
- CORS checked
- Rate limiting enabled
- Heavy queries reviewed
- N+1 checked

## 15) Definition Of Done

Task done khi:
1. API/DB implementation khop contracts.
2. Dung architecture controller/service/repository.
3. Tests lien quan pass.
4. Khong con bug critical (race condition, N+1, duplicate order).
5. Swagger/OpenAPI docs su dung duoc cho frontend.
