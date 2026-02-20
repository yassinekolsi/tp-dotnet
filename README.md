# 🎬 TP .NET — ASP.NET Core MVC Labs

> A progressive series of 5 hands-on labs (TPs) building a **Movies CRUD application** with ASP.NET Core 8 MVC, Entity Framework Core, Repository Pattern, and Identity Authentication.

---

## 📁 Project Structure

```
tp_dotnet/
├── tp_dotnet.sln            # Root solution (all 5 TPs)
├── .gitignore
│
├── tp1/                     # TP1 — MVC Fundamentals
│   ├── Controllers/
│   │   ├── HomeController.cs
│   │   └── MovieController.cs
│   ├── Models/
│   ├── Views/
│   ├── ViewModels/
│   └── tp1.csproj
│
├── tp2/                     # TP2 — CRUD with EF Core + MySQL
│   ├── Controllers/
│   │   ├── HomeController.cs
│   │   └── MoviesController.cs
│   ├── Data/
│   │   └── ApplicationDbContext.cs
│   ├── Models/
│   │   ├── Movie.cs
│   │   ├── Genre.cs
│   │   └── ViewModels/
│   ├── Migrations/
│   ├── Views/
│   └── MoviesCrudApp.csproj
│
├── tp3/                     # TP3 — Extended Models & Audit Log
│   ├── Controllers/
│   │   ├── MoviesController.cs
│   │   ├── CustomersController.cs
│   │   └── MembershipTypesController.cs
│   ├── Data/
│   │   ├── ApplicationDbContext.cs
│   │   └── Interceptors/
│   │       └── AuditLogInterceptor.cs
│   ├── Models/
│   │   ├── Movie.cs, Customer.cs, Genre.cs
│   │   ├── MembershipType.cs, AuditLog.cs
│   │   └── ViewModels/
│   ├── Migrations/
│   └── MoviesCrudApp.csproj
│
├── tp4/                     # TP4 — Repository, UoW & Services
│   ├── Controllers/
│   │   ├── MoviesController.cs
│   │   ├── CustomersController.cs
│   │   ├── RepositoryController.cs
│   │   └── ServicesController.cs
│   ├── Data/
│   ├── Models/
│   ├── Repositories/
│   │   ├── IGenericRepository.cs
│   │   ├── GenericRepository.cs
│   │   ├── IUnitOfWork.cs
│   │   ├── UnitOfWork.cs
│   │   ├── IMovieRepository.cs / MovieRepository.cs
│   │   ├── ICustomerRepository.cs / CustomerRepository.cs
│   │   ├── IGenreRepository.cs / GenreRepository.cs
│   │   └── IMembershipTypeRepository.cs / MembershipTypeRepository.cs
│   ├── Services/
│   │   ├── IMovieService.cs
│   │   ├── MovieService.cs
│   │   └── RepositoryDemoService.cs
│   ├── Views/
│   └── MoviesCrudApp.csproj
│
└── tp5/                     # TP5 — Identity & Authentication
    └── IdentityApp/
        ├── Areas/Identity/Pages/Account/
        │   ├── Login.cshtml.cs
        │   └── Register.cshtml.cs
        ├── Controllers/
        ├── Data/
        ├── Models/
        │   ├── ApplicationUser.cs
        │   ├── Produit.cs
        │   └── PanierParUser.cs
        ├── Services/
        │   └── EmailSender.cs
        └── IdentityApp.csproj
```

---

## 🧭 Architecture Diagram

![ ASP.NET Core MVC Pipeline](./_-%20visual%20selection.png)

---

## 🧪 TP Progression Overview

| TP | Topic | Key Concepts | Database |
|:--:|-------|-------------|----------|
| **1** | MVC Fundamentals | Controllers, Views, Models, ViewModels, Routing | None |
| **2** | CRUD + EF Core | Entity Framework, Migrations, MySQL, Seed Data, Pagination, Sorting, Search | MySQL |
| **3** | Extended Models | Customers, MembershipTypes, AuditLog Interceptor, ViewModels | MySQL |
| **4** | Design Patterns | Generic Repository, Unit of Work, Service Layer, DI, LINQ queries | MySQL |
| **5** | Authentication | ASP.NET Core Identity, Login/Register, Email confirmation, Lockout, Custom `ApplicationUser` | SQLite |

---

## 🛠️ Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [MySQL](https://dev.mysql.com/downloads/) (for TP2–TP4) or update `appsettings.json` with your DB connection
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/) + C# Dev Kit

## 🚀 Getting Started

```bash
# Clone the repo
git clone <repo-url>
cd tp_dotnet

# Restore all projects
dotnet restore

# Run a specific TP (e.g., TP2)
cd tp2
dotnet run
```

> **Note (TP2–TP4):** Update the MySQL connection string in `appsettings.json` before running:
> ```json
> "ConnectionStrings": {
>   "DefaultConnection": "Server=localhost;Database=MoviesDb;User=root;Password=YOUR_PASSWORD;"
> }
> ```

> **Note (TP5):** Uses SQLite — no external database needed. Run `dotnet ef database update` to create the local `app.db`.

## 📄 License

This project is for educational purposes — university lab work for ASP.NET Core MVC.
