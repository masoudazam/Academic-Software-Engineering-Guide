# Step 03 - Database Integration

## Objective

Implement persistent local data storage using SQLite.

## 1. Install SQLite Library

```powershell
dotnet add package Microsoft.Data.Sqlite
dotnet build
```

## 2. Database Design

Identify entities, attributes, primary keys and relationships based on your project requirements.

Example educational table:

```sql
CREATE TABLE IF NOT EXISTS Items (
    Id INTEGER PRIMARY KEY,
    Name TEXT NOT NULL,
    CreatedAt TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Design your own database schema according to your application.

## 3. Database Location

Store writable application data under LocalAppData.

Example:

```text
%LOCALAPPDATA%\MyAcademicApp\Data\app.db
```

Avoid storing writable databases inside Program Files.

## 4. CRUD Operations

| Operation | Purpose |
| --- | --- |
| Create | Insert new records |
| Read | Retrieve records |
| Update | Modify existing records |
| Delete | Remove records |

Implement these operations using a dedicated data access layer.

## 5. Security

- Use parameterized SQL queries.
- Validate user input.
- Never store plaintext passwords.
- Use established password hashing algorithms.
- Apply access controls when required.
- Keep credentials outside source control.

## 6. Backup and Restore

Use SQLite-compatible backup methods.

Always create a backup before restoring another database.

Test backup and restore using synthetic data.

## Official Documentation

https://learn.microsoft.com/dotnet/standard/data/sqlite/

## Acceptance Checklist

- [ ] Database initializes successfully.
- [ ] CRUD operations work.
- [ ] Data survives application restarts.
- [ ] Input validation works.
- [ ] Backup and restore are tested.

[Next Step](04-Testing-and-Installer.md)
