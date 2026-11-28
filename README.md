# Hospital Management System

A web application for managing core hospital operations: departments, doctors, rooms, appointments, medical records and payments. Built as a team project.

## Features

- Department overview and doctor directory
- Appointment booking
- Patient accounts (registration and login)
- Medical records and room management
- Admin area
- Online payment through PayPal (Sandbox)

## Tech Stack

- .NET 8, ASP.NET Core MVC
- Entity Framework Core 8 (SQL Server, lazy-loading proxies)
- ASP.NET Core Identity
- Repository pattern with dependency injection
- HTML, CSS, JavaScript

## Repository Status

The application source (Controllers, Models, repositories and Views) is not yet included, so the project does not build from this repository alone.

## Configuration

Keep secrets out of source control:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:cs" "<your-connection-string>"
dotnet user-secrets set "PayPalOptions:ClientId" "<your-sandbox-client-id>"
dotnet user-secrets set "PayPalOptions:ClientSecret" "<your-sandbox-client-secret>"
```

## Contents

- [`database/`](database/): sample data scripts (SQL Server)
- [`docs/`](docs/): project presentation, ERD and schema
