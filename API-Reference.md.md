
# API Reference

Code reference for MC Server Manager 3.

## Table of Contents

1. [Form1 Class](#form1-class)
2. [ServerInfo Record](#serverinfo-record)
3. [ServerConfig Class](#serverconfig-class)
4. [NewServerWizardForm Class](#newserverwizardform-class)
5. [ProgressDialog Class](#progressdialog-class)
6. [Utilities](#utilities)

## Form1 Class

Main application window and core server manager logic.

**Namespace:** `MC_Server_Manager_3`  
**Base Class:** `Form`  
**File:** `Form1.cs`

### Properties

#### ServersRoot
```csharp
private string ServersRoot { get; }
```
- **Type:** `string`
- **Description:** Root directory path where all server folders are stored
- **Returns:** Path combining `AppContext.BaseDirectory` and "servers"
- **Example:** `C:\Program Files\MC Server Manager 3\servers`

#### SelectedIndex
```csharp
private int SelectedIndex { get; }
```
- **Type:** `int`
- **Description:** Index of currently selected server in list
- **Returns:** `listBoxServers.SelectedIndex`
- **Value:** -1 if no selection

### Methods

#### LoadServersFromDisk
```csharp
private void LoadServersFromDisk()
```
- **Description:** Load all server configurations from disk into memory
- **Behavior:**
  1. Creates ServersRoot if not exists
  2. Iterates each subfolder in ServersRoot
  3. Attempts to load `config.json`
  4. Falls back to inferring config from `server.properties`
  5. Populates `servers` collection
- **Exceptions:** Silently handles errors, logs missing configs
- **Called:** Constructor, after server creation/deletion

#### PopulateServerList
```csharp
private void PopulateServerList()
```
- **Description:** Refresh server list display in UI
- **Behavior:**
  1. Clears listBox
  2. Adds server names from `servers` collection
  3. Selects first server if available
- **UI Update:** Updates `listBoxServers`
- **Called:** After LoadServersFromDisk, after changes

#### StartServer
```csharp
private void StartServer()
```
- **Description:** Launch selected server process
- **Preconditions:** Server must be selected and not running
- **Behavior:**
  1. Validates server exists
  2. Prepares Java command line
  3. Creates Process with launch parameters
  4. Starts detached process
  5. Updates ServerInfo.ProcessInstance
  6. Updates UI status to "Running"
- **RAM:** Uses `server.RamMB` for `-Xmx` parameter
- **Working Directory:** Server's folder path
- **Returns:** void
- **Exceptions:** Handles missing Java, JAR not found

#### StopServer
```csharp
private void StopServer()
```
- **Description:** Gracefully shut down running server
- **Preconditions:** Server must be running
- **Behavior:**
  1. Validates server is running
  2. Calls Process.Kill() or sends stop command
  3. Waits for process termination
  4. Updates ServerInfo.ProcessInstance
  5. Updates UI status to "Stopped"
- **Returns:** void
- **Notes:** Allows server to perform save-all before shutdown

#### DeleteServer
```csharp
private void DeleteServer()
```
- **Description:** Permanently remove server and all data
- **Preconditions:** Server must be selected and stopped
- **Behavior:**
  1. Confirms deletion with user
  2. Deletes server folder from disk
  3. Removes from `servers` collection
  4. Updates UI
- **Warning:** Non-recoverable operation
- **Returns:** void

#### EditServerProperties
```csharp
private void EditServerProperties()
```
- **Description:** Open server properties file in default editor
- **Behavior:**
  1. Validates server selected
  2. Opens `server.properties` with default editor
  3. User edits file
  4. Changes take effect after server restart
- **Returns:** void

#### OnServerStatusChanged
```csharp
private void OnServerStatusChanged()
```
- **Description:** Handle server status update
- **Behavior:**
  1. Updates UI labels
  2. Updates player list
  3. Enables/disables buttons based on state
- **Called:** After server state change
- **Returns:** void

### Event Handlers

#### Form_Load
```csharp
private void Form1_Load(object sender, EventArgs e)
```
Initial form setup on application start.

#### btnStart_Click
```csharp
private void btnStart_Click(object sender, EventArgs e)
```
User clicked Start button - calls StartServer().

#### btnStop_Click
```csharp
private void btnStop_Click(object sender, EventArgs e)
```
User clicked Stop button - calls StopServer().

#### btnDelete_Click
```csharp
private void btnDelete_Click(object sender, EventArgs e)
```
User clicked Delete button - calls DeleteServer().

#### btnEditProperties_Click
```csharp
private void btnEditProperties_Click(object sender, EventArgs e)
```
User clicked Edit Properties button - calls EditServerProperties().

#### listBoxServers_SelectedIndexChanged
```csharp
private void listBoxServers_SelectedIndexChanged(object sender, EventArgs e)
```
Server selection changed - updates details panel.

## ServerInfo Record

In-memory representation of a server instance.

**Namespace:** `MC_Server_Manager_3.Form1`  
**Base:** Record type  
**File:** `Form1.cs`

### Constructor
```csharp
private record ServerInfo(string Name, string IP, int Port, string Version)
```

**Parameters:**
- `Name` - Display name of server
- `IP` - Server IP (typically "127.0.0.1")
- `Port` - Server port (typically 25565)
- `Version` - Minecraft version (e.g., "1.20.4")

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | (required) | Server display name |
| `IP` | `string` | (required) | Server IP address |
| `Port` | `int` | (required) | Server port number |
| `Version` | `string` | (required) | Minecraft version |
| `RamMB` | `int` | 2048 | RAM in megabytes |
| `PropertiesPath` | `string` | `""` | Path to server.properties |
| `EulaAccepted` | `bool` | false | EULA acceptance flag |
| `Running` | `bool` | false | Current running state |
| `Players` | `List<string>` | empty | Connected player names |
| `FolderPath` | `string` | `""` | Server directory path |
| `ProcessInstance` | `Process?` | null | Running process reference |

### Usage Example

```csharp
var server = new ServerInfo("Survival", "127.0.0.1", 25565, "1.20.4")
{
    RamMB = 4096,
    PropertiesPath = "/servers/Survival/server.properties",
    EulaAccepted = true,
    FolderPath = "/servers/Survival"
};

servers.Add(server);
```

## ServerConfig Class

Persistent configuration model for JSON serialization.

**Namespace:** `MC_Server_Manager_3.Form1`  
**File:** `Form1.cs`

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | `""` | Server name |
| `Version` | `string` | `""` | Minecraft version |
| `Port` | `int` | 0 | Server port |
| `RamMB` | `int` | 0 | RAM allocation |
| `PropertiesFileName` | `string` | `""` | Properties file name |
| `EulaAccepted` | `bool` | false | EULA flag |

### JSON Example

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

### Serialization

**Serialize to JSON:**
```csharp
var config = new ServerConfig 
{ 
    Name = "My Server",
    Version = "1.20.4",
    Port = 25565,
    RamMB = 2048,
    PropertiesFileName = "server.properties",
    EulaAccepted = true
};

var json = JsonSerializer.Serialize(config);
File.WriteAllText("config.json", json);
```

**Deserialize from JSON:**
```csharp
var json = File.ReadAllText("config.json");
var config = JsonSerializer.Deserialize<ServerConfig>(json);
```

## NewServerWizardForm Class

Multi-step dialog for creating new servers.

**Namespace:** `MC_Server_Manager_3`  
**Base Class:** `Form`  
**File:** `NewServerWizardForm.cs`

### Properties

#### ServerName
```csharp
public string ServerName { get; }
```
- **Returns:** Trimmed text from server name input
- **Read-Only:** Computed property

#### ServerVersion
```csharp
public string ServerVersion { get; }
```
- **Returns:** Selected version from dropdown
- **Read-Only:** Computed property
- **Returns Empty:** If no selection

#### ServerRamMB
```csharp
public int ServerRamMB { get; }
```
- **Returns:** RAM value from numeric control
- **Type:** Casted to int
- **Default:** 2048

#### EulaAccepted
```csharp
public bool EulaAccepted { get; }
```
- **Returns:** Checkbox state
- **Required:** Must be true to proceed

#### ServerFolderPath
```csharp
public string ServerFolderPath { get; private set; }
```
- **Type:** `string`
- **Set During:** Step 1→2 transition (folder creation)
- **Usage:** Path where server files created

#### DownloadedJarPath
```csharp
public string DownloadedJarPath { get; private set; }
```
- **Type:** `string`
- **Set During:** Step 2→3 transition (JAR download)
- **Usage:** Path to downloaded paper-*.jar

### Methods

#### LoadPaperVersions
```csharp
private void LoadPaperVersions()
```
- **Description:** Load available Minecraft versions from paper-versions.json
- **Behavior:**
  1. Searches multiple paths for JSON file
  2. Parses version manifest
  3. Populates `paperVersions` dictionary
  4. Sorts versions for dropdown display
  5. Falls back to hardcoded version if unavailable
- **Called:** Constructor
- **Returns:** void

#### UpdateStep
```csharp
private void UpdateStep()
```
- **Description:** Update wizard UI based on current step
- **Behavior:**
  1. Hides all step panels
  2. Shows current step panel
  3. Enables/disables navigation buttons
  4. Updates labels and instructions
- **Called:** After step change
- **Returns:** void

#### OnNext
```csharp
private void OnNext()
```
- **Description:** Advance to next wizard step
- **Behavior:**
  1. Validates current step
  2. Creates server folder (step 1)
  3. Downloads JAR (step 2)
  4. Generates configs (step 2)
  5. Increments stepIndex
  6. Calls UpdateStep()
- **Returns:** void

#### OnFinish
```csharp
private void OnFinish()
```
- **Description:** Complete wizard and close dialog
- **Behavior:**
  1. Validates final configuration
  2. Creates all necessary files
  3. Sets DialogResult.OK
  4. Closes form
- **Returns:** void

#### DownloadPaperJar
```csharp
private Task DownloadPaperJar(string url, string outputPath)
```
- **Description:** Download Paper JAR from URL
- **Parameters:**
  - `url` - Download URL from paperVersions dict
  - `outputPath` - Destination file path
- **Behavior:**
  1. Uses HttpClient for download
  2. Shows progress dialog
  3. Extracts ZIP if needed
  4. Saves JAR to outputPath
- **Returns:** `Task` (async operation)
- **Exceptions:** Throws on network error, invalid URL

#### CreateServerFolder
```csharp
private void CreateServerFolder()
```
- **Description:** Create server directory structure
- **Behavior:**
  1. Creates main server folder
  2. Creates subdirectories
  3. Sets ServerFolderPath
- **Returns:** void
- **Exceptions:** Throws if creation fails

#### GenerateConfigFiles
```csharp
private void GenerateConfigFiles()
```
- **Description:** Create configuration files
- **Behavior:**
  1. Generates config.json
  2. Generates server.properties with defaults
  3. Creates other necessary files
- **Returns:** void

## ProgressDialog Class

Progress indicator for long-running operations.

**Namespace:** `MC_Server_Manager_3`  
**Base Class:** `Form`  
**File:** `ProgressDialog.cs`

### Properties

#### Title
```csharp
public string Title { get; set; }
```
Dialog window title.

#### Message
```csharp
public string Message { get; set; }
```
Progress message displayed to user.

#### Progress
```csharp
public int Progress { get; set; }
```
Progress percentage (0-100).

### Methods

#### Show (Async)
```csharp
public async Task ShowAsync()
```
Display progress dialog asynchronously.

#### Close
```csharp
public new void Close()
```
Close progress dialog.

### Usage Example

```csharp
using (var progress = new ProgressDialog())
{
    progress.Title = "Creating Server";
    progress.Message = "Downloading Paper JAR...";
    progress.Show();

    await DownloadJar();

    progress.Progress = 50;
    progress.Message = "Extracting files...";

    await ExtractFiles();

    progress.Close();
}
```

## Utilities

### Global Constants

#### DLL Imports

**Windows API Interop:**
```csharp
[DllImport("kernel32.dll", SetLastError = true)]
private static extern bool AllocConsole();

[DllImport("kernel32.dll", SetLastError = true)]
private static extern bool FreeConsole();

[DllImport("kernel32.dll")]
private static extern IntPtr GetConsoleWindow();

[DllImport("user32.dll")]
private static extern bool ShowWindow(IntPtr hWnd, int nCmdShow);
```

**Purpose:** Legacy console management (deprecated in current version)

#### Window Display Constants

```csharp
private const int SW_HIDE = 0;   // Hide window
private const int SW_SHOW = 5;   // Show window
```

### JSON Utilities

**Serialization Options:**
```csharp
var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNameCaseInsensitive = true
};
```

**Common Usage:**
```csharp
// Serialize
var json = JsonSerializer.Serialize<T>(obj, options);

// Deserialize
var obj = JsonSerializer.Deserialize<T>(json);
```

### File Path Utilities

**Server Root Path:**
```csharp
string ServersRoot = Path.Combine(AppContext.BaseDirectory, "servers");
```

**Server Folder:**
```csharp
string serverFolder = Path.Combine(ServersRoot, serverName);
```

**Config Path:**
```csharp
string configPath = Path.Combine(serverFolder, "config.json");
```

### Process Utilities

**Launch Server:**
```csharp
var psi = new ProcessStartInfo
{
    FileName = "java.exe",
    Arguments = $"-Xmx{ramMB}M -jar \"{jarPath}\" nogui",
    WorkingDirectory = serverFolder,
    CreateNoWindow = true,
    UseShellExecute = false
};

var process = Process.Start(psi);
```

---

**Related Documentation:**
- [Architecture](./Architecture.md) - Design overview
- [Development](./Development.md) - Development guide
