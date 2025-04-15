# Performance Tuning

This guide provides recommendations for optimizing the performance of your PaperMC server running in Docker.

## Memory Optimization

### Allocating Appropriate Memory

The container uses Docker's memory limits to control Java heap size:

```bash
docker run -d \
  --name minecraft-server \
  --memory 4G \  # Container memory limit
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

Memory requirements based on player count:

| Player Count | Recommended Memory | Notes |
|-------------|-------------------|-------|
| 1-5 players | 2GB | Suitable for small, vanilla-like servers |
| 5-15 players | 4GB | Good for moderate plugin usage |
| 15-30 players | 6-8GB | Recommended for larger servers with multiple plugins |
| 30+ players | 10GB+ | For busy servers with many plugins and large worlds |

> **Note**: This image is designed to use container runtime limits. The Java runtime will automatically detect and adapt to the container's memory limits, so you don't need to specify Java memory flags (Xms/Xmx) directly.

### Kubernetes Memory Management

If you're using Kubernetes, consider using the Vertical Pod Autoscaler:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: minecraft-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: minecraft-server
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
      - containerName: "*"
        minAllowed:
          memory: "1Gi"
          cpu: "500m"
        maxAllowed:
          memory: "8Gi"
          cpu: "2"
```

## JVM Tuning

### Aikar's Flags

This container uses Aikar's flags by default, which are extensively tested and optimized for Minecraft servers. These flags optimize garbage collection and memory usage patterns specific to Minecraft.

If you need to customize them, use the `JAVAFLAGS` environment variable:

```bash
docker run -d \
  --name minecraft-server \
  -e JAVAFLAGS="-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true" \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

> **Important**: Do not set `-Xms` or `-Xmx` flags in `JAVAFLAGS`. The container automatically uses Docker's memory limits to configure the Java heap appropriately. Setting these manually can interfere with container memory management.

### Key JVM Parameters Explained

- `-XX:+UseG1GC`: Use the Garbage-First (G1) Garbage Collector
- `-XX:MaxGCPauseMillis=200`: Target max GC pause time of 200ms
- `-XX:G1NewSizePercent=30`: Allocate 30% of heap to the young generation
- `-XX:G1ReservePercent=20`: Reserve 20% of heap to avoid full GC

## Server Configuration Optimization

### View Distance and Simulation Distance

In `server.properties`, optimize these key settings:

```properties
view-distance=8        # Reduce for better performance, increase for better visibility
simulation-distance=6  # How far away to simulate entities and redstone
network-compression-threshold=256  # Default 256; consider 512 for slower connections
```

### Paper-specific Optimizations

Edit `paper-world-defaults.yml` to further optimize:

```yaml
max-auto-save-chunks-per-tick: 6
optimize-explosions: true
mob-spawner-tick-rate: 2
game-mechanics:
  disable-chest-cat-detection: true
  disable-player-crits: false
  scan-for-legacy-ender-dragon: false
tick-rates:
  monster-spawns: 1
  water: 5
  villager:
    breeding: 32
    activation: 32
```

### Entity and Redstone Limits

In `paper-world-defaults.yml`, set appropriate limits for entities:

```yaml
entities:
  spawning:
    per-player-mob-spawns: true
  entity-activation-range:
    animals: 16
    monsters: 24
    raiders: 48
    misc: 8
    villagers: 16
  despawn-ranges:
    soft: 28
    hard: 96
hopper:
  disable-move-event: true
  ignore-occluding-blocks: true
```

## Plugin Optimization

### Plugin Selection

Choose lightweight plugins and avoid redundant ones:

- Use multi-function plugins instead of many single-function plugins
- Avoid plugins with known performance issues
- Consider lightweight alternatives to popular but heavy plugins

### Plugin Configuration

For each plugin, review and optimize their configs:

- **WorldGuard/WorldEdit**: Set appropriate region limitation
- **Dynmap**: Adjust render distance and rate
- **CoreProtect**: Configure appropriate logging levels

## Filesystem Performance

### Docker Storage Driver

If possible, use `overlay2` storage driver:

```bash
docker info | grep "Storage Driver"
```

### Volume Mount Considerations

- Use a fast SSD for volume mounts
- For Docker Desktop on macOS or Windows, be aware of filesystem performance limitations

On Linux, mount options can improve performance:

```bash
docker run -d \
  --name minecraft-server \
  --mount type=bind,source=/path/to/data,target=/data,bind-propagation=shared \
  lexfrei/papermc:latest
```

## Network Optimization

### Connection Throttling

In `paper-global.yml`:

```yaml
connection-throttle: 3000  # Milliseconds between connection attempts
```

### Compression Threshold

In `server.properties`:

```properties
network-compression-threshold=512  # Default 256, higher values use less CPU but more bandwidth
```

## Docker-specific Optimizations

### CPU Allocation

Use the `--cpus` flag to allocate CPUs appropriately:

```bash
docker run -d \
  --name minecraft-server \
  --memory 4G \
  --cpus 2 \  # Allocate 2 CPU cores
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

### Container Block I/O

If running on a busy host, consider limiting I/O:

```bash
docker run -d \
  --name minecraft-server \
  --memory 4G \
  --device-write-bps /dev/sda:50mb \  # Limit write speed
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

### Process Scheduling

Using the `--cpu-rt-runtime` can help with consistent performance:

```bash
docker run -d \
  --name minecraft-server \
  --cpu-rt-runtime=950000 \  # 95% of CPU time guaranteed
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

## Monitoring and Profiling

### Using Spark Plugin

1. Install the [Spark plugin](https://spark.lucko.me/)
2. Run profiling commands from the console:

```
/spark profiler:start
# Wait a few minutes during normal server load
/spark profiler:stop
```

### Using Docker Stats

Monitor container resource usage:

```bash
docker stats minecraft-server
```

### Using cAdvisor (for advanced monitoring)

```bash
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  gcr.io/cadvisor/cadvisor:latest
```

Then access metrics at http://localhost:8080/

## Pre-generation of Chunks

Pre-generating chunks can reduce lag during gameplay:

1. Install a plugin like [Chunky](https://www.spigotmc.org/resources/chunky.81534/)
2. Generate chunks before players explore:

```
/chunky radius 2000 shape square
/chunky start
```

## Performance Testing

Run a controlled load test with simulation players:

1. Install the [Simpleload plugin](https://www.spigotmc.org/resources/simpleload.54295/)
2. Run varying numbers of simulated players
3. Monitor TPS (ticks per second) with `/tps`

Target TPS should stay at 19-20. If it drops below 18, apply more optimizations.

## External Resources

- [PaperMC Performance Tuning Guide](https://docs.papermc.io/paper/optimization)
- [Aikar's Flags Explanation](https://docs.papermc.io/paper/aikars-flags)
- [Paper GitHub Wiki](https://github.com/PaperMC/Paper/wiki)
- [Minecraft Server Optimization Guide](https://github.com/YouHaveTrouble/minecraft-optimization)
