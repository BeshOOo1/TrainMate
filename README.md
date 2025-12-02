📘 Train Mate – ASP.NET MVC Project

A professional and well‑structured ASP.NET MVC Gym Management System that follows clean architecture principles and separation of concerns across three main layers:

- Presentation Layer (PL) – UI Controllers & Views

- Business Logic Layer (BLL) – Services, ViewModels, AutoMapper

- Data Access Layer (DAL) – EF Core, Repositories, Migrations

---

🏛 Architecture Overview

The solution is divided into a clean, scalable N‑Tier Architecture:

GymManagementSystemSolution
│
├── GymManagementPL (Presentation Layer)
│ ├── Controllers
│ ├── Views
│ └── wwwroot
│
├── GymManagementBLL (Business Logic Layer)
│ ├── Services
│ ├── ViewModels
│ └── MappingProfiles
│
└── GymManagementDAL (Data Access Layer)
├── Entities
├── Configurations
├── Repositories
├── Contexts
└── Migrations

---

✨ Features

- Full management for Members, Trainers, Plans, Sessions, Categories

- Member Progress Tracking through Health Records

- Session booking & attendance system

- Authentication & Authorization using Identity

- Generic Repository + UnitOfWork Pattern

- Full use of EF Core Fluent API configurations

- AutoMapper integrated for mapping between Entities and ViewModels

---

🧱 Technologies & Tools

- ASP.NET MVC 5 / .NET Core

- Entity Framework Core

- SQL Server

- AutoMapper

- Repository Pattern + Unit of Work

---

🗂 Data Access Layer (DAL)

Components

- Entities: Member, Trainer, Category, Plan, Session, Membership, HealthRecord, MemberSession, etc.

- DbContext with full configurations

- Fluent API Configurations in separate files

- Migrations for database versioning

- Repositories for database operations

Repository Structure

- GenericRepository<T> – common CRUD logic

- MemberSessionRepository – custom logic

- SessionRepository – specialized operations

- UnitOfWork – manages all repositories

---

🧠 Business Logic Layer (BLL)

This layer contains:

- Services for handling business rules

- ViewModels grouped by modules (Account, Member, Plan, Session, Trainer)

- MappingProfiles for converting entities ↔ view models

- ViewModels are divided into structured folders for clarity.

---

🎨 Presentation Layer (PL)

- Handles all user‑facing logic:

  - Controllers:

    - AccountController

    - HomeController

    - MemberController

    - MemberSessionController

    - PlanController

    - SessionController

    - TrainerController

  - Views (Razor)

  - Static files under wwwroot

---

🗃 Main Database Tables

- Members

- Trainers

- Categories

- Plans

- Sessions

- MemberSessions

- Memberships

- HealthRecords

🎯 Project Objectives

- Build a scalable Gym Management System

- Practice Clean Architecture (DAL, BLL, PL separation)

- Apply Repository + Unit of Work patterns

- Strengthen knowledge in EF Core & Fluent Configurations

- Implement AutoMapper correctly

---

## 🧭 Getting Started

## 🚀 How to Run the Project

1. Clone the Repository
   git clone <https://github.com/BeshOOo1/GymAppSystemSolution>

# Configure the database connection

- Update the connection string inside appsettings.json if needed:
  ```json
  "ConnectionStrings": {
    "DefaultConnection": "Server= DESKTOP-5K15M44; Database = GymManagementSystemDB; Trusted_Connection = True; TrustServerCertificate=True;"
  }
  ```

# Apply database migrations

```bash
update-database
```

# Run the project

Press F5 or click Run — the app will open automatically

---

## 👥 Login Accounts

| Role           | Email                         | Password   |
| -------------- | ----------------------------- | ---------- |
| **SuperAdmin** | `mohamedbesher44@gmail.com`   | `P@ssw0rd` |
| **Admin**      | `abdelrahmanbesher@gmail.com` | `P@ssw0rd` |

---

👨‍💻 Author

Developed by **mohamed besher**.

## If you want to add screenshots, diagrams, or installation videos — I can prepare them for you anytime.

## 🤝 Contributing

Contributions, issues, and feature requests are always welcome!  
If you’d like to improve **TrainMate**, feel free to **fork** the repository, make your changes, and **submit a pull request**.

⭐ Don’t forget to give the project a **star** if you find it helpful!

---
