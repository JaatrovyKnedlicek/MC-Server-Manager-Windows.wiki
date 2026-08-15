
# Architecture

Technical architecture and design of MC Server Manager 3.

## Table of Contents

1. [Overview](#overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Component Design](#component-design)
5. [Data Flow](#data-flow)
6. [Storage Architecture](#storage-architecture)
7. [Process Management](#process-management)
8. [Key Design Decisions](#key-design-decisions)

## Overview

MC Server Manager 3 is a Windows Forms application built with .NET 9 that manages multiple Minecraft server instances. The architecture emphasizes simplicity, reliability, and user experience.

### Design Principles

- **Single Responsibility** - Each component has focused purpose
- **Separation of Concerns** - UI, business logic, and data storage separated
- **Resilience** - Graceful error handling and recovery
- **Simplicity** - Minimal dependencies, standard .NET libraries only

## Technology Stack

### Core Framework

| Component | Version | Purpose |
|-----------|---------|---------|
| **.NET** | 9.0 | Framework for compilation and runtime |
| **C#** | 13.0 | Programming language |
| **WinForms** | Net9.0-windows | UI framework |
| **System.Text.Json** | Net9.0 | JSON serialization |
| **System.Net.Http** | Net9.0 | HTTP client for downloads |

### Runtime Requirements

- Windows 10 or later (64-bit recommended)
- .NET 9 Runtime (included in installer)
- Java 17+ (external dependency)

### No External Dependencies

The application intentionally uses only .NET standard libraries:
- No third-party NuGet packages
- Simpler maintenance and deployment
- Reduced attack surface
- Easier to audit code

## Project Structure

```
MC Server Manager 3/
├── MC Server Manager 3.csproj      (Project file, .NET 9)
├── Program.cs                       (Application entry point)
├── Form1.cs                         (Main window logic)
├── Form1.Designer.cs                (Main window UI)
├── NewServerWizardForm.cs           (Wizard logic)
├── NewServerWizardForm.Designer.cs  (Wizard UI)
├── ProgressDialog.cs                (Progress indicator)
└── bin/
    └── Release/net9.0-windows/
        ├── MC Server Manager 3.exe
        ├── paper-versions.json      (Version manifest)
        └── ... (runtime files)
```

### File Responsibilities

| File | Responsibility |
|------|-----------------|
| **Program.cs** | Application bootstrap, entry point |
| **Form1.cs** | Main window logic, server management |
| **Form1.Designer.cs** | UI controls and layout (auto-generated) |
| **NewServerWizardForm.cs** | Server creation wizard flow |
| **NewServerWizardForm.Designer.cs** | Wizard UI (auto-generated) |
| **ProgressDialog.cs** | Download progress indication |

## Component Design

### Form1 (Main Window)

**Responsibilities:**
- Server list management and display
- Server lifecycle control (start, stop)
- UI state management
- Event handling and user interactions

**Key Members:**

```csharp
// Server collection
private List<ServerInfo> servers;

// Data models
private record ServerInfo { /* ... */ }
private class ServerConfig { /* ... */ }

// UI Methods
LoadServersFromDisk()
PopulateServerList()
UpdateServerStatus()
DeleteServer()
StartServer()
StopServer()
EditServerProperties()

// Event Handlers
btnStart_Click()
btnStop_Click()
btnDelete_Click()
listBoxServers_SelectedIndexChanged()
```

### ServerInfo Record

In-memory representation of a server:

```csharp
private record ServerInfo(string Name, string IP, int Port, string Version)
{
    public int RamMB { get; set; } = 2048;
    public string PropertiesPath { get; set; }
    public bool EulaAccepted { get; set; }
    public bool Running { get; set; }
    public List<string> Players { get; } = new();
    public string FolderPath { get; set; }
    public Process? ProcessInstance { get; set; }
}
```

**Usage:**
- Represents server state in memory
- Loaded from disk configs
- Updated when server runs/stops
- Serialized to JSON for persistence

### ServerConfig Class

Persistent configuration model:

```csharp
private class ServerConfig
{
    public string Name { get; set; }
    public string Version { get; set; }
    public int Port { get; set; }
    public int RamMB { get; set; }
    public string PropertiesFileName { get; set; }
    public bool EulaAccepted { get; set; }
}
```

**Purpose:**
- DTO (Data Transfer Object) for JSON serialization
- Maps to `config.json` file format
- Decouples storage format from in-memory representation

### NewServerWizardForm

**Responsibilities:**
- Multi-step server creation flow
- Paper JAR version management
- File download and extraction
- Configuration file generation

**Key Methods:**

```csharp
LoadPaperVersions()          // Fetch available versions
UpdateStep()                 // Navigate wizard steps
OnNext()                     // Move to next step
OnFinish()                   // Complete creation
DownloadPaperJar()           // Download and extract JAR
CreateServerFolder()         // Initialize server directory
GenerateConfigFiles()        // Create config.json, properties
```

## Data Flow

### Server Startup Sequence

```
User clicks "Start"
    ↓
Form1.StartServer() called
    ↓
Validate server exists and is stopped
    ↓
Prepare launch arguments
  - Java path
  - RAM allocation (from config)
  - Server JAR path
  - Working directory
    ↓
Create Process object
    ↓
Set StartInfo properties
  - FileName: java.exe
  - Arguments: -Xmx{ram}M -jar ...
  - WorkingDirectory: server folder
  - CreateNoWindow: true (detached)
    ↓
Process.Start()
    ↓
Track process via ProcessInstance
    ↓
Update UI status to "Running"
```

### New Server Creation Flow

```
User clicks "New Server"
    ↓
NewServerWizardForm appears
    ↓
Step 1: User enters name
    ↓
Step 2: User selects version, RAM, accepts EULA
    ↓
Create server folder structure
    ↓
Download Paper JAR from URL
    ↓
Extract JAR to server folder
    ↓
Generate config.json with settings
    ↓
Generate server.properties with defaults
    ↓
Update main window server list
```

### Server Loading from Disk

```
Application startup
    ↓
Form1 constructor called
    ↓
LoadServersFromDisk()
    ↓
Enumerate folders in servers/ directory
    ↓
For each folder:
  - Check for config.json
    ├─ If found:
    │   ├─ Deserialize JSON
    │   ├─ Create ServerInfo
    │   └─ Add to collection
    │
    └─ If not found (fallback):
        ├─ Infer name from folder
        ├─ Check server.properties for port
        └─ Create ServerInfo with defaults
    ↓
PopulateServerList()
    ↓
Display all servers in listbox
```

## Storage Architecture

### Folder Structure

```
C:\Program Files\MC Server Manager 3\
├── MC Server Manager 3.exe
├── paper-versions.json
├── servers/
│   ├── Survival Realm/
│   │   ├── config.json
│   │   ├── server.properties
│   │   ├── paper-1.20.4-318.jar
│   │   ├── world/
│   │   ├── world_nether/
│   │   ├── world_the_end/
│   │   ├── logs/
│   │   │   └── latest.log
│   │   └── ...
│   └── Creative World/
│       ├── config.json
│       ├── server.properties
│       └── ...
```

### JSON Serialization

**config.json Format:**

```json
{
  "Name": "Survival Realm",
  "Version": "1.20.4",
  "Port": 25565,
  "RamMB": 4096,
  "PropertiesFileName": "server.properties",
  "EulaAccepted": true
}
```

**Serialization Settings:**
- Uses `System.Text.Json`
- Case-insensitive property matching
- Null values allowed for optional fields
- Automatic conversion of types (int, bool, string)

**Loading Process:**

```csharp
var json = File.ReadAllText(configPath);
var config = JsonSerializer.Deserialize<ServerConfig>(json);
```

**Saving Process:**

```csharp
var json = JsonSerializer.Serialize(config, options);
File.WriteAllText(configPath, json);
```

### paper-versions.json

Version manifest file:

```json
{
  "latest": "1.20.4",
  "versions": {
    "1.20.4": "https://...",
    "1.20.3": "https://...",
    "1.20.2": "https://..."
  }
}
```

**Purpose:**
- Central source for available Minecraft versions
- Maps version strings to Paper download URLs
- Allows offline-first approach (fallback hardcoded)
- Loaded on application startup

## Process Management

### Detached Process Model

Servers run in detached processes to:
- Isolate server from manager crash
- Allow manager to close while servers run
- Provide independent resource management
- Enable graceful shutdown

**Launch Configuration:**

```csharp
var psi = new ProcessStartInfo
{
    FileName = "java.exe",
    Arguments = $"-Xmx{server.RamMB}M -jar \"{jarPath}\" nogui",
    WorkingDirectory = server.FolderPath,
    CreateNoWindow = true,           // No console window
    UseShellExecute = false,
    RedirectStandardOutput = false   // No output capture
};

var process = Process.Start(psi);
server.ProcessInstance = process;
```

### Graceful Shutdown

```csharp
if (server.ProcessInstance?.HasExited == false)
{
    // Close gracefully (allows save-all, etc.)
    process.Kill();  // Or: send stop command to console
}
```

### Player Tracking

Player detection mechanism:
- Periodically reads latest server log
- Parses join/leave messages
- Updates player list in UI
- Updates ServerInfo.Players collection

## Key Design Decisions

### 1. No Console Output Capture

**Decision:** Servers run in detached processes without console output redirection.

**Rationale:**
- Simplifies process management
- Allows independent server operation
- Reduces manager complexity
- Servers write to log files instead

**Alternative Considered:** Real-time console output in manager UI
- Would complicate threading and updates
- Large overhead for minimal benefit
- Players use external log viewers instead

### 2. JSON-Based Configuration

**Decision:** Use `config.json` for configuration storage instead of database or registry.

**Rationale:**
- Human-readable and editable
- No external dependencies
- Easy to backup and version control
- Portable across machines
- Simple to parse with System.Text.Json

### 3. Process-Per-Server Model

**Decision:** Each server runs in separate Java process managed independently.

**Rationale:**
- Matches Minecraft server architecture
- Better resource isolation
- Independent crash recovery
- Natural scalability

### 4. Windows Forms UI

**Decision:** Use WinForms instead of WPF or newer frameworks.

**Rationale:**
- Mature and stable framework
- Simpler for this use case
- Smaller memory footprint
- Faster development time

### 5. No External Dependencies

**Decision:** Use only .NET standard library, no NuGet packages.

**Rationale:**
- Reduces deployment complexity
- Simpler maintenance
- Smaller attack surface
- Easier to audit
- Fewer version conflicts

### 6. Fallback Server Detection

**Decision:** If `config.json` missing, infer settings from folder name and `server.properties`.

**Rationale:**
- Supports legacy server migration
- Backward compatible
- User-friendly recovery
- Non-destructive operation

---

**Related Documentation:**
- [API Reference](./API-Reference.md) - Code reference
- [Configuration](./Configuration.md) - Configuration details
- [Development](./Development.md) - Development setup
