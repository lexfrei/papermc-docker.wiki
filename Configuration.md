# PaperMC Server Configuration

This page covers the various configuration options for your PaperMC server container.

## Basic Server Configuration

### server.properties

The primary configuration file for your Minecraft server is `server.properties`. This file will be created in your `/data` directory on the first run.

Here are some important settings you might want to customize:

```properties
# Basic server settings
server-port=25565
motd=My PaperMC Server
max-players=20

# Gameplay settings
gamemode=survival
difficulty=normal
pvp=true
spawn-protection=0
view-distance=10
simulation-distance=6

# World settings
level-seed=           # Set a specific seed for world generation
level-name=world      # Default world name
generate-structures=true
allow-nether=true

# Security settings
white-list=false
enforce-whitelist=false
online-mode=true      # Validates player accounts with Mojang's servers
```

To modify these settings:

1. Stop the server (`docker stop minecraft-server`)
2. Edit the `server.properties` file in your mounted volume
3. Start the server (`docker start minecraft-server`)

## Memory Allocation

Unlike many other Minecraft Docker containers, this image doesn't use memory-related environment variables. Instead, it relies on Docker's memory limits:

```bash
docker run -d \
  --name minecraft-server \
  --memory 4G \  # Set container memory limit
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Advanced Java Flags

The container uses Aikar's flags by default, which are optimized for PaperMC servers. You can override these by setting the `JAVAFLAGS` environment variable:

```bash
docker run -d \
  --name minecraft-server \
  -e JAVAFLAGS="-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -Xms4G -Xmx4G" \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## PaperMC Configuration

### paper-world-defaults.yml and paper-global.yml

PaperMC has its own configuration files for more advanced settings:

- `/data/config/paper-world-defaults.yml` - Default settings for all worlds
- `/data/config/paper-global.yml` - Global server settings

These files contain many performance-related settings that can be tuned for your specific needs.

### Example paper-global.yml Settings

```yaml
# Chunk settings
chunk-loading:
  min-load-radius: 2
  max-concurrent-sends: 2
  autoconfig-send-distance: true

# Optimizations
use-faster-eigencraft-redstone: true
optimize-explosions: true
enable-player-collisions: true

# Additional things to track
verbose:
  timing-command-colors: true
  enable-queue-statistics: false

# Console settings
console:
  enable-brigadier-highlighting: true
  enable-brigadier-completions: true
```

## Using RCON (Optional)

Remote Console (RCON) allows you to send commands to your Minecraft server remotely.

To enable RCON, add these settings to your `server.properties`:

```properties
enable-rcon=true
rcon.password=your_secure_password  # Use a strong password!
rcon.port=25575
```

And expose the RCON port when running your container:

```bash
docker run -d \
  --name minecraft-server \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -p 25575:25575/tcp \  # Expose RCON port
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Logging Configuration

PaperMC uses Log4j2 for logging. The default configuration is usually sufficient, but you can customize logging behavior by editing `/data/log4j2.xml`.

### Viewing Logs

```bash
# View container logs
docker logs minecraft-server

# Access detailed logs from the mounted volume
cat /path/to/data/logs/latest.log
```

### Example log4j2.xml Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN" packages="com.mojang.logging">
    <Appenders>
        <Console name="SysOut" target="SYSTEM_OUT">
            <PatternLayout pattern="[%d{HH:mm:ss}] [%t/%level]: %msg%n" />
        </Console>
        <Queue name="ServerGuiConsole">
            <PatternLayout pattern="[%d{HH:mm:ss} %level]: %msg%n" />
        </Queue>
        <RollingRandomAccessFile name="File" fileName="logs/latest.log" filePattern="logs/%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="[%d{HH:mm:ss}] [%t/%level]: %msg%n" />
            <Policies>
                <TimeBasedTriggeringPolicy />
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="200MB"/>
            </Policies>
            <DefaultRolloverStrategy max="5" fileIndex="min"/>
        </RollingRandomAccessFile>
    </Appenders>
    <Loggers>
        <Root level="info">
            <filters>
                <MarkerFilter marker="NETWORK_PACKETS" onMatch="DENY" onMismatch="NEUTRAL" />
                <MarkerFilter marker="NETWORK_HANDSHAKE" onMatch="DENY" onMismatch="NEUTRAL" />
            </filters>
            <AppenderRef ref="SysOut"/>
            <AppenderRef ref="File"/>
            <AppenderRef ref="ServerGuiConsole"/>
        </Root>
    </Loggers>
</Configuration>
```

## Whitelist and Permissions

### Setting Up a Whitelist

Enable whitelist in `server.properties`:

```properties
white-list=true
enforce-whitelist=true
```

Add players to the whitelist:

1. From the Minecraft server console: `whitelist add playername`
2. By editing `/data/whitelist.json` manually (with the server stopped)

### Server Operators

Add server operators:

1. From the Minecraft server console: `op playername`
2. By editing `/data/ops.json` manually (with the server stopped)

The ops.json format supports permission levels:

```json
[
  {
    "uuid": "player-uuid-here",
    "name": "playername",
    "level": 4,
    "bypassesPlayerLimit": false
  }
]
```

Permission levels:
- 1: Moderator (can bypass spawn protection)
- 2: Gamemaster (can use basic commands)
- 3: Admin (can use most commands)
- 4: Owner (can use all commands)
