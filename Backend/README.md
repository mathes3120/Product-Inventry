# product-inventory-management-backend

## 📌 Project Overview
This project is a backend REST API for managing product inventory.  
It allows users to add, update, delete, and view products while tracking stock levels.

The backend is built using **Node.js, Express.js, and MongoDB**.

---

## 🚀 Features
- User Authentication (JWT)
- Add Products
- Update Product Details
- Delete Products
- View Product List
- Inventory Stock Tracking

---

## 🛠 Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- dotenv

---

## 📂 Project Structure

inventory-backend
│
├── node_modules
│
├── src
│   ├── controllers
│   │   ├── auth.controller.js
│   │   └── product.controller.js
│   │
│   ├── db
│   │   └── db.js
│   │
│   ├── middlewares
│   │   └── auth.middleware.js
│   │
│   ├── models
│   │   ├── Product.js
│   │   └── User.js
│   │
│   ├── routes
│   │   ├── auth.routes.js
│   │   └── product.routes.js
│   │
│   └── server.js
│
├── .env
├── .gitignore
├── package.json
└── package-lock.json

---

## ⚙️ Installation

1️⃣ Clone the repository

git clone https://github.com/username/product-inventory-management-backend.git


2️⃣ Install dependencies

npm install

3️⃣ Run the server

npm run dev

Server runs on:

http://localhost:5000

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| POST | /api/v1/auth/register | Register user |
| POST | /api/v1/auth/login | Login user |
| GET | /api/v1/products | Get all products |
| POST | /api/v1/products | Add new product |
| PUT | /api/v1/products/:id | Update product |
| DELETE | /api/v1/products/:id | Delete product |

---

## 🔮 Future Improvements
- Frontend dashboard
- Product search
- Inventory alerts
- Role based access

---
