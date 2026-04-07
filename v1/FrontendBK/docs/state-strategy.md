# State Management Strategy

Use Redux Toolkit.

State chia 3 loại:

1 Global state
2 Server state
3 Local state

---

# Global State (Redux)

Redux store chứa:

auth
cart
wishlist
admin UI state

Example:

authSlice
cartSlice
wishlistSlice

---

# Server State

Managed bởi RTK Query.

Không lưu server data trong Redux slice.

Example:

productApi
orderApi
categoryApi

---

# Local State

Component state:

useState

Ví dụ:

modal open
form state
filter UI

---

# Redux Folder

features/

auth/
authSlice.js

cart/
cartSlice.js

wishlist/
wishlistSlice.js

admin/
adminUISlice.js

---

# RTK Query

services/api/

baseApi.js

productApi.js
orderApi.js
authApi.js
categoryApi.js
adminApi.js

---

# Cache strategy

RTK Query cache

tagTypes:

Product
Category
Order
Cart

Example:

providesTags
invalidatesTags

---

# Cart Strategy

Cart lưu trong:

Redux + LocalStorage

Khi login:

merge cart server

---

# Wishlist Strategy

Guest:

localStorage

User:

database

sync khi login