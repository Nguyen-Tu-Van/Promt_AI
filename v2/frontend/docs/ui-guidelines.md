# UI / Design Guidelines

> Quy tắc thiết kế UI cho Ecommerce Shop frontend.
> AI agent PHẢI tuân theo guidelines này để sinh UI nhất quán.

---

## Design Tool

- **UI Generation:** Sử dụng MCP Stitch để generate UI components
- Khi cần tạo UI mới, ưu tiên dùng Stitch để đảm bảo consistency
- Adapt output từ Stitch theo conventions bên dưới

---

## Styling Framework

- **Primary:** TailwindCSS (utility-first)
- **Complex cases:** CSS Modules (animations, pseudo-elements)
- **KHÔNG dùng:** styled-components, Emotion, inline styles

---

## Layout Rules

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
| Large | `lg:` (1024px) | 3-4 columns grid |
| XL | `xl:` (1280px) | Max width content |

---

## Typography

| Element | Classes |
|---------|---------|
| Page title (h1) | `text-2xl sm:text-3xl font-bold` |
| Section title (h2) | `text-xl sm:text-2xl font-semibold` |
| Card title (h3) | `text-lg font-semibold` |
| Body text | `text-sm sm:text-base` |
| Small/caption | `text-xs text-gray-500` |
| Price (primary) | `text-lg font-bold text-red-600` |
| Price (strikethrough) | `text-sm line-through text-gray-400` |

---

## Spacing Conventions

| Context | Class |
|---------|-------|
| Between form fields | `space-y-4` |
| Between sections | `space-y-6` hoặc `space-y-8` |
| Button group gap | `gap-3` |
| Grid gap | `gap-4 sm:gap-6` |
| Inline items | `gap-2` |

---

## Component Patterns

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
Default: border border-gray-300 rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500
Error:   border-red-500 focus:ring-red-500
Label:   text-sm font-medium text-gray-700 mb-1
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
| pending | `bg-yellow-100 text-yellow-800 px-2 py-1 rounded-full text-xs font-medium` |
| confirmed | `bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-medium` |
| shipping | `bg-purple-100 text-purple-800 px-2 py-1 rounded-full text-xs font-medium` |
| completed | `bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium` |
| cancelled | `bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium` |
| unpaid | `bg-gray-100 text-gray-800 px-2 py-1 rounded-full text-xs font-medium` |
| paid | `bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium` |
| failed | `bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium` |
| refunded | `bg-orange-100 text-orange-800 px-2 py-1 rounded-full text-xs font-medium` |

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
Header:    bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider px-4 py-3
Cell:      px-4 py-3 text-sm text-gray-900
Row hover: hover:bg-gray-50
```

---

## Empty States

- Hiển thị icon + message + CTA button
- Ví dụ: Giỏ hàng trống → icon cart + "Giỏ hàng trống" + button "Tiếp tục mua sắm"

## Loading States

| Type | Usage |
|------|-------|
| Skeleton | Cho content areas (product list, order list) |
| Spinner | Cho buttons, small areas |
| Full page | Spinner center cho route-level loading (Suspense fallback) |

---

## Toast Notifications

| Type | Usage |
|------|-------|
| Success | Thêm vào giỏ, đặt hàng thành công, cập nhật thành công |
| Error | API error, validation, network error |
| Info | Thông báo chung |

---

## Currency Formatting

```js
// Luôn format tiền VND theo chuẩn
const formatCurrency = (amount) =>
  new Intl.NumberFormat("vi-VN", { style: "currency", currency: "VND" }).format(amount);

// Output: 29.990.000 ₫
```

---

## Image Handling

| Context | Rules |
|---------|-------|
| Product thumbnail | `aspect-square object-cover rounded-lg` |
| Product gallery | `aspect-[4/3] object-cover rounded-lg` |
| Category image | `aspect-square object-cover rounded-full` hoặc `rounded-lg` |
| Avatar | `w-10 h-10 rounded-full object-cover` |
| Fallback | Hiển thị placeholder icon khi image lỗi |
