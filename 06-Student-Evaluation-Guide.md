# Student Evaluation System - Development Guide

Prepared by Masoud Azam

## 1. Project Objective

Develop a functional desktop application for managing students, classes, academic evaluations and reports.

Complete the five common development guides before starting this project.

## 2. Analyze the Original Project

- Review the instructor-provided project.
- Identify existing pages and features.
- Identify missing functionality.
- Check how student information is stored.
- Create a backup before making changes.

## 3. Define Functional Requirements

| Module | Required Functionality |
| --- | --- |
| Dashboard | Display academic statistics |
| Classes | Create and manage classes |
| Students | Register and manage students |
| Evaluation | Record student marks |
| Results | Calculate academic results |
| Reports | Print and export records |
| Backup | Protect and restore data |

Adjust these requirements according to your instructor's instructions.

## 4. Recommended Technology Stack

- HTML, CSS and JavaScript
- C# and .NET
- Windows Forms
- Microsoft WebView2
- Microsoft.Data.Sqlite
- Inno Setup

## 5. Desktop Application Foundation

Create a new Windows Forms project:

```powershell
dotnet new winforms -n StudentEvaluation
cd StudentEvaluation
dotnet add package Microsoft.Web.WebView2
dotnet add package Microsoft.Data.Sqlite
dotnet build
```

Copy your original frontend into a dedicated Frontend directory.

Configure WebView2 to display your local application.

## 6. Database Planning

Design your own database based on the following suggested entities:

| Entity | Suggested Fields |
| --- | --- |
| Classes | Id, Name, AcademicYear |
| Students | Id, ClassId, FullName, StudentCode |
| Subjects | Id, Name, MaximumMark |
| Evaluations | Id, StudentId, SubjectId, Mark |

These entities are educational suggestions, not the original project database.

Define primary keys, foreign keys and validation constraints.

## 7. Development Sequence

### Step A - Class Management

Implement class creation, editing, searching and deletion.

Prevent deletion of classes containing student records unless an appropriate safe policy is implemented.

### Step B - Student Management

Implement student registration, editing, searching and class assignment.

Prevent duplicate student identifiers.

### Step C - Evaluation Management

Implement subject selection and mark registration.

Validate marks against the permitted range.

### Step D - Result Calculation

Implement total marks, averages and percentages according to the academic rules provided by your instructor.

Do not assume a grading or passing threshold without confirming the requirements.

### Step E - Reporting

Implement:

- Student lists.
- Class reports.
- Individual evaluation reports.
- Printable results.
- Excel export if required.

Check print layout and support for right-to-left text if required.

### Step F - Persistent Storage

Replace temporary browser-only storage with SQLite.

Test whether records remain available after closing and reopening the application.

### Step G - Backup and Restore

Implement safe database backup and restore functionality.

Test using synthetic student records only.

## 8. Acceptance Tests

| Test | Expected Result |
| --- | --- |
| Create class | Class is saved |
| Register student | Student is saved |
| Duplicate student ID | Rejected |
| Invalid mark | Rejected |
| Calculate results | Matches approved academic rules |
| Restart application | Records remain available |
| Print report | Readable and complete |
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

Students must implement their own application and acknowledge the original instructor-provided project.

No completed source code, database or installer is provided.

[Return to Main Guide](README.md)
