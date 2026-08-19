# Employee Management System

A web-based Employee Management System built using ASP.NET Core MVC, C#, Entity Framework Core, and SQL Server.

The application provides employee and department management with CRUD operations, a dashboard, REST APIs, and Swagger API documentation.

## Features

### Employee Management
- Add new employees
- View all employees
- View employee details
- Edit employee information
- Delete employees
- Validate employee information
- Assign employees to departments
- Track employee active/inactive status

### Department Management
- Add departments
- View all departments
- View department details
- Edit departments
- Delete departments
- Display the number of employees in each department
- Prevent deletion of departments that have employees assigned to them
- Track department active/inactive status

### Dashboard
- Total employee count
- Active employee count
- Total department count
- Active department count
- Quick navigation to employee and department management

### REST API
The application also provides REST API endpoints for employee operations:

- GET - Retrieve all employees
- GET by ID - Retrieve a specific employee
- POST - Create an employee
- PUT - Update an employee
- DELETE - Delete an employee

The API can be tested using Swagger UI.

## Technologies Used

- C#
- ASP.NET Core 8.0
- ASP.NET Core MVC
- Entity Framework Core 8
- SQL Server
- REST API
- Swagger / OpenAPI
- HTML
- CSS
- Bootstrap
- JavaScript
- Git & GitHub

## Project Structure

```text
EmployeeManagementSystem
│
├── Controllers
│   ├── DepartmentsController.cs
│   ├── EmployeesController.cs
│   ├── EmployeesApiController.cs
│   └── HomeController.cs
│
├── Data
│   └── ApplicationDbContext.cs
│
├── Migrations
│
├── Models
│   ├── Department.cs
│   ├── Employee.cs
│   └── ErrorViewModel.cs
│
├── Views
│   ├── Departments
│   ├── Employees
│   ├── Home
│   └── Shared
│
├── wwwroot
│
├── Program.cs
└── EmployeeManagementSystem.csproj
