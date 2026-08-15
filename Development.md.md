
# Development Guide

Contributing and building MC Server Manager 3 from source.

## Table of Contents

1. [Setup](#setup)
2. [Project Structure](#project-structure)
3. [Building](#building)
4. [Development Workflow](#development-workflow)
5. [Code Style](#code-style)
6. [Testing](#testing)
7. [Contributing](#contributing)
8. [Debugging](#debugging)

## Setup

### Prerequisites

- **Windows 10 or later** (development requires Windows)
- **Visual Studio 2022** or later (Community Edition free)
- **.NET 9 SDK** - [Download](https://dotnet.microsoft.com/download/dotnet/9.0)
- **Git** - [Download](https://git-scm.com/download/win)
- **Java 17+** (for testing server launches)

### Clone Repository

```powershell
git clone https://github.com/JaatrovyKnedlicek/MC-Server-Manager-Windows.git
cd "MC Server Manager 3"
```

### Open in Visual Studio

```powershell
# Option 1: Open from command line
start "MC Server Manager 3.sln"

# Option 2: Open manually
# - Launch Visual Studio
# - File → Open → Project/Solution
# - Navigate to repo directory
# - Select "MC Server Manager 3.sln"
```

### Verify Setup

```powershell
# Check .NET SDK
dotnet --version
# Should show: 9.0.x

# Build solution
dotnet build
# Should complete without errors
```

## Project Structure

### Solution Organization

```
MC Server Manager 3/
├── MC Server Manager 3.sln         (Solution file)
├── MC Server Manager 3.csproj       (Project file)
├── .gitignore
├── .github/
│   └── workflows/                   (CI/CD if configured)
│
├── Source Files:
├── Program.cs                       (Entry point)
├── Form1.cs                         (Main window)
├── Form1.Designer.cs                (Main window UI)
├── NewServerWizardForm.cs           (Server wizard)
├── NewServerWizardForm.Designer.cs  (Wizard UI)
├── ProgressDialog.cs                (Progress indicator)
│
├── Data Files:
├── paper-versions.json              (Version manifest)
│
├── bin/                             (Compiled output)
├── obj/                             (Build artifacts)
└── wiki/                            (Documentation)
```

### File Responsibilities

| File | Type | Purpose | Lines |
|------|------|---------|-------|
| `Program.cs` | Code | Application entry point | ~20 |
| `Form1.cs` | Code | Main window logic | ~1000+ |
| `Form1.Designer.cs` | Designer | Main UI layout | Auto-generated |
| `NewServerWizardForm.cs` | Code | Wizard flow | ~500+ |
| `NewServerWizardForm.Designer.cs` | Designer | Wizard UI | Auto-generated |
| `ProgressDialog.cs` | Code | Progress UI | ~100 |
| `paper-versions.json` | Data | Version list | ~20 |

## Building

### Build from Command Line

```powershell
# Restore dependencies
dotnet restore

# Build Debug configuration
dotnet build -c Debug

# Build Release configuration
dotnet build -c Release
```

### Build from Visual Studio

1. **Open Solution** in Visual Studio
2. **Build → Build Solution** (Ctrl+Shift+B)
3. **Output Window** shows progress
4. **No errors** = successful build

### Build Output

```
bin/
├── Debug/
│   └── net9.0-windows/
│       ├── MC Server Manager 3.exe
│       ├── MC Server Manager 3.dll
│       └── ...
└── Release/
    └── net9.0-windows/
        ├── MC Server Manager 3.exe
        └── ...
```

### Clean Build

```powershell
# Remove build artifacts
dotnet clean

# Full rebuild
dotnet build -c Release --no-restore
```

## Development Workflow

### Making Changes

#### 1. Create Feature Branch

```powershell
git checkout -b feature/your-feature-name
```

#### 2. Make Code Changes

```csharp
// Example: Adding new method to Form1.cs
private void NewFeature()
{
    // Implementation
}
```

#### 3. Build & Test

```powershell
dotnet build
# Test changes locally
```

#### 4. Commit Changes

```powershell
git add .
git commit -m "Add new feature: description"
```

#### 5. Push & Create Pull Request

```powershell
git push origin feature/your-feature-name
# Then create PR on GitHub
```

### Common Development Tasks

#### Add New UI Form

1. **Right-click** in Solution Explorer
2. **Add → Windows Form**
3. **Name:** `YourFormName.cs`
4. **Designer** opens automatically
5. **Drag controls** from Toolbox
6. **Write event handlers** in code-behind

**Minimal Template:**
```csharp
using System;
using System.Windows.Forms;

namespace MC_Server_Manager_3
{
    public partial class YourFormName : Form
    {
        public YourFormName()
        {
            InitializeComponent();
        }

        private void YourFormName_Load(object sender, EventArgs e)
        {
            // Initialization
        }
    }
}
```

#### Add New Server Property

1. **Edit ServerInfo record** in Form1.cs:
```csharp
private record ServerInfo(string Name, string IP, int Port, string Version)
{
    // ...existing properties...
    public string NewProperty { get; set; } = string.Empty;
}
```

2. **Update ServerConfig DTO:**
```csharp
private class ServerConfig
{
    // ...existing fields...
    public string NewProperty { get; set; } = string.Empty;
}
```

3. **Handle serialization:**
```csharp
// When loading
si.NewProperty = cfg.NewProperty;

// When saving
config.NewProperty = serverInfo.NewProperty;
```

#### Add New Button

1. **Open Form1.Designer.cs**
2. **Find Controls section**
3. **Add button definition:**
```csharp
private System.Windows.Forms.Button btnNewAction;
// ...
btnNewAction.Location = new System.Drawing.Point(10, 100);
btnNewAction.Text = "New Action";
btnNewAction.Click += new System.EventHandler(this.btnNewAction_Click);
this.Controls.Add(btnNewAction);
```

4. **Add event handler** in Form1.cs:
```csharp
private void btnNewAction_Click(object sender, EventArgs e)
{
    // Handle button click
}
```

## Code Style

### Naming Conventions

```csharp
// Classes - PascalCase
public class ServerManager { }

// Methods - PascalCase
public void StartServer() { }

// Properties - PascalCase
public string ServerName { get; set; }

// Local variables - camelCase
int playerCount = 5;
string serverPath = "";

// Private fields - camelCase with underscore
private List<ServerInfo> _servers;
// OR: Just camelCase (project style)
private List<ServerInfo> servers;

// Constants - UPPER_SNAKE_CASE or PascalCase
private const int MAX_PLAYERS = 100;
private const int SW_HIDE = 0;
```

### Formatting

```csharp
// Method formatting
private void MethodName()
{
    // Opening brace on same line
    if (condition)
    {
        // 4-space indentation
        DoSomething();
    }

    // Spacing around operators
    int result = a + b;
}

// Class formatting
public class MyClass
{
    private int _field;

    public string Property { get; set; }

    public void Method()
    {
        // Implementation
    }
}
```

### Comments

```csharp
// Use comments for complex logic only
// Avoid obvious comments

// Good: Explains why
// We retry on network timeout as Paper API can be temporarily unavailable
var result = RetryDownload(url);

// Bad: Restates code
// Increment counter
counter++;

// Method comments only for public APIs
/// <summary>
/// Start the selected server with configured RAM allocation.
/// </summary>
/// <exception cref="Exception">Thrown if Java not found</exception>
public void StartServer()
{
}
```

## Testing

### Manual Testing

#### Test New Server Creation

1. Delete `servers/` folder
2. Run application
3. Click "New Server"
4. Fill in wizard:
   - Name: "Test Server"
   - Version: Latest
   - RAM: 2048
   - Accept EULA
5. Click Finish
6. Verify:
   - Server appears in list
   - Folder created at `servers/Test Server/`
   - `config.json` exists and is valid

#### Test Server Lifecycle

1. Create test server (above)
2. Click "Start"
3. Wait 5 seconds
4. Verify:
   - Status shows "Running"
   - No console window appears
5. Click "Stop"
6. Verify:
   - Status shows "Stopped"
   - Process cleanly terminates

#### Test Server Deletion

1. Create test server
2. Don't start it
3. Click "Delete"
4. Confirm deletion
5. Verify:
   - Server removed from list
   - Folder deleted from disk

### Unit Testing (Future Enhancement)

The project doesn't currently have unit tests. Adding them is a good contribution:

```csharp
// Example: NewTestProject\ServerInfoTests.cs
[TestClass]
public class ServerInfoTests
{
    [TestMethod]
    public void ServerInfo_DefaultRamIs2048()
    {
        var server = new ServerInfo("Test", "127.0.0.1", 25565, "1.20.4");
        Assert.AreEqual(2048, server.RamMB);
    }
}
```

## Debugging

### Debug in Visual Studio

#### Start Debugging

```
Debug → Start Debugging (F5)
```

#### Breakpoints

```
1. Click left margin of line number
2. Red circle appears
3. Application stops at breakpoint
4. Use Debug windows to inspect state
```

#### Debug Windows

| Window | Access | Purpose |
|--------|--------|---------|
| **Locals** | Debug → Windows → Locals | View local variables |
| **Autos** | Debug → Windows → Autos | Auto-relevant variables |
| **Watch** | Debug → Windows → Watch | Monitor specific expressions |
| **Immediate** | Debug → Windows → Immediate | Execute code during debug |
| **Output** | Debug → Windows → Output | View debug messages |

#### Example Debugging

```csharp
private void DebugExample()
{
    var server = new ServerInfo("Test", "127.0.0.1", 25565, "1.20.4");
    // BREAKPOINT HERE: Inspect 'server' object
    int ram = server.RamMB;
    // BREAKPOINT HERE: Check 'ram' value
}
```

### Debug Console Output

```csharp
// Write to Output window
System.Diagnostics.Debug.WriteLine("Debug message: " + value);

// Write to error output
System.Diagnostics.Debug.WriteLineIf(condition, "Conditional message");
```

### Common Debug Scenarios

#### Server Won't Start

1. Set breakpoint in `StartServer()`
2. Step through code (F10 = step over, F11 = step into)
3. Check `ProcessStartInfo` values
4. Check `Process.Start()` return value
5. Look at `latest.log` for Java errors

#### UI Not Updating

1. Check if `PopulateServerList()` called
2. Verify `servers` collection has items
3. Check `listBoxServers.Items.Count`
4. Use Watch window to monitor collection

#### Configuration Not Loading

1. Verify file path with `File.Exists()` check
2. Validate JSON content
3. Step through `JsonSerializer.Deserialize()`
4. Check null handling

## Contributing

### Before Starting

1. **Check Issues** - Avoid duplicate work
2. **Discuss Major Changes** - Create issue first
3. **Follow Style** - Consistent with codebase

### Quality Standards

- **No Breaking Changes** - Maintain backward compatibility
- **Error Handling** - Handle edge cases gracefully
- **Documentation** - Update wiki if adding features
- **Testing** - Manual testing for UI changes

### Common Contributions

#### Documentation

- Update wiki pages
- Add code comments
- Improve error messages

**Contribute:**
```powershell
git checkout -b docs/improve-guide
# Edit wiki/ files
git commit -m "docs: improve getting started guide"
git push origin docs/improve-guide
```

#### Bug Fixes

- Fix reported issues
- Add defensive code
- Improve error messages

**Contribute:**
```powershell
git checkout -b fix/issue-description
# Fix the issue
git commit -m "fix: description of fix"
git push origin fix/issue-description
```

#### Features

- New server management capabilities
- UI improvements
- Performance enhancements

**Contribute:**
```powershell
git checkout -b feature/new-capability
# Add feature
git commit -m "feat: description of feature"
git push origin feature/new-capability
```

### Pull Request Checklist

- [ ] Code builds without errors
- [ ] No breaking changes
- [ ] Follows code style
- [ ] Manually tested
- [ ] Wiki updated if needed
- [ ] Commit messages clear and descriptive

## Resources

### Microsoft Documentation

- [WinForms Documentation](https://docs.microsoft.com/dotnet/desktop/winforms/)
- [System.Text.Json](https://docs.microsoft.com/dotnet/standard/serialization/system-text-json/)
- [Process Class](https://docs.microsoft.com/dotnet/api/system.diagnostics.process)
- [File I/O](https://docs.microsoft.com/dotnet/standard/io/)

### Related Tools

- [Visual Studio 2022](https://visualstudio.microsoft.com/)
- [.NET SDK](https://dotnet.microsoft.com/download/dotnet/)
- [Git](https://git-scm.com/)
- [GitHub Desktop](https://desktop.github.com/) (GUI for Git)

---

**Questions?**
- Check existing issues on GitHub
- Review closed issues for solutions
- Reference [Architecture](./Architecture.md) for design details
