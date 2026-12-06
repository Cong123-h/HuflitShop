# HuflitShop

Website thương mại điện tử bán quần áo thời trang được xây dựng bằng **ASP.NET Core MVC (.NET 5)**, **Entity Framework Core** và **SQL Server**. Hệ thống hỗ trợ phân quyền đa vai trò (`Admin`, `Employee`, `Customer`), quản lý tồn kho theo từng kích cỡ sản phẩm, đăng nhập bằng Google/Facebook, thanh toán PayPal Sandbox và thống kê doanh thu, giá vốn, lợi nhuận.

## Công nghệ sử dụng

- **Backend:** .NET 5, ASP.NET Core MVC, Entity Framework Core 5, ASP.NET Core Identity, Repository Pattern
- **Cơ sở dữ liệu:** Microsoft SQL Server (EF Core Migrations & script SQL `tracyshop.sql`)
- **Xác thực & Email:** ASP.NET Core Identity (phân quyền RBAC), Google OAuth, Facebook OAuth, MailKit / SMTP
- **Thanh toán:** Thanh toán khi nhận hàng (COD) & PayPal Sandbox SDK (`PayPal`)
- **Giao diện (Frontend):** Razor Views, HTML5, CSS3, Bootstrap, jQuery, Chart.js, Font Awesome, SweetAlert

## Các chức năng chính

### Phía Khách hàng (Storefront)
- Xem danh sách sản phẩm thời trang theo danh mục, tìm kiếm & lọc sản phẩm, xem nhiều ảnh chi tiết, chọn size còn hàng (`ProductSize`), xem khuyến mãi và đánh giá sản phẩm.
- **Tài khoản & Bảo mật:** Đăng ký, đăng nhập, xác nhận email và đặt lại mật khẩu qua SMTP (`EmailService`), hỗ trợ đăng nhập nhanh bằng **Google** và **Facebook** (`LoginController`).
- **Giỏ hàng & Thanh toán:** Lưu giỏ hàng vào database (`Carts`), đặt hàng hỗ trợ **COD** và **PayPal Sandbox** (`OrderController`), tự động trừ số lượng tồn kho theo đúng sản phẩm và size đã mua.
- **Hỗ trợ khách hàng:** Chat hỗ trợ với bot trả lời tự động theo từ khóa FAQ và nhận phản hồi trực tiếp từ Admin (`ChatController`).

### Phía Quản trị (`Areas/Admin`)
- **Phân quyền vai trò (RBAC):** Kiểm soát quyền truy cập cho `Admin`, `Employee` và `Customer`.
- **Quản lý bán hàng:** Quản lý danh mục, sản phẩm, size sản phẩm (`ProductSizesController`), hình ảnh (`ImagesController`), chương trình khuyến mãi, đánh giá, khách hàng, nhân viên và xử lý đơn hàng.
- **Quản lý nhập kho:** Lập phiếu nhập hàng (`StockReceived` / `StockReceivedDetail` trong `StockController`) và tự động cộng dồn số lượng tồn kho theo từng size.
- **Báo cáo doanh thu & Lợi nhuận:** Thống kê doanh thu, giá vốn nhập hàng và lợi nhuận theo từng tháng hoặc cả năm (`ReportController` & biểu đồ Dashboard Admin).

## Cấu trúc thư mục

```text
HuflitShop/
├── HuflitShop.sln
├── HuflitShop.csproj               # Cấu hình project .NET 5 và các gói NuGet
├── Program.cs / Startup.cs         # Cấu hình DI, Identity, OAuth, Session và định tuyến
├── appsettings.json                # Template cấu hình (dùng appsettings.Development.json cho key thật)
├── tracyshop.sql                   # Script SQL Server tạo database và dữ liệu mẫu
├── Areas/
│   └── Admin/                      # Khu vực quản trị (Products, Stock, Order, Promotions, Report, Messages)
├── Controllers/                    # Controller phía người dùng (Home, Product, Cart, Order, Login, Chat)
├── Data/AppDbContext.cs            # DbContext kế thừa IdentityDbContext và cấu hình quan hệ bảng
├── Migrations/                     # Lịch sử EF Core Migrations
├── Models/                         # Các entity (AppUser, Product, ProductSize, Order, StockReceived, Chat...)
├── Repository/                     # Lớp Repository cho xác thực người dùng (ILoginRepository, LoginRepository)
├── Services/                       # Các service (EmailService, UserService, AvatarService, ProductsService)
├── ViewModels/                     # ViewModel và cấu hình SMTP
└── Views/                          # Giao diện Razor phía khách hàng
```

## Hướng dẫn cài đặt và chạy dự án

### Yêu cầu môi trường
- [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) (hoặc Visual Studio 2019/2022 có hỗ trợ .NET 5)
- SQL Server / SQL Server Express

### 1. Khởi tạo cơ sở dữ liệu

Chọn một trong hai cách sau:
- **Cách 1 (Khuyên dùng - Dùng script SQL có sẵn dữ liệu mẫu):** Mở file `tracyshop.sql` trong SQL Server Management Studio (SSMS) và chạy toàn bộ script để tạo database `HuflitShop` kèm dữ liệu mẫu.
- **Cách 2 (Dùng EF Core Migrations):** Cấu hình chuỗi kết nối SQL Server trước, sau đó chạy lệnh:
  ```powershell
  dotnet ef database update
  ```

### 2. Cấu hình thông số ứng dụng

Tạo file `appsettings.Development.json` (đã được `.gitignore` loại trừ khỏi Git) hoặc dùng `dotnet user-secrets` để điền chuỗi kết nối và các key tích hợp cá nhân:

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

### 3. Chạy ứng dụng

```powershell
dotnet restore
dotnet run
```

- Đường dẫn chạy local mặc định (`Properties/launchSettings.json`): `https://localhost:5001` / `http://localhost:5000` (hoặc IIS Express `https://localhost:44380`).
