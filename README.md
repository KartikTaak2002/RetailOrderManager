# Retail Order Manager
A desktop application for managing retail products and customer orders, built using C#, .NET 8, .NET MAUI, and PostgreSQL.

## Technology Stack
- Language:C#
- Framework:.NET 8
- UI:.NET MAUI
- Database:PostgreSQL
- Database Connectivity: Npgsql
- SQL:Plain SQL queries
- Version Control: Git and GitHub

## Platform Support
- macOS (Mac Catalyst)
- Windows

## Note: The original assignment specified Windows Forms (WinForms). Since my development environment is macOS, I received approval to use .NET MAUI as the alternative UI framework.

## Key Implementation Details
- PostgreSQL for persistent data storage.
- Npgsql for database connectivity.
- Parameterized SQL queries for database operations.
- No Entity Framework or other ORM.

## Prerequisites
- .NET 8 SDK
- .NET MAUI workload
- PostgreSQL

## Database Setup
- Database name: `retail_order_manager`
- Database schema and sample data are maintained in `database/setup.sql`.
- Execute the setup script to create the required tables and insert sample data.
## psql -d retail_order_manager -f database/setup.sql


## Database Configuration
- Connection string is stored in `appsettings.json`.
- Database credentials should not be committed to GitHub.
- Provide an example configuration file with placeholder credentials.

## Business Rules
- Wholesale customers receive a 10% discount.
- Orders above ₹5,000 receive a 5% discount.
- GST is 18% on the amount after discount, rounded to 2 decimal places.
- Order status flow: Draft → Confirmed → Delivered.
- Draft and Confirmed orders can be cancelled.
- Stock is deducted on order confirmation and restored on cancellation.
- Stock must never become negative.
- Only Draft orders can be edited.
- Inactive products cannot be added to orders.

## Assumptions
- Customers are seeded directly into the database.
- Products are deactivated instead of permanently deleted.
- Any additional assumptions will be documented as implementation progresses.

## Run the Application

**macOS:**
Command: dotnet build -t:Run -f net8.0-maccatalyst

**Windows:**
Command: dotnet build -t:Run -f net8.0-windows10.0.19041.0

## IMPORTANT ##
net8.0-maccatalyst —> builds the app to run on macOS through Mac Catalyst.
UseMaui=true —> tells .NET to use the MAUI UI framework.
SingleProject=true —> keeps the MAUI app's platform-specific files in one project.
Nullable=enable —> enables C# nullable reference checks.
Npgsql —> the PostgreSQL driver we'll use to connect to your database.
dotnet build ->compiles your C# project.
-f net8.0-maccatalyst -> tells it to build specifically for your Mac.

## Author
Kartik Taak