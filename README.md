# UserManagement

A simple .NET 8 solution for managing users.  
Includes:
- **Task 1** – Core models and data access
- **Task 2** – ASP.NET Core Web API for CRUD operations
- **Task 3** – ASP.NET Core MVC UI that consumes the API

## How to Run

1. **Apply migrations & seed data**  
   ```powershell
   dotnet ef database update -p UserManagement.Task1 -s UserManagement.Task2

Start the API (Task2)
cd UserManagement.Task2
dotnet run


Start the MVC UI (Task3)
cd UserManagement.Task3
dotnet run
