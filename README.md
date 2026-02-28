# 🛒 ShopNest — Full-Stack E-Commerce Platform

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-005C84?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=JSON%20web%20tokens)](https://jwt.io/)

> A production-grade e-commerce platform with product catalog, cart management, order processing, and secure payments — built with Spring Boot microservices and React.

---

## 📋 Table of Contents
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)

---

## ✨ Features

- 🛍️ **Product Catalog** — Browse, search, and filter products by category/price/rating
- 🛒 **Cart Management** — Add, update, remove items with persistent cart state
- 📦 **Order Management** — Full order lifecycle: place → process → ship → deliver
- 🔐 **JWT Auth** — Secure user authentication and session management
- 👑 **Admin Dashboard** — Product, inventory, order, and user management
- 💳 **Payment Integration** — Payment gateway integration with order confirmation
- 📊 **Order History** — Track past orders with status and invoice download
- ⭐ **Product Reviews** — Rating and review system for products
- 🔔 **Email Notifications** — Order confirmation and status update emails

---

## 🏗️ Architecture

```
shopnest/
├── backend/                            # Spring Boot REST API
│   └── src/main/java/com/shopnest/
│       ├── controller/
│       │   ├── ProductController.java
│       │   ├── CartController.java
│       │   ├── OrderController.java
│       │   ├── UserController.java
│       │   └── AdminController.java
│       ├── service/
│       │   ├── ProductService.java
│       │   ├── CartService.java
│       │   ├── OrderService.java
│       │   └── PaymentService.java
│       ├── repository/                 # Spring Data JPA
│       ├── model/
│       │   ├── Product.java
│       │   ├── Category.java
│       │   ├── Cart.java
│       │   ├── CartItem.java
│       │   ├── Order.java
│       │   ├── OrderItem.java
│       │   └── User.java
│       ├── dto/                        # Request/Response DTOs
│       ├── security/                   # JWT Security Config
│       ├── exception/                  # Custom Exception Handling
│       └── config/                     # App Configuration
│
└── frontend/                           # React + Context API
    └── src/
        ├── components/
        │   ├── ProductCard/
        │   ├── Cart/
        │   ├── Checkout/
        │   └── AdminPanel/
        ├── pages/
        │   ├── HomePage.jsx
        │   ├── ProductPage.jsx
        │   ├── CartPage.jsx
        │   └── OrderHistoryPage.jsx
        ├── context/
        │   ├── AuthContext.jsx
        │   └── CartContext.jsx
        └── services/                   # API Integration
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.x |
| Security | Spring Security + JWT |
| Frontend | React 18, Context API, Axios |
| Database | MySQL 8.0 |
| ORM | Spring Data JPA / Hibernate |
| Build Tool | Maven |
| API Testing | Postman |

---

## 🚀 Getting Started

### Prerequisites
- Java 17+, Node.js 18+, MySQL 8.0, Maven 3.8+

### Backend Setup
```bash
git clone https://github.com/Amanrai1480/ShopNest-Ecommerce.git
cd ShopNest-Ecommerce/backend
# Set DB credentials in application.properties
mvn spring-boot:run
```

### Frontend Setup
```bash
cd ShopNest-Ecommerce/frontend
npm install
npm start
```

---

## 📡 API Endpoints

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products (paginated) |
| GET | `/api/products/search?q=` | Search products |
| GET | `/api/products/{id}` | Get product by ID |
| GET | `/api/products/category/{id}` | Get by category |
| POST | `/api/admin/products` | Add product (Admin) |
| PUT | `/api/admin/products/{id}` | Update product (Admin) |
| DELETE | `/api/admin/products/{id}` | Delete product (Admin) |

### Cart
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cart` | Get current user's cart |
| POST | `/api/cart/add` | Add item to cart |
| PUT | `/api/cart/update` | Update item quantity |
| DELETE | `/api/cart/remove/{itemId}` | Remove item |
| DELETE | `/api/cart/clear` | Clear entire cart |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders` | Place a new order |
| GET | `/api/orders/user` | Get user's orders |
| GET | `/api/orders/{orderId}` | Get order details |
| PUT | `/api/admin/orders/{id}/status` | Update order status (Admin) |

---

## 🗄️ Database Schema

```sql
Categories     (id, name, description, image_url)
Products       (id, name, description, price, stock_quantity,
                category_id, image_url, rating, created_at)
Users          (id, name, email, password, role, phone, address)
Carts          (id, user_id, created_at, updated_at)
Cart_Items     (id, cart_id, product_id, quantity)
Orders         (id, user_id, total_amount, status,
                shipping_address, payment_status, ordered_at)
Order_Items    (id, order_id, product_id, quantity, price_at_purchase)
Reviews        (id, user_id, product_id, rating, comment, created_at)
```

---

## 📄 License
[MIT](LICENSE)
