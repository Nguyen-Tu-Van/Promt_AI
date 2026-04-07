# CSS Strategy

Use TailwindCSS.

Rules:

Không viết CSS inline.

Ưu tiên:

Tailwind utility classes:
layout
spacing
color
typography

CSS Modules dùng khi style phức tạp hoặc cần encapsulation:
animation
complex hover
pseudo elements (::before)
nhiều selector lồng nhau

* Tránh global css:
Không nên viết:

.product-card {
  ...
}

Trừ khi:
reset CSS
typography global
layout global
---

# Component styles

Reusable components trong:

components/ui/

Example:

Button
Input
Modal
Card

---

# Layout styles

components/layout/

Navbar
Footer
Sidebar

---

# Responsive

Use Tailwind breakpoints:

sm
md
lg
xl