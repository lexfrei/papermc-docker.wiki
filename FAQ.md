# Frequently Asked Questions

This page answers common questions about using the PaperMC Docker image.

## General Questions

### What is PaperMC?

PaperMC is a high-performance fork of Spigot (which is a fork of Bukkit), designed to significantly improve server performance while maintaining plugin compatibility. It includes optimizations, bug fixes, and features that aren't in vanilla Minecraft servers.

### What Minecraft version does this container support?

The container supports the latest three minor versions within the current major release, each with its specific PaperMC build number. The supported versions follow this pattern:

- `latest` → `<newest-version>` → `<newest-version>-<build>` (all point to the same image)
- `<second-newest-version>` → `<second-newest-version>-<build>` (both point to the same image)
- `<third-newest-version>` → `<third-newest-version>-<build>` (both point to the same image)

The version tags function as aliases, with `latest` pointing to the newest version, and each version tag (e.g., `1.21.5`) pointing to its corresponding build-specific tag (e.g., `1.21.5-20`).

To find the current available tags, check [Docker Hub](https://hub.docker.com/r/lexfrei/papermc/tags).

### Does this work with Minecraft Bedrock Edition?

No, this container only works with Minecraft Java Edition. Bedrock Edition players cannot connect to this server directly. If you need cross-platform compatibility, consider using a proxy like [GeyserMC](https://geysermc.org/).

### How often is the Docker image updated?

The container is rebuilt daily with the latest PaperMC builds for each of the three supported minor versions. This ensures you always have access to the most recent bug fixes and performance improvements while maintaining version stability.

## Container Setup

### What's the minimum hardware requirement?

Minimum recommended specifications:
- 2GB RAM for a small server (1-5 players)
- 1 CPU core
- 5GB disk space

For a smooth experience with more players, we recommend:
- 4GB+ RAM for 5+ players
- 2+ CPU cores
- 20GB+ disk space

### How do I change the server port?

You can either:

1. Map a different host port in your Docker configuration:
   ```bash
   docker run -d -p 25570:25565 ... lexfrei/papermc:latest
   ```

2. Change the port in `server.properties`:
   ```properties
   server-port=25570
   ```
   And then map that port: `-p 25570:25570`

### Does the container need any volumes?

Yes, you should mount a volume at `/data` to persist your server data:
```bash
docker run -d -v /path/to/data:/data ... lexfrei/papermc:latest
```

### Why does the container run as user ID 9001?

The container runs as a non-root user (UID 9001) for security reasons. This follows Docker best practices of not running processes as root inside containers.

## Configuration

### How do I change server settings?

Edit the `server.properties` file in your mounted data volume. Any changes require a server restart to take effect.

### How can I add mods instead of plugins?

This container runs PaperMC, which supports Bukkit/Spigot/Paper plugins, not Forge or Fabric mods. If you need mod support, consider using a different container designed for modded Minecraft.

### Can I use a custom world?

Yes, place your world folders in the `/data` directory, and make sure to set the correct world name in `server.properties`:
```properties
level-name=your_world_name
```

### How do I set up a whitelist?

1. Enable whitelist in `server.properties`:
   ```properties
   white-list=true
   enforce-whitelist=true
   ```
2. Add players using the console:
   ```
   whitelist add playername
   ```
   Or by editing `/data/whitelist.json`

### How do I make myself an operator (admin)?

1. From the server console:
   ```
   op your_username
   ```
2. Or by editing `/data/ops.json` directly

## Performance

### My server is lagging. How can I improve performance?

Try these steps:
1. Allocate more memory: `--memory 6G`
2. Reduce view-distance in `server.properties`
3. Remove unnecessary plugins
4. Pre-generate world chunks
5. See our [Performance Tuning](Performance-Tuning) page for detailed optimizations

### What are Aikar's flags and why does this container use them?

Aikar's flags are Java VM arguments specifically optimized for Minecraft servers. They improve garbage collection and memory management, resulting in less lag and smoother gameplay. This container includes them by default for optimal performance.

### How many players can this server support?

This depends on your hardware, plugins, and configuration:
- 1-5 players: 2GB RAM
- 5-15 players: 4GB RAM
- 15-30 players: 6-8GB RAM
- 30+ players: 10GB+ RAM

These are general guidelines; your actual capacity may vary.

## Plugins

### How do I install plugins?

Place plugin JAR files in the `/data/plugins` directory. The server will load them automatically on the next restart.

### Which plugins work with this container?

Any plugin compatible with PaperMC will work. This includes Bukkit, Spigot, and Paper plugins for your current Minecraft version.

### How do I update plugins?

1. Stop the server
2. Replace the old plugin JAR with the new version in `/data/plugins`
3. Start the server

Alternatively, use the `/data/plugins/update` directory for plugins that support auto-updating.

### Why don't my plugins load?

Check the following:
1. Plugin is compatible with your PaperMC/Minecraft version
2. Plugin JAR file has correct permissions (should be readable by UID 9001)
3. Plugin dependencies are installed
4. Check server logs for errors

## Backups and Data

### How do I back up my server?

The recommended approach is to stop the server and backup the data directory:
```bash
docker stop minecraft-server
tar -czf minecraft-backup-$(date +%Y%m%d).tar.gz -C /path/to/data .
docker start minecraft-server
```

See our [Backups and Data Management](Backups-and-Data-Management) page for automated solutions.

### How do I restore from a backup?

1. Stop the server
2. Replace the data directory with your backup:
   ```bash
   docker stop minecraft-server
   rm -rf /path/to/data/*  # Be careful with this command!
   tar -xzf minecraft-backup.tar.gz -C /path/to/data
   docker start minecraft-server
   ```

### What happens if my Docker container is deleted?

If you've properly mounted the `/data` volume, your world and configuration will be preserved. You can create a new container pointing to the same data directory, and everything will be as you left it.

### Can I move my server to another machine?

Yes, copy your data directory to the new machine and run the container with the same volume mount. See our [Migration Guide](Backups-and-Data-Management#migrating-to-a-new-server) for details.

## Upgrading

### How do I update to a newer Minecraft version?

See our detailed [Version Management](Version-Management) guide, but in short:

1. Backup your server
2. Check plugin compatibility
3. Run with the new version tag:
   ```bash
   docker run -d \
     --name minecraft-server \
     -v /path/to/data:/data \
     lexfrei/papermc:1.21  # Updated version
   ```

### Can I downgrade to an older version?

Downgrading can be problematic as Minecraft world formats are not always backward compatible. See our [Downgrading section](Version-Management#downgrading-versions) for best practices.

### Will I lose my world when upgrading?

Not normally. Minecraft is designed to convert worlds forward to newer versions. However, always backup before upgrading, especially for major version changes.

## Troubleshooting

### My container keeps stopping/crashing

Check the logs:
```bash
docker logs minecraft-server
```

Common issues:
- Out of memory: Increase container memory limit
- Plugin conflicts: Try removing plugins one by one
- Corrupted world: Check for errors about regions/chunks
- Permission issues: Fix ownership of data directory

### Players can't connect to the server

Check:
1. Container is running (`docker ps`)
2. Port forwarding is correctly set up
3. Firewall allows connections on port 25565
4. Server is listening on correct IP (check `server-ip` in `server.properties`)

### Container health check fails but server seems to be running

The container uses a socket-based health check that verifies the Minecraft port is accessible. If this fails:
1. Verify the server is actually listening on port 25565
2. Check server.properties for any configuration that might prevent the server from binding to the port
3. Look for startup errors in the logs

## Using RCON

### How do I enable RCON for remote administration?

1. Update `server.properties`:
   ```properties
   enable-rcon=true
   rcon.password=your_secure_password
   rcon.port=25575
   ```
2. Expose the RCON port in your Docker configuration:
   ```bash
   docker run -d \
     -p 25565:25565 \
     -p 25575:25575 \
     ...
   ```
3. Use an RCON client to connect to your server

### Why isn't RCON built into this container?

This container focuses on running PaperMC as efficiently as possible. RCON support was removed to reduce complexity and allow you to use any RCON client of your choice, or run it as a separate sidecar container if needed.

## Docker and Deployment

### Can I use Docker Compose with this container?

Yes, see our [Docker Compose](Docker-Compose) page for examples and best practices.

### How do I deploy on Kubernetes?

See our [Kubernetes](Kubernetes) page for detailed deployment examples, including StatefulSets, persistent volumes, and service configurations.

### How do I run multiple Minecraft servers?

You can run multiple containers with different port mappings:
```bash
# Server 1
docker run -d \
  --name minecraft-survival \
  -p 25565:25565 \
  -v /path/to/survival:/data \
  lexfrei/papermc:latest

# Server 2
docker run -d \
  --name minecraft-creative \
  -p 25566:25565 \
  -v /path/to/creative:/data \
  lexfrei/papermc:latest
```

See [Multi-Server Setup](Docker-Compose#multi-server-setup) for more details.

### Does this container work with Docker Swarm or other orchestrators?

Yes, though you'll need to ensure persistent storage is properly configured. When using orchestration platforms, make sure to use a stateful deployment approach.
