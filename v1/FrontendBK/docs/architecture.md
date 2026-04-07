# Frontend Architecture

Project: Ecommerce Website  
Frontend stack:

- React (Vite)
- Redux Toolkit
- RTK Query
- React Hook Form
- React Router
- TailwindCSS

Frontend consume API từ Laravel backend.

---

# Architecture Layers

UI Layer
↓
Page Layer
↓
Feature Layer
↓
API Layer (RTK Query)
↓
Backend API

---

# Folder Structure

src/

app/
store.js
provider.jsx

features/
auth/
product/
cart/
wishlist/
order/
admin/

pages/
home/
product/
cart/
checkout/
profile/
admin/

components/
ui/
layout/
common/

hooks/

services/
api/

utils/

types/

routes/

---

# Responsibilities

Pages

- route level components
- compose UI

Features

- business logic
- redux slices

Components

- reusable UI

Services

- API communication
- RTK Query

Hooks

- reusable logic

---

# State types

Global state (Redux)

- auth
- cart
- wishlist
- admin

Server state

RTK Query

UI state

useState / useReducer

---

# Admin Dashboard

Admin sử dụng cùng project nhưng route prefix:

/admin

Admin có:

- dashboard analytics
- product management
- order management
- user management

---

# Principles

Không gọi API trực tiếp trong component.

Luôn dùng:

RTK Query

---

Component phải:

- nhỏ
- reusable
- testable