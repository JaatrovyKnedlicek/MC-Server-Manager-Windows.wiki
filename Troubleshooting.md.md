
# Troubleshooting

Common issues and solutions for MC Server Manager 3.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Server Creation Issues](#server-creation-issues)
3. [Server Startup Issues](#server-startup-issues)
4. [Server Runtime Issues](#server-runtime-issues)
5. [Connection Issues](#connection-issues)
6. [Performance Issues](#performance-issues)
7. [Data & Configuration Issues](#data--configuration-issues)
8. [Frequently Asked Questions](#frequently-asked-questions)

## Installation Issues

### .NET 9 Runtime Not Found

**Error:** "This app requires .NET 9 Runtime to run"

**Solution:**
1. Download [.NET 9 Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)
2. Run installer
3. Restart your computer
4. Launch MC Server Manager 3

**Verify Installation:**
```powershell
dotnet --version
```
Should show "9.0.x" or higher.

### Java Not Found

**Error:** "java is not recognized as an internal or external command"

**Solution:**
1. Download [Java 17 LTS](https://www.oracle.com/java/technologies/downloads/)
2. Run installer
3. Restart your computer
4. Verify installation:
   ```powershell
   java -version
   ```

### Application Won't Launch

**Check Prerequisites:**
- Windows 10 or later
- .NET 9 Runtime installed
- Sufficient disk space (2 GB minimum)
- Not running in read-only location

**Solution:**
1. Run as Administrator
2. Check antivirus isn't blocking execution
3. Clear temp folder:
   ```powershell
   Remove-Item $env:TEMP\* -Recurse -Force -ErrorAction SilentlyContinue
   ```

## Server Creation Issues

### New Server Wizard Won't Open

**Check:**
1. Close and reopen application
2. Ensure application not frozen (Ctrl+Alt+Delete, check Task Manager)
3. Check disk space available

**Solution:**
- Restart application
- Run as Administrator

### Download Fails

**Error:** "Failed to download Paper JAR"

**Causes:**
- No internet connection
- Paper server down or unreachable
- Firewall blocking downloads
- Proxy issues

**Solution:**
1. Check internet connection:
   ```powershell
   ping google.com
   ```
2. Check firewall settings
3. Try different Minecraft version
4. Check [Paper Status](https://papermc.io)

### Invalid Version Selection

**Error:** "Selected version is invalid"

**Solution:**
1. Ensure `paper-versions.json` exists in program directory
2. Delete and recreate `paper-versions.json` with valid content
3. See [Configuration](./Configuration.md#paper-versionsjson) for format
4. Restart application

### EULA Acceptance Required

**Error:** "Cannot proceed without accepting EULA"

**Solution:**
1. Check the "I accept the Minecraft EULA" checkbox
2. Click Next to proceed
3. Accept is required by Minecraft

**EULA Text:** You confirm you've read and agreed to Minecraft EULA at https://www.minecraft.net/eula

### Server Folder Already Exists

**Error:** "Server folder already exists"

**Solution:**
1. Use different server name
2. Or delete existing folder:
   - Navigate to: `servers/{ServerName}/`
   - Delete entire folder
   - Try creation again

## Server Startup Issues

### Server Won't Start

**Check Manager Logs:**
1. Open `latest.log` in server folder
2. Look for Java errors

**Common Causes:**

#### Java Not Found
```
Error: could not find java.exe
```
**Solution:** Install Java 17+, ensure in PATH

#### Port Already in Use
```
Address already in use
```
**Solution:**
- Change port in `server.properties`
- Kill process using port:
  ```powershell
  # Find process on port 25565
  Get-NetTCPConnection -LocalPort 25565 | Select-Object OwningProcess

  # Kill process (replace PID)
  Stop-Process -Id <PID> -Force
  ```

#### EULA Not Accepted
```
You need to accept the EULA
```
**Solution:** Set `EulaAccepted: true` in `config.json`

#### Corrupted World
```
Unable to load world
```
**Solution:**
1. Rename `world` folder to `world.backup`
2. Server creates new world on start
3. Check logs for specific issue

#### Insufficient Memory
```
OutOfMemoryError
```
**Solution:**
1. Stop server
2. Increase RAM allocation in `config.json`
3. Restart server

### Server Starts But Stops Immediately

**Causes:**
- Invalid `server.properties`
- Corrupted JAR file
- Java memory issue

**Debug Steps:**
1. Check `latest.log` for errors
2. Verify `server.properties` syntax
3. Delete and recreate server
4. Check system RAM available:
   ```powershell
   Get-ComputerInfo | Select-Object CsPhyicallyInstalledSystemMemory
   ```

## Server Runtime Issues

### Server Shows Running But No Response

**Check:**
1. Is server actually running:
   ```powershell
   tasklist | findstr java
   ```
2. Check `latest.log` for errors
3. Verify port is listening:
   ```powershell
   netstat -ano | findstr 25565
   ```

**Solution:**
1. Click "Stop" button (may need to force)
2. Wait 10 seconds
3. Click "Start" again
4. Check logs

### Server Freezes or Lags

**Causes:**
- Insufficient RAM
- Too many players
- Large world data
- CPU bottleneck

**Solutions:**

**Increase RAM:**
1. Stop server
2. Edit `config.json`
3. Increase `RamMB`
4. Restart server

**Reduce Load:**
1. Decrease `view-distance` in `server.properties` (10→8)
2. Decrease `simulation-distance` (10→8)
3. Reduce `max-players`

**Monitor Performance:**
```powershell
# Open Task Manager
taskmgr
# Look for java.exe process
# Check CPU and Memory usage
```

### Server Crashes

**Steps to Diagnose:**
1. Open `latest.log`
2. Look for error lines (usually at end)
3. Check for common issues:
   - OutOfMemoryError → increase RAM
   - NullPointerException → plugin conflict
   - World corruption → restore backup

**Common Errors:**

| Error | Cause | Solution |
|-------|-------|----------|
| `OutOfMemoryError` | Insufficient RAM | Increase RamMB |
| `SocketException` | Port conflict | Change server-port |
| `FileNotFoundException` | Missing files | Recreate server |
| `ClassNotFoundException` | Plugin issue | Remove problematic plugin |

## Connection Issues

### Can't Connect to Server

**Diagnose:**

1. Check server is running:
   ```
   Server status shows "Running"
   ```

2. Can reach server from local machine:
   ```powershell
   Test-NetConnection -ComputerName 127.0.0.1 -Port 25565
   # Should show "TcpTestSucceeded: True"
   ```

3. Firewall allows connections:
   - Windows Defender → Firewall & Security
   - Check Java has inbound access allowed

### Localhost vs Network Connection

**Local Player (Same Computer):**
- Connect to: `127.0.0.1:25565` or `localhost:25565`
- No firewall issues usually

**Local Network Player (Different Computer):**
- Connect to: `{Your-IP}:25565`
- Find your IP:
  ```powershell
  ipconfig
  # Look for IPv4 Address (e.g., 192.168.1.100)
  ```
- Firewall must allow port

**Enable Firewall Port:**
```powershell
# Run as Administrator
netsh advfirewall firewall add rule name="Minecraft 25565" `
  dir=in action=allow protocol=tcp localport=25565
```

### Connection Refused

**Error:** "Connection refused" or "No route to host"

**Check:**
1. Server running:
   ```
   Status shows "Running"
   ```
2. Port is open:
   ```powershell
   netstat -ano | findstr 25565
   ```
3. Correct IP and port used
4. Firewall not blocking

**Solution:**
1. Verify port in `server.properties`: `server-port=25565`
2. Restart server
3. Add firewall exception
4. Try `127.0.0.1` first

### Player List Shows Empty

**Issue:** Server running but no players listed

**Causes:**
- No one connected yet
- Player detection not working
- Players waiting in login queue

**Solution:**
- Connect and player should appear
- Check `latest.log` for player join events
- Verify `online-mode=true` in `server.properties`

## Performance Issues

### High CPU Usage

**Symptoms:**
- Server running, other programs slow
- Task Manager shows java.exe at 90%+ CPU

**Solutions:**

**Reduce Load:**
```properties
# server.properties
view-distance=6        # Lower from 10
simulation-distance=6   # Lower from 10
```

**Check for Issues:**
1. Is world very large?
2. Too many entities?
3. Plugin performance issues?

**Monitor:**
```powershell
# Check processor usage per process
Get-Process | Where-Object {$_.ProcessName -eq 'java'} | Select-Object Name, CPU, Memory
```

### High Memory Usage

**Symptoms:**
- Server gradually uses more memory
- System becomes very slow
- Server crashes after hours of running

**Causes:**
- Memory leak in server/plugins
- World too large
- Too many players

**Solutions:**

**Restart Regularly:**
- Restart server daily to clear memory
- Setup scheduled restart in `server.properties` using plugins

**Increase RAM Cautiously:**
```json
"RamMB": 6144
```
- Check available system memory first
- Monitor usage over time

**Monitor:**
```powershell
# Real-time monitoring
while($true) {
  Get-Process -Name java | Select-Object Name, @{n='MemMB'; e={[int]($_.WS/1MB)}}
  Start-Sleep -Seconds 5
}
```

### Low Disk Space

**Error:** "Not enough space" or server stops writing

**Solution:**
1. Check available space:
   ```powershell
   Get-Volume
   ```
2. Free up space:
   - Delete old world backups
   - Clear system temp folder
   - Uninstall unused programs

3. Monitor regularly:
   ```powershell
   Get-ChildItem servers | Measure-Object -Sum -Property Length
   ```

## Data & Configuration Issues

### Can't Edit Server Properties

**Error:** "File is locked" or "Access denied"

**Solution:**
1. Stop server first
2. Close all editors with file open
3. Exit manager completely
4. Try editing again
5. Restart manager

### World Corrupted

**Error:** "Unable to load chunk" or server crashes with world errors

**Solutions:**

**Option 1: Restore Backup**
```powershell
# If backup exists
Copy-Item world.backup world -Recurse -Force
```

**Option 2: Delete World**
1. Stop server
2. Rename or delete `world` folder
3. Server creates new world next start
4. All progress lost

### Lost Server Configuration

**Issue:** Server folder deleted or config.json missing

**Recovery:**

**Option 1: Server Folder Exists**
1. Manager auto-detects on startup
2. Generates `config.json` from `server.properties`
3. Server appears in list

**Option 2: Complete Loss**
- Must recreate server with New Server Wizard
- World data can be restored if backup exists

### Duplicate Servers in List

**Cause:** Corrupted config or manual folder copying

**Solution:**
1. Stop all running servers
2. Exit manager
3. Manually check `servers/` folder
4. Delete duplicate folders
5. Restart manager

### Manager Won't Load Server List

**Error:** Application opens but server list blank

**Solutions:**
1. Check `servers/` folder exists:
   ```powershell
   Test-Path "servers"
   ```
2. Check folder permissions
3. Check disk space available
4. Check `config.json` files are valid JSON

**Debug:**
1. Delete `config.json` files in server folders
2. Restart manager
3. Manager recreates configs from `server.properties`

## Frequently Asked Questions

### Q: Can I run multiple servers simultaneously?

**A:** Yes! Each server runs in separate Java process. Requirements:
- Sufficient RAM for all servers
- Different port for each server
- Disk space for world data

**Example:** 3 servers × 2GB each = 6GB total RAM needed

### Q: How do I move a server to another computer?

**A:** Copy entire server folder:
1. On source: `servers/{ServerName}/`
2. Copy entire folder to destination
3. Paste into destination's `servers/` folder
4. Restart manager on destination
5. Server appears in list

**Note:** Ensure Java and .NET 9 installed on destination

### Q: Can I play single-player while server runs?

**A:** Yes, manager is Windows Forms application, doesn't prevent launcher/client usage.

**Performance:** 
- May experience lag if both use significant resources
- Recommend 8+ GB RAM for comfortable experience

### Q: How do I backup my server?

**A:**
```powershell
# Copy entire server folder
Copy-Item "servers/MyServer" "servers/MyServer.backup" -Recurse

# Or use 7-Zip/WinRAR
# Right-click servers/MyServer → Compress
```

**Regular Backups:**
- Backup weekly
- Keep multiple backups (weekly for 4 weeks)
- Store off-site for critical servers

### Q: What if port 25565 is already in use?

**A:** 
1. Use different port for second server
2. Edit `server.properties`: `server-port=25566`
3. Players connect: `127.0.0.1:25566`

### Q: Can I use plugins or mods?

**A:** 
- **Plugins:** Yes (Paper supports Bukkit/Spigot plugins)
- **Mods:** No (Java server doesn't support client mods)

### Q: Where are server logs?

**A:** `servers/{ServerName}/logs/latest.log`
- Helpful for debugging issues
- Auto-rotated daily by server
- Check last 50 lines for recent errors

### Q: How much RAM does each server need?

**A:** Depends on players and world size:

| Players | RAM | Notes |
|---------|-----|-------|
| 1-5 | 1-2 GB | Casual play |
| 5-10 | 2-3 GB | Small community |
| 10-20 | 3-4 GB | Medium server |
| 20-50 | 4-6 GB | Popular server |
| 50+ | 6-8+ GB | Large server |

### Q: Can I run server 24/7?

**A:** Yes, but:
- Ensure adequate cooling
- Monitor disk space (world grows)
- Restart weekly to clear memory
- Have regular backups

**Power Management:**
- Set computer to not sleep
- Disable automatic updates during playtime
- Use UPS for power reliability

### Q: Server crashes after X hours

**Cause:** Likely memory leak

**Solution:**
1. Scheduled restart (use third-party plugin)
2. Increase allocated RAM
3. Reduce player limit
4. Remove plugins one-by-one to identify culprit

### Q: How do I completely remove MC Server Manager?

**A:**
1. Stop all running servers
2. Control Panel → Programs → Uninstall
3. Select "MC Server Manager 3"
4. Click Uninstall
5. (Optional) Delete `servers/` folder for data cleanup

---

**Still Need Help?**
- Check [User Guide](./User-Guide.md) for usage questions
- See [Configuration](./Configuration.md) for setup details
- Review [Architecture](./Architecture.md) for technical details
- Check GitHub Issues for known problems
