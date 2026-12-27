# MaverickBank

MaverickBank is an ASP.NET Core 8.0 Web API for core banking operations, featuring JWT-based authentication, role-based authorization (`Customer`, `Employee`, `Admin`), Entity Framework Core with SQL Server, PDF account statement generation, SMTP-based password reset OTP delivery, and an NUnit unit test suite.

## Tech Stack & Dependencies

### Backend (`MaverickBank`)
- **Framework:** .NET 8.0 (`net8.0`), ASP.NET Core Web API
- **Database & ORM:** Entity Framework Core `8.0.11` with SQL Server (`Microsoft.EntityFrameworkCore.SqlServer`, `Design`, `Tools`)
- **Authentication & Security:** JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer` `8.0.11`, `Microsoft.IdentityModel.Tokens` `8.3.2`, `System.IdentityModel.Tokens.Jwt` `8.3.2`), `BCrypt.Net-Next` (`4.0.3`)
- **API Versioning & Documentation:** `Asp.Versioning.Mvc` & `Asp.Versioning.Mvc.ApiExplorer` (`8.1.1`), `Microsoft.AspNetCore.OpenApi` (`8.0.11`), `Swashbuckle.AspNetCore` (`6.9.0`)
- **Mapping:** `AutoMapper.Extensions.Microsoft.DependencyInjection` (`12.0.1`)
- **PDF Reporting:** `QuestPDF` (`2024.3.4`, Community license)

### Testing (`MaverickBankTests`)
- **Test Framework:** `NUnit` (`3.14.0`), `NUnit3TestAdapter` (`4.5.0`), `Microsoft.NET.Test.Sdk` (`17.8.0`)
- **Mocking & In-Memory DB:** `Moq` (`4.20.72`), `Microsoft.EntityFrameworkCore.InMemory` (`8.0.27`)
- **Coverage:** `coverlet.collector` (`6.0.0`)

## Project Structure

```text
MaverickBank/
├── MaverickBank.slnx                       # Solution file
├── MaverickBank/                           # ASP.NET Core Web API project
│   ├── Controllers/                        # Versioned REST API controllers (v1)
│   │   ├── AccountClosureRequestsController.cs
│   │   ├── AccountOpeningRequestsController.cs
│   │   ├── AccountsController.cs
│   │   ├── AuditLogController.cs
│   │   ├── AuthController.cs
│   │   ├── BeneficiariesController.cs
│   │   ├── BranchesController.cs
│   │   ├── LoanTypesController.cs
│   │   ├── LoansController.cs
│   │   ├── TransactionsController.cs
│   │   └── UsersController.cs
│   ├── Data/
│   │   └── AppDbContext.cs                 # EF Core DbContext and entity relationships
│   ├── DTOs/                               # Request/response and pagination DTOs
│   ├── Extensions/
│   │   └── ClaimsPrincipleExtensions.cs    # ClaimsPrincipal helpers (user ID, role checks)
│   ├── MappingProfile/
│   │   └── AutoMapperProfile.cs            # AutoMapper entity/DTO mappings
│   ├── Middleware/
│   │   └── GlobalExceptionHandler.cs       # Centralized exception handling (IExceptionHandler)
│   ├── Migrations/                         # EF Core migrations
│   ├── Models/                             # Domain entities (User, Account, Loan, Transaction, etc.)
│   ├── Properties/
│   │   └── launchSettings.json             # Local launch profiles (ports 5068 / 7022)
│   ├── Services/                           # Business logic interfaces & implementations
│   │   ├── Account/
│   │   ├── AccountClosureRequest/
│   │   ├── AccountOpeningRequest/
│   │   ├── AuditLog/
│   │   ├── Auth/
│   │   ├── Beneficiary/
│   │   ├── Branch/
│   │   ├── Email/
│   │   ├── Loan/
│   │   ├── Report/
│   │   ├── Transaction/
│   │   └── User/
│   ├── Program.cs                          # Service registration, auth, Swagger, CORS, pipeline
│   ├── appsettings.Development.json
│   └── MaverickBank.csproj
└── MaverickBankTests/                      # NUnit unit tests for services
    ├── AccountClosureRequestServiceTests.cs
    ├── AccountOpeningRequestTests.cs
    ├── AccountServiceTests.cs
    ├── AuditLogServiceTests.cs
    ├── AuthServiceForgotPasswordTests.cs
    ├── AuthServiceTests.cs
    ├── BeneficiaryServiceTests.cs
    ├── BranchServiceTests.cs
    ├── LoanServiceTests.cs
    ├── LoanTypeServiceTests.cs
    ├── TransactionServiceTests.cs
    ├── UserServiceTests.cs
    ├── TestHelpers.cs
    └── MaverickBankTests.csproj
```

## API Overview

All controllers expose version `1.0` endpoints under `/api/v1/<controller>`.

| Controller | Base Route | Key Operations |
| :--- | :--- | :--- |
| `AuthController` | `/api/v1/Auth` | Login (`POST login`), forgot password OTP (`POST forgot-password`), reset password (`POST reset-password`) |
| `UsersController` | `/api/v1/Users` | Customer registration (`POST register`), employee creation (`POST employees`), profile lookup/update, user listing, activation status toggle |
| `AccountsController` | `/api/v1/Accounts` | List/create/get accounts, update status, close account, fetch by user, download PDF transaction statement (`GET {id}/report`) |
| `AccountOpeningRequestsController` | `/api/v1/AccountOpeningRequests` | Submit opening requests, list pending/user requests, approve/reject requests |
| `AccountClosureRequestsController` | `/api/v1/AccountClosureRequests` | Submit closure requests, list pending requests, approve requests |
| `TransactionsController` | `/api/v1/Transactions` | Deposit, withdraw, transfer, paginated account transaction history (with optional date range filter), account summary |
| `BeneficiariesController` | `/api/v1/Beneficiaries` | Add, list by user, and delete beneficiaries |
| `BranchesController` | `/api/v1/Branches` | List, search by bank name, create, update, and delete branches |
| `LoansController` | `/api/v1/Loans` | Apply for loans, view user/loan details, list pending applications, approve/reject applications, repay loans |
| `LoanTypesController` | `/api/v1/LoanTypes` | List, get, create, update, and delete loan types |
| `AuditLogController` | `/api/v1/AuditLog` | Paginated audit logs (all logs or filtered by user ID) |

## Configuration

`MaverickBank/appsettings.json` is excluded from version control via `.gitignore`. Before running the API, configure the following sections in `MaverickBank/appsettings.json` (or via environment variables / .NET user secrets):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=<server>;Database=<database>;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "JwtSettings": {
    "SecretKey": "<your-secret-key>",
    "Issuer": "<issuer>",
    "Audience": "<audience>",
    "ExpiryMinutes": 60
  },
  "SmtpSettings": {
    "Host": "<smtp-host>",
    "Port": 587,
    "Username": "<smtp-username>",
    "Password": "<smtp-password>",
    "EnableSsl": true,
    "FromEmail": "<from-email>",
    "FromName": "MaverickBank"
  }
}
```

> **Note:** CORS is configured in `Program.cs` under the `"AllowReactApp"` policy for `http://localhost:5173`.

## Setup & Running

### Prerequisites
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server instance accessible via `ConnectionStrings:DefaultConnection`

### Commands

1. **Restore dependencies and build the solution:**
   ```powershell
   dotnet restore MaverickBank.slnx
   dotnet build MaverickBank.slnx
   ```

2. **Apply Entity Framework Core migrations to the database:**
   ```powershell
   dotnet ef database update --project MaverickBank
   ```

3. **Run the Web API:**
   ```powershell
   dotnet run --project MaverickBank
   ```
   Per `MaverickBank/Properties/launchSettings.json`, the development server listens on:
   - HTTP: `http://localhost:5068`
   - HTTPS: `https://localhost:7022`
   - Swagger UI (in `Development` environment): `http://localhost:5068/swagger` or `https://localhost:7022/swagger`

4. **Run unit tests:**
   ```powershell
   dotnet test MaverickBank.slnx
   ```
