# Coding Skills & Rules

> Quy tắc code và patterns cho frontend development.

---

## General Rules

- Component dưới 200 dòng (tùy logic, có thể hơn 1 chút)
- Không gọi API trực tiếp trong component — luôn dùng RTK Query
- Avoid prop drilling — dùng hooks hoặc Redux
- Prefer composition over inheritance
- Extract hook nếu logic phức tạp
- Component phải: nhỏ, reusable, testable

---

## Component Patterns

### Structure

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

### Reusable UI Components (`components/ui/`)

- Button, Input, Modal, Card, Badge, Select, Textarea
- Không chứa business logic
- Props-driven, flexible

### Layout Components (`components/layout/`)

- Navbar, Footer, Sidebar, AdminLayout
- Responsive (Tailwind breakpoints: sm, md, lg, xl)

---

## Hook Patterns

### Custom Hooks

| Hook | Responsibilities |
|------|-----------------|
| `useAuth` | Login, logout, register, current user, isAuthenticated |
| `useCart` | addItem, removeItem, updateQuantity, cart state |
| `useProducts` | Product list, filters, search, pagination |
| `useDebounce` | Debounce input values (search, filters) |
| `useRealtime` | Laravel Echo subscriptions, channel management |

### Rules

- Hook tên bắt đầu bằng `use`
- Mỗi hook 1 responsibility
- Return object `{ data, loading, error, actions }` pattern

---

## Form Patterns

### Library

- **React Hook Form** cho form management
- **Zod** cho validation schema

### Key Forms

| Form | Fields | Validation |
|------|--------|------------|
| Login | email, password | required, email format, min:8 |
| Register | name, email, password, password_confirmation, phone | required fields, email unique, password confirmed |
| Checkout | address_id, payment_method, coupon_code, note | address required, payment enum |
| Product Create (Admin) | category_id, name, slug, description, variants[] | required fields, unique slug/sku |
| Address | label, receiver_name, phone, province, district, ward, address_detail, is_default | required except label & is_default |
| Review | product_id, rating, comment | rating 1-5, product exists |
| Coupon (Admin) | code, type, value, min_order_amount, max_discount_amount, usage_limit, starts_at, expires_at | code unique, type enum, dates |

### Pattern

```jsx
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema)
})
```

---

## API Integration Patterns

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

### API Modules (`services/api/`)

| Module | Key Endpoints |
|--------|--------------|
| `authApi` | login, register, logout, getMe |
| `productApi` | getProducts, getProductDetail, searchProducts |
| `categoryApi` | getCategories, getCategoryBySlug |
| `cartApi` | getCart, addItem, updateItem, removeItem |
| `orderApi` | getOrders, createOrder, getOrderDetail, cancelOrder |
| `wishlistApi` | getWishlist, addToWishlist, removeFromWishlist |
| `addressApi` | getAddresses, createAddress, updateAddress, deleteAddress |
| `couponApi` | validateCoupon |
| `reviewApi` | getProductReviews, submitReview |
| `notificationApi` | getNotifications, markRead, markAllRead |
| `adminApi` | dashboard, admin CRUD cho products/categories/orders/users/employees/coupons/reviews |

### Mutations with Side Effects

```js
// Invalidate cache after mutation
createOrder: builder.mutation({
  invalidatesTags: ['Cart', 'Order']
})
```

---

## State Patterns

### Redux Slices

| Slice | State Fields |
|-------|-------------|
| `authSlice` | user, token, isAuthenticated, loading |
| `cartSlice` | items, total (synced with localStorage) |
| `wishlistSlice` | items (guest: localStorage, auth: server) |
| `adminUISlice` | sidebarOpen, filters, selectedItems |

### Persistence Strategy

```
Cart  → Redux + localStorage → merge with server on login
Wishlist → localStorage (guest) → sync to DB on login
Auth token → localStorage → set in RTK Query headers
```

---

## Styling Rules

### TailwindCSS (Primary)

- Dùng utility classes cho: layout, spacing, color, typography
- Responsive: `sm:`, `md:`, `lg:`, `xl:` prefixes

### CSS Modules (Complex Cases)

- Animations, complex hover effects
- Pseudo-elements (::before, ::after)
- Nhiều selector lồng nhau

### Avoid

- Global CSS (trừ reset, base typography, layout skeleton)
- Inline styles
- CSS-in-JS (không dùng styled-components)

---

## Performance Rules

| Rule | Implementation |
|------|---------------|
| Code splitting | `React.lazy()` cho page-level components |
| Image lazy load | `loading="lazy"` attribute |
| Memoization | `React.memo` cho expensive components |
| Callback stability | `useCallback` cho handlers passed to children |
| Computed values | `useMemo` cho expensive calculations |
| API caching | RTK Query automatic cache |
| Pagination | Không load tất cả — dùng paginated API |

---

## Error Handling Rules

### API Errors

```
401 → Clear auth state, redirect to login
403 → Show "Access Denied" message
404 → Show "Not Found" page
422 → Map errors to form fields
500 → Show generic error notification
409 → Handle idempotency conflict (order already created)
```

### Global Error Middleware (RTK Query)

```js
// In baseApi.js — custom baseQuery wrapper
const baseQueryWithErrorHandling = async (args, api, extraOptions) => {
  const result = await baseQuery(args, api, extraOptions);

  if (result.error) {
    const { status } = result.error;

    if (status === 401) {
      // Auto-logout: clear token + redirect
      api.dispatch(logout());
    }

    if (status === 500) {
      // Show generic toast
      toast.error("Đã xảy ra lỗi, vui lòng thử lại sau.");
    }
  }

  return result;
};
```

### Form Validation Errors (422)

```js
// Map backend errors to React Hook Form
if (error?.status === 422 && error?.data?.errors) {
  Object.entries(error.data.errors).forEach(([field, messages]) => {
    setError(field, { type: "server", message: messages[0] });
  });
}
```

### Error UI Patterns

| Scenario | UI |
|----------|-----|
| 401 Unauthenticated | Redirect `/login`, toast "Phiên đăng nhập hết hạn" |
| 403 Forbidden | Inline message hoặc redirect về trang trước |
| 404 Not Found | Render `NotFoundPage` component |
| 422 Validation | Highlight fields + error messages bên dưới |
| 422 Business rule | Toast error với `error.data.message` |
| 500 Server error | Toast "Lỗi hệ thống, vui lòng thử lại" |
| Network error | Toast "Không có kết nối mạng" |

---

## File Naming

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `ProductCard.jsx` |
| Hooks | camelCase, `use` prefix | `useCart.js` |
| Slices | camelCase, `Slice` suffix | `authSlice.js` |
| API modules | camelCase, `Api` suffix | `productApi.js` |
| Pages | PascalCase | `ProductListPage.jsx` |
| Utils | camelCase | `formatCurrency.js` |
