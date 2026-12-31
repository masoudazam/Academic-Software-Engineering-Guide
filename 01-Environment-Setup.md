# Step 01 - Development Environment

## Objective

Prepare your Windows computer for software development.

## Required Tools

| Tool | Purpose |
| --- | --- |
| Visual Studio Community | C# and Windows Forms development |
| .NET 10 SDK | Application development and compilation |
| Visual Studio Code | Frontend development |
| Git | Version control |
| WebView2 Runtime | Desktop web interface |
| Inno Setup | Windows installer creation |

## Official Downloads

- [Visual Studio](https://visualstudio.microsoft.com/)
- [.NET SDK](https://dotnet.microsoft.com/download)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/)
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)
- [Inno Setup](https://jrsoftware.org/isinfo.php)

Select the .NET Desktop Development workload when installing Visual Studio.

## Verify Installation

Open CMD or PowerShell:

```powershell
dotnet --version
dotnet --list-sdks
git --version
```

## Create a Workspace

```powershell
mkdir C:\MyAcademicProject
cd C:\MyAcademicProject
```

Use a directory name appropriate for your project.

## Acceptance Checklist

- [ ] Development tools are installed.
- [ ] Verification commands work.
- [ ] A dedicated workspace exists.

[Next Step](02-Project-Development.md)
