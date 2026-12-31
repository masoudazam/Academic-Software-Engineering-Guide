# Step 02 - Project Development

## Objective

Analyze and transform an existing academic project into a functional desktop application.

## 1. Project Analysis

Identify:

- The purpose of the application.
- Target users.
- Existing features.
- Missing functionality.
- Current technical limitations.
- Data storage requirements.

Create a backup of the original project before making changes.

## 2. Requirements Engineering

Define the functional requirements of your application.

Common examples:

- Create records.
- Display records.
- Search records.
- Update records.
- Delete records.
- Generate reports.

## 3. Create a Desktop Application

For projects using HTML, CSS and JavaScript, Windows Forms and WebView2 provide a desktop integration option.

```powershell
dotnet new winforms -n MyAcademicApp
cd MyAcademicApp
dotnet add package Microsoft.Web.WebView2
dotnet build
dotnet run
```

## 4. Recommended Project Structure

```text
MyAcademicApp/
    Frontend/
        index.html
        css/
        js/
    Models/
    Services/
    Data/
    Form1.cs
    MyAcademicApp.csproj
```

## 5. Desktop Integration

1. Copy your frontend files into the Frontend directory.
2. Add a WebView2 control to the main form.
3. Initialize the WebView2 environment.
4. Configure frontend files to copy to the build output.
5. Load your local frontend using WebView2.
6. Implement communication between JavaScript and C#.
7. Validate messages received from the frontend.
8. Implement and test each required feature.

Read the official documentation:

https://learn.microsoft.com/microsoft-edge/webview2/

## 6. Version Control

```powershell
dotnet new gitignore
git init
git add .
git commit -m "Initial project foundation"
```

Review files before committing. Never commit credentials or private databases.

## Acceptance Checklist

- [ ] Requirements are documented.
- [ ] Desktop application launches.
- [ ] Frontend is displayed correctly.
- [ ] Required features are implemented.
- [ ] Project structure is organized.

[Next Step](03-Database-Integration.md)
