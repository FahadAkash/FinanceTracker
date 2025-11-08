<div align="center">

# 💰 Finance Tracker

**Simplify Finances, Ease Collaboration**

[![.NET](https://img.shields.io/badge/.NET-8.0-6C2E9B?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Next.js](https://img.shields.io/badge/Next.js-15.2-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server)](https://www.microsoft.com/sql-server)
[![Entity Framework](https://img.shields.io/badge/EF%20Core-9.0-4D26CE?style=for-the-badge)](https://learn.microsoft.com/ef/core/)
[![Azure](https://img.shields.io/badge/Azure-0072C6?style=for-the-badge&logo=microsoft-azure)](https://azure.microsoft.com/)

[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Code Quality](https://img.shields.io/badge/Code%20Quality-A+-brightgreen?style=for-the-badge)](https://sonarcloud.io/)

**Made with ❤️ by [fahadakash](https://github.com/fahadakash)**

---

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Visual Diagrams](#-visual-diagrams)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [Development Guidelines](#-development-guidelines)
- [Contributing](#-contributing)

---

## 🎯 Overview

**Finance Tracker** is a comprehensive financial management application designed to help users track personal finances and manage collaborative financial activities. The application provides a seamless experience for managing income, expenses, wallets, categories, and loans.

### Objectives

- ✅ **Organized Finance Tracking**: Track income and expenses in an organized manner
- ✅ **Financial Analytics**: Gain visibility into financial habits through analytics and reports
- ✅ **Collaborative Finance**: Enable collaborative financial activities like borrowing and lending money
- ✅ **Loan Management**: Complete loan lifecycle management with requests, approvals, installments, and claims

---

## ✨ Features

### 🏦 Wallet Management
- Create and manage multiple wallets
- Support for different wallet types and currencies
- Track balances across all wallets
- Transfer funds between wallets
- Soft delete functionality

### 📊 Category Management
- Create custom categories for income and expenses
- Assign default transaction types to categories
- Edit and delete categories
- Category-based transaction filtering

### 💳 Personal Transactions
- Add, edit, and delete income/expense transactions
- Link transactions to wallets and categories
- Add notes and timestamps to transactions
- Filter transactions by date, category, wallet, and type
- Generate category-wise expense reports

### 💰 Loan Management
- **Loan Creation**: Create loans as lender or borrower
- **Loan Requests**: Send and receive loan requests with approval workflow
- **Installments**: Break down loans into installments with due dates
- **Loan Claims**: Track loan repayments with claim functionality
- **Installment Claims**: Manage installment payments
- Support for registered and non-registered users

### 📈 Analytics & Reports
- Category-wise expense breakdown
- Transaction trend charts
- Spending analysis over time
- Income vs expense comparisons

---

## 🛠 Tech Stack

### Backend
- **Framework**: .NET 8.0
- **ORM**: Entity Framework Core 9.0
- **Database**: SQL Server
- **Authentication**: ASP.NET Core Identity
- **Architecture**: Clean Architecture (CQRS, Mediator, Repository patterns)
- **Validation**: FluentValidation
- **Mapping**: AutoMapper
- **Logging**: Serilog with Application Insights
- **API Documentation**: Swagger/OpenAPI

### Frontend
- **Framework**: Next.js 15.2
- **UI Library**: React 19
- **Language**: TypeScript 5.0
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Styling**: Tailwind CSS 4.0
- **Authentication**: NextAuth.js 5.0
- **Form Management**: React Hook Form + Zod validation
- **Charts**: Recharts
- **Icons**: Lucide React
- **Toast Notifications**: Sonner

### Development Tools
- **IDE**: Visual Studio 2022
- **Package Manager**: npm
- **Version Control**: Git
- **Testing**: xUnit (backend), Jest (frontend)

---

## 🏗 Architecture

This project follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │         FinanceTracker.Api (Controllers)              │  │
│  │  - REST API Endpoints                                 │  │
│  │  - Middleware (Exception Handling)                    │  │
│  │  - Authentication & Authorization                     │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   Application Layer                          │
│  ┌───────────────────────────────────────────────────────┐  │
│  │    FinanceTracker.Application (CQRS)                  │  │
│  │  - Commands (Write Operations)                        │  │
│  │  - Queries (Read Operations)                          │  │
│  │  - DTOs (Data Transfer Objects)                       │  │
│  │  - Validators (FluentValidation)                      │  │
│  │  - Handlers (MediatR)                                 │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                      Domain Layer                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │      FinanceTracker.Domain                            │  │
│  │  - Entities (Domain Models)                           │  │
│  │  - Repository Interfaces                              │  │
│  │  - Domain Exceptions                                  │  │
│  │  - Constants                                          │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                  Infrastructure Layer                        │
│  ┌───────────────────────────────────────────────────────┐  │
│  │    FinanceTracker.Infrastructure                      │  │
│  │  - Entity Framework Core DbContext                    │  │
│  │  - Repository Implementations                         │  │
│  │  - Database Migrations                                │  │
│  │  - External Service Integrations                      │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   SQL Server    │
              │    Database     │
              └─────────────────┘
```

### Design Patterns

- **CQRS (Command Query Responsibility Segregation)**: Separates read and write operations
- **Mediator Pattern**: Decouples components using MediatR
- **Repository Pattern**: Abstracts data access logic
- **Dependency Injection**: Loose coupling between layers

---

## 📁 Project Structure

```
FinanceTracker/
│
├── backend/
│   ├── src/
│   │   ├── FinanceTracker.Api/              # API Layer
│   │   │   ├── Controllers/                 # REST API Controllers
│   │   │   │   ├── WalletsController.cs
│   │   │   │   ├── CategoriesController.cs
│   │   │   │   ├── PersonalTransactionsController.cs
│   │   │   │   ├── LoansController.cs
│   │   │   │   ├── LoanRequestsController.cs
│   │   │   │   ├── LoanClaimsController.cs
│   │   │   │   ├── InstallmentController.cs
│   │   │   │   ├── InstallmentClaimController.cs
│   │   │   │   └── UsersController.cs
│   │   │   ├── Middlewares/                 # Custom Middleware
│   │   │   ├── Extensions/                  # Extension Methods
│   │   │   └── Program.cs                   # Application Entry Point
│   │   │
│   │   ├── FinanceTracker.Application/      # Application Layer
│   │   │   ├── Wallets/
│   │   │   │   ├── Commands/               # Write Operations
│   │   │   │   ├── Queries/                # Read Operations
│   │   │   │   └── Dtos/                   # Data Transfer Objects
│   │   │   ├── Categories/
│   │   │   ├── PersonalTransactions/
│   │   │   ├── Loans/
│   │   │   ├── LoanRequests/
│   │   │   ├── LoanClaims/
│   │   │   ├── Installments/
│   │   │   ├── InstallmentClaims/
│   │   │   ├── Users/
│   │   │   └── Extensions/
│   │   │
│   │   ├── FinanceTracker.Domain/           # Domain Layer
│   │   │   ├── Entities/                   # Domain Models
│   │   │   │   ├── User.cs
│   │   │   │   ├── Wallet.cs
│   │   │   │   ├── Category.cs
│   │   │   │   ├── PersonalTransaction.cs
│   │   │   │   ├── Loan.cs
│   │   │   │   ├── LoanRequest.cs
│   │   │   │   ├── LoanClaim.cs
│   │   │   │   ├── Installment.cs
│   │   │   │   └── InstallmentClaim.cs
│   │   │   ├── Repositories/               # Repository Interfaces
│   │   │   ├── Exceptions/                 # Domain Exceptions
│   │   │   └── Constants/                  # Domain Constants
│   │   │
│   │   └── FinanceTracker.Infrastructure/   # Infrastructure Layer
│   │       ├── Persistence/                # Database Context
│   │       ├── Repositories/               # Repository Implementations
│   │       ├── Migrations/                 # EF Core Migrations
│   │       └── Seeders/                    # Database Seeders
│   │
│   └── tests/                               # Test Projects
│       ├── FinanceTracker.Api.Tests/
│       ├── FinanceTracker.Application.Tests/
│       └── FinanceTracker.Infrastructure.Tests/
│
├── frontend/
│   └── finance-tracker/                     # Next.js Application
│       ├── src/
│       │   ├── app/                        # Next.js App Router
│       │   │   ├── api/                   # API Routes
│       │   │   ├── auth/                  # Authentication Pages
│       │   │   ├── dashboard/             # Dashboard Pages
│       │   │   │   ├── wallets/
│       │   │   │   ├── categories/
│       │   │   │   ├── transactions/
│       │   │   │   ├── loans/
│       │   │   │   ├── loan-requests/
│       │   │   │   └── claimables/
│       │   │   └── layout.tsx
│       │   ├── components/                # React Components
│       │   │   ├── ui/                   # shadcn/ui Components
│       │   │   ├── wallet/
│       │   │   ├── category/
│       │   │   ├── transaction/
│       │   │   ├── loans/
│       │   │   ├── loan-requests/
│       │   │   ├── claimables/
│       │   │   ├── dashboard/
│       │   │   ├── navigation/
│       │   │   └── auth/
│       │   ├── lib/                       # Utilities & Helpers
│       │   │   ├── actions/              # Server Actions
│       │   │   ├── data/                 # Data Fetching
│       │   │   ├── auth.ts              # Authentication
│       │   │   ├── definitions.ts       # TypeScript Types
│       │   │   └── utils.ts             # Utility Functions
│       │   ├── hooks/                    # Custom React Hooks
│       │   ├── types/                    # TypeScript Types
│       │   ├── validations/              # Zod Schemas
│       │   └── styles/                   # Global Styles
│       │
│       ├── public/                        # Static Assets
│       ├── package.json
│       └── tsconfig.json
│
├── docs/                                   # Documentation
│   ├── conventions.md                     # Development Conventions
│   └── SRS.pdf                            # Software Requirements Specification
│
├── FinanceTracker.sln                     # Solution File
└── README.md                              # This File
```

---

## 🎨 Visual Diagrams

### Data Flow Diagram

```
┌──────────────┐
│   Frontend   │
│  (Next.js)   │
└──────┬───────┘
       │ HTTP Request
       ▼
┌─────────────────────────────────────┐
│      FinanceTracker.Api             │
│  ┌───────────────────────────────┐  │
│  │    Controllers                │  │
│  │  - WalletsController          │  │
│  │  - CategoriesController       │  │
│  │  - TransactionsController     │  │
│  │  - LoansController            │  │
│  └───────────┬───────────────────┘  │
│              │                       │
│  ┌───────────▼───────────────────┐  │
│  │    Middleware                 │  │
│  │  - Exception Handling         │  │
│  │  - Authentication             │  │
│  │  - Authorization              │  │
│  └───────────┬───────────────────┘  │
└──────────────┼───────────────────────┘
               │ MediatR
               ▼
┌─────────────────────────────────────┐
│  FinanceTracker.Application         │
│  ┌───────────────────────────────┐  │
│  │    Command/Query Handler      │  │
│  │  - CreateWalletCommandHandler │  │
│  │  - GetAllWalletsQueryHandler  │  │
│  │  - Validators (FluentValidation)│ │
│  │  - AutoMapper (Mapping)       │  │
│  └───────────┬───────────────────┘  │
└──────────────┼───────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  FinanceTracker.Domain              │
│  ┌───────────────────────────────┐  │
│  │    Repository Interface       │  │
│  │  - IWalletRepository          │  │
│  │  - ICategoryRepository        │  │
│  │  - ITransactionRepository     │  │
│  └───────────┬───────────────────┘  │
└──────────────┼───────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  FinanceTracker.Infrastructure      │
│  ┌───────────────────────────────┐  │
│  │    Repository Implementation  │  │
│  │  - WalletRepository           │  │
│  │  - CategoryRepository         │  │
│  │  - TransactionRepository      │  │
│  └───────────┬───────────────────┘  │
│              │                       │
│  ┌───────────▼───────────────────┐  │
│  │    DbContext                  │  │
│  │  - FinanceTrackerDbContext    │  │
│  └───────────┬───────────────────┘  │
└──────────────┼───────────────────────┘
               │
               ▼
       ┌───────────────┐
       │  SQL Server   │
       │   Database    │
       └───────────────┘
```

### Entity Relationship Diagram

```
┌──────────────┐
│     User     │
│ ───────────  │
│ Id (PK)      │
│ Email        │
│ UserName     │
│ RegisteredAt │
└──┬───────────┘
   │
   │ 1:N
   ├────────────────────────────────────────────────────┐
   │                                                    │
   ▼ 1:N              ▼ 1:N              ▼ 1:N         ▼ 1:N
┌──────────┐    ┌──────────┐    ┌──────────────┐  ┌─────────────┐
│  Wallet  │    │ Category │    │ Personal     │  │   Loan      │
│ ──────── │    │ ──────── │    │ Transaction  │  │ ─────────── │
│ Id (PK)  │    │ Id (PK)  │    │ ──────────── │  │ Id (PK)     │
│ UserId   │    │ UserId   │    │ Id (PK)      │  │ LenderId    │
│ Type     │    │ Title    │    │ UserId       │  │ BorrowerId  │
│ Name     │    │ Default  │    │ WalletId     │  │ Amount      │
│ Currency │    │ Type     │    │ CategoryId   │  │ DueDate     │
│ Balance  │    │          │    │ Type         │  │ DueAmount   │
│          │    │          │    │ Amount       │  │ Note        │
└──────────┘    └──────┬───┘    │ Timestamp    │  │ IssuedAt    │
                       │        │ Note         │  │             │
                       │ N:1    └──────────────┘  └──────┬──────┘
                       │                                    │
                       └────────────────────────────────────┘
                                    │
                                    │ 1:1
                                    ▼
                          ┌─────────────────┐
                          │  LoanRequest    │
                          │ ─────────────── │
                          │ Id (PK)         │
                          │ LoanId (FK)     │
                          │ BorrowerId      │
                          │ LenderId        │
                          │ Amount          │
                          │ DueDate         │
                          │ IsApproved      │
                          └─────────────────┘
                                    │
                                    │ 1:1
                                    ▼
                          ┌─────────────────┐
                          │   LoanClaim     │
                          │ ─────────────── │
                          │ Id (PK)         │
                          │ LoanId (FK)     │
                          │ IsClaimed       │
                          │ ClaimedAt       │
                          └─────────────────┘
                                    │
                                    │ 1:N
                                    ▼
                          ┌─────────────────┐
                          │  Installment    │
                          │ ─────────────── │
                          │ Id (PK)         │
                          │ LoanId (FK)     │
                          │ Amount          │
                          │ Timestamp       │
                          │ NextDueDate     │
                          │ Note            │
                          └────────┬────────┘
                                   │
                                   │ 1:1
                                   ▼
                          ┌─────────────────┐
                          │ InstallmentClaim│
                          │ ─────────────── │
                          │ Id (PK)         │
                          │ InstallmentId   │
                          │ IsClaimed       │
                          │ ClaimedAt       │
                          └─────────────────┘
```

### API Structure Diagram

```
/api
│
├── /identity                      # ASP.NET Core Identity
│   ├── POST   /register
│   ├── POST   /login
│   ├── POST   /refresh
│   └── POST   /logout
│
├── /wallets                       # Wallet Management
│   ├── GET    /                   # Get all wallets
│   ├── GET    /{id}               # Get wallet by ID
│   ├── POST   /                   # Create wallet
│   ├── PATCH  /{id}               # Update wallet
│   ├── DELETE /{id}               # Delete wallet
│   └── POST   /{id}/transfer      # Transfer funds
│
├── /categories                    # Category Management
│   ├── GET    /                   # Get all categories
│   ├── GET    /{id}               # Get category by ID
│   ├── POST   /                   # Create category
│   ├── PATCH  /{id}               # Update category
│   └── DELETE /{id}               # Delete category
│
├── /personaltransactions          # Transaction Management
│   ├── GET    /                   # Get all transactions
│   ├── GET    /{id}               # Get transaction by ID
│   ├── GET    /report/categories  # Get category report
│   ├── POST   /                   # Create transaction
│   ├── PATCH  /{id}               # Update transaction
│   └── DELETE /{id}               # Delete transaction
│
├── /loans                         # Loan Management
│   ├── GET    /lent               # Get loans as lender
│   ├── GET    /borrowed           # Get loans as borrower
│   ├── GET    /{id}               # Get loan by ID
│   ├── POST   /lend               # Create loan as lender
│   └── POST   /borrow             # Create loan as borrower
│
├── /loanrequests                  # Loan Request Management
│   ├── GET    /received           # Get received requests
│   ├── GET    /sent               # Get sent requests
│   ├── GET    /{id}               # Get request by ID
│   ├── POST   /                   # Create loan request
│   └── POST   /{id}/approve       # Approve loan request
│
├── /loanclaims                    # Loan Claim Management
│   ├── GET    /                   # Get all loan claims
│   ├── GET    /{id}               # Get claim by ID
│   └── POST   /{id}/claim         # Claim loan
│
├── /installments                  # Installment Management
│   ├── GET    /                   # Get all installments
│   ├── GET    /{id}               # Get installment by ID
│   ├── POST   /                   # Create installment
│   └── PATCH  /{id}               # Update installment
│
└── /installmentclaims             # Installment Claim Management
    ├── GET    /                   # Get all installment claims
    ├── GET    /{id}               # Get claim by ID
    └── POST   /{id}/claim         # Claim installment
```

---

## 🚀 Getting Started

### Prerequisites

- **.NET 8 SDK** ([Download](https://dotnet.microsoft.com/download/dotnet/8.0))
- **Visual Studio 2022** (with ASP.NET and web development workload) or **Visual Studio Code**
- **SQL Server** ([Download](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)) or **SQL Server Express**
- **Node.js** (v18.18 or higher) ([Download](https://nodejs.org/))
- **Git** ([Download](https://git-scm.com/))

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/fahadakash/FinanceTracker.git
cd FinanceTracker
```

#### 2. Backend Setup

1. **Open the Solution**
   ```bash
   # Windows
   start FinanceTracker.sln
   
   # Or open in Visual Studio
   ```

2. **Configure Database Connection**
   
   Open `backend/src/FinanceTracker.Api/appsettings.Development.json` and update the connection string:
   
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=FinanceTracker;Trusted_Connection=True;MultipleActiveResultSets=true;Encrypt=false"
     }
   }
   ```

3. **Run Database Migrations**
   
   The application will automatically run migrations on startup. Alternatively, you can run:
   
   ```bash
   cd backend/src/FinanceTracker.Api
   dotnet ef database update --project ../FinanceTracker.Infrastructure
   ```

4. **Run the API**
   
   - Set **FinanceTracker.Api** as the startup project
   - Press **F5** or click the **▶ Start** button
   - The API will be available at `https://localhost:5001` or `http://localhost:5000`
   - Swagger documentation: `https://localhost:5001/swagger`

#### 3. Frontend Setup

1. **Navigate to Frontend Directory**
   ```bash
   cd frontend/finance-tracker
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Generate Auth Secret**
   ```bash
   npx auth secret
   ```
   
   This creates a `.env.local` file with `AUTH_SECRET`.

4. **Configure Environment Variables**
   
   Create or update `.env.local`:
   ```env
   AUTH_SECRET=your-generated-secret
   AUTH_TRUST_HOST=true
   BACKEND_BASE_URL=http://localhost:5000
   # or https://localhost:5001 if using HTTPS
   ```

5. **Configure CORS** (if needed)
   
   If your frontend runs on a different port, update `appsettings.Development.json`:
   ```json
   {
     "Cors": {
       "AllowedOrigin": "http://localhost:3000"
     }
   }
   ```

6. **Run the Frontend**
   ```bash
   npm run dev
   ```
   
   The application will be available at `http://localhost:3000`

### Troubleshooting

- **Fetch Error**: If you encounter SSL certificate errors, use `http` instead of `https` in `BACKEND_BASE_URL` for local development
- **Database Connection**: Ensure SQL Server is running and the connection string is correct
- **Port Conflicts**: Change ports in `launchSettings.json` (backend) or `package.json` (frontend)

---

## 📚 API Documentation

### Authentication

All API endpoints (except `/api/identity/*`) require authentication. Include the JWT token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

### Base URL

- **Development**: `http://localhost:5000` or `https://localhost:5001`
- **Production**: `https://fintrack-api-dev-hrb9cae8fef8facy.eastasia-01.azurewebsites.net`

### Swagger Documentation

When running in development mode, Swagger UI is available at:
- `https://localhost:5001/swagger`

### Example Requests

#### Create Wallet
```http
POST /api/wallets
Content-Type: application/json
Authorization: Bearer <token>

{
  "type": "Bank",
  "name": "Savings Account",
  "currency": "USD"
}
```

#### Create Transaction
```http
POST /api/personaltransactions
Content-Type: application/json
Authorization: Bearer <token>

{
  "transactionType": "Expense",
  "amount": 100.50,
  "walletId": 1,
  "categoryId": 1,
  "note": "Groceries",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Create Loan Request
```http
POST /api/loanrequests
Content-Type: application/json
Authorization: Bearer <token>

{
  "lenderId": "user-id-here",
  "amount": 1000.00,
  "dueDate": "2024-12-31T00:00:00Z",
  "note": "Loan for emergency"
}
```

---

## 🧪 Testing

### Backend Tests

```bash
cd backend/tests
dotnet test
```

### Frontend Tests

```bash
cd frontend/finance-tracker
npm test
```

---

## 📖 Development Guidelines

### Branching Model

This project uses **Gitflow** branching model:

- `main`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: New features
- `bugfix/*`: Bug fixes
- `hotfix/*`: Critical production fixes

### Commit Messages

Follow **Conventional Commit** format:

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example**:
```
feat(wallets): add wallet transfer functionality

Implement fund transfer between wallets with validation
and balance updates.
```

### Code Style

- **Backend**: Follow Microsoft C# coding conventions
- **Frontend**: Follow ESLint and Prettier configurations
- **Naming**: Use descriptive names, follow PascalCase (C#) and camelCase (TypeScript)

### Detailed Guidelines

See [conventions.md](docs/conventions.md) for detailed development guidelines.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'feat: Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Review Process

1. All code must be reviewed before merging
2. Ensure all tests pass
3. Update documentation as needed
4. Follow the project's coding standards

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**fahadakash**

- GitHub: [@fahadakash](https://github.com/fahadakash)

---

## 🙏 Acknowledgments

- **Team Members**: 
  - Md. Sakib Hossain (Team Leader)
  - Shat-El Shahriar Khan
  - Md. Redwan Bhuiyan Rafio
- **Mentor**: Mahbubur Rahman
- **Technologies**: .NET, Next.js, React, Entity Framework, SQL Server

---

## 📞 Support

For support, please open an issue on the [GitHub repository](https://github.com/fahadakash/FinanceTracker/issues).

---

## 🔗 Links

- [Live Demo](https://procastinators.onrender.com)
- [API Documentation](https://fintrack-api-dev-hrb9cae8fef8facy.eastasia-01.azurewebsites.net/swagger/index.html)
- [Software Requirements Specification](docs/SRS.pdf)
- [Wiki](https://github.com/Learnathon-By-Geeky-Solutions/procastinators/wiki)

---

<div align="center">

**Made with ❤️ by [fahadakash](https://github.com/fahadakash)**

⭐ Star this repo if you find it helpful!

</div>
