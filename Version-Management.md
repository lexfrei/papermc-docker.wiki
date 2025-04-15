# Version Management

This guide covers how to manage Minecraft and PaperMC versions using this Docker container, including upgrading, downgrading, and handling version-specific issues.

## Understanding Version Tags

The PaperMC Docker image uses a versioning system with the following tag structure:

- `latest` - Points to the newest Minecraft version
- `<version>` - Specific Minecraft version (e.g., `1.21.5`), which points to the same image as its corresponding build tag
- `<version>-<build>` - Specific Minecraft version with PaperMC build number (e.g., `1.21.5-20`)

Tag relationships follow this pattern:
- `latest` → `<newest-version>` → `<newest-version>-<build>` (all point to the same image)
- `<older-version>` → `<older-version>-<build>` (both point to the same image)

Note that there are no major version tags like `1.21` - only specific minor version tags are provided.

## Version Update Policy

The container follows these update practices:

- **Daily builds**: The container is automatically rebuilt daily with the latest PaperMC builds for each supported minor version
- **Minor version selection**: The container maintains the latest three minor versions within the current major version (e.g., 1.21.5, 1.21.4, 1.21.3)
- **Build tracking**: For each minor version, the latest Paper build number is tracked and updated (e.g., `1.21.5-123`)

## Choosing the Right Version Tag

For different environments, consider these recommendations:

- **Development/Testing**: Use `latest` tag for the newest features and improvements
- **Staging**: Use version tag (e.g., `1.21.4`) for a specific Minecraft version but with latest bugfixes
- **Production**: Use version-build tag (e.g., `1.21.4-222`) for maximum stability and control over updates

## Upgrading Minecraft Versions

### Minor Version Upgrades

Upgrading between minor versions (e.g., 1.21.3 to 1.21.4) is usually safe and requires minimal preparation:

1. Create a backup (always!):
   ```bash
   docker stop minecraft-server
   tar -czf minecraft-backup-before-upgrade.tar.gz -C /path/to/data .
   ```

2. Update the container image:
   ```bash
   # Using docker run
   docker stop minecraft-server
   docker rm minecraft-server
   docker run -d \
     --name minecraft-server \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/data:/data \
     lexfrei/papermc:1.21.4  # Updated version
   
   # Or with docker-compose
   docker-compose pull
   docker-compose up -d
   ```

### Major Version Upgrades

Upgrading major versions (e.g., 1.20 to 1.21) requires more preparation:

1. Create a complete backup:
   ```bash
   docker stop minecraft-server
   tar -czf minecraft-backup-$(date +%Y%m%d)-pre-upgrade.tar.gz -C /path/to/data .
   ```

2. Check plugin compatibility with the new version
   - Visit plugin websites or repository pages
   - Update plugins to versions compatible with the new Minecraft version
   - Remove incompatible plugins temporarily

3. Use the `--forceUpgrade` flag to assist with world conversion:
   ```bash
   docker run -d \
     --name minecraft-server \
     -e PAPERMC_FLAGS="--nojline --forceUpgrade" \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/data:/data \
     lexfrei/papermc:1.21  # Major version upgrade
   ```

4. Monitor the logs during upgrade:
   ```bash
   docker logs -f minecraft-server
   ```

5. Once upgraded, restart with normal flags:
   ```bash
   docker stop minecraft-server
   docker rm minecraft-server
   docker run -d \
     --name minecraft-server \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/data:/data \
     lexfrei/papermc:1.21
   ```

## Downgrading Versions

Downgrading Minecraft versions is risky but sometimes necessary. Here's how to approach it:

1. Create a full backup of your current server:
   ```bash
   docker stop minecraft-server
   tar -czf minecraft-backup-before-downgrade.tar.gz -C /path/to/data .
   ```

2. Use a separate test environment first:
   ```bash
   mkdir -p /path/to/test-data
   cp -r /path/to/data/* /path/to/test-data/
   
   docker run -d \
     --name minecraft-test \
     -p 25566:25565 \
     -v /path/to/test-data:/data \
     lexfrei/papermc:1.20.4  # Older version
   ```

3. If testing looks good, apply to production:
   ```bash
   docker stop minecraft-server
   docker rm minecraft-server
   
   docker run -d \
     --name minecraft-server \
     -p 25565:25565/tcp \
     -p 25565:25565/udp \
     -v /path/to/data:/data \
     lexfrei/papermc:1.20.4  # Downgraded version
   ```

**Important Note**: Worlds converted to newer versions often cannot be downgraded. You may need to restore from an older backup.

## Testing New Versions

Before upgrading your production server, test new versions in a controlled environment:

### Using Docker Clone for Testing

```bash
# Create a copy of your data
cp -r /path/to/data /path/to/test-data

# Run a test container with the new version
docker run -d \
  --name minecraft-test \
  -p 25566:25565 \
  -v /path/to/test-data:/data \
  lexfrei/papermc:1.21  # Version to test
```

### Testing with Modified server.properties

For testing with the same world but different settings:

1. Copy your data directory
2. Modify the `server.properties` in the test directory:
   ```properties
   # Prevent conflicts with production
   server-port=25566
   # Protect the world during testing
   spawn-protection=16384
   gamemode=spectator
   ```

## Version-specific Considerations

### Java Version Compatibility

This container uses Eclipse Temurin 21 JRE, which supports all recent Minecraft versions:

- Minecraft 1.18+ works best with Java 17 or newer
- Minecraft 1.17 introduced Java 16 requirement
- Older versions (1.12 - 1.16) may have issues with Java 17+

### Paper Build Numbering

PaperMC uses two version numbers:
1. The Minecraft version (e.g., 1.21.4)
2. The Paper build number (e.g., 222)

Higher build numbers contain more bug fixes and performance improvements, but occasionally might introduce regressions.

## Managing Plugins Across Versions

Plugin compatibility is a major consideration when changing Minecraft versions:

### Plugin Version Matrix

Create a version compatibility matrix for your critical plugins:

| Plugin | MC 1.19.x | MC 1.20.x | MC 1.21.x | Notes |
|--------|-----------|-----------|-----------|-------|
| EssentialsX | ✓ | ✓ | ✓ | Very stable across versions |
| WorldEdit | ✓ | ✓ | ✓ | Version 7.2+ for 1.19+ |
| Dynmap | ✓ | ✓ | ✓ | Check for version-specific builds |
| MyCustomPlugin | ✓ | ✓ | ❌ | Incompatible with 1.21 |

### Plugin Management During Upgrades

1. Remove potentially incompatible plugins before upgrading
2. Start with essential plugins only, then add others gradually
3. Check plugin logs for compatibility issues
4. Wait for plugin updates if needed before upgrading

## Automated Version Management

### Using Watchtower for Automatic Updates

```yaml
# docker-compose.yml
version: '3'

services:
  papermc:
    image: lexfrei/papermc:1.21.5  # Pins to specific version
    # or image: lexfrei/papermc:1.21.5-20  # Pins to specific version and build
    container_name: minecraft-server
    # ... other configuration ...
    labels:
      - "com.centurylinklabs.watchtower.enable=true"
  
  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --schedule "0 3 * * *" --cleanup --label-enable
    restart: unless-stopped
```

### Using CI/CD Pipelines with Kubernetes

For Kubernetes deployments, create a CI/CD pipeline that:

1. Updates the image tag in your manifests
2. Performs a database backup
3. Applies the update
4. Verifies server health after update

Example GitLab CI/CD pipeline:

```yaml
stages:
  - backup
  - deploy
  - verify

variables:
  KUBE_NAMESPACE: minecraft
  SERVER_NAME: survival-server

backup:
  stage: backup
  script:
    - kubectl exec -n $KUBE_NAMESPACE deployment/$SERVER_NAME -- sh -c "cd /data && tar -czf /tmp/backup-$(date +%Y%m%d).tar.gz world*"
    - kubectl cp $KUBE_NAMESPACE/$SERVER_NAME:/tmp/backup-$(date +%Y%m%d).tar.gz ./backups/

deploy:
  stage: deploy
  script:
    - sed -i "s/image: lexfrei\/papermc:.*/image: lexfrei\/papermc:$NEW_VERSION/" kubernetes/deployment.yaml
    - kubectl apply -f kubernetes/deployment.yaml
  dependencies:
    - backup

verify:
  stage: verify
  script:
    - sleep 180  # Wait for server to start
    - kubectl exec -n $KUBE_NAMESPACE deployment/$SERVER_NAME -- sh -c "nc -z localhost 25565"
    - echo "Server upgrade complete and verified!"
  dependencies:
    - deploy
```

## Version Rollback Strategy

When an upgrade goes wrong, having a rollback strategy is crucial:

1. Keep the previous container image available
2. Maintain versioned backups before upgrades
3. Have a documented rollback procedure:

```bash
# Example rollback procedure
docker stop minecraft-server
docker rm minecraft-server

# Restore data
rm -rf /path/to/data/*
tar -xzf /path/to/backups/pre-upgrade-backup.tar.gz -C /path/to/data

# Start with previous version
docker run -d \
  --name minecraft-server \
  -p 25565:25565/tcp \
  -p 25565:25565/udp \
  -v /path/to/data:/data \
  lexfrei/papermc:1.20.4  # Roll back to previous version
```

## PaperMC vs Vanilla Minecraft Versions

PaperMC typically releases builds shortly after official Minecraft releases. When a new Minecraft version is released:

1. Wait for PaperMC to release a stable build for the new version
2. Monitor the [PaperMC website](https://papermc.io/downloads) and [GitHub](https://github.com/PaperMC/Paper) for updates
3. Check for the new version tag in the Docker image repository
4. Test the new version in a non-production environment first

## Security Considerations

When managing versions, consider security implications:

1. **Critical security fixes**: Prioritize upgrading when security vulnerabilities are patched
2. **Log4j vulnerabilities**: Newer versions include fixes for critical Log4j (CVE-2021-44228) vulnerabilities
3. **Plugin security**: Outdated plugins may contain security vulnerabilities

## Monitoring Version Changes

Stay informed about new Minecraft and PaperMC versions:

1. Follow the official Minecraft and PaperMC release announcements
2. Subscribe to Minecraft and PaperMC Discord servers for notifications
3. Join server admin communities to learn about issues with new versions
4. Set up automated monitoring for version changes:

```bash
#!/bin/bash
# Script to check for new PaperMC versions

latest_version=$(curl -s https://papermc.io/api/v2/projects/paper | jq -r '.versions[-1]')
current_version=$(docker inspect --format='{{.Config.Image}}' minecraft-server | cut -d':' -f2)

if [[ "$latest_version" != "$current_version" ]]; then
  echo "New version available: $latest_version (current: $current_version)"
  # Optionally: Send notification via email, Discord, etc.
fi
```

## Summary: Version Management Best Practices

1. **Use specific version tags** in production for stability
2. **Always backup before upgrading**
3. **Test upgrades** in a non-production environment
4. **Check plugin compatibility** before upgrading
5. **Use the `--forceUpgrade` flag** for major version upgrades
6. **Monitor logs carefully** during and after upgrades
7. **Have a rollback strategy** in case of issues
8. **Document your version history** and any issues encountered
