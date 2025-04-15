# Docker Compose Deployment

Using Docker Compose provides a more manageable way to run your PaperMC server, especially when you want to:

- Manage multiple containers together
- Store your configuration as code
- Simplify complex setup with a single file
- Add related services (like monitoring or backup tools)

## Basic Docker Compose Setup

Create a file named `docker-compose.yml` with the following content:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - ./data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
```

Save this file and run:

```bash
docker-compose up -d
```

To stop the server:

```bash
docker-compose down
```

> **Note**: This image is designed to use container runtime limits. The Java runtime will automatically detect and adapt to the container's memory limits, so you don't need to specify Java memory flags (Xms/Xmx) directly.

## Multi-Server Setup

Running multiple Minecraft servers (like a survival and creative server) is straightforward with Docker Compose:

```yaml
version: '3'

services:
  survival:
    image: lexfrei/papermc:latest
    container_name: mc-survival
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - ./survival-data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
    
  creative:
    image: lexfrei/papermc:latest
    container_name: mc-creative
    ports:
      - "25566:25565/tcp"  # Note different host port
      - "25566:25565/udp"
    volumes:
      - ./creative-data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
```

This configuration:
- Creates two separate Minecraft servers
- Uses different port mappings (25565 for survival, 25566 for creative)
- Uses separate data directories for each server

## Advanced Configurations

### Using with Dynmap

If you're using the Dynmap plugin, you need to expose port 8123:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
      - "8123:8123/tcp"  # Dynmap web interface
    volumes:
      - ./data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
```

### Adding a Backup Service

You can add a scheduled backup service using Docker Compose:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - minecraft-data:/data  # Named volume for backups
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
    
  backup:
    image: alpine:latest
    volumes:
      - minecraft-data:/minecraft:ro  # Read-only access to Minecraft data
      - ./backups:/backups
    command: >
      sh -c '
        while true; do
          echo "Creating backup..."
          tar -czf /backups/minecraft-backup-$$(date +%Y%m%d-%H%M%S).tar.gz -C /minecraft .
          echo "Backup complete"
          sleep 86400  # Wait 24 hours
        done
      '
    depends_on:
      - papermc

volumes:
  minecraft-data:
```

This setup:
- Creates a backup container that runs alongside your Minecraft server
- Takes daily backups of your server data
- Stores compressed backups in the `./backups` directory

### Automatic Updates with Watchtower

This example includes [Watchtower](https://containrrr.dev/watchtower/) to automatically update your PaperMC container when new versions are released:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
      - "8123:8123/tcp"  # Dynmap web interface
    volumes:
      - ./data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
    labels:
      - "com.centurylinklabs.watchtower.enable=true"
      - "com.centurylinklabs.watchtower.stop-signal=SIGTERM"
      - "com.centurylinklabs.watchtower.stop-timeout=30s"
  
  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --schedule "0 0 4 * * *" --cleanup --label-enable
    restart: unless-stopped
```

This configuration:
- Sets up automatic updates at 4:00 AM daily
- Only updates containers with the watchtower label
- Ensures proper server shutdown with a 30-second timeout

## Environment Variables and Custom Java Flags

You can customize Java flags or other environment variables:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - ./data:/data
    environment:
      - JAVAFLAGS=-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200
      - PAPERMC_FLAGS=--nojline --forceUpgrade
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
```

> **Important**: Do not set `-Xms` or `-Xmx` flags in `JAVAFLAGS`. The container automatically uses Docker's memory limits to configure the Java heap appropriately. Setting these manually can interfere with container memory management.

## Using a Specific Version

To use a specific version of PaperMC:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:1.21.5  # Use specific version
    # Can also use lexfrei/papermc:1.21.5-20 for the explicit build number
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - ./data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
```

## Advanced Server Setup with Monitoring

Adding Prometheus and Grafana for monitoring:

```yaml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    container_name: minecraft-server
    ports:
      - "25565:25565/tcp"
      - "25565:25565/udp"
    volumes:
      - ./data:/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped
  
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped
  
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=secret
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

Note: This requires additional setup for the Prometheus exporter.

## Troubleshooting Docker Compose

If you encounter issues with your Docker Compose setup:

1. Check logs:
   ```bash
   docker-compose logs
   ```

2. Check container status:
   ```bash
   docker-compose ps
   ```

3. Verify volume mounts:
   ```bash
   docker-compose exec papermc ls -la /data
   ```

4. Test network connectivity:
   ```bash
   # From another terminal
   telnet localhost 25565
   ```

## External Resources

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Watchtower Documentation](https://containrrr.dev/watchtower/)
- [Docker Compose File Reference](https://docs.docker.com/compose/compose-file/)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [Grafana Documentation](https://grafana.com/docs/)
