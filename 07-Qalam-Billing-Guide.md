# Qalam Billing System - Development Guide

Prepared by Masoud Azam

## 1. Project Objective

Develop a functional desktop billing application for managing customers, products or services, invoices and financial records.

Complete the five common development guides before starting this project.

## 2. Analyze the Original Project

- Review the instructor-provided application.
- Identify existing billing functionality.
- Identify missing features.
- Review current data storage.
- Identify calculation and security problems.
- Create a backup before making changes.

## 3. Define Functional Requirements

| Module | Required Functionality |
| --- | --- |
| Dashboard | Display business statistics |
| Customers | Manage customer records |
| Products or Services | Manage billable items |
| Invoices | Create and manage bills |
| Payments | Record customer payments |
| Reports | Display financial summaries |
| Users | Authentication and permissions |
| Backup | Protect and restore records |

Adjust the modules according to your assignment requirements.

## 4. Recommended Technology Stack

- HTML, CSS and JavaScript
- C# and .NET
- Windows Forms
- Microsoft WebView2
- Microsoft.Data.Sqlite
- Inno Setup

## 5. Desktop Application Foundation

```powershell
dotnet new winforms -n QalamBilling
cd QalamBilling
dotnet add package Microsoft.Web.WebView2
dotnet add package Microsoft.Data.Sqlite
dotnet build
```

Integrate your original frontend with WebView2.

## 6. Database Planning

Suggested educational entities:

| Entity | Suggested Fields |
| --- | --- |
| Customers | Id, Name, Phone |
| Products | Id, Name, UnitPrice |
| Invoices | Id, CustomerId, InvoiceDate |
| InvoiceItems | Id, InvoiceId, ProductId, Quantity, UnitPrice |
| Payments | Id, InvoiceId, Amount, PaymentDate |
| Users | Id, Username, PasswordHash, Role |

These are suggested entities, not the original project database.

Design your own relationships and constraints.

## 7. Development Sequence

### Step A - Customer Management

Implement customer registration, editing, searching and record management.

### Step B - Product or Service Management

Implement item registration, price management and searching.

Reject invalid prices and quantities.

### Step C - Invoice Management

Implement invoice creation, item selection, quantities and unique invoice numbers.

Save invoice records and invoice items in a database transaction.

### Step D - Financial Calculations

Implement and verify:

```text
Line Total = Quantity x Unit Price
Subtotal = Sum of Line Totals
Total = Subtotal - Discount + Applicable Tax
Balance = Total - Valid Payments
```

Apply discounts and taxes only when required by the assignment.

Use C# decimal arithmetic and an appropriate exact monetary storage strategy, such as integer minor currency units in SQLite.

Define consistent rounding rules.

Preserve historical invoice prices when product prices change.

### Step E - Payment Management

Record payments and calculate outstanding balances.

Prevent accidental duplicate payments.

Define a clear policy for overpayments, refunds and invoice cancellation.

### Step F - Authentication and Security

Implement:

- Secure login.
- Password hashing.
- User roles.
- Permission checks in the C# backend.
- Input validation.
- Parameterized SQL queries.

Do not use hardcoded production passwords.

### Step G - Persistent Storage

Replace temporary browser storage with SQLite.

Test data persistence after application restarts.

### Step H - Reports and Printing

Implement:

- Printable invoices.
- Customer statements.
- Sales summaries.
- Payment reports.
- Outstanding balance reports.

### Step I - Backup and Restore

Implement safe database backup and restore.

Test using synthetic customer and financial records.

## 8. Acceptance Tests

| Test | Expected Result |
| --- | --- |
| Register customer | Customer is saved |
| Register product | Product is saved |
| Invalid quantity | Rejected |
| Create invoice | Invoice is saved correctly |
| Financial calculation | Matches manual calculation |
| Record payment | Balance is updated correctly |
| Unauthorized operation | Access denied |
| Restart application | Records remain available |
| Print invoice | Readable and complete |
| Backup and restore | Records are recovered |

## 9. Final Delivery

Prepare:

- Your own source code.
- Windows installer.
- Installation instructions.
- Technical report.
- Actual test results.

Follow the common testing and submission guides.

## 10. Academic Integrity

This document provides a development roadmap only.

Students must develop their own implementation and acknowledge the original instructor-provided project.

No completed source code, database or installer is provided.

[Return to Main Guide](README.md)
