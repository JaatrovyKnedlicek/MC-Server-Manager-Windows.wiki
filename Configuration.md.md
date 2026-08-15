
# Configuration

Detailed configuration guide for MC Server Manager 3.

## Table of Contents

1. [Configuration Files](#configuration-files)
2. [server.properties](#serverproperties)
3. [config.json](#configjson)
4. [paper-versions.json](#paper-versionsjson)
5. [Common Settings](#common-settings)
6. [Performance Tuning](#performance-tuning)
7. [Troubleshooting Config Issues](#troubleshooting-config-issues)

## Configuration Files

Each server has multiple configuration files:

### File Locations

```
servers/
└── MyServer/
    ├── config.json              (Manager config - JSON)
    ├── server.properties        (Minecraft config - text)
    ├── paper-1.20.4-318.jar     (Server JAR)
    ├── world/                   (World data)
    ├── logs/
    │   └── latest.log           (Server log)
    └── ...
```

### File Purposes

| File | Format | Purpose | Editable |
|------|--------|---------|----------|
| `config.json` | JSON | Manager settings | Yes (via GUI) |
| `server.properties` | Text | Minecraft settings | Yes |
| `paper-*.jar` | Binary | Server executable | No |
| `latest.log` | Text | Server output log | No (generated) |

## server.properties

Minecraft server configuration file. Controls core server behavior.

### Access & Editing

**Via GUI:**
1. Select server in manager
2. Click "Edit Properties" button
3. File opens in default text editor
4. Make changes and save
5. Restart server for changes to take effect

**Via File Explorer:**
1. Navigate to: `servers/{ServerName}/server.properties`
2. Right-click → "Open with..." → Select editor
3. Make changes and save

### Common Properties

#### Connection Settings

**server-port**
```properties
server-port=25565
```
- **Default:** 25565
- **Range:** 1-65535
- **Description:** Port server listens on
- **Example:** 25566 for second server
- **Note:** No two servers on same port

**server-ip**
```properties
server-ip=
```
- **Default:** (blank - all interfaces)
- **Description:** Specific IP to bind to
- **Note:** Usually leave blank for local servers

**query.port**
```properties
query.port=25565
```
- **Default:** Same as server-port
- **Description:** Port for server query protocol

#### Gameplay Settings

**gamemode**
```properties
gamemode=survival
```
- **Options:** `survival`, `creative`, `adventure`, `spectator`
- **Default:** survival
- **Description:** Default game mode for new players

**difficulty**
```properties
difficulty=hard
```
- **Options:** `peaceful` (0), `easy` (1), `normal` (2), `hard` (3)
- **Default:** hard
- **Description:** Game difficulty level

**pvp**
```properties
pvp=true
```
- **Options:** `true`, `false`
- **Default:** true
- **Description:** Enable player vs. player combat

**hardcore**
```properties
hardcore=false
```
- **Options:** `true`, `false`
- **Default:** false
- **Description:** Enable hardcore mode (permanent death)

#### World Settings

**level-name**
```properties
level-name=world
```
- **Default:** world
- **Description:** World folder name
- **Note:** Creates/loads folder with this name

**level-seed**
```properties
level-seed=
```
- **Default:** (blank - random)
- **Description:** World seed for generation
- **Example:** `12345` for reproducible worlds

**level-type**
```properties
level-type=minecraft:normal
```
- **Default:** minecraft:normal
- **Options:** `minecraft:normal`, `minecraft:flat`, `minecraft:amplified`, `minecraft:large_biomes`
- **Description:** World type/generation

**generate-structures**
```properties
generate-structures=true
```
- **Options:** `true`, `false`
- **Default:** true
- **Description:** Generate temples, villages, etc.

**spawn-protection**
```properties
spawn-protection=16
```
- **Default:** 16
- **Range:** 0-59
- **Description:** Spawn area protection radius
- **Note:** 0 = no protection

#### Performance Settings

**max-players**
```properties
max-players=20
```
- **Default:** 20
- **Range:** 1-1000+
- **Description:** Maximum concurrent players
- **Note:** Doesn't affect server load much

**view-distance**
```properties
view-distance=10
```
- **Default:** 10
- **Range:** 3-32
- **Description:** Chunk render distance
- **Impact:** Higher = more server load
- **Recommendation:**
  - Busy servers: 8-10
  - Small servers: 10-12
  - High-end: up to 32

**simulation-distance**
```properties
simulation-distance=10
```
- **Default:** 10
- **Range:** 3-32
- **Description:** Chunks where entities update
- **Impact:** Higher = more server load
- **Recommendation:** Same as or less than view-distance

**enable-query**
```properties
enable-query=false
```
- **Default:** false
- **Description:** Enable server query protocol
- **Use:** Server status tools, monitoring

**online-mode**
```properties
online-mode=true
```
- **Default:** true
- **Description:** Authenticate players with Mojang
- **Security:** Keep true for public servers
- **LAN:** Can set false for LAN only

#### Memory Settings

**Note:** Server RAM is NOT configured here. Use manager GUI to set `-Xmx` JVM parameter.

### Advanced Properties

**allow-nether**
```properties
allow-nether=true
```
- Enable/disable Nether dimension

**allow-end**
```properties
allow-end=true
```
- Enable/disable End dimension

**announce-player-achievements**
```properties
announce-player-achievements=true
```
- Broadcast achievements to chat

**enable-rcon**
```properties
enable-rcon=false
```
- Enable remote console (dangerous!)

**rcon.password**
```properties
rcon.password=
```
- RCON password (if enabled)

**motd**
```properties
motd=A Minecraft Server
```
- Message of the Day
- Shown in server browser
- Supports color codes

#### Network Settings

**network-compression-threshold**
```properties
network-compression-threshold=256
```
- Compress packets above this size
- Lower = less bandwidth, more CPU
- Default usually optimal

**use-native-transport**
```properties
use-native-transport=true
```
- Use OS network optimizations
- Improves performance

## config.json

Manager-specific configuration. Stored in JSON format.

### File Location

```
servers/{ServerName}/config.json
```

### Schema

```json
{
  "Name": "string",
  "Version": "string",
  "Port": integer,
  "RamMB": integer,
  "PropertiesFileName": "string",
  "EulaAccepted": boolean
}
```

### Properties

#### Name
- **Type:** String
- **Description:** Display name in server list
- **Example:** "Survival Realm"
- **Editable:** Via manager GUI

#### Version
- **Type:** String
- **Description:** Minecraft version this server runs
- **Example:** "1.20.4"
- **Editable:** No (set during creation)
- **Note:** For reference only; doesn't change JAR

#### Port
- **Type:** Integer
- **Description:** Server port number
- **Example:** 25565
- **Editable:** Manually (edit config.json)
- **Note:** Should match `server.properties` server-port

#### RamMB
- **Type:** Integer
- **Range:** 512-32768 (practical)
- **Default:** 2048
- **Description:** RAM allocated to server in MB
- **Unit:** Megabytes
- **Editable:** Via manager GUI (future enhancement)
- **Used For:** JVM `-Xmx{RamMB}M` parameter

#### PropertiesFileName
- **Type:** String
- **Default:** "server.properties"
- **Description:** Name of Minecraft properties file
- **Example:** "server.properties"
- **Note:** Usually shouldn't change

#### EulaAccepted
- **Type:** Boolean
- **Default:** false
- **Description:** EULA acceptance flag
- **Required:** Must be true to run server
- **Set During:** New server wizard

### Example Configuration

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

### Editing Manually

If manual edit needed:

1. **Stop the server** first
2. Open `config.json` in text editor
3. Make changes
4. Save file (ensure valid JSON)
5. Restart manager
6. Restart server

**Validation:** Ensure JSON is valid:
- All strings quoted with `""`
- Numbers without quotes
- No trailing commas
- Proper braces `{}`

## paper-versions.json

Version manifest for available Minecraft versions.

### File Location

```
{Program Directory}/paper-versions.json
```

### Schema

```json
{
  "latest": "string",
  "versions": {
    "version_string": "download_url",
    ...
  }
}
```

### Properties

#### latest
- **Type:** String
- **Description:** Latest stable version
- **Used By:** Wizard to highlight latest option
- **Example:** "1.20.4"

#### versions
- **Type:** Object
- **Keys:** Version strings (e.g., "1.20.4")
- **Values:** Paper download URLs
- **Used By:** Wizard to populate version dropdown

### Example Configuration

```json
{
  "latest": "1.20.4",
  "versions": {
    "1.20.4": "https://api.papermc.io/v2/projects/paper/versions/1.20.4/builds/318/downloads/paper-1.20.4-318.jar",
    "1.20.3": "https://api.papermc.io/v2/projects/paper/versions/1.20.3/builds/307/downloads/paper-1.20.3-307.jar",
    "1.20.2": "https://api.papermc.io/v2/projects/paper/versions/1.20.2/builds/301/downloads/paper-1.20.2-301.jar",
    "1.20.1": "https://api.papermc.io/v2/projects/paper/versions/1.20.1/builds/287/downloads/paper-1.20.1-287.jar"
  }
}
```

### Updating Versions

To add new versions:

1. **Locate the file:** Program directory
2. **Open in editor:** Text editor (JSON format)
3. **Add entry:**
   ```json
   "1.21.0": "https://api.papermc.io/v2/projects/paper/versions/1.21.0/builds/XXX/downloads/paper-1.21.0-XXX.jar"
   ```
4. **Save file**
5. **Restart manager**
6. **New version appears** in wizard

### Version URL Format

Paper download URL format:
```
https://api.papermc.io/v2/projects/paper/versions/{version}/builds/{build}/downloads/paper-{version}-{build}.jar
```

**Components:**
- `{version}` - Minecraft version (e.g., "1.20.4")
- `{build}` - Paper build number

**Finding URLs:**
1. Visit [Paper API Docs](https://papermc.io)
2. Look up version's latest build
3. Construct download URL

## Common Settings

### For Small Servers (1-5 players)

```properties
# server.properties
max-players=10
view-distance=10
simulation-distance=8
difficulty=normal
pvp=true
```

```json
# config.json
"RamMB": 2048
```

### For Medium Servers (6-20 players)

```properties
# server.properties
max-players=30
view-distance=10
simulation-distance=10
difficulty=normal
pvp=true
enable-query=true
```

```json
# config.json
"RamMB": 4096
```

### For Large Servers (20+ players)

```properties
# server.properties
max-players=60
view-distance=8
simulation-distance=8
difficulty=normal
pvp=true
network-compression-threshold=256
use-native-transport=true
```

```json
# config.json
"RamMB": 6144-8192
```

### For Creative Mode

```properties
gamemode=creative
difficulty=peaceful
pvp=false
generate-structures=true
allow-nether=false
allow-end=false
```

### For Survival with PvP Disabled

```properties
gamemode=survival
difficulty=normal
pvp=false
hardcore=false
allow-nether=true
allow-end=true
```

## Performance Tuning

### RAM Allocation

**Too Little RAM:**
- Frequent garbage collection pauses
- Server lag spikes
- Player complaints

**Too Much RAM:**
- Wasted system resources
- Longer garbage collection times
- Risk of system instability

**Optimal RAM Formula:**
```
RAM (MB) = 1024 + (Players × 256) + (View-Distance × 50)
```

**Examples:**
- 5 players, view-distance 10: 1024 + (5 × 256) + (10 × 50) = 2,274 MB → Use 2,560 MB (2.5 GB)
- 20 players, view-distance 8: 1024 + (20 × 256) + (8 × 50) = 6,224 MB → Use 6,144 MB (6 GB)

### CPU Optimization

**view-distance:** Primary CPU driver
- Decrease for CPU relief
- Increases at expense of player experience
- Typical: 8-12

**simulation-distance:** Chunk update frequency
- Keep <= view-distance
- Lower = fewer entity updates

**tick-rate:** Server tick speed
- Default: 20 ticks/second
- Can reduce in bukkit.yml if using Paper plugins
- Trade-off: responsiveness vs. CPU

### Network Optimization

**network-compression-threshold**
- Default: 256 bytes
- Lower: Smaller packets, higher CPU
- Higher: Larger packets, less compression

**use-native-transport**
- Enable for better OS integration
- Default: true (recommended)

## Troubleshooting Config Issues

### Server Won't Start

**Check:**
1. `config.json` is valid JSON
2. `EulaAccepted: true` in config.json
3. Java 17+ installed and in PATH
4. Port not in use by another application
5. `server.properties` has no syntax errors

**Solution:**
```bash
# Check Java
java -version

# Check port (Windows)
netstat -ano | findstr :25565

# Validate JSON
# Use online JSON validator
```

### Port Already in Use

**Error Message:** "Address already in use"

**Solution:**
1. Change `server-port` in `server.properties`
2. Ensure port number is unique for each server
3. Check nothing else uses the port:
   ```powershell
   netstat -ano | findstr :25565
   ```

### Server Crashes on Start

**Check logs:**
1. Open `servers/{ServerName}/logs/latest.log`
2. Look for error messages
3. Common causes:
   - Corrupted world data
   - Plugin conflicts
   - Insufficient RAM

**Solutions:**
- Increase RAM allocation
- Delete corrupted world folder
- Check JAR integrity

### Players Can't Connect

**Check:**
1. Server showing as "Running" in manager
2. Firewall allows port (Windows Defender)
3. Players using correct IP and port
4. `online-mode=true` and launcher is legitimate

**Windows Firewall:**
```powershell
# Allow port through firewall
netsh advfirewall firewall add rule name="Minecraft Server 25565" `
  dir=in action=allow protocol=tcp localport=25565
```

### Configuration Won't Save

**Issue:** Changes made but not persisting

**Check:**
1. File has write permissions
2. File isn't open in another program
3. Manager has restarted
4. JSON is valid syntax

**Solution:**
1. Stop the server
2. Exit manager completely
3. Edit config file manually
4. Restart manager

---

**Related Documentation:**
- [User Guide](./User-Guide.md#server-configuration) - Configuration walkthrough
- [Troubleshooting](./Troubleshooting.md) - Common problems
- [Features](./Features.md) - Configuration capabilities
