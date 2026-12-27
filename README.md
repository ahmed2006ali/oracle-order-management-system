# Talabat Desktop Application

A Windows desktop application for managing customer records and viewing or updating customer orders against an Oracle database. The application is implemented with Windows Forms and includes Crystal Reports views for customer orders and restaurant order data.

> **Project status:** This repository contains a student desktop application. It does not contain a database schema or seed data, so a compatible Oracle database must be provisioned separately.

## Features

- Search for a customer by ID and display the customer’s name, phone, email, and address.
- Add a customer record.
- Load a customer’s orders into a Windows Forms data grid and submit grid changes through an `OracleDataAdapter`.
- Retrieve customer details and orders through Oracle stored procedure calls.
- Display a customer orders report using Crystal Reports.
- Display a restaurant sales report for a selected restaurant ID or for all rows returned by the application’s orders query.

## Technology stack

| Area | Implementation |
| --- | --- |
| Language | C# (the project sets C# 7.3 for its x86 configurations) |
| Desktop UI | Windows Forms |
| Runtime target | .NET Framework 4.8 |
| Database | Oracle Database |
| Data access | Oracle Data Provider for .NET (`Oracle.DataAccess`, unmanaged provider) and ADO.NET `DataSet` / `OracleDataAdapter` |
| Reporting | SAP Crystal Reports for Visual Studio (`CrystalDecisions` assemblies, version 13.0.4000.0 references) |
| Solution | `Talabat.slnx`, containing the `Talabat/Talabat.csproj` project |

## Architecture

This is a single-project, event-driven Windows Forms application. `Program.Main` starts `Form1`; form event handlers issue Oracle SQL or stored procedure calls directly and bind results to controls or `DataSet` objects. The report forms load `.rpt` files and assign the supplied `DataSet` as their data source.

```mermaid
flowchart LR
    UI[Windows Forms UI] --> Events[Form event handlers]
    Events --> ADO[Oracle.DataAccess and ADO.NET]
    ADO --> DB[(Oracle database)]
    Events --> DataSet[DataSet report data]
    DataSet --> Reports[Crystal Reports forms and .rpt files]
```

The repository does not show a separate service or repository layer, web/API layer, or authentication flow. The diagram describes the visible application path; the database schema and stored procedure definitions are not included.

## Project structure

```text
.
├── Talabat.slnx
└── Talabat/
    ├── Talabat.csproj
    ├── Program.cs
    ├── Form1.cs                         # Customer operations, order lookup, report entry points
    ├── Form2.cs                         # Customer order loading and grid update
    ├── RestaurantIdInputForm.cs         # Restaurant ID input for report flow
    ├── CustomerOrdersReportForm.cs      # Customer order report viewer
    ├── RestaurantSalesReportForm.cs     # Restaurant sales report viewer
    ├── CustomerOrdersReport.rpt
    ├── RestaurantSalesReport.rpt
    ├── DataSet1.xsd                     # Typed report DataSet schema
    ├── App.config
    └── Properties/
```

Designer files and generated report/DataSet code are omitted above for readability.

## Database and data access

The application uses Oracle objects named `CUSTOMERS` and `ORDERS`. The code references these customer fields: `CUSTOMER_ID`, `FULL_NAME`, `PHONE`, `EMAIL`, `ADDRESS`, and `PASSWORD`. Its order queries read `ORDER_ID`, `CUSTOMER_ID`, `RESTAURANT_ID`, `ORDER_DATE`, `TOTAL_AMOUNT`, `ORDER_STATUS`, and `DELIVERY_ADDRESS`.

The code calls the stored procedures `GET_CUSTOMER_BY_ID` and `GET_ORDERS_BY_CUSTOMER`. The repository contains no DDL, migrations, seed data, or stored procedure definitions. Consequently, column types, constraints, indexes, and the authoritative relationships between tables cannot be verified from this repository. `DataSet1.xsd` describes a report data table named `Oracle`; it is not a complete application database schema.

Data access is performed in form event handlers using parameterized `OracleCommand` calls for customer lookup and order filtering, plus `OracleDataAdapter`/`DataSet` for grid and report data. Order grid updates use `OracleCommandBuilder`.

## API

There is no HTTP API in this repository. The application is a Windows desktop client.

## Prerequisites

The source project targets Windows and .NET Framework 4.8. A compatible Windows development environment is required; this application is not a cross-platform .NET application.

- Visual Studio with the .NET Framework 4.8 targeting/developer pack and Windows Forms tooling.
- Oracle client/provider components compatible with the project’s `Oracle.DataAccess` reference. The project file references an x86 Oracle assembly, so configure a compatible 32-bit Oracle client/provider and build the `x86` platform.
- Crystal Reports for Visual Studio components compatible with the referenced `CrystalDecisions` assemblies, plus a matching runtime on the machine that runs the built application.
- An Oracle database configured with the tables and procedures described above. Database setup scripts are not included.

Exact provider and Crystal Reports installer versions are not documented in the repository; confirm compatible versions for your Windows and Visual Studio installation before setup.

## Configuration and security

No environment variables are read by the application, and `App.config` only declares the .NET Framework 4.8 startup runtime. The Oracle connection settings are currently embedded in application source rather than supplied through a documented configuration mechanism.

**Do not copy database credentials into this README or commit them to source control.** Before connecting this application to a database, replace the embedded settings with a secure local configuration approach and rotate any database credential that has been committed or shared. Making connection settings configurable requires an application change; this README-only update does not make that change.

The customer creation code writes a value supplied by the form into a `PASSWORD` database column. The repository does not include the database-side handling, so password hashing or other secure storage cannot be verified. No sign-in, session, or authorization flow is visible in the inspected application code.

## Build and run

1. Install the prerequisites above and provision the required Oracle database objects separately.
2. Open `Talabat.slnx` in a Visual Studio version that supports the checked-in solution format.
3. Select the `Debug` configuration and `x86` platform, then build the solution.
4. Run the `Talabat` Windows Forms application from Visual Studio or its generated executable. A working Oracle connection and matching Crystal Reports runtime are required for database and report features.

The repository does not provide database provisioning instructions, a portable configuration template, or a command-line launch script. A reliable first run cannot be completed from this repository alone until the database and secure connection configuration are supplied.

## Tests

No test project or automated test files are present in the repository. Tests were not run as part of this README-only review.

## Screenshots

No application screenshots are included in the repository, so this README does not present screenshots.

## Potential improvements

- Add database schema/procedure scripts or a documented, reproducible database setup.
- Move connection settings to a local, untracked configuration source and document safe setup without committing credentials.
- Define and document database constraints and relationships so the data model can be reviewed accurately.
- Add validation and error handling around user input and database operations.
- Add automated tests for data access and application behavior, with dependencies isolated from a developer’s database.
- Separate UI event handlers from database access and reporting responsibilities as the application grows.
- Document supported Windows, Visual Studio, Oracle client, and Crystal Reports versions.

## Repository presentation

- **Suggested GitHub description:** `C# Windows Forms application for Oracle-backed customer and order management with Crystal Reports.`
- **Suggested tagline:** `A Windows desktop client for customer records, order management, and Crystal Reports.`
- **Suggested topics:** `csharp`, `winforms`, `dotnet-framework`, `oracle-database`, `ado-net`, `crystal-reports`, `desktop-application`
