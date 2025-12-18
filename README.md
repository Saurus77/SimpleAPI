# SimpleAPI

## Project Description
SimpleAPI is a .NET 7 Web API project designed to import and process product, inventory, and pricing data from CSV files into a SQL Server database. The API provides endpoints to import data, retrieve supplier information, and manage warehouse data efficiently, including bulk operations for high-volume CSV datasets.

---

## Table of Contents

- [Technologies Used](#technologies-used)  
- [Project Structure](#project-structure)  
- [Database Schema](#database-schema)  
- [Stored Procedures](#stored-procedures)  
- [CSV Import Process](#csv-import-process)  
- [CSV Endpoints](#csv-endpoints)  
- [API Endpoints](#api-endpoints)  
- [Running the Project](#running-the-project)  
- [Notes](#notes)
- 
---
## Technologies Used
- **.NET 7 / C#**
- **ASP.NET Core Web API**
- **Dapper** for database access
- **CsvHelper** for CSV parsing
- **SQL Server** for database
- **Swagger / OpenAPI** for API documentation
- **Dependency Injection** and **HttpClientFactory** for service management

---

## Project Structure
```
SimpleAPI.sln
│
├── MyApi
│ ├── Controllers
│ │ ├── ImportController.cs
│ │ └── SupplierController.cs
│ ├── Helpers
│ │ ├── CustomNumberConverter.cs
│ │ ├── DataBaseHelper.cs
│ │ └── ParallelProcessing.cs
│ ├── Models
│ │ ├── InventoryCsvModel.cs
│ │ ├── PricesCsvModel.cs
│ │ └── ProductCsvModel.cs
│ ├── Dtos
│ │ └── SupplierInfoDto.cs
│ ├── Repositories
│ │ ├── IWarehouseRepository.cs
│ │ ├── ISupplierInfoRepository.cs
│ │ ├── WarehouseRepository.cs
│ │ └── SupplierInfoRepository.cs
│ ├── Services
│ │ ├── CsvDataService.cs
│ │ └── PrepCsvService.cs
│ ├── appsettings.json
│ └── Program.cs
│
├── MyDatabase
│ ├── Tables
│ │ ├── Products.sql
│ │ ├── Inventory.sql
│ │ └── Prices.sql
│ └── Stored Procedures
│ ├── usp_UpsertProducts.sql
│ ├── usp_UpsertInventory.sql
│ └── usp_UpsertPrices.sql
│
└── MyWebsite
├── Calculator.html
├── scripts.js
└── styles.css
```

---

## Database Schema

### Products Table
```sql
CREATE TABLE [dbo].[Products]
(
    [ID] VARCHAR(50) UNIQUE PRIMARY KEY NOT NULL,
    [SKU] VARCHAR(50) UNIQUE NOT NULL,
    [Name] NVARCHAR(255) NULL,
    [EAN] VARCHAR(50) NULL,
    [ProducerName] NVARCHAR(255) NULL,
    [MainCategory] NVARCHAR(100) NULL,
    [SubCategory] NVARCHAR(100) NULL,
    [ChildCategory] NVARCHAR(100) NULL,
    [IsWire] BIT NULL,
    [Shipping] VARCHAR(20) NULL,
    [Available] BIT NULL,
    [IsVendor] BIT NULL,
    [DefaultImage] NVARCHAR(2048) NULL
);
```
### Inventory Table
```sql
CREATE TABLE [dbo].[Inventory]
(
    [ProductID] VARCHAR(50) UNIQUE PRIMARY KEY NOT NULL,
    [SKU] VARCHAR(50) UNIQUE NOT NULL,
    [StockQuantity] INT NULL,
    [Shipping] NVARCHAR(255) NULL
);
```
### Prices Table
```sql
CREATE TABLE [dbo].[Prices]
(
    [ProductID] VARCHAR(50) UNIQUE PRIMARY KEY NOT NULL,
    [SKU] VARCHAR(50) UNIQUE NOT NULL,
    [DiscountNetPrice] DECIMAL(10,2) NULL,
    [LogisticDiscountNetPrice] DECIMAL(10,2) NULL
);
```
---
## Stored Procedures
###usp_UpsertProducts

Upserts product data based on ID.
```sql
-- If product exists, UPDATE; otherwise INSERT
```
### usp_UpsertInventory

Upserts inventory data based on ProductID.
```sql
-- If inventory exists, UPDATE; otherwise INSERT
```
### usp_UpsertPrices

Upserts price data based on ProductID.
```sql
-- If price record exists, UPDATE; otherwise INSERT
```
These stored procedures are used by WarehouseRepository for bulk CSV insert/update operations.

---

## CSV Import Process

### Services:
```
CsvDataService → downloads CSVs, parses, filters, and calls repository methods

PrepCsvService → detects delimiter, maps CSV to models, supports batch parallel processing
```
### CSV Models:
```
ProductCsvModel / ProductCsvMap

InventoryCsvModel / InventoryCsvMap

PricesCsvModel / PricesCsvMap
```

Batching & Parallelism: Handles large files efficiently (default batch: 200k records, parallel degree: 4)

## CSV Endpoints
```
POST /api/import/import → triggers download & import of Products, Inventory, and Prices from remote URLs
```
---
## API Endpoints
###ImportController
```
POST /api/import/import → Imports CSV data
```
### SupplierController
```
GET /api/supplier/{supplierName}/supplierInfo → Retrieves supplier information including categories, stock, and pricing
```
---
## Running the Project

Update appsettings.json with your SQL Server connection string:

```json
"ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=MyDatabase;Integrated Security=True;Connect Timeout=30;"
}
```
### Build and run the project:
```bash
dotnet build
dotnet run
```

Access Swagger UI for API testing: https://localhost:{port}/swagger
---
## Notes

    Supports bulk data import efficiently using Dapper + SQL Server stored procedures

    Uses CustomNumberConverter to correctly parse numeric CSV values

    Filters products by IsWire and Shipping before insertion

    Parallel processing ensures large CSV files do not block the application

---

## Author
Mikołaj Żółciński
