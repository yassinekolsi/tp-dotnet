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

---

## 🔍 Senior Dev Code Review

<details>
<summary><b>⚠️ Click to expand — honest critique from a senior dev perspective</b></summary>

### 🔴 Critical Issues

**1. Hardcoded DB credentials in source code**
- `appsettings.json` has `Password=;` and `User=root` committed directly. In a real project, use **User Secrets** (`dotnet user-secrets`) or environment variables. Never commit credentials.

**2. Swallowed exceptions in `GenericRepository.SaveAsync()` and `UnitOfWork.SaveAsync()`**
```csharp
catch (Exception)
{
    return false;  // ❌ Silently swallowing ALL exceptions
}
```
This is a **cardinal sin**. You lose all diagnostic information. At minimum, log the exception. Better yet, let it propagate and handle it at the controller/middleware level.

**3. `GenericRepository` takes `DbContext` but DI registers `ApplicationDbContext`**
```csharp
public GenericRepository(DbContext context) // ← base class
```
```csharp
builder.Services.AddScoped(typeof(IGenericRepository<>), typeof(GenericRepository<>));
```
This will fail at runtime because DI can't resolve `DbContext` — only `ApplicationDbContext` is registered. The constructor should accept `ApplicationDbContext`.

### 🟡 Design Smells

**4. Each repo method calls `SaveAsync()` internally**
```csharp
public async Task<T> AddAsync(T entity)
{
    await _dbSet.AddAsync(entity);
    await SaveAsync();  // ❌ Saves immediately — defeats UoW purpose
    return entity;
}
```
The **entire point** of Unit of Work is to batch multiple operations and commit once. If every Add/Update/Delete auto-saves, you lose transactional consistency.

**5. `PagingInfo` in `MovieListViewModel.cs` — two classes in one file**
```csharp
public class MovieListViewModel { ... }
public class PagingInfo { ... }  // ← should be its own file
```
One class per file is a fundamental C# convention.

**6. Inconsistent project naming**
- TP2, TP3, TP4 all use `MoviesCrudApp.csproj` — confusing in a single solution
- TP1 uses `tp1.csproj` (good), TP5 uses `IdentityApp.csproj` (good)
- The root namespace is `MoviesCrudApp` across 3 different projects — collision risk

**7. ViewBag abuse for dropdown data**
```csharp
ViewBag.Genres = _context.Genres.OrderBy(g => g.Name).ToList();
```
Use strongly-typed ViewModels with a `SelectList` property instead. `ViewBag` is dynamic, has no compile-time safety, and makes refactoring fragile.

**8. Direct `DbContext` usage in controllers (TP2–TP3)**
```csharp
private readonly ApplicationDbContext _context;
```
Controllers should depend on a service or repository interface, not the raw DB context. TP4 fixes this, but TP2-3 coupling the controller directly to EF is a violation of **Separation of Concerns**.

### 🟢 Minor / Style Issues

**9. Mixed language comments**
- French comments in code: `// Nombre d'éléments par page`, `// Requête de base avec include du Genre`
- French validation messages: `"Le titre est requis"`
- Pick one language for the entire codebase (English recommended for open-source)

**10. No async naming convention violations**
- `MovieExists()` is synchronous but could be async — inconsistency with the rest of the controller

**11. Missing `AsNoTracking()` on read-only queries**
- `Index()`, `Details()`, `Delete()` load entities for display only. They should use `.AsNoTracking()` for better performance.

**12. `RepositoryDemoService` & `ServicesController` are demo code left in the project**
- Demo/scratch code shouldn't ship in the final codebase

**13. No input validation middleware or global error handling**
- No `app.UseExceptionHandler()` in development mode (TP2–4)
- No global model validation filters

**14. TP5 models `Produit` and `PanierParUser` feel completely disconnected**
- They have nothing to do with the Identity auth lab and look like they were thrown in last-minute. No controllers reference them.

### 📊 Verdict

| Aspect | Score | Notes |
|--------|:-----:|-------|
| Functionality | 7/10 | CRUD works, pagination works, Identity works |
| Architecture | 5/10 | Good progression but repos auto-save defeats UoW |
| Code Quality | 4/10 | Swallowed exceptions, mixed languages, naming inconsistency |
| Security | 3/10 | Hardcoded creds, no input sanitization, weak password policy |
| Testability | 3/10 | No unit tests, no integration tests, tight coupling in TP2-3 |
| Documentation | 2/10 | No README existed before, minimal inline docs |

**Overall: 4/10** — Functional lab code but not production-ready. The progression from TP1→TP5 shows good learning intent, but several fundamental mistakes (swallowed exceptions, auto-saving repos, hardcoded creds) would get flagged in any code review.

</details>

---

## 📄 License

This project is for educational purposes — university lab work for ASP.NET Core MVC.
