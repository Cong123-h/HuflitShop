# HuflitShop

A fashion e-commerce web application built with **ASP.NET Core MVC (.NET 5)**, **Entity Framework Core**, and **SQL Server**. The application supports multi-role administration (`Admin`, `Employee`, `Customer`), size-based inventory management, OAuth login, PayPal Sandbox checkout, and monthly/yearly revenue and profit reporting.

## Tech Stack

- **Backend:** .NET 5, ASP.NET Core MVC, Entity Framework Core 5, ASP.NET Core Identity, Repository Pattern
- **Database:** Microsoft SQL Server (EF Core Migrations & SQL Seed Script `tracyshop.sql`)
- **Authentication & Email:** ASP.NET Core Identity (RBAC), Google OAuth, Facebook OAuth, MailKit / SMTP
- **Payment Integration:** Cash on Delivery (COD) & PayPal Sandbox SDK (`PayPal`)
- **Frontend:** Razor Views, HTML5, CSS3, Bootstrap, jQuery, Chart.js, Font Awesome, SweetAlert

## Key Features

### Customer Storefront
- Browse fashion products by category, search & filter items, view multiple product images, available sizes (`ProductSize`), promotions, and customer reviews.
- **Authentication & Account:** User registration, email confirmation & password reset via SMTP (`EmailService`), plus external sign-in with **Google** and **Facebook** (`LoginController`).
- **Cart & Checkout:** Persistent shopping cart (`Carts` table), order creation supporting **COD** and **PayPal Sandbox** (`OrderController`), and automatic deduction of size-level stock quantities upon checkout.
- **Customer Support Chat:** Built-in FAQ keyword auto-reply and direct admin response history (`ChatController`).

### Admin & Store Management (`Areas/Admin`)
- **Role-Based Access Control:** Separates permissions across `Admin`, `Employee`, and `Customer` roles.
- **Catalog & Operations:** Manage categories, products, size variants (`ProductSizesController`), product images (`ImagesController`), promotions, reviews, customers, and employees.
- **Inventory Receiving:** Record stock-in batches (`StockReceived` / `StockReceivedDetail` via `StockController`) and update available size quantities.
- **Revenue & Profit Reports:** Track monthly and yearly revenue, cost price (from stock-in records), and profit (`ReportController` & Admin Dashboard charts).

## Project Structure

```text
HuflitShop/
├── HuflitShop.sln
├── HuflitShop.csproj               # .NET 5 project configuration & NuGet packages
├── Program.cs / Startup.cs         # DI, Identity, OAuth, Session, and routing configuration
├── appsettings.json                # Base configuration template (use appsettings.Development.json for local secrets)
├── tracyshop.sql                   # SQL Server database schema & sample data script
├── Areas/
│   └── Admin/                      # Admin Area controllers & Razor views (Products, Stock, Orders, Reports, Messages)
├── Controllers/                    # Customer-facing controllers (Home, Product, Cart, Order, Login, Chat)
├── Data/AppDbContext.cs            # EF Core IdentityDbContext & entity mappings
├── Migrations/                     # EF Core migrations
├── Models/                         # Domain entities (AppUser, Product, ProductSize, Order, StockReceived, Chat, etc.)
├── Repository/                     # Authentication repository (ILoginRepository, LoginRepository)
├── Services/                       # EmailService, UserService, AvatarService, ProductsService
├── ViewModels/                     # Request/view models and SMTP configuration model
└── Views/                          # Storefront Razor views
```

## Getting Started

### Prerequisites
- [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) (or Visual Studio 2019/2022 with .NET 5 support)
- SQL Server / SQL Server Express

### 1. Database Setup

Choose one of the following methods:
- **Option A (SQL Script):** Open `tracyshop.sql` in SQL Server Management Studio (SSMS) and execute it to create the `HuflitShop` database with sample data.
- **Option B (EF Core Migrations):** Update the connection string, then run:
  ```powershell
  dotnet ef database update
  ```

### 2. Configure App Settings

Copy the sensitive sections into `appsettings.Development.json` (ignored by Git) or configure via `dotnet user-secrets`:

```json
{
  "ConnectionStrings": {
    "AppDbContext": "Server=.;Database=HuflitShop;Trusted_Connection=True;MultipleActiveResultSets=true;"
  },
  "SMTPConfig": {
    "UserName": "your_smtp_username",
    "Password": "your_smtp_password"
  },
  "Authentication": {
    "Google": { "ClientId": "your_google_client_id", "ClientSecret": "your_google_client_secret" },
    "Facebook": { "AppId": "your_facebook_app_id", "AppSecret": "your_facebook_app_secret" }
  },
  "PaypalSettings": {
    "ClientId": "your_paypal_sandbox_client_id",
    "SecretKey": "your_paypal_sandbox_secret_key"
  }
}
```

### 3. Run the Application

```powershell
dotnet restore
dotnet run
```

- Default URLs (`Properties/launchSettings.json`): `https://localhost:5001` / `http://localhost:5000` (or IIS Express `https://localhost:44380`).
