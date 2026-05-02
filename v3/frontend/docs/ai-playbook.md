# AI Playbook — Frontend (React + Vite)

## 1) Project Context

### Tổng Quan

| | |
|---|---|
| Tên dự án | Ecommerce Shop |
| Backend | Laravel 10 (PHP 8.1+) |
| Frontend | React 18+ (Vite) + Redux Toolkit + TailwindCSS |
| Auth | Laravel Sanctum (Bearer Token) |
| Base API URL | `/api/v1` |
| API Docs | `GET /api/documentation` (Swagger UI) |
| Database | MySQL |

### User Roles

| Role | Guard | Quyền |
|------|-------|-------|
| Customer (User) | `users` table | Browse, cart, order, review, wishlist |
| Admin | `admins` table | Full dashboard, quản lý tất cả |
| Employee | `admins` table (role=employee) | Dashboard, không quản lý employee |

Lưu ý:
- User không truy cập admin dashboard.
- Admin route prefix: `/admin`.
- Employee do admin tạo, không tự đăng ký.

### Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Customer | `user@shop.test` | `password` |
| Admin | `admin@shop.test` | `password` |

---

## 2) Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18+ (Vite) |
| State Management | Redux Toolkit |
| Server State | RTK Query |
| Forms | React Hook Form + Zod validation |
| Routing | React Router v6 |
| Styling | TailwindCSS (utility-first) + CSS Modules (complex cases) |
| Realtime | Laravel Echo + Pusher |

---

## 3) Architecture & Folder Structure

### Layer Diagram

```
UI Layer (components/ui, components/layout)
    ↓
Page Layer (pages/)
    ↓
Feature Layer (features/ — slices, business logic)
    ↓
API Layer (services/api/ — RTK Query)
    ↓
Backend API (Laravel — /api/v1)
```

### Folder Tree

```
src/
├── app/
│   ├── store.js          # Redux store configuration
│   └── provider.jsx      # App providers (Redux, Router, etc.)
│
├── features/
│   ├── auth/             # authSlice — user/admin authentication
│   ├── product/          # product-related logic
│   ├── cart/             # cartSlice — cart state + localStorage sync
│   ├── wishlist/         # wishlistSlice — wishlist state
│   ├── order/            # order-related logic
│   └── admin/            # adminUISlice — admin UI state
│
├── pages/
│   ├── home/
│   ├── product/          # list + detail
│   ├── cart/
│   ├── checkout/
│   ├── profile/
│   ├── order/
│   ├── wishlist/
│   ├── address/
│   ├── notifications/
│   └── admin/
│       ├── dashboard/
│       ├── products/
│       ├── orders/
│       ├── users/
│       ├── employees/
│       ├── coupons/
│       └── reviews/
│
├── components/
│   ├── ui/               # Button, Input, Modal, Card, Badge, ...
│   ├── layout/           # Navbar, Footer, Sidebar, AdminLayout
│   └── common/           # Shared composite components
│
├── hooks/
│   ├── useAuth.js
│   ├── useCart.js
│   ├── useProducts.js
│   ├── useDebounce.js
│   └── useRealtime.js
│
├── services/
│   └── api/
│       ├── baseApi.js        # fetchBaseQuery({ baseUrl: "/api/v1" })
│       ├── authApi.js
│       ├── productApi.js
│       ├── categoryApi.js
│       ├── cartApi.js
│       ├── orderApi.js
│       ├── wishlistApi.js
│       ├── addressApi.js
│       ├── couponApi.js
│       ├── notificationApi.js
│       ├── reviewApi.js
│       └── adminApi.js
│
├── utils/
├── types/
└── routes/
    ├── UserRoutes.jsx
    ├── AdminRoutes.jsx
    └── guards/
        ├── RequireAuth.jsx
        └── RequireAdmin.jsx
```

### Layer Responsibilities

| Layer | Trách Nhiệm |
|-------|-------------|
| **Pages** | Route-level components, compose UI từ features & components |
| **Features** | Business logic, Redux slices (auth, cart, wishlist, adminUI) |
| **Components** | Reusable UI elements, không có business logic |
| **Services** | API communication qua RTK Query, không fetch trực tiếp trong component |
| **Hooks** | Reusable logic, abstract complex operations |

---

## 4) State Management

### Phân Loại State

| Loại | Tool | Ví dụ |
|------|------|-------|
| Global state | Redux Toolkit | auth, cart, wishlist, admin UI |
| Server state | RTK Query | products, orders, categories, reviews |
| Local state | useState / useReducer | modal open, form state, filter UI |

### Redux Slices

| Slice | State Fields |
|-------|-------------|
| `authSlice` | user, token, isAuthenticated, loading |
| `cartSlice` | items, total (synced với localStorage) |
| `wishlistSlice` | items (guest: localStorage, auth: server) |
| `adminUISlice` | sidebarOpen, filters, selectedItems |


### RTK Query Cache Tags

```js
tagTypes: ['Product', 'Category', 'Order', 'Cart', 'Wishlist',
           'Address', 'Review', 'Coupon', 'Notification', 'User']
```

Dùng `providesTags` / `invalidatesTags` để tự động refetch sau mutation.

---

## 5) Authentication

### Phương Thức

- Laravel Sanctum Bearer Token
- Storage: `localStorage`
- Token không expire tự động — revoke khi logout
- Guest browsing: catalog, search, product detail
- Login required: cart, wishlist, checkout, review, orders

### Auth Flow

```
Guest → Browse products → Click "Add to Cart"
    → Redirect to Login → Login success
    → Return về action trước đó
```

### Route Guards

| Component | Bảo vệ |
|-----------|--------|
| `RequireAuth` | User routes (cart, orders, profile, ...) |
| `RequireAdmin` | Admin routes (/admin/*) |

---

## 6) API Integration

### RTK Query Base Config

```js
fetchBaseQuery({
  baseUrl: "/api/v1",
  prepareHeaders: (headers, { getState }) => {
    const token = getState().auth.token
    if (token) headers.set("Authorization", `Bearer ${token}`)
    return headers
  }
})
```

### Global Error Middleware (`baseApi.js`)

```js
const baseQueryWithErrorHandling = async (args, api, extraOptions) => {
  const result = await baseQuery(args, api, extraOptions);

  if (result.error) {
    const { status } = result.error;
    if (status === 401) {
      api.dispatch(logout()); // Auto-logout: clear token + redirect
    }
    if (status === 500) {
      toast.error("Đã xảy ra lỗi, vui lòng thử lại sau.");
    }
  }
  return result;
};
```

### Mutations với Side Effects

```js
// Invalidate cache sau mutation
createOrder: builder.mutation({
  invalidatesTags: ['Cart', 'Order']
})
```

---

## 7) Component Patterns

### Quy Tắc

- Component dưới 200 dòng (tùy logic)
- Không gọi API trực tiếp trong component — luôn dùng RTK Query
- Tránh prop drilling — dùng hooks hoặc Redux
- Prefer composition over inheritance
- Extract hook nếu logic phức tạp
- Component phải: nhỏ, reusable, testable

### Cấu Trúc Component

```jsx
// 1. Imports
// 2. Component definition
// 3. Export

const ProductCard = ({ product }) => {
  // hooks first
  // derived state
  // handlers
  // render
  return (...)
}
```

### Reusable UI (`components/ui/`)

- Button, Input, Modal, Card, Badge, Select, Textarea
- Không chứa business logic; props-driven, flexible

### Layout (`components/layout/`)

- Navbar, Footer, Sidebar, AdminLayout
- Responsive theo Tailwind breakpoints: sm, md, lg, xl

---

## 8) Hook Patterns

| Hook | Trách Nhiệm |
|------|------------|
| `useAuth` | Login, logout, register, current user, isAuthenticated |
| `useCart` | addItem, removeItem, updateQuantity, cart state |
| `useProducts` | Product list, filters, search, pagination |
| `useDebounce` | Debounce input values (search, filters) |
| `useRealtime` | Laravel Echo subscriptions, channel management |

### Quy Tắc

- Tên bắt đầu bằng `use`
- Mỗi hook 1 responsibility
- Return pattern: `{ data, loading, error, actions }`

---

## 9) Form Patterns

### Libraries

- **React Hook Form** — form management
- **Zod** — validation schema

### Pattern Chuẩn

```jsx
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema)
})
```

### Map Backend Errors (422) vào Form

```js
if (error?.status === 422 && error?.data?.errors) {
  Object.entries(error.data.errors).forEach(([field, messages]) => {
    setError(field, { type: "server", message: messages[0] });
  });
}
```

## 10) UI / Design Guidelines

> AI agent PHẢI tuân theo guidelines này để sinh UI nhất quán.
> Khi cần tạo UI mới, ưu tiên dùng MCP Stitch để generate, sau đó adapt theo conventions bên dưới.

### Layout Rules

| Rule | Value |
|------|-------|
| Max content width | `max-w-7xl` (1280px) |
| Page padding | `px-4 sm:px-6 lg:px-8` |
| Section spacing | `py-8` hoặc `space-y-8` |
| Card padding | `p-4 sm:p-6` |
| Border radius | `rounded-lg` (default), `rounded-xl` (cards) |

### Responsive Breakpoints

| Breakpoint | Prefix | Usage |
|------------|--------|-------|
| Mobile | default | 1 column, stack layout |
| Tablet | `sm:` (640px) | 2 columns |
| Desktop | `md:` (768px) | Sidebar visible |
| Large | `lg:` (1024px) | 3–4 columns grid |
| XL | `xl:` (1280px) | Max width content |

### Typography

| Element | Classes |
|---------|---------|
| Page title (h1) | `text-2xl sm:text-3xl font-bold` |
| Section title (h2) | `text-xl sm:text-2xl font-semibold` |
| Card title (h3) | `text-lg font-semibold` |
| Body text | `text-sm sm:text-base` |
| Small/caption | `text-xs text-gray-500` |
| Price (primary) | `text-lg font-bold text-red-600` |
| Price (strikethrough) | `text-sm line-through text-gray-400` |

### Spacing Conventions

| Context | Class |
|---------|-------|
| Between form fields | `space-y-4` |
| Between sections | `space-y-6` hoặc `space-y-8` |
| Button group gap | `gap-3` |
| Grid gap | `gap-4 sm:gap-6` |
| Inline items | `gap-2` |

### Buttons

| Variant | Classes |
|---------|---------|
| Primary | `bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg font-medium transition-colors` |
| Secondary | `bg-gray-100 hover:bg-gray-200 text-gray-700 px-4 py-2 rounded-lg font-medium transition-colors` |
| Danger | `bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg font-medium transition-colors` |
| Outline | `border border-gray-300 hover:bg-gray-50 text-gray-700 px-4 py-2 rounded-lg font-medium transition-colors` |
| Disabled | Thêm `opacity-50 cursor-not-allowed` |
| Loading | Thêm spinner icon + `pointer-events-none` |

### Form Inputs

```
Default:   border border-gray-300 rounded-lg px-3 py-2 text-sm
           focus:ring-2 focus:ring-blue-500 focus:border-blue-500
Error:     border-red-500 focus:ring-red-500
Label:     text-sm font-medium text-gray-700 mb-1
Error msg: text-xs text-red-600 mt-1
```

### Cards

```
Default: bg-white rounded-xl shadow-sm border border-gray-200 p-4 sm:p-6
Hover:   hover:shadow-md transition-shadow (cho product cards)
```

### Badges / Status Tags

| Status | Classes |
|--------|---------|
| `pending` | `bg-yellow-100 text-yellow-800 px-2 py-1 rounded-full text-xs font-medium` |
| `confirmed` | `bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-medium` |
| `shipping` | `bg-purple-100 text-purple-800 px-2 py-1 rounded-full text-xs font-medium` |
| `completed` | `bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium` |
| `cancelled` | `bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium` |
| `unpaid` | `bg-gray-100 text-gray-800 px-2 py-1 rounded-full text-xs font-medium` |
| `paid` | `bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium` |
| `failed` | `bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium` |
| `refunded` | `bg-orange-100 text-orange-800 px-2 py-1 rounded-full text-xs font-medium` |

### Modal

```
Overlay:   fixed inset-0 bg-black/50 z-50 flex items-center justify-center
Container: bg-white rounded-xl shadow-xl max-w-lg w-full mx-4 p-6
Header:    text-lg font-semibold mb-4
Footer:    flex justify-end gap-3 mt-6
```

### Table (Admin)

```
Container: overflow-x-auto rounded-lg border border-gray-200
Table:     min-w-full divide-y divide-gray-200
Header:    bg-gray-50 text-left text-xs font-medium text-gray-500
           uppercase tracking-wider px-4 py-3
Cell:      px-4 py-3 text-sm text-gray-900
Row hover: hover:bg-gray-50
```

### Empty States

- Hiển thị icon + message + CTA button
- Ví dụ: Giỏ hàng trống → icon cart + "Giỏ hàng trống" + button "Tiếp tục mua sắm"

### Loading States

| Loại | Usage |
|------|-------|
| Skeleton | Content areas (product list, order list) |
| Spinner | Buttons, small areas |
| Full page | Spinner center cho route-level loading (Suspense fallback) |

### Toast Notifications

| Loại | Usage |
|------|-------|
| Success | Thêm vào giỏ, đặt hàng thành công, cập nhật thành công |
| Error | API error, validation, network error |
| Info | Thông báo chung |

### Currency Formatting

```js
// Luôn format tiền VND theo chuẩn
const formatCurrency = (amount) =>
  new Intl.NumberFormat("vi-VN", { style: "currency", currency: "VND" }).format(amount);
// Output: 29.990.000 ₫
```

### Image Handling

| Context | Rules |
|---------|-------|
| Product thumbnail | `aspect-square object-cover rounded-lg` |
| Product gallery | `aspect-[4/3] object-cover rounded-lg` |
| Category image | `aspect-square object-cover rounded-full` hoặc `rounded-lg` |
| Avatar | `w-10 h-10 rounded-full object-cover` |
| Fallback | Hiển thị placeholder icon khi image lỗi |

---

## 11) Styling Rules

- **Primary:** TailwindCSS utility classes (layout, spacing, color, typography)
- **Complex cases:** CSS Modules (animations, pseudo-elements `::before/::after`, nhiều selector lồng nhau)
- **KHÔNG dùng:** styled-components, Emotion, inline styles
- **KHÔNG dùng:** Global CSS (trừ reset, base typography, layout skeleton)
- **Responsive:** Tailwind breakpoints `sm:`, `md:`, `lg:`, `xl:`

---

## 12) Performance Rules

| Rule | Implementation |
|------|---------------|
| Code splitting | `React.lazy()` cho page-level components + `Suspense` |
| Image lazy load | `loading="lazy"` attribute |
| Memoization | `React.memo` cho expensive components |
| Callback stability | `useCallback` cho handlers truyền xuống children |
| Computed values | `useMemo` cho expensive calculations |
| API caching | RTK Query automatic cache |
| Pagination | Không load tất cả — dùng paginated API |
| Tránh re-render | Kết hợp `React.memo`, `useMemo`, `useCallback` |

---

## 13) Error Handling

### Error UI Patterns

| Scenario | UI |
|----------|-----|
| 401 Unauthenticated | Redirect `/login`, toast "Phiên đăng nhập hết hạn" |
| 403 Forbidden | Inline message hoặc redirect về trang trước |
| 404 Not Found | Render `NotFoundPage` component |
| 422 Validation | Highlight fields + error messages bên dưới field |
| 422 Business rule | Toast error với `error.data.message` |
| 409 Conflict | Xử lý idempotency conflict (order đã được tạo) |
| 500 Server error | Toast "Lỗi hệ thống, vui lòng thử lại" |
| Network error | Toast "Không có kết nối mạng" |

---

## 14) Realtime (Laravel Echo + Pusher)

- Broadcast driver: Pusher
- Frontend: Laravel Echo + pusher-js
- Use cases: order status updates, admin dashboard metrics, notifications
- Dùng `useRealtime` hook để quản lý subscriptions và cleanup channels
- Ưu tiên queue cho broadcasting, không xử lý sync trên request path

---

## 15) Admin Dashboard

Admin sử dụng cùng project, route prefix `/admin`.

| Feature | Mô tả |
|---------|-------|
| Dashboard | Analytics: total users, orders, revenue, pending orders, low stock |
| Products | CRUD with variants, attributes, images |
| Categories | CRUD (không xóa nếu đang có products) |
| Orders | View, filter, cập nhật status theo state machine |
| Users | List, view, toggle active/block |
| Employees | CRUD (admin role only) |
| Coupons | CRUD with type, limits, date range |
| Reviews | List, approve, reject |

---

## 16) Notifications

- Laravel database notifications
- Realtime qua Laravel Echo + Pusher
- Use cases: order status changes, admin actions
- Endpoints: list, mark read, mark all read

---

## 17) File Naming

| Loại | Convention | Ví dụ |
|------|-----------|-------|
| Components | PascalCase | `ProductCard.jsx` |
| Hooks | camelCase, prefix `use` | `useCart.js` |
| Slices | camelCase, suffix `Slice` | `authSlice.js` |
| API modules | camelCase, suffix `Api` | `productApi.js` |
| Pages | PascalCase | `ProductListPage.jsx` |
| Utils | camelCase | `formatCurrency.js` |

---

## 18) Bug Notes

### Bug #1: WebSocket Reconnect

**Problem:** WebSocket mất kết nối không tự reconnect, gây mất realtime updates.
**Solution:** Sử dụng exponential backoff strategy cho reconnect logic.

### Bug #2: Cart State Lost After Refresh

**Problem:** Cart state bị mất sau khi refresh trang.
**Solution:** Persist Redux cart state vào localStorage, rehydrate khi app khởi động.

### Template — Thêm Bug Mới

```
## Bug #N: [Tiêu đề ngắn]

**Problem:** [Mô tả vấn đề]
**Root Cause:** [Nguyên nhân gốc, nếu biết]
**Solution:** [Cách giải quyết]
**Status:** [Fixed / In Progress / Investigating]
**Related:** [File, API endpoint, hoặc feature liên quan]
```

---

## 19) AI Coding Workflow

### Khi tạo component mới:
1. Xác định layer: page / feature / component / hook
2. Đặt đúng thư mục theo folder structure
3. Tham chiếu UI guidelines (section 10) cho styling
4. Dùng RTK Query, không fetch trực tiếp trong component
5. Tuân thủ file naming convention (section 17)

### Khi tạo form mới:
1. Dùng React Hook Form + Zod schema
2. Map 422 errors từ backend vào form fields (section 9)
3. Tuân thủ form input styling (section 10)

### Khi tạo API module mới:
1. Thêm vào `services/api/` với suffix `Api`
2. Inject vào `baseApi` với `injectEndpoints`
3. Định nghĩa `providesTags` / `invalidatesTags`
4. Không fetch trong component — dùng hook được export từ RTK Query

### Khi xây dựng tính năng Admin:
1. Route prefix `/admin`, bảo vệ bởi `RequireAdmin`
2. Dùng `adminApi` cho CRUD
3. Kiểm tra role/permission trước khi render action nhạy cảm

### Source of Truth (theo thứ tự ưu tiên):
1. `contracts/openapi.json` (API contract)
2. `docs/ai-playbook.md` (rules + workflow — file này)
3. `services/api/` (API modules hiện tại)
4. `features/` (Redux slices hiện tại)
