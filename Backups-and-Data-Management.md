# Backups and Data Management

Proper backup and data management are crucial for maintaining a Minecraft server. This guide covers best practices for backing up your PaperMC server data, managing worlds, and handling server migrations.

## Manual Backups

### Basic Backup Procedure

The simplest way to back up your server is to stop it and copy the data directory:

```bash
# Stop the server
docker stop minecraft-server

# Create a compressed backup
tar -czf minecraft-backup-$(date +%Y%m%d).tar.gz -C /path/to/data .

# Restart the server
docker start minecraft-server
```

### What to Back Up

At minimum, these important files should be included in backups:

- `world/` - Main world data
- `world_nether/` - Nether dimension
- `world_the_end/` - End dimension
- `server.properties` - Server configuration
- `plugins/` - Plugins and their configuration
- `banned-*.json` - Ban lists
- `ops.json` - Operator list
- `whitelist.json` - Whitelist

### Incremental Backups

For larger servers, incremental backups may be more efficient:

```bash
# Initial full backup
rsync -av /path/to/data/ /path/to/backup/full/

# Subsequent incremental backups
rsync -av --link-dest=/path/to/backup/full/ /path/to/data/ /path/to/backup/incremental-$(date +%Y%m%d)/
```

## Automated Backup Solutions

### Using Docker Volumes and Backup Container

Create a dedicated backup container:

```yaml
# docker-compose.yml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:latest
    # ... other configuration ...
    volumes:
      - minecraft-data:/data
    
  backup:
    image: alpine:latest
    volumes:
      - minecraft-data:/minecraft:ro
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

### Using Specialized Backup Tools

Several dedicated backup solutions work well with Docker containers:

#### Duplicati

1. Run Duplicati alongside your Minecraft server:

```yaml
# docker-compose.yml
services:
  # ... minecraft service ...
  
  duplicati:
    image: duplicati/duplicati:latest
    ports:
      - "8200:8200"
    volumes:
      - /path/to/data:/source:ro
      - /path/to/backups:/backups
      - duplicati-config:/config
    environment:
      - PUID=1000
      - PGID=1000
    restart: unless-stopped

volumes:
  duplicati-config:
```

2. Access Duplicati at http://localhost:8200 and configure backups

#### Restic

Example script for Restic backups:

```bash
#!/bin/bash
# Backup script for Minecraft server using Restic

# Stop the server for consistent backups
docker stop minecraft-server

# Run backup
export RESTIC_REPOSITORY="/path/to/restic/repo"
export RESTIC_PASSWORD="your-secure-password"

restic backup /path/to/data --tag minecraft

# Maintain backups - keep last 7 daily, 4 weekly, and 6 monthly backups
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

# Restart the server
docker start minecraft-server
```

## Kubernetes Backup Solutions

### Using CronJobs for Scheduled Backups

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: minecraft-backup
spec:
  schedule: "0 2 * * *"  # Every day at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: bitnami/kubectl:latest
            command:
            - /bin/sh
            - -c
            - |
              # Create backup name with timestamp
              TIMESTAMP=$(date +%Y%m%d%H%M%S)
              
              # Get PaperMC pod name
              PODS=$(kubectl get pods -l app=papermc -o jsonpath='{.items[0].metadata.name}')
              
              # Create backup within pod
              kubectl exec $PODS -- sh -c "cd /data && tar -czf backup-$TIMESTAMP.tar.gz world world_nether world_the_end server.properties"
              
              echo "Backup completed: backup-$TIMESTAMP.tar.gz"
          restartPolicy: OnFailure
```

### Using Velero for Kubernetes Backups

[Velero](https://velero.io/) provides a more robust Kubernetes backup solution:

1. Install Velero in your cluster
2. Create scheduled backups:

```bash
velero schedule create minecraft-daily --schedule="0 2 * * *" --include-namespaces=minecraft
```

## Backup Rotation and Management

### Rotation Strategy

Implement a backup rotation strategy to manage disk space:

```bash
#!/bin/bash
# Backup rotation script

BACKUP_DIR="/path/to/backups"

# Keep 7 daily backups
find $BACKUP_DIR -name "minecraft-backup-*.tar.gz" -type f -mtime +7 -delete

# For more complex rotation:
# Keep all backups from the past 7 days
# Keep weekly backups for 1 month
# Keep monthly backups for 1 year
```

### Compression and Storage Optimization

For large worlds, consider these options:

1. **Compression levels**: Use higher compression for archival backups
   ```bash
   XZ_OPT='-9' tar -cJf backup.tar.xz -C /path/to/data .
   ```

2. **Exclude unnecessary files**: Skip temporary or cache files
   ```bash
   tar --exclude='*/cache/*' --exclude='*.tmp' -czf backup.tar.gz -C /path/to/data .
   ```

3. **World trimming**: Use tools like [MCEdit](https://www.mcedit.net/) or plugins to trim unused chunks before backup

## World Management

### World Trimming

Large worlds can impact server performance and backup size. Consider trimming unused chunks:

1. Install a world border plugin like [WorldBorder](https://www.spigotmc.org/resources/worldborder.60905/)
2. Set a reasonable border: `/worldborder set 10000`
3. Trim outside regions: `/worldborder trim`

### World Optimization

Optimize world files periodically:

1. Stop the server: `docker stop minecraft-server`
2. Create a world directory backup
3. Reset unused chunks or run optimization tools
4. Start the server: `docker start minecraft-server`

## Data Migration

### Migrating to a New Server

To migrate your Minecraft server to a new host:

1. Create a full backup: 
   ```bash
   docker stop minecraft-server
   tar -czf minecraft-full.tar.gz -C /path/to/data .
   ```

2. Transfer the backup to the new server:
   ```bash
   scp minecraft-full.tar.gz newserver:/path/to/destination/
   ```

3. Extract on the new server:
   ```bash
   mkdir -p /path/to/new/data
   tar -xzf minecraft-full.tar.gz -C /path/to/new/data
   ```

4. Set correct permissions:
   ```bash
   chown -R 9001:9001 /path/to/new/data
   ```

5. Start the container on the new server:
   ```bash
   docker run -d \
     --name minecraft-server \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/new/data:/data \
     lexfrei/papermc:latest
   ```

### Migrating from Other Minecraft Containers

If you're migrating from another container (like itzg/minecraft-server):

1. Stop your existing container:
   ```bash
   docker stop existing-container
   ```

2. Identify the data location:
   ```bash
   docker inspect -f '{{ range .Mounts }}{{ if eq .Destination "/data" }}{{ .Source }}{{ end }}{{ end }}' existing-container
   ```

3. Copy the required files:
   ```bash
   mkdir -p /path/to/new/data
   cp -r /path/to/old/data/world* /path/to/new/data/
   cp -r /path/to/old/data/plugins /path/to/new/data/
   cp /path/to/old/data/server.properties /path/to/new/data/
   cp /path/to/old/data/*.json /path/to/new/data/
   ```

4. Adjust permissions:
   ```bash
   chown -R 9001:9001 /path/to/new/data
   ```

5. Start the new container:
   ```bash
   docker run -d \
     --name minecraft-server \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/new/data:/data \
     lexfrei/papermc:latest
   ```

## Disaster Recovery

### Testing Backups

Regularly test your backups to ensure they're usable:

1. Create a test container:
   ```bash
   mkdir -p /path/to/test
   tar -xzf /path/to/backup.tar.gz -C /path/to/test
   chown -R 9001:9001 /path/to/test
   
   docker run -d \
     --name minecraft-test \
     -p 25566:25565 \
     -v /path/to/test:/data \
     lexfrei/papermc:latest
   ```

2. Verify the server starts correctly and contains expected data

### Recovery Procedure

In case of data loss or corruption:

1. Stop the affected server:
   ```bash
   docker stop minecraft-server
   ```

2. Rename or move the corrupted data:
   ```bash
   mv /path/to/data /path/to/data.corrupted
   ```

3. Create a new data directory:
   ```bash
   mkdir -p /path/to/data
   ```

4. Extract the most recent backup:
   ```bash
   tar -xzf /path/to/latest-backup.tar.gz -C /path/to/data
   ```

5. Set correct permissions:
   ```bash
   chown -R 9001:9001 /path/to/data
   ```

6. Start the server:
   ```bash
   docker start minecraft-server
   ```

## Best Practices Summary

1. **Regular backups**: Schedule daily backups at minimum
2. **Off-site storage**: Store copies of backups in a different location
3. **Backup before updates**: Always backup before updating Minecraft or plugins
4. **Test restores**: Periodically verify backups can be successfully restored
5. **Document procedures**: Keep clear documentation of your backup and restore procedures
6. **Automate**: Use scripts or tools to automate the backup process
7. **Monitor**: Check that backups complete successfully and alert on failures
