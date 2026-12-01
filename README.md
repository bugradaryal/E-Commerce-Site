# 🛒 ShopGrid — E-Commerce Web Application

An e-commerce web application built with ASP.NET Core MVC, with a customer side and an admin panel. Customers can browse products by category, sort and filter them, manage a shopping cart, and place orders. Admins manage products and users from a dedicated panel.

![.NET Core](https://img.shields.io/badge/.NET_Core-3.1-512BD4)
![EF Core](https://img.shields.io/badge/EF_Core-5.0.3-blue)
![SQL Server](https://img.shields.io/badge/SQL_Server-Express-CC2927)
![Status](https://img.shields.io/badge/status-legacy-lightgrey)

> **📦 Legacy project:** This is an old project that is no longer maintained. It worked at the time it was written (around 2022) with the versions listed below. It may not build or run with current SDKs, packages, or Visual Studio versions, and some dependencies are end-of-life. It is kept here for reference and portfolio purposes.

## 📌 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Admin Login](#-admin-login)
- [Project Structure](#-project-structure)
- [Author](#-author)

## ✨ Features

### Customer side
- **Authentication:** Register, log in, and log out (ASP.NET Core Identity)
- **Product listing:** Paging, sorting (by name, price, or type), and filtering by product type
- **Product details page**
- **Shopping cart:** Add items, update quantities, remove items. The cart is stored in both session and cookie, so it survives closing the browser
- **Checkout:** Place an order with full name, email, phone, and address. An order summary is sent by email (MailKit). Login is required to access the cart and checkout
- **About** and **Contact** pages

### Admin panel (`/admin`)
- **Product management:** Add, edit, delete, and search products
- **User management:** Add and delete users, grant or revoke admin rights
- Admin pages are only accessible to users in the `Admin` role

### Pre-seeded categories
Electronics, Office, Sports, Cosmetics, and Fashion categories are added automatically when the database is created.

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core MVC (`netcoreapp3.1`) |
| Authentication | ASP.NET Core Identity |
| ORM / Database | Entity Framework Core 5.0.3 + SQL Server (Express) |
| Email | MailKit 3.2.0 |
| Frontend | Razor views, HTML, CSS, JavaScript |
| Architecture | Repository + Unit of Work, ViewModels, and DTOs |

## 🚀 Getting Started

### Prerequisites
- [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet/3.1) (or Visual Studio 2019/2022 with .NET Core 3.1 support)
- SQL Server Express (or any other SQL Server instance)
- The `dotnet-ef` tool:
  ```bash
  dotnet tool install --global dotnet-ef --version 5.0.3
  ```

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/bugradaryal/E-Commerce-Site.git
cd E-Commerce-Site/eticaretsitesi

# 2. Edit the connection string in appsettings.json (see below)

# 3. Create the database
dotnet ef database update

# 4. Run the application
dotnet run
```

By default the app runs at `https://localhost:5001` and `http://localhost:5000`. If you run it with IIS Express from Visual Studio, the address is `http://localhost:53770`.

## ⚙️ Configuration

### Database connection
Edit the connection string in `eticaretsitesi/appsettings.json` to match your SQL Server setup:

```json
"ConnectionStrings": {
  "ProductContext": "Server=.\\SQLEXPRESS;Database=eticaretsitesidb;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

### Email sending
Order confirmation emails are sent via Gmail SMTP (`smtp.gmail.com:465`) in the `Checkout_done` method of `Controllers/CartController.cs`. To use it in your own environment, replace the sender address and password in that method with **your own account**. Instead of hardcoding the password, use [User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or an environment variable.

## 🔑 Admin Login

A default admin account is checked on every app start and created if missing, by the `CreateAdminUser` method in `Models/DataLayer/ProductContext.cs`:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `123asd` |

The admin panel is available at `/admin/products`. To change the default credentials, edit the same file. If an admin account already exists, you need to recreate the database for the change to take effect.

> ⚠️ The default admin can grant admin rights to other users and create admin accounts. Change these credentials before any real deployment.

## 🗂️ Project Structure

```
E-Commerce-Site/
├── eticaretsitesi.sln
└── eticaretsitesi/
    ├── Areas/Admin/          # Admin panel (Products and User controllers, views)
    ├── Controllers/          # Home, Products, Cart, Account, About, Contact
    ├── Models/
    │   ├── DomainModels/     # User, Product, ProductType, Image, Cart, CartItem
    │   ├── DataLayer/        # DbContext, Repository / Unit of Work, query options, seed data
    │   ├── DTOs/             # Data transfer objects
    │   ├── ViewModels/       # Login, Register, Cart, ProductList, etc.
    │   ├── Grid/             # Paging, sorting, and filtering infrastructure
    │   └── ExtensionMethods/ # Session, cookie, and other helpers
    ├── Migrations/           # EF Core migrations
    ├── Views/                # Razor views
    ├── wwwroot/              # CSS, JS, and images
    ├── Startup.cs
    └── Program.cs
```
