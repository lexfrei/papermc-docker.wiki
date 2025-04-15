# Troubleshooting

This guide helps you diagnose and fix common issues with the PaperMC Docker container.

## Container Issues

### Container Won't Start

**Symptoms:**
- Container exits immediately after starting
- `docker ps` doesn't show the container running

**Troubleshooting Steps:**

1. Check container logs:
   ```bash
   docker logs minecraft-server
   ```

2. Verify volume permissions:
   ```bash
   # Check volume path
   ls -la /path/to/data
   
   # Fix permissions
   sudo chown -R 9001:9001 /path/to/data
   ```

3. Check for port conflicts:
   ```bash
   # Check if port 25565 is already in use
   sudo lsof -i :25565
   ```

4. Verify resource limits:
   ```bash
   # If container is OOMKilled
   docker inspect minecraft-server | grep -i oom
   ```

**Common Solutions:**
- Adjust permissions: `sudo chown -R 9001:9001 /path/to/data`
- Use different ports: `-p 25566:25565`
- Increase memory limit: `--memory 6G`

### Container Health Check Failure

**Symptoms:**
- Container shows "unhealthy" status
- Server appears to be running but health check fails

**Troubleshooting Steps:**

1. Check container logs:
   ```bash
   docker logs minecraft-server
   ```

2. Verify if the server is actually running:
   ```bash
   # Enter container to check
   docker exec -it minecraft-server sh
   ps aux | grep java
   ```

3. Check if port 25565 is accessible from inside the container:
   ```bash
   docker exec -it minecraft-server sh
   nc -zv localhost 25565
   ```

**Common Solutions:**
- Restart the container: `docker restart minecraft-server`
- Check server logs for errors: `docker exec minecraft-server cat /data/logs/latest.log`
- Verify server actually binds to port 25565 in `server.properties`

## Server Issues

### Out of Memory Errors

**Symptoms:**
- Server crashes with "java.lang.OutOfMemoryError" in logs
- Players experience severe lag before server crash

**Troubleshooting Steps:**

1. Check memory usage before crash:
   ```bash
   docker stats minecraft-server
   ```

2. Look for memory errors in logs:
   ```bash
   docker logs minecraft-server | grep -i "memory"
   ```

3. Check world size:
   ```bash
   docker exec minecraft-server du -sh /data/world*
   ```

**Common Solutions:**
- Increase container memory: `--memory 8G`
- Limit view distance in `server.properties`: `view-distance=8`
- Remove unnecessary plugins
- Limit entity counts with plugins like ClearLag

### Slow Server Performance

**Symptoms:**
- Players report lag
- TPS (Ticks Per Second) drops below 20
- Block breaking/placement delays

**Troubleshooting Steps:**

1. Check TPS in-game:
   ```
   /tps
   ```

2. Use a profiling plugin like Spark:
   ```
   /spark profiler:start
   # Wait a few minutes
   /spark profiler:stop
   ```

3. Monitor resource usage:
   ```bash
   docker stats minecraft-server
   ```

**Common Solutions:**
- Optimize server settings - see [Performance Tuning](Performance-Tuning)
- Reduce view-distance and simulation-distance
- Limit redstone contraptions
- Remove unused or heavy plugins

### World Corruption

**Symptoms:**
- Chunks reset to previous state or generate as new
- Missing blocks or structures
- Errors about regions/chunks in logs

**Troubleshooting Steps:**

1. Check server logs for region errors:
   ```bash
   docker logs minecraft-server | grep -i "corrupted\|region\|chunk"
   ```

2. Verify disk space:
   ```bash
   df -h
   ```

3. Check world file sizes and dates:
   ```bash
   docker exec minecraft-server ls -la /data/world*/region
   ```

**Common Solutions:**
- Restore from backup
- Ensure proper shutdown: `docker stop --time=30 minecraft-server`
- Check disk space and disk health
- Use PaperMC's region repair tools or MCEdit

## Network Issues

### Players Can't Connect

**Symptoms:**
- Players get "Connection refused" or timeout errors
- Server is running but inaccessible from outside

**Troubleshooting Steps:**

1. Verify server is listening on right port:
   ```bash
   docker exec minecraft-server netstat -tulpn | grep java
   ```

2. Check Docker port mapping:
   ```bash
   docker port minecraft-server
   ```

3. Verify firewall settings:
   ```bash
   # Linux
   sudo iptables -L
   
   # Check if UFW is blocking
   sudo ufw status
   ```

**Common Solutions:**
- Properly map both TCP and UDP: `-p 25565:25565/tcp -p 25565:25565/udp`
- Check firewall settings and open the port
- Verify `server-ip` setting in `server.properties` (should be blank or 0.0.0.0)
- For home networks, set up port forwarding in your router

### Connection Timeout

**Symptoms:**
- Players can initially connect but get disconnected
- "Timed out" error messages

**Troubleshooting Steps:**

1. Check server logs during player connection attempts:
   ```bash
   docker logs -f minecraft-server
   ```

2. Monitor network performance:
   ```bash
   # Check packet loss
   ping <server-ip>
   ```

3. Test local vs. remote connections

**Common Solutions:**
- Adjust `network-compression-threshold` in `server.properties`
- Check for bandwidth limitations
- Increase `connection-timeout` in `server.properties`

## Plugin Issues

### Plugin Compatibility

**Symptoms:**
- Server crashes after adding plugin
- Plugin doesn't work as expected
- Console errors related to specific plugin

**Troubleshooting Steps:**

1. Check server logs for plugin errors:
   ```bash
   docker logs minecraft-server | grep -i "<plugin-name>"
   ```

2. Start server without plugins:
   ```bash
   # Rename plugins directory temporarily
   docker exec minecraft-server mv /data/plugins /data/plugins.bak
   docker restart minecraft-server
   ```

3. Add plugins back one by one to identify the problematic one

**Common Solutions:**
- Update plugin to version compatible with your PaperMC version
- Check for plugin dependencies
- Look for alternative plugins that serve the same purpose

### Plugin Configuration

**Symptoms:**
- Plugin loads but doesn't function correctly
- Configuration errors in logs

**Troubleshooting Steps:**

1. Check plugin configuration files:
   ```bash
   docker exec minecraft-server cat /data/plugins/<plugin-name>/config.yml
   ```

2. Verify permissions for plugin config files:
   ```bash
   docker exec minecraft-server ls -la /data/plugins/<plugin-name>/
   ```

**Common Solutions:**
- Reset config to defaults and reconfigure
- Check plugin documentation for correct configuration syntax
- Ensure config file is properly formatted (valid YAML/JSON)

## Data Management Issues

### Backup/Restore Problems

**Symptoms:**
- Backups fail to complete
- Restored backups have missing data

**Troubleshooting Steps:**

1. Check disk space:
   ```bash
   df -h
   ```

2. Verify backup/restore process:
   ```bash
   # Check backup file
   ls -la /path/to/backup/file.tar.gz
   ```

3. Test backup integrity:
   ```bash
   tar -tzf /path/to/backup/file.tar.gz
   ```

**Common Solutions:**
- Stop server before backup/restore: `docker stop minecraft-server`
- Ensure sufficient disk space
- Use compression for large worlds: `tar -czf backup.tar.gz -C /path/to/data .`

### Lost Player Data

**Symptoms:**
- Players lose inventory or progress
- Player data files missing or corrupted

**Troubleshooting Steps:**

1. Check player data files:
   ```bash
   docker exec minecraft-server ls -la /data/world/playerdata/
   ```

2. Look for UUID conversion issues:
   ```bash
   docker logs minecraft-server | grep -i "uuid\|playerdata"
   ```

**Common Solutions:**
- Restore from backup
- Install a player data backup plugin
- Verify `online-mode=true` in `server.properties` for correct UUID handling

## Advanced Troubleshooting

### JVM Debugging

For detailed Java debugging:

```bash
docker run -d \
  --name minecraft-server \
  -e JAVAFLAGS="-Xms2G -Xmx4G -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/heapdump.hprof" \
  -v /path/to/data:/data \
  lexfrei/papermc:latest
```

This creates a heap dump on OOM errors, which can be analyzed with tools like VisualVM or Eclipse MAT.

### Using Debug Tools

To diagnose complex issues:

1. Install Java debug tools in the container:
   ```bash
   docker exec -it minecraft-server sh
   apt-get update && apt-get install -y openjdk-17-jdk-headless
   ```

2. Use jstack to get thread dumps:
   ```bash
   jstack <java-pid> > /data/thread-dump.txt
   ```

3. Use jmap to analyze memory:
   ```bash
   jmap -heap <java-pid> > /data/heap-info.txt
   ```

### Diagnosing Docker Host Issues

If the container runs poorly despite optimization:

1. Check host system load:
   ```bash
   top
   ```

2. Check disk I/O:
   ```bash
   iostat -dx 5
   ```

3. Check network traffic:
   ```bash
   iftop
   ```

## Common Error Messages

### "Unable to access jarfile"

**Cause:** The PaperMC JAR file is missing or inaccessible.

**Solution:** Check if `/opt/minecraft/paperspigot.jar` exists in the container and has proper permissions.

### "Failed to bind to address"

**Cause:** Another process is using port 25565 or the server is configured to use a port that's already taken.

**Solution:** Change the port in `server.properties` or map a different host port in Docker.

### "Can't keep up! Is the server overloaded?"

**Cause:** The server can't process game ticks fast enough, indicating CPU or memory issues.

**Solution:** Reduce view distance, limit player count, remove heavy plugins, or allocate more resources.

### "Exception in thread 'Server thread' java.lang.OutOfMemoryError: Java heap space"

**Cause:** The server has run out of memory.

**Solution:** Increase container memory limit, optimize plugin usage, or reduce server load.

## Reporting Issues

If you encounter a bug with the container itself (not Minecraft or PaperMC issues):

1. Collect relevant information:
   - Container logs: `docker logs minecraft-server > container.log`
   - Docker info: `docker info > docker-info.txt`
   - Container details: `docker inspect minecraft-server > container-details.json`

2. Create an issue on the GitHub repository:
   - Include all collected information
   - Describe steps to reproduce
   - Mention your environment (OS, Docker version, etc.)
   - Explain what you expected to happen vs. what actually happened
