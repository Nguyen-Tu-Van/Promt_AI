# Frontend Architecture

> Tài liệu kiến trúc frontend cho dự án Ecommerce Shop.
> Frontend consume REST API từ Laravel backend (Sanctum auth api token).

---

## Tech Stack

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

## Architecture Layers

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

---

## Folder Structure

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

---

## Layer Responsibilities

| Layer | Responsibility |
|-------|---------------|
| **Pages** | Route-level components, compose UI from features & components |
| **Features** | Business logic, Redux slices (auth, cart, wishlist, adminUI) |
| **Components** | Reusable UI elements, no business logic |
| **Services** | API communication via RTK Query, no direct fetch in components |
| **Hooks** | Reusable logic, abstract complex operations |

---

## State Management

| Type | Tool | Examples |
|------|------|---------|
| Global state | Redux Toolkit | auth, cart, wishlist, admin UI |
| Server state | RTK Query | products, orders, categories, reviews |
| Local state | useState / useReducer | modal open, form state, filter UI |

### RTK Query Cache Tags

```
tagTypes: ['Product', 'Category', 'Order', 'Cart', 'Wishlist',
           'Address', 'Review', 'Coupon', 'Notification', 'User']
```

Sử dụng `providesTags` / `invalidatesTags` để tự động refetch.

### Cart Strategy
- Lưu trong Redux + localStorage
- Khi login: merge cart với server

### Wishlist Strategy
- Guest: localStorage
- Authenticated: database (sync khi login)

---

## Authentication

- **Method:** Laravel Sanctum Bearer Token
- **Storage:** localStorage
- Token không expire — revoke khi logout
- Guest browsing cho: catalog, search, product detail
- Login required cho: cart, wishlist, checkout, review, orders

### Auth Flow

```
Guest → Browse products → Click "Add to Cart"
    → Redirect to Login → Login success
    → Return to previous action
```

### Route Guards

| Component | Protect |
|-----------|---------|
| `RequireAuth` | User routes (cart, orders, profile, ...) |
| `RequireAdmin` | Admin routes (/admin/*) |

---

## Styling Rules

- **Primary:** Tailwind utility classes (layout, spacing, color, typography)
- **Complex cases:** CSS Modules (animations, pseudo-elements, nested selectors)
- **Avoid:** Global CSS (trừ reset, typography global, layout global)
- **Responsive:** Tailwind breakpoints (sm, md, lg, xl)

---

## Performance

| Technique | Implementation |
|-----------|---------------|
| Code splitting | `React.lazy()` + `Suspense` |
| Image optimization | Lazy loading, modern formats |
| API caching | RTK Query cache |
| Pagination | Cursor/offset pagination |
| Avoid re-render | `React.memo`, `useMemo`, `useCallback` |

---

## Realtime

- **Technology:** Laravel Echo + Pusher
- **Use cases:** Order status updates, admin dashboard, notifications

---

## Admin Dashboard

Admin sử dụng cùng project, route prefix `/admin`.

| Feature | Description |
|---------|-------------|
| Dashboard | Analytics: total users, orders, revenue, pending orders, low stock |
| Products | CRUD with variants, attributes, images |
| Categories | CRUD (cannot delete if has products) |
| Orders | View, filter, update status (state machine) |
| Users | List, view, toggle active/block |
| Employees | CRUD (admin role only) |
| Coupons | CRUD with type, limits, date range |
| Reviews | List, approve, reject |

---

## API Error Handling

Global error middleware xử lý:

| Code | Action |
|------|--------|
| 401 | Redirect to login, clear auth state |
| 403 | Show forbidden message |
| 422 | Show validation errors on form |
| 500 | Show generic error notification |