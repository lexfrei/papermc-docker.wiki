# Docker Examples

This page provides examples of how to use the PaperMC Docker image with vanilla Docker commands, without requiring Docker Compose or Kubernetes.

> **Version Tag Note**: These examples use the `latest` tag which is appropriate for testing. For production environments, it's recommended to replace `latest` with a specific version-build tag (e.g., `1.21.5-20`) to ensure stability and predictability. You can find available tags on [Docker Hub](https://hub.docker.com/r/lexfrei/papermc/tags).

## Basic Server Setup

The simplest way to get a Minecraft server running:

```bash
docker run -d \
  --name minecraft-server \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  --memory 4G \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

This command:
- Creates a detached container named "minecraft-server"
- Maps port 25565 (both TCP and UDP) to the host
- Limits memory to 4GB
- Mounts a local directory for data persistence
- Uses the latest Minecraft version

> **Note**: This image is designed to use container runtime limits. The Java runtime will automatically detect and adapt to the container's memory limits, so you don't need to specify Java memory flags (Xms/Xmx) directly.

## Resource Management

### Memory Limits

Memory limits should be set based on expected player count and plugin usage:

```bash
# Small server (1-5 players)
docker run -d \
  --name minecraft-small \
  --memory 2G \
  --memory-reservation 1.5G \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:1.21.5

# Medium server (5-15 players)
docker run -d \
  --name minecraft-medium \
  --memory 4G \
  --memory-reservation 3G \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:1.21.5

# Larger server (15-30 players)
docker run -d \
  --name minecraft-large \
  --memory 8G \
  --memory-reservation 6G \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:1.21.5
```

### CPU Resource Controls

You can limit or reserve CPU resources to ensure stable server performance:

```bash
# Limit to 2 CPUs with some extra burst capacity
docker run -d \
  --name minecraft-server \
  --cpus 2 \
  --cpu-shares 1024 \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Multiple Servers on Different Ports

Run multiple Minecraft servers on the same host:

```bash
# Survival server on default port
docker run -d \
  --name mc-survival \
  -p 25565:25565 \
  -v /path/to/survival-data:/data \
  lexfrei/papermc:latest

# Creative server on alternate port
docker run -d \
  --name mc-creative \
  -p 25566:25565 \
  -v /path/to/creative-data:/data \
  lexfrei/papermc:latest
```

## Using a Specific Version and Build

For maximum stability, you can pin to a specific PaperMC build:

```bash
docker run -d \
  --name minecraft-stable \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:1.21.5-20  # Specific version and build
```

Check [Docker Hub](https://hub.docker.com/r/lexfrei/papermc/tags) for available version-build tags.

## Environment Variable Customization

Customize server behavior with environment variables:

```bash
docker run -d \
  --name minecraft-server \
  -e JAVAFLAGS="-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200" \
  -e PAPERMC_FLAGS="--nojline --forceUpgrade" \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

> **Important**: Do not set `-Xms` or `-Xmx` flags in `JAVAFLAGS`. The container automatically uses Docker's memory limits to configure the Java heap appropriately. Setting these manually can interfere with container memory management.

## Special Use Cases

### RCON for Remote Management

Enable RCON for remote server management:

```bash
# First, create or edit server.properties
cat > /path/to/data/server.properties << EOF
enable-rcon=true
rcon.password=your_secure_password
rcon.port=25575
EOF

# Run the server with RCON port exposed
docker run -d \
  --name minecraft-server \
  -p 25565:25565 \
  -p 25575:25575 \  # RCON port
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

### DynMap Web Interface

Set up DynMap with its web interface:

```bash
# Run the server with DynMap port exposed
docker run -d \
  --name minecraft-server \
  -p 25565:25565 \
  -p 8123:8123 \  # DynMap web interface
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

After adding the DynMap plugin to the plugins directory, you can access the web interface at http://your-server-ip:8123.

## Container Management

### Proper Shutdown

Ensure proper world saving by giving the server time to shut down gracefully:

```bash
docker stop --time=30 minecraft-server
```

This sends a signal to the container and waits up to 30 seconds for it to shut down cleanly before forcing termination.

### Automatic Restarts

Configure the container to automatically restart after crashes or system reboots:

```bash
docker run -d \
  --name minecraft-server \
  --restart unless-stopped \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

### Viewing Logs

View server logs to troubleshoot issues:

```bash
# Stream logs (follow)
docker logs -f minecraft-server

# Show last 100 lines of logs
docker logs --tail 100 minecraft-server

# Show logs since a certain time
docker logs --since 2023-01-01T00:00:00 minecraft-server
```

### Checking Server Status

Check if your server is running and view container details:

```bash
# Check if container is running
docker ps -f name=minecraft-server

# View detailed container information
docker inspect minecraft-server

# Get container health status
docker inspect --format='{{.State.Health.Status}}' minecraft-server
```

## Updating the Server

Update to a newer version:

```bash
# Pull the latest image
docker pull lexfrei/papermc:latest

# Stop the current container
docker stop --time=30 minecraft-server

# Remove the current container (data is preserved in the volume)
docker rm minecraft-server

# Start a new container with the updated image
docker run -d \
  --name minecraft-server \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Backup and Restore

Backup your Minecraft server data:

```bash
# Stop the server before backing up to ensure consistency
docker stop minecraft-server

# Create a backup
tar -czf minecraft-backup-$(date +%Y%m%d).tar.gz -C /path/to/data .

# Restart the server
docker start minecraft-server
```

Restore from a backup:

```bash
# Stop the server
docker stop minecraft-server

# Remove current data (be careful!)
rm -rf /path/to/data/*

# Extract the backup
tar -xzf minecraft-backup.tar.gz -C /path/to/data

# Restart the server
docker start minecraft-server
```

## Custom Server Properties

Configure your server by creating a custom server.properties file:

```bash
# Create server.properties file in your data directory
cat > /path/to/data/server.properties << EOF
server-port=25565
motd=My Custom Minecraft Server
max-players=20
view-distance=10
gamemode=survival
difficulty=normal
pvp=true
enable-command-block=true
spawn-protection=0
EOF

# Run the server
docker run -d \
  --name minecraft-server \
  -p 25565:25565 \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## External Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Run Reference](https://docs.docker.com/engine/reference/run/)
- [PaperMC Documentation](https://docs.papermc.io/)
- [Minecraft Server Administration Guide](https://minecraft.wiki/w/Tutorials/Server_administration)
