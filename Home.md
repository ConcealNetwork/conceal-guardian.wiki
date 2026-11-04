# Conceal Node Guardian Wiki

Welcome to the Conceal Node Guardian Wiki! This comprehensive guide will help you understand, install, configure, and troubleshoot the Conceal Node Guardian.

## What is Conceal Node Guardian?

Conceal Node Guardian is a robust monitoring and management system for Conceal Network nodes. It provides:

- **Automatic Daemon Management**: Monitors and restarts the `conceal-daemon` daemon when needed (legacy name `conceald` is still accepted)
- **Error Detection & Recovery**: Catches daemon errors and automatically restarts the process
- **Pool Integration**: Connects to the Conceal network pool for infrastructure monitoring
- **Notification System**: Sends alerts via Discord webhooks and email
- **Web API**: Provides real-time node status information
- **Security Features**: Implements secure file operations and input sanitization
- **Cross-Platform Support**: Works on Windows, Linux (Ubuntu 22/24/26), and macOS

## Quick Start

1. **[Installation Guide](Installation)** - Get started with installation
2. **[Configuration](Configuration)** - Learn how to configure the guardian
3. **[Usage Guide](Usage)** - Understand how to run and manage the guardian
4. **[Troubleshooting](Troubleshooting)** - Solve common issues

## Advanced Guides

- **[HTTPS Setup](HOW-TO_HTTPS)** - Set up HTTPS access for your node
- **[SSL Certificate Setup](HOW-TO_self-issue-SSL-certificate)** - Self-issue SSL certificates

## Key Features

### 🔄 **Automatic Process Management**
- Monitors daemon health and performance
- Automatic restart on failures
- Graceful shutdown handling
- Process recovery mechanisms

### 🌐 **Pool Integration**
- Automatic registration with Conceal network pool
- Real-time status reporting
- Geolocation data collection
- Fee-based node support

### 🔔 **Notification System**
- Discord webhook integration
- Email notifications
- Configurable alert thresholds
- Error tracking and reporting

### 🛡️ **Security Features**
- Secure file operations (TOCTOU protection)
- Input sanitization and validation
- CodeQL compliance
- Bootstrap security updates

### 📊 **Monitoring & API**
- Real-time node status
- Blockchain data monitoring
- Web-based dashboard
- RESTful API endpoints

## Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Guardian      │    │   Conceal       │    │   Pool Service  │
│   Process       │◄──►│   Daemon        │    │   (Optional)    │
│                 │    │ (conceal-daemon)│    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web API       │    │   RPC           │    │   Notification  │
│   Server        │    │   Communication │    │   System        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Recent Updates

### v0.7.10
- **Daemon naming**: Prefers `conceal-daemon` / `conceal-daemon.exe` (Conceal Core >= 6.7.6); keeps legacy `conceald` / `conceald.exe` when the new name is absent
- **Packaged binary lookup**: With an empty `node.path`, also starts a packaged `conceal-daemon` from `/usr/bin` or `PATH`
- **Daemon logs**: Reads the daemon log from the Core data directory (`~/.conceal`, `%APPDATA%\conceal`, or `~/Library/Application Support/conceal`) first, then falls back beside the binary
- **Node.js (source installs)**: Requires Node.js **22.23.4** or higher (`engines` + startup check)
- **Prebuilt SEA binaries**: Self-contained (embedded Node.js runtime); host needs matching glibc — builds for Ubuntu 22.04, 24.04, and 26.04

### v0.7.5 Security Improvements
- **CodeQL Compliance**: Fixed unsafe-jquery-plugin and file operation race conditions
- **Enhanced File Operations**: Atomic file creation with retry mechanisms
- **Input Sanitization**: Comprehensive data validation and sanitization
- **Daemon Management**: Improved graceful shutdown with safety measures
- **Pool Notifications**: Enhanced URL validation and data sanitization

## Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/ConcealNetwork/conceal-guardian/issues)
- **Discord**: Join the [Conceal Network Discord](https://discord.gg/conceal) for community support
- **Documentation**: This wiki contains comprehensive guides and troubleshooting information

## Contributing

We welcome contributions! Please see our [Contributing Guide](Contributing) for details on how to submit pull requests, report issues, and contribute to the project.

---

*Last updated: November 2026 (Guardian 0.7.10)*
