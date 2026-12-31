# Step 04 - Testing and Installer

## Objective

Prepare a stable application for installation and use.

## 1. Functional Testing

| Test | Result |
| --- | --- |
| Application startup | Pending |
| Create records | Pending |
| Update records | Pending |
| Delete records | Pending |
| Search records | Pending |
| Data persistence | Pending |
| Backup and restore | Pending |
| Input validation | Pending |

Record actual results. Do not mark untested features as passed.

## 2. Dependency Security

```powershell
dotnet list package --vulnerable --include-transitive
```

Review reported vulnerabilities and update affected packages to compatible secure versions.

## 3. Release Build

```powershell
dotnet build -c Release
```

## 4. Publish for Windows x64

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -o publish
```

Self-contained deployment includes the .NET runtime. Other dependencies, including WebView2 Runtime, must be checked separately.

## 5. Create a Windows Installer

Use Inno Setup:

1. Open the Script Wizard.
2. Enter your application name and version.
3. Select the published executable.
4. Include all required published files and subdirectories.
5. Configure the installation directory.
6. Create application shortcuts.
7. Compile the installer.
8. Test installation, execution and uninstallation.

## 6. Verify Installer Integrity

```powershell
Get-FileHash ".\Setup.exe" -Algorithm SHA256
```

Replace Setup.exe with your actual installer path.

Document whether the installer is digitally signed.

## Acceptance Checklist

- [ ] Required features are tested.
- [ ] Release build succeeds.
- [ ] Installer is created.
- [ ] Installation works in a separate test environment.
- [ ] Installer SHA-256 is recorded.

[Next Step](05-Final-Submission.md)
