# Managing Plugins

PaperMC supports a wide variety of plugins that enhance gameplay, add features, or improve server administration. This guide explains how to install and manage plugins with this container.

## Installing Plugins

### Basic Plugin Installation

Installing plugins is straightforward:

1. Download the plugin JAR file from a trusted source (like [Modrinth](https://modrinth.com/plugins), [SpigotMC](https://www.spigotmc.org/resources/), or [PaperMC Forums](https://forums.papermc.io/))
2. Place the JAR file in the `/data/plugins` directory of your mounted volume
3. Restart the server to load the plugin

```bash
# Assuming your container is named 'minecraft-server' and your data volume is mounted
docker restart minecraft-server
```

### Auto-Updating Plugins

PaperMC supports automatically updating plugins placed in a special directory:

1. Place plugin JAR files in the `/data/plugins/update` directory
2. PaperMC will automatically move and update these plugins when the server starts

This feature is useful for plugins that are frequently updated and don't store configuration in their JAR files.

## Recommended Plugins

These plugins are known to work well with this container:

### Server Administration

- **[EssentialsX](https://essentialsx.net/)** - Core server commands and functionality
  - Features: Economy, spawn management, homes, warps, and many basic commands
  - Installation: Download `EssentialsX-[version].jar` and place in plugins folder
  - [Documentation](https://wiki.mc-ess.net/wiki/Main_Page)

- **[LuckPerms](https://luckperms.net/)** - Permission management
  - Features: Group-based permissions, prefix/suffix management, inheritance
  - Installation: Download `LuckPerms-Bukkit-[version].jar` and place in plugins folder
  - [Documentation](https://luckperms.net/wiki/Home)

- **[CoreProtect](https://modrinth.com/plugin/coreprotect)** - Block logging and rollback
  - Features: Rollback griefing, inspect who placed/broke blocks, logging
  - Installation: Download `CoreProtect-[version].jar` and place in plugins folder
  - [Documentation](https://docs.coreprotect.net/)

### World Management

- **[WorldEdit](https://enginehub.org/worldedit/)** - In-game world editing
  - Features: Edit large areas of blocks, copy/paste structures, generate terrain
  - Installation: Download `WorldEdit-Bukkit-[version].jar` and place in plugins folder
  - [Documentation](https://worldedit.enginehub.org/en/latest/)

- **[WorldGuard](https://enginehub.org/worldguard/)** - Area protection
  - Features: Create protected regions, custom flags, prevent griefing
  - Installation: Download `WorldGuard-Bukkit-[version].jar` and place in plugins folder
  - Dependencies: Requires WorldEdit
  - [Documentation](https://worldguard.enginehub.org/en/latest/)

### Web Maps

- **[Dynmap](https://dynmap.us/)** - Real-time web-based map
  - Features: Live web-based map of your server, custom markers, user chat
  - Installation: Download `Dynmap-[version].jar` and place in plugins folder
  - Additional configuration:
    - Expose port 8123: Add `-p 8123:8123/tcp` to your docker run command
    - Access the map at http://your-server-ip:8123/
  - [Documentation](https://github.com/webbukkit/dynmap/wiki)

### Performance and Optimization

- **[Spark](https://spark.lucko.me/)** - Performance profiling and monitoring
  - Features: CPU/memory profiling, lag source identification
  - Installation: Download `spark-[version].jar` and place in plugins folder
  - [Documentation](https://spark.lucko.me/docs/)

- **[Chunky](https://github.com/pop4959/Chunky)** - World pre-generator
  - Features: Pre-generate chunks to reduce lag during gameplay
  - Installation: Download `Chunky-[version].jar` and place in plugins folder
  - [Documentation](https://github.com/pop4959/Chunky/wiki)

## Plugin Configuration

Most plugins create their own configuration folders inside `/data/plugins`. After installing a plugin:

1. Start the server to generate default configuration files
2. Stop the server
3. Edit the configuration files in the plugin's directory
4. Restart the server to apply changes

## Plugin Compatibility

Most plugins designed for Paper, Spigot, or Bukkit should work with this container. However:

- Always use plugins that match your server version
- Some plugins may conflict with each other
- Performance impact varies by plugin; monitor your server after installing new plugins

### Finding Compatible Plugins

Check these resources to find plugins compatible with your server version:
- [Modrinth Plugins](https://modrinth.com/plugins)
- [SpigotMC Resources](https://www.spigotmc.org/resources/)
- [PaperMC Forums](https://forums.papermc.io/)
- [Hangar](https://hangar.papermc.io/)

## Troubleshooting Plugin Issues

If you encounter issues with plugins:

1. Check the server logs for error messages:
   ```bash
   docker logs minecraft-server
   ```

2. Try starting with minimal plugins to identify conflicts:
   - Temporarily move plugin JAR files out of the plugins directory
   - Restart the server
   - Add plugins back one by one, restarting each time

3. Verify that the plugin is compatible with your PaperMC version

4. Check for plugin updates - older plugins may not work with newer Minecraft versions

## Using Plugin Managers

For more advanced plugin management, consider using a plugin manager:

### Method 1: Installing a Plugin Manager

1. Install a plugin manager like [ServerUtils](https://www.spigotmc.org/resources/serverutils.106704/)
2. Use its interface to browse, install, and update plugins

### Method 2: Plugin Management with Kubernetes

If you're using Kubernetes, you can use the provided example to download plugins during initialization:

```yaml
initContainers:
  - name: plugin-downloader
    image: curlimages/curl:latest
    command:
      - /bin/sh
      - -c
      - |
        mkdir -p /plugins-temp
        # Example plugin downloads
        curl -L -o /plugins-temp/Dynmap-3.7-beta-5.jar https://dev.bukkit.org/projects/dynmap/files/latest
        curl -L -o /plugins-temp/EssentialsX-2.21.0.jar https://github.com/EssentialsX/Essentials/releases/download/2.21.0/EssentialsX-2.21.0.jar
        # Add more plugins as needed
    volumeMounts:
      - name: plugins-volume
        mountPath: /plugins-temp
```

See the [full Kubernetes example](Kubernetes#kubernetes-with-plugins) for details.

## External Resources

- [PaperMC Plugin API Documentation](https://docs.papermc.io/paper/dev/)
- [Bukkit Plugin Development Tutorial](https://bukkit.fandom.com/wiki/Plugin_Tutorial)
- [SpigotMC Plugin Development Resources](https://www.spigotmc.org/wiki/spigot-plugin-development/)
- [Modrinth Plugin Repository](https://modrinth.com/plugins)
