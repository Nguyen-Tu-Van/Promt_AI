# API Layer

Frontend dùng:

RTK Query

Location:

services/api/

---

# Base API

baseApi.js

config:

baseUrl
credentials: include

Example:

fetchBaseQuery({
  baseUrl: "/api/v1",
  credentials: "include"
})

---

# API modules

productApi.js
categoryApi.js
cartApi.js
orderApi.js
authApi.js
adminApi.js

---

# Example

productApi:

getProducts
getProductDetail
searchProducts

---

# Mutation

createOrder
addToCart
login

---

# Error handling

Global error middleware

Handle:

401
403
500

---

# Retry strategy

RTK Query retry for network errors.

---

# Response format

Backend response:

{
 status: true,
 message: "...",
 data: {}
}