# Authentication Strategy

Backend sử dụng:

Laravel Sanctum

Token lưu trong: localStorage

Browser tự gửi token khi gọi API.

---

# Guest browsing

User KHÔNG cần login để:

- xem sản phẩm
- xem category
- search
- xem product detail

---

# Login required actions

User phải login khi:

add to cart
wishlist
checkout
review
order history

---

# Auth Flow

Guest user

↓
Browse product

↓
Click add to cart

↓
Redirect login

↓
Login success

↓
Return previous action

---

# Auth API

POST /login
POST /register
POST /logout
GET /me

---

# Redux Auth State

authSlice

state:

user
isAuthenticated
loading

---

# Protected Routes

Admin routes:

/admin/*

Require:

admin role

---

# Auth Guard

Component:

RequireAuth
RequireAdmin