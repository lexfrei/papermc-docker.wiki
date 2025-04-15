# PaperMC Docker Wiki

Welcome to the PaperMC Docker image wiki! This wiki provides detailed documentation on how to use the lightweight, optimized Docker image for running PaperMC Minecraft servers.

## Quick Navigation

- [Getting Started](Getting-Started) - Basic setup and usage instructions
- [Docker Examples](Docker-Examples) - Vanilla Docker command examples
- [Configuration](Configuration) - Detailed configuration options
- [Plugins](Plugins) - Installing and managing plugins
- [Deployment](Deployment) - Deployment guides for different environments
  - [Docker Compose](Docker-Compose)
  - [Kubernetes](Kubernetes)
- [Performance Tuning](Performance-Tuning) - Tips for optimizing performance
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Backups and Data Management](Backups-and-Data-Management) - Backup strategies and data handling
- [Version Management](Version-Management) - Managing Minecraft and PaperMC versions
- [Frequently Asked Questions](FAQ) - Common questions and answers

## Features

- Based on Eclipse Temurin 21 JRE
- Automatically updated daily with the latest Paper builds
- Optimized with [Aikar's flags](https://docs.papermc.io/paper/aikars-flags)
- Simple socket-based health checks
- Plugin installation support
- Multi-architecture support (amd64, arm64)
- Minimal image size with optimized configuration
- Security-focused: runs as non-root user (UID 9001)

## Available Tags

- `latest` - Points to the newest Minecraft version
- `<version>` - Specific Minecraft version (e.g., `1.21.5`), which points to the same image as `<version>-<build>`
- `<version>-<build>` - Specific Minecraft version and Paper build (e.g., `1.21.5-20`)

Example of tag relationships:
- `latest` → `<newest-version>` → `<newest-version>-<build>` (all point to the same image)
- `<older-version>` → `<older-version>-<build>` (both point to the same image)

> **Recommendation**: Use `latest` tag for testing, but switch to a specific version-build tag (e.g., `<version>-<build>`) for production environments to ensure stability.

## Supported Minecraft Versions

This image automatically builds the latest three minor versions within the current major version daily. For example:

- Latest minor version
- Second most recent minor version
- Third most recent minor version

Only the three most recent minor versions are maintained, not all versions within a major release range. As new minor versions are released, older ones are removed from active maintenance.

To find the latest available tags, check [Docker Hub](https://hub.docker.com/r/lexfrei/papermc/tags).

## Contributing

Contributions to the project and this documentation are welcome! See the [Contributing](Contributing) page for guidelines.

## License

This project is licensed under the BSD License - see the LICENSE file for details.
