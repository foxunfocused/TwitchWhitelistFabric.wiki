# Installation

This guide covers building and installing the Twitch Whitelist mod on your Minecraft server.

## Prerequisites

### For Building
- **Docker Desktop** (recommended for consistent builds)
- **Git** (to clone the repository)

### For Running
- **Minecraft 1.21.1 server** with Fabric Loader 0.18.4+
- **Fabric API 0.116.7+1.21.1** installed in `mods/` folder
- **Twitch Developer Account** (free)
- **Two Twitch accounts:** broadcaster and bot

## Building from Source

### Using Docker (Recommended)

Docker ensures consistent builds across all platforms and avoids platform-specific issues.

#### On Windows PowerShell:

```powershell
# Clone the repository
git clone https://github.com/foxunfocused/TwitchWhitelistFabric.git
cd TwitchWhitelistFabric

# Build the Docker image
docker build -t twitchwhitelist-builder .

# Create output directory
New-Item -ItemType Directory -Force -Path docker-output

# Extract JAR from container
docker create --name temp twitchwhitelist-builder
docker cp temp:/build/b/libs/twitchwhitelist-mc1.21.1-fabric0.18.4-1.2.0.jar docker-output/
docker rm temp
```

#### On Linux/Mac:

```bash
# Clone the repository
git clone https://github.com/foxunfocused/TwitchWhitelistFabric.git
cd TwitchWhitelistFabric

# Build the Docker image
docker build -t twitchwhitelist-builder .

# Extract JAR
mkdir -p docker-output
docker create --name temp twitchwhitelist-builder
docker cp temp:/build/b/libs/twitchwhitelist-mc1.21.1-fabric0.18.4-1.2.0.jar docker-output/
docker rm temp
```

The compiled JAR will be in `docker-output/` (~14 MB).

### Using Gradle (Alternative)

If you prefer not to use Docker:

```bash
# Clone and navigate to project
git clone https://github.com/foxunfocused/TwitchWhitelistFabric.git
cd TwitchWhitelistFabric

# Build with Gradle (requires Java 21)
./gradlew build

# JAR will be in build/libs/
```

## Installing on Server

1. **Copy the JAR file** to your server's `mods/` folder:
   ```
   server/mods/twitchwhitelist-mc1.21.1-fabric0.18.4-1.2.0.jar
   ```

2. **Ensure Fabric API is installed:**
   - Download from [Modrinth](https://modrinth.com/mod/fabric-api) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api)
   - Version 0.116.7+1.21.1 or newer
   - Place in `mods/` folder

3. **Start the server once** to generate default config:
   ```bash
   java -jar server.jar
   ```

4. **Stop the server** and proceed to [Configuration →](Configuration)

## File Structure After Installation

```
server/
├── mods/
│   ├── twitchwhitelist-mc1.21.1-fabric0.18.4-1.2.0.jar
│   └── fabric-api-0.116.7+1.21.1.jar
├── config/
│   └── twitchwhitelist/
│       ├── config.json           # Created on first run
│       ├── HOWTO.txt            # Auto-generated guide
│       └── database.db           # Created when first redemption occurs
├── whitelist.json
└── server.jar
```

## Verification

After installation, check your server log for:

```
[twitchwhitelist] Twitch Whitelist Server Mod initialized!
```

If you see this, the mod loaded successfully!

## Next Steps

Continue to **[Configuration →](Configuration)** to set up your Twitch credentials.

## Troubleshooting Installation

### "Incompatible mod" error
- Verify Minecraft version is 1.21.1
- Check Fabric Loader is 0.18.4 or newer
- Ensure Fabric API is 0.116.7+1.21.1 or newer

### JAR file not found after building
- Check `docker-output/` or `build/libs/` directory
- Ensure Docker build completed successfully
- Look for build errors in console output

### Permission denied errors
- Ensure you have write permissions to server directory
- On Linux, use `chmod +x gradlew` if using Gradle

---

**Next:** [Configuration →](Configuration)
