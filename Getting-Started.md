
# Getting Started

Quick setup guide for MC Server Manager 3.

## Installation

### Prerequisites

Before running MC Server Manager 3, ensure you have:

- **Windows 10 or later** (64-bit recommended)
- **.NET 9 Runtime** - [Download here](https://dotnet.microsoft.com/download/dotnet/9.0)
- **Java 17 or later** - [Download here](https://www.oracle.com/java/technologies/downloads/)

### Steps

1. **Download** the latest release from the [GitHub Releases page](https://github.com/JaatrovyKnedlicek/MC-Server-Manager-Windows/releases)

2. **Extract** the ZIP file to your desired location (e.g., `C:\MC Server Manager 3\`)

3. **Run** `MC Server Manager 3.exe`

4. The application will automatically create a `servers` folder in the program directory

## First Launch

When you launch the application for the first time:

1. You'll see the main window with an empty server list
2. No console window will appear (this is normal)
3. The `servers` folder is created automatically at:
   ```
   {Program Directory}/servers/
   ```

## Creating Your First Server

### Using the New Server Wizard

1. Click the **"New Server"** button in the main window
2. The **New Server Wizard** dialog will open in a multi-step process:

   **Step 1: Server Details**
   - Enter a **Server Name** (e.g., "Survival Realm")
   - This name will appear in the server list

   **Step 2: Configuration**
   - Select a **Minecraft Version** from the dropdown (sorted newest first)
   - Adjust **RAM allocation** (default: 2048 MB / 2 GB)
   - **Accept EULA** checkbox (required to proceed)

   **Step 3: Download & Setup**
   - The wizard will automatically download the Paper server JAR
   - A server folder is created with:
     - `paper-{version}.jar` (the server executable)
     - `config.json` (your server configuration)
     - `server.properties` (Minecraft server settings)

3. Click **"Finish"** to complete setup

## Managing Servers

### Main Window Controls

After creating a server:

1. **Select a server** from the list on the left
2. The right panel will display:
   - Server status (Running/Stopped)
   - Connected players (if running)
   - Configuration options

3. **Available actions:**
   - **Start** - Launch the selected server
   - **Stop** - Shut down the selected server (graceful)
   - **Delete** - Remove the server (irreversible)
   - **Edit Properties** - Modify server configuration

### Starting a Server

1. Select a server from the list
2. Click **"Start"** button
3. The server will launch in a detached process
4. Status will update to "Running"

### Stopping a Server

1. Select a running server
2. Click **"Stop"** button
3. The server will attempt graceful shutdown
4. Status will update to "Stopped"

## Folder Structure

After creating servers, your folder structure looks like:

```
MC Server Manager 3/
├── MC Server Manager 3.exe
├── paper-versions.json          (Version list)
├── servers/
│   ├── Survival Realm/
│   │   ├── config.json          (Manager config)
│   │   ├── server.properties    (Minecraft settings)
│   │   ├── paper-1.20.4-###.jar (Server executable)
│   │   ├── world/               (Game world)
│   │   ├── logs/                (Server logs)
│   │   └── ...                  (Other server files)
│   └── Creative World/
│       ├── config.json
│       ├── server.properties
│       └── ...
```

## Important Notes

- **To stop the server:** Enter `stop` command to the server console. (WIP on stop button)
- **Persistent Data:** All server settings are saved in JSON format
- **Port Configuration:** Default port is 25565; change in `server.properties` for each server

## Next Steps

- Read the [User Guide](./User-Guide.md) for detailed feature explanations
- Check [Configuration](./Configuration.md) to customize `server.properties`
- See [Troubleshooting](./Troubleshooting.md) if you encounter issues

---

**Need Help?** See [Troubleshooting](./Troubleshooting.md) or check the [FAQ](./Troubleshooting.md#frequently-asked-questions)
