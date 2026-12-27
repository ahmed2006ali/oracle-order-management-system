# Talabat Order Management System

A C# Windows Forms application built as a university project to manage customer records and orders with an Oracle database, with Crystal Reports for customer order and restaurant sales reporting.

## Project highlights

- Search customer records by ID and display contact details.
- Create customer records through a desktop form.
- Retrieve customer details and orders using Oracle stored procedures.
- Load and update a customer’s orders in a Windows Forms data grid.
- Generate customer order and restaurant sales reports with Crystal Reports.

## Technology

| Area | Technology |
| --- | --- |
| Language | C# 7.3 |
| Desktop application | Windows Forms |
| Framework | .NET Framework 4.8 |
| Database | Oracle Database |
| Data access | Oracle Data Provider for .NET and ADO.NET (`OracleCommand`, `OracleDataAdapter`, `DataSet`) |
| Reporting | Crystal Reports for Visual Studio |

## Architecture

The application starts from `Program.Main` and opens the main customer management form. Windows Forms event handlers perform database operations through Oracle commands and bind query results to forms, grids, and report data sets. Crystal Reports viewer forms render the customer orders and restaurant sales reports.

```mermaid
flowchart LR
    UI[Windows Forms] --> Forms[Customer and order forms]
    Forms --> Data[Oracle.DataAccess and ADO.NET]
    Data --> DB[(Oracle Database)]
    Forms --> Reports[Crystal Reports]
```

## Core modules

| Module | Responsibility |
| --- | --- |
| `Form1` | Customer lookup and creation, order lookup, and report entry points |
| `OrderManagement` (`Form2`) | Load a customer’s orders and submit grid updates |
| `RestaurantIdInputForm` | Collect the restaurant ID for the sales report flow |
| `CustomerOrdersReportForm` | Display the customer orders report |
| `RestaurantSalesReportForm` | Display the restaurant sales report |

The project also includes the Crystal Reports definitions, a typed report `DataSet`, and the Visual Studio solution and project files.

## Data operations

The application works with customer and order data in Oracle. Customer operations use customer ID, full name, phone, email, and address. Order views and reports use order ID, customer ID, restaurant ID, order date, total amount, status, and delivery address.

Customer lookup and order retrieval include calls to `GET_CUSTOMER_BY_ID` and `GET_ORDERS_BY_CUSTOMER`. The desktop client uses `OracleCommand` for SQL and stored procedure calls, and `OracleDataAdapter` with `DataSet` for displaying order and report data.

## Build and run

This is a Windows desktop application targeting .NET Framework 4.8.

1. Open `Talabat.slnx` in Visual Studio with the .NET Framework 4.8 developer tools installed.
2. Select the `Debug` configuration and `x86` platform.
3. Build and run the `Talabat` project.

The application uses Oracle’s .NET data provider and Crystal Reports components. A compatible Oracle client/provider, Oracle database, and Crystal Reports runtime are needed to run the database and reporting workflows.

## Repository layout

```text
.
├── Talabat.slnx
└── Talabat/
    ├── Talabat.csproj
    ├── Program.cs
    ├── Form1.cs
    ├── Form2.cs
    ├── RestaurantIdInputForm.cs
    ├── CustomerOrdersReportForm.cs
    ├── RestaurantSalesReportForm.cs
    ├── CustomerOrdersReport.rpt
    ├── RestaurantSalesReport.rpt
    ├── DataSet1.xsd
    └── Properties/
```
