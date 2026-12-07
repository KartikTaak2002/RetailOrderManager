# Retail Order Manager

A desktop application for managing retail products and customer orders, built using C#, .NET 8, .NET MAUI, and PostgreSQL.

## Technology Stack
- **Language:** C#
- **Framework:** .NET 8
- **UI:** .NET MAUI
- **Database:** PostgreSQL
- **Database Connectivity:** Npgsql
- **SQL:** Plain SQL queries
- **Version Control:** Git and GitHub

## Platform Support
- macOS (Mac Catalyst)
- Windows

**Note:** The original assignment specified Windows Forms (WinForms). Since my development environment is macOS, I received approval to use .NET MAUI as the alternative UI framework.

## Key Implementation Details
- PostgreSQL for persistent data storage.
- Npgsql for database connectivity.
- Parameterized SQL queries for database operations.
- No Entity Framework or other ORM.

## Prerequisites
- .NET 8 SDK
- .NET MAUI workload
- PostgreSQL
- Docker Desktop (for local PostgreSQL setup)

## Run the Application

**macOS:**
```bash
dotnet build -t:Run -f net8.0-maccatalyst
```

**Windows:**
```bash
dotnet build -t:Run -f net8.0-windows10.0.19041.0
```

## Author
Kartik Taak