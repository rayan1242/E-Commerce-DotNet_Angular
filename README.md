
# 🛒 E-Commerce App (ASP.NET Core + Angular)

This is a concept e-commerce application built using **.NET Core** for the backend and **Angular** for the frontend, with integrated payment processing via **Stripe**.

This project was inspired and developed through the Udemy course _"Learn to Build an E-Commerce App with .NET Core and Angular"_ by Neil Cummings.

---

## 📦 Technologies Used

### Backend:
- ASP.NET Core Web API
- Entity Framework Core
- C# Generics
- Repository + Unit of Work Pattern
- Specification Pattern
- SQL Server
- Caching (in-memory)

### Frontend:
- Angular
- Angular Routing
- Lazy Loading Modules
- Reactive Forms & Multi-Step Form Wizard
- Reusable Components
- Form Validation (sync + async)

### Payments:
- Stripe Integration

---

## 🚀 Key Features

- ✅ User authentication & authorization
- 🛍 Product catalog with filtering, sorting, pagination
- 🛒 Shopping cart and order checkout flow
- 💳 Stripe payment gateway
- 🔄 Persistent cart and order history
- 📦 Admin product & order management (optional)

---

## 🧠 What I Learned

- Setting up a full-stack development environment
- Creating a multi-project .NET Core solution with the CLI
- Building a modular Angular frontend with lazy-loaded features
- Implementing core software architecture patterns (Repository, UoW, Specification)
- Handling secure payments using Stripe
- Building real-world forms and validation logic in Angular

---

## 📁 Project Structure

```
E-commerce-DotNet-Angular-main/
├── API/                    # .NET Core Web API backend
├── Core/                   # Domain models and interfaces
├── Infrastructure/         # Data access, repositories, specifications
├── client/                 # Angular frontend app
├── skinet.sln              # Solution file
└── README.md
```

---

## 🔧 Getting Started

### Prerequisites

- [.NET 6 SDK](https://dotnet.microsoft.com/)
- [Node.js + npm](https://nodejs.org/)
- SQL Server
- Stripe Account (for keys)

---

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ecommerce-app.git
cd E-commerce-DotNet-Angular-main
```

### 2. Set up the backend

- Update the database connection string in `appsettings.json`
- Apply migrations:

```bash
cd API
dotnet ef database update
dotnet run
```

### 3. Set up the frontend

```bash
cd client
npm install
npm start
```

Access the app at: [http://localhost:4200](http://localhost:4200)

---

## ✅ Testing & Debugging

Use Swagger for testing backend APIs (usually at `http://localhost:5000/swagger` when running backend). Angular tests can be added with Karma and Jasmine.

---

## 📝 License

This project is for educational purposes. Stripe keys and credentials should be kept secure and never exposed in client code.

---
