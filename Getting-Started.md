# Getting Started with PaperMC Docker

This guide will help you quickly set up a Minecraft server using the PaperMC Docker image.

## Prerequisites

- Docker installed on your system
- Basic knowledge of Docker commands
- A machine with sufficient resources (see [resource recommendations](#resource-recommendations))
- TCP/UDP port 25565 available (default Minecraft port)

## Quick Start

The simplest way to start a PaperMC server is with the following command:

```bash
docker run -d \
  --name minecraft-server \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  --memory 4G \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

This will:
1. Create a container named "minecraft-server"
2. Expose the Minecraft server port (25565) for both TCP and UDP
3. Limit the container's memory to 4GB
4. Mount a local directory to store world data and configuration
5. Use the latest version of PaperMC

## First-time Setup

After starting the container for the first time:

1. The server will generate a default world and configuration files
2. You can customize `server.properties` by editing the file in your mounted volume
3. The server will be accessible at your server's IP address on port 25565

## Resource Recommendations

PaperMC's memory requirements vary based on player count, world size, and installed plugins:

| Player Count | Recommended Memory | Notes |
|-------------|-------------------|-------|
| 1-5 players | 2GB | Suitable for small, vanilla-like servers |
| 5-15 players | 4GB | Good for moderate plugin usage |
| 15-30 players | 6-8GB | Recommended for larger servers with multiple plugins |
| 30+ players | 10GB+ | For busy servers with many plugins and large worlds |

## Basic Directory Structure

The container uses a single mounted volume at `/data`:

```
/data/
├── config/           # Configuration files for PaperMC
├── logs/             # Server logs
├── plugins/          # Server plugins
│   └── update/       # Plugins that PaperMC will auto-update
├── world/            # Main world data
├── world_nether/     # Nether dimension data
├── world_the_end/    # End dimension data
├── banned-ips.json   # Banned IPs list
├── banned-players.json  # Banned players list
├── ops.json          # Server operators list
├── server.properties # Main server configuration
└── whitelist.json    # Whitelisted players list
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `JAVAFLAGS` | Java flags for optimized performance | Aikar's flags |
| `PAPERMC_FLAGS` | Additional PaperMC flags | `--nojline` |

For example, to add custom Java flags:

```bash
docker run -d \
  --name minecraft-server \
  -e JAVAFLAGS="-Xms2G -Xmx4G -XX:+UseG1GC" \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Checking Server Status

You can check the server logs to see if it started correctly:

```bash
docker logs minecraft-server
```

A successful startup will show:

```
[09:15:37 INFO]: Done (25.345s)! For help, type "help"
```

## Next Steps

After your server is running, you might want to:

- [Configure advanced server settings](Configuration)
- [Install plugins](Plugins)
- [Set up backups](Backups-and-Data-Management)
- [Deploy with Docker Compose](Docker-Compose) or [Kubernetes](Kubernetes) for better management
