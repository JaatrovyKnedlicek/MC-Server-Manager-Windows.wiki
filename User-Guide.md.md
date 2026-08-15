
# Features

Comprehensive overview of MC Server Manager 3 features.

## Core Features

### Multi-Server Management

- **Create Multiple Servers** - Manage as many Minecraft servers as your hardware allows
- **Independent Configuration** - Each server has isolated settings and world data
- **Quick Server Selection** - Easy server list with single-click selection
- **Server Status Display** - Real-time status indicator (Running/Stopped)

### Automated Server Deployment

- **New Server Wizard** - Step-by-step wizard for creating servers
- **Automatic JAR Downloads** - Paper server JARs downloaded automatically
- **Version Selection** - Choose from multiple Minecraft versions
- **Default Configuration** - Auto-generates `server.properties` and config files

### Server Lifecycle Management

- **Start Server** - Launch servers with configurable RAM allocation
- **Stop Server** - Graceful shutdown with proper cleanup
- **Status Monitoring** - Real-time server state tracking
- **Delete Server** - Remove servers and their data

### Memory & Performance

- **Configurable RAM** - Allocate specific amounts of RAM per server
- **Default: 2048 MB** - Pre-configured for typical servers
- **Custom Allocation** - Adjust per-server during setup or via properties

### Player Tracking

WIP

### Configuration Management

- **Properties Editor** - Modify `server.properties` settings
- **Config Persistence** - Settings saved in JSON format (`config.json`)
- **EULA Acceptance** - Accept Minecraft EULA during setup
- **Auto-Detection** - Port detection from existing server configurations

### Version Support

- **Paper Server** - Official Paper downloads via API
- **Multiple Versions** - Support for various Minecraft versions
- **Semantic Versioning** - Versions sorted newest-first
- **Latest Version Highlight** - Latest stable version prominently displayed

## UI Components

### Main Window

- **Server List Panel** (Left)
  WIP

- **Server Details Panel** (Right)
  - Server name and configuration
  - Status indicator
  - Action buttons

### New Server Wizard

- **Multi-step Dialog**
  - Step 1: Basic server details
  - Step 2: Version selection and RAM
  - Step 3: Download and confirmation

- **Validation**
  - Server name validation
  - EULA acceptance requirement
  - RAM range checking

### Property Editors

- **Server Properties Editor**
  - Edit `server.properties` in external editor
  - Quick access to configuration files

- **Config Editor**
  - Modify manager-specific settings
  - JSON-based configuration

## Data Storage

### Server Configuration (`config.json`)

Each server directory contains a `config.json` file:

```json
{
  "Name": "Survival Server",
  "Version": "1.20.4",
  "Port": 25565,
  "RamMB": 4096,
  "PropertiesFileName": "server.properties",
  "EulaAccepted": true
}
```

### Server Persistence

- **Automatic Saving** - Configuration changes saved immediately
- **Disk-Based Storage** - All data stored in `servers/` folder
- **JSON Format** - Human-readable configuration files
- **Version Recovery** - Load and migrate from older server configs

## Advanced Features



### Server Deployment

- **Detached Process** - Servers run independently from the manager
- **Process Tracking** - Manager tracks running server processes

### Error Handling

- **Configuration Recovery** - Handles missing/corrupted configs gracefully
- **Port Detection** - Auto-detect ports from existing configs
- **Folder Fallback** - Use folder name when config missing

## Limitations & Considerations

- **Windows Only** - Currently designed for Windows 10+
- **Detached Windows** - Servers run without visible console
- **Single Instance** - Manager runs as single instance application
- **Java Dependency** - Requires Java 17+ installed separately
- **No Remote Management** - Manages local servers only

## Planned Features

(These may be in consideration for future releases)

- Console output capture and display
- Web-based remote management
- Automated backups
- Plugin management
- Performance monitoring/statistics
- Scheduled server start/stop
- Discord notifications

---

For detailed usage instructions, see the [User Guide](./User-Guide.md).
