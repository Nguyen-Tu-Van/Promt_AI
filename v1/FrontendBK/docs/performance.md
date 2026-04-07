# Performance Strategy

---

# Code splitting

Use React lazy.

Example:

const ProductPage = lazy(() => import(...))

---

# Image optimization

Use:

lazy loading
modern formats

---

# API caching

RTK Query cache.

---

# Pagination

Product list:

cursor pagination

---

# Avoid re-render

Use:

memo
useMemo
useCallback