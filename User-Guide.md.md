
# User Guide

Detailed guide for using MC Server Manager 3.

## Table of Contents

1. [Overview](#overview)
2. [Main Window](#main-window)
3. [Creating Servers](#creating-servers)
4. [Managing Servers](#managing-servers)
5. [Server Configuration](#server-configuration)
6. [Common Tasks](#common-tasks)
7. [Tips & Tricks](#tips--tricks)

## Overview

MC Server Manager 3 is a desktop application for Windows that simplifies Minecraft server management. It automates common tasks like JAR downloading, configuration, and server lifecycle management.

### Key Concepts

- **Server** - An independent Minecraft server instance with its own world and configuration
- **Server Folder** - Directory containing all server files (`servers/{ServerName}/`)
- **Config** - Settings stored in `config.json` and `server.properties`
- **Running State** - Whether the server process is currently active

## Main Window

### Layout

The main window consists of several sections:

```
![Screenshot](https://github.com/JaatrovyKnedlicek/MC-Server-Manager-Windows/raw/main/Sn%C3%ADmka%20obrazovky%202026-08-13%20025506.png?raw=true)
```

### Controls & Buttons

| Button | Action | Condition |
|--------|--------|-----------|
| **New Server** | Opens New Server Wizard | Always available |
| **Start** | Launches selected server | Server stopped |
| **Delete** | Removes selected server | Server stopped |
| **Edit Properties** | Opens editor for settings | Server selected |

### Status Indicators

- **Status Display**
  - "Running" - Server is active and accepting connections
  - "Stopped" - Server is not running


## Creating Servers

### Using the New Server Wizard

#### Launch the Wizard

Click the **"New Server"** button in the main window.

#### Step 1: Enter Server Details

```
Server Name: [_____________________]
```

- Enter a descriptive name for your server
- Examples: "Survival Realm", "Creative World", "Minigames"
- This name will appear in the server list

#### Step 2: Select Version & RAM

```
Version: [v 1.20.4         ]  (sorted newest first)
RAM: [2048 MB]    ⬅ ⬜ ➡  (adjust with sliders)
☐ I accept the Minecraft EULA
```

- **Version Dropdown**
  - Lists available Minecraft versions from Paper
  - Latest version appears first
  - Sorted by semantic versioning

- **RAM Slider**
  - Default: 2048 MB (2 GB)
  - Typical range: 1024 MB (1 GB) to 8192 MB (8 GB)
  - Adjust based on expected player count and mods
  - RAM Recommendations:
    - 1-5 players: 2-3 GB
    - 6-15 players: 3-4 GB
    - 16+ players: 4-8 GB

- **EULA Checkbox**
  - Required to proceed
  - Indicates acceptance of Minecraft EULA
  - Cannot continue without checking

#### Step 3: Download & Setup

```
Downloading Paper JAR...
[████████████] 50%

Creating server files...
✓ Downloaded: paper-1.20.4-318.jar
✓ Created: server.properties
✓ Created: config.json

[Previous] [Finish]
```

- The wizard automatically:
  1. Downloads the Paper server JAR
  2. Creates server folder structure
  3. Generates configuration files
  4. Prepares first-time setup

- Progress is displayed
- Click **"Finish"** to complete

### After Creation

The server appears in the main window list immediately and is ready to:
- Start with the **Start** button
- Configure via **Edit Properties**
- Delete if no longer needed

## Managing Servers

### Selecting a Server

Click on any server name in the left panel to select it. The selected server's details appear on the right.

### Starting a Server

1. Select the server from the list
2. Click the **"Start"** button
3. Server status changes to "Running"
4. Server is now accepting player connections

**Note:** There's a brief delay (1-2 seconds) while the Java process starts.

### Stopping a Server

WIP on stop button for now enter `stop` command into the console window.

**Warning:** Stopping doesn't save player progress - ensure players disconnect naturally or use server commands.

### Deleting a Server

1. Select the server (must be stopped)
2. Click the **"Delete"** button
3. Confirm deletion in the dialog
4. The entire server folder and all data are permanently removed

**Caution:** This action cannot be undone! Ensure you have backups if needed.

### Viewing Player List

When a server is running:
- Connected players appear in the "Players" section
- Player count updates in real-time
- List clears when server stops

## Server Configuration

### Accessing Configuration Files

#### Via the Application

1. Select the server
2. Click **"Edit Properties"** button
3. Default editor opens the file
4. Make changes and save
5. Server must be restarted for changes to take effect

#### Manually (File Explorer)

1. Open file explorer
2. Navigate to: `{Program Directory}/servers/{ServerName}/`
3. Edit files directly:
   - `server.properties` - Minecraft settings
   - `config.json` - Manager settings

### `server.properties`

Key Minecraft server settings:

```properties
# Port the server listens on
server-port=25565

# Difficulty (peaceful, easy, normal, hard)
difficulty=normal

# Max players
max-players=20

# Gamemode (survival, creative, adventure, spectator)
gamemode=survival

# Enable PvP
pvp=true

# World name
level-name=world

# Spawn protection radius
spawn-protection=16

# MOTD (Message of the Day)
motd=Welcome to my server!
```

**Common Adjustments:**

| Setting | Purpose | Example |
|---------|---------|---------|
| `server-port` | Connection port | 25565, 25566, etc. |
| `max-players` | Player limit | 10, 20, 50, etc. |
| `difficulty` | Game difficulty | hard, normal, easy |
| `gamemode` | Default game mode | survival, creative |
| `pvp` | Player combat enabled | true, false |
| `motd` | Server message | Any text message |

**For full options, see [Configuration](./Configuration.md)**

### `config.json`

Manager-specific settings:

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

- **Name** - Display name in manager
- **Version** - Minecraft version
- **Port** - Server port from properties
- **RamMB** - RAM allocated to server
- **EulaAccepted** - EULA acceptance status

## Common Tasks

### Create Multiple Servers

1. Click **"New Server"** multiple times
2. Each server gets unique name and configuration
3. All servers appear in the list simultaneously
4. Start/stop independently

### Run Multiple Servers Simultaneously

1. Create multiple servers on different ports
2. Start each server individually
3. Each runs in separate Java process
4. Manager maintains connections to all

**Note:** Requires sufficient RAM for all running servers.

### Change Server Port

1. Stop the server
2. Click **"Edit Properties"**
3. Change `server-port` value
4. Save the file
5. Start the server on new port

### Increase Server RAM

1. Stop the server
2. Click **"Edit Properties"**
3. Open `config.json`
4. Change `RamMB` value
5. Save and restart

### Backup Server Data

1. Navigate to `{Program Directory}/servers/{ServerName}/`
2. Copy the entire folder
3. Store copy in safe location
4. Restore by copying back if needed

### Migrate Server from Another Location

1. Copy server folder to `{Program Directory}/servers/`
2. Ensure folder contains `config.json`
3. Relaunch the manager
4. Server appears in the list automatically

## Tips & Tricks

### Optimal RAM Settings

- **Single Server** - 2-4 GB is usually sufficient
- **Multiple Servers** - Distribute total available RAM
- **Performance** - More RAM = fewer server pauses for garbage collection
- **Example** - With 16 GB total:
  - 4 servers × 3 GB each = good distribution
  - 2 servers × 6 GB each = good for large player bases

### Multiple Instances

You can run multiple managers against different `servers` folders:

1. Copy the entire MC Server Manager folder
2. Rename to distinguish (e.g., "MC Server Manager 3 - Creative")
3. Run the second instance
4. Each has its own `servers/` folder
5. Good for organizing networks

### Port Management

If running multiple servers:
- Server 1: Port 25565 (default)
- Server 2: Port 25566
- Server 3: Port 25567
- etc.

Ensure no port conflicts with other applications.

### Monitoring Server Performance

While servers run:
1. Open Windows Task Manager
2. Look for `java.exe` processes
3. Check CPU and Memory usage
4. Verify expected RAM allocation
5. Monitor for memory leaks over time

### Working with Existing Servers

If you have an existing server folder:

1. Copy it to `{Program Directory}/servers/`
2. Manager auto-detects on next launch
3. Creates `config.json` if missing
4. Attempts to detect settings from `server.properties`

### Server Logs

Server logs are stored in each server's `logs/` folder:

- Located at: `servers/{ServerName}/logs/`
- Latest log: `latest.log`
- Useful for debugging issues
- Rotated daily by Minecraft server

---

**Next Steps:**
- See [Troubleshooting](./Troubleshooting.md) for common issues
- Check [Configuration](./Configuration.md) for detailed settings
- Review [Features](./Features.md) for advanced capabilities
