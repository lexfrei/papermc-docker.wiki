# Contributing Guide

We welcome contributions to both the PaperMC Docker image and this documentation! This guide will help you get started with the contribution process.

## Ways to Contribute

There are several ways you can contribute to this project:

- **Code improvements**: Enhancing the Dockerfile, scripts, or build process
- **Documentation**: Adding to or improving this wiki
- **Bug reports**: Identifying and reporting issues
- **Feature requests**: Suggesting new features or improvements
- **Examples**: Sharing deployment examples or configurations
- **Testing**: Verifying compatibility with different environments and configurations

## Getting Started

### Prerequisites

To contribute to the code, you'll need:

- Basic knowledge of Docker and containerization
- Git installed on your system
- A GitHub account
- Familiarity with PaperMC and Minecraft servers (for relevant contributions)

### Setting Up Your Development Environment

1. Fork the repository on GitHub
2. Clone your fork to your local machine:
   ```bash
   git clone https://github.com/YOUR-USERNAME/papermc-docker.git
   cd papermc-docker
   ```

3. Add the upstream repository as a remote:
   ```bash
   git remote add upstream https://github.com/lexfrei/papermc-docker.git
   ```

## Making Changes

### Code Contributions

1. Create a new branch for your feature or bug fix:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-you-are-fixing
   ```

2. Make your changes to the code

3. Test your changes:
   ```bash
   # Build the image locally
   docker build -t papermc-test .
   
   # Run a test container
   docker run -d \
     --name minecraft-test \
     -p 25566:25565 \
     -v /path/to/test-data:/data \
     papermc-test
   
   # Verify the server starts and functions correctly
   docker logs -f minecraft-test
   ```

4. Commit your changes with clear, descriptive commit messages:
   ```bash
   git commit -am "Add feature: your feature description"
   ```

### Documentation Contributions

For wiki contributions:

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/lexfrei/papermc-docker.wiki.git
   ```

2. Create or edit markdown files in the wiki repository

3. Commit and push your changes to your fork

## Pull Request Process

1. Push your changes to your fork:
   ```bash
   git push origin your-branch-name
   ```

2. Go to the GitHub website and create a pull request from your fork to the main repository

3. In your pull request description:
   - Clearly describe what your changes do
   - Reference any relevant issues using the `#issue-number` format
   - Include screenshots if applicable (for UI changes)
   - Explain how you tested your changes

4. Wait for maintainers to review your pull request

5. Address any feedback or requested changes

6. Once approved, your changes will be merged!

## Code Style Guidelines

### Dockerfile Best Practices

- Use multi-stage builds when appropriate
- Minimize the number of layers
- Group related commands in a single RUN instruction
- Use explicit versions for base images
- Include proper labels and documentation
- Follow security best practices (run as non-root, etc.)

### Shell Scripts

- Include shebang line: `#!/bin/sh` or `#!/bin/bash`
- Add comments explaining complex logic
- Use shellcheck to validate scripts
- Make scripts executable (`chmod +x`)
- Use safe shell options: `set -eo pipefail`

### Commit Messages

- Use imperative mood ("Add feature" not "Added feature")
- Keep the first line under 72 characters
- Reference issues when applicable
- Separate subject from body with a blank line
- Use the body to explain what and why, not how

## Bug Reports and Feature Requests

### Reporting a Bug

1. Check if the bug has already been reported
2. Use the bug report template if available
3. Include detailed steps to reproduce the issue
4. Provide your environment details (Docker version, host OS, etc.)
5. Include logs and error messages
6. If possible, suggest a fix or workaround

### Requesting a Feature

1. Check if the feature has already been requested
2. Use the feature request template if available
3. Clearly describe the feature and its use case
4. Explain how this feature would benefit the project
5. If possible, suggest an implementation approach

## Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Focus on the issue, not the person
- Accept constructive criticism gracefully
- Be patient with new contributors
- Help create a welcoming environment for everyone

### Communication Channels

- GitHub Issues: For bug reports and feature requests
- Pull Requests: For code and documentation contributions
- Wiki Discussions: For documentation planning and improvements

## Testing Guidelines

When contributing code, please ensure:

1. Your changes don't break existing functionality
2. The server starts correctly with your changes
3. For significant changes, test across different Docker environments

## Release Process

Our release process follows these general steps:

1. Code changes are merged into the main branch
2. CI/CD pipeline builds and tests the image
3. New image is pushed to Docker Hub with appropriate tags
4. Release notes are updated if necessary

## Documentation Style Guide

When contributing to the wiki:

1. Use Markdown formatting consistently
2. Keep a clear and concise writing style
3. Include code examples where helpful
4. Use relative links for cross-referencing other wiki pages
5. Organize content logically with appropriate headings
6. Include screenshots or diagrams for complex topics

## Legal Aspects

By contributing to this project, you agree that:

1. Your contributions are submitted under the project's license
2. You have the right to submit the code/content under this license
3. You will respect the intellectual property rights of others

Thank you for contributing to the PaperMC Docker project!
