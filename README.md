# Mini Supermarket System

This workspace contains a complete submission package for the **Mini Supermarket System** project.

## Folder Structure

- `sql/mini_supermarket_system.sql`  
  SQL Server schema, constraints, triggers, function, view, stored procedures, and sample data.

- `java/src/`  
  Java source code for the desktop GUI application.

- `docs/Mini_Supermarket_System_Documentation.md`  
  Editable project report in Markdown.

- `docs/Mini_Supermarket_System_Documentation.docx`  
  Submission-ready Word document.

- `docs/mini_supermarket_erd.png`  
  ERD diagram used in the documentation.

## Database Setup

1. Open Microsoft SQL Server Management Studio.
2. Run [`sql/mini_supermarket_system.sql`](C:\Users\hp\Documents\Codex\2026-05-25\files-mentioned-by-the-user-db\sql\mini_supermarket_system.sql).
3. The script creates the `MiniSupermarketDB` database, tables, sample data, and database objects.

Default seeded accounts:

- Manager: `manager1` / `Manager@123`
- Cashier: `cashier1` / `Cashier@123`
- Cashier: `cashier2` / `Cashier@123`

## Java Compile and Run

Compile:

```powershell
$files = Get-ChildItem -Path 'java\src' -Recurse -Filter *.java | ForEach-Object { $_.FullName }
javac -d 'java\out' $files
```

Run:

```powershell
$env:MSSQL_HOST='localhost'
$env:MSSQL_PORT='1433'
$env:MSSQL_DB='MiniSupermarketDB'
$env:MSSQL_USER='sa'
$env:MSSQL_PASSWORD='YourStrongPassword123'
java -cp 'java\out;path\to\mssql-jdbc.jar' com.minisupermarket.Main
```

Important:

- The application uses JDBC and needs the Microsoft SQL Server JDBC driver jar on the runtime classpath.
- Update the database environment variables to match your SQL Server installation.
- The current version opens a Swing desktop interface with a login screen and manager/cashier dashboards.

Common alternatives:

If your SQL Server is a named instance such as `SQLEXPRESS`:

```powershell
$env:MSSQL_HOST='localhost'
$env:MSSQL_INSTANCE='SQLEXPRESS'
$env:MSSQL_DB='MiniSupermarketDB'
$env:MSSQL_USER='sa'
$env:MSSQL_PASSWORD='YourStrongPassword123'
java -cp 'java\out;path\to\mssql-jdbc.jar' com.minisupermarket.Main
```

If you want to supply the full JDBC URL directly:

```powershell
$env:MSSQL_JDBC_URL='jdbc:sqlserver://localhost;instanceName=SQLEXPRESS;databaseName=MiniSupermarketDB;encrypt=true;trustServerCertificate=true;'
$env:MSSQL_USER='sa'
$env:MSSQL_PASSWORD='YourStrongPassword123'
java -cp 'java\out;path\to\mssql-jdbc.jar' com.minisupermarket.Main
```

## What the System Demonstrates

- Database design with ERD and 3NF normalization
- Primary keys, foreign keys, constraints, and sample data
- Stored procedures, a view, a function, and triggers
- Java classes and objects
- Encapsulation, inheritance, polymorphism, and abstraction
- Interface-based repository design
- Role-based login and simple user management

## Documentation Note

The Word document was generated locally and is ready for editing. A full visual render QA pass to PDF/PNG could not be completed in this environment because the required LibreOffice renderer was not available.
