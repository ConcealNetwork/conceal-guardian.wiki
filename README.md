# Conceal Node Guardian Documentation

Welcome to the comprehensive documentation for Conceal Node Guardian. This wiki provides detailed guides for installation, configuration, usage, troubleshooting, and security.

## Documentation Structure

### 📚 **Main Guides**

- **[Home](Home)** - Overview and quick start guide
- **[Installation](Installation)** - Complete installation guide
- **[Usage](Usage)** - How to use and manage the guardian
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### 🚀 **Quick Start**

1. **Installation**: Follow the [Installation Guide](Installation) for your platform
2. **Configuration**: Use the [Configuration Guide](Configuration) to set up your node
3. **Usage**: Learn how to manage your guardian with the [Usage Guide](Usage)
4. **Troubleshooting**: Check the [Troubleshooting Guide](Troubleshooting) if you encounter issues

### 📋 **Platform Support**

- **Windows**: Complete support with precompiled binaries
- **Ubuntu 22.04**: Full support with systemd service (SEA binary)
- **Ubuntu 24.04**: Full support with systemd service (SEA binary)
- **Ubuntu 26.04**: Full support with systemd service (SEA binary)
- **macOS**: Support for development and testing (from source)

### 🔧 **Key Features**

- **Automatic Daemon Management**: Monitors and restarts `conceal-daemon` (legacy `conceald` still accepted)
- **Packaged daemon support**: Empty `node.path` can start `/usr/bin` / `PATH` `conceal-daemon`
- **Pool Integration**: Connects to the Conceal network pool
- **Notification System**: Discord and email alerts
- **Web API**: Real-time node status and monitoring
- **Security Features**: TOCTOU protection, input sanitization, CodeQL compliance

### 🛡️ **Release Highlights**

- **v0.7.10**:
  - Dual-name daemon support (`conceal-daemon` preferred; `conceald` fallback)
  - Daemon log lookup from Core data directory first
  - Node.js **22.23.4+** required for source installs
  - SEA prebuilds for Ubuntu 22 / 24 / 26
- **v0.7.5 Security Improvements**:
  - CodeQL compliance (fixed unsafe-jquery-plugin and file-operation-race)
  - Atomic file operations with retry mechanisms
  - Comprehensive input sanitization
  - Enhanced URL validation
  - Improved daemon shutdown logic

### 📖 **Documentation Sections**

#### **Getting Started**
- [Home](Home) - Overview and architecture
- [Installation](Installation) - Step-by-step installation
- [Configuration](Configuration) - Setup and configuration

#### **Usage & Management**
- [Usage](Usage) - Daily operations and monitoring
- [Troubleshooting](Troubleshooting) - Problem solving

### 🔍 **Finding Information**

**By Topic:**
Configuration

**By Platform:**
- **Windows**: [Installation](Installation) → Windows section
- **Linux**: [Installation](Installation) → Ubuntu sections
- **macOS**: [Installation](Installation) → macOS section

### 📞 **Getting Help**

1. **Check Documentation**: Search this wiki for your issue
2. **Troubleshooting**: Review the [Troubleshooting Guide](Troubleshooting)
3. **Community Support**: Join the [Conceal Network Discord](https://discord.gg/conceal)
4. **GitHub Issues**: Report bugs on [GitHub](https://github.com/ConcealNetwork/conceal-guardian/issues)


*For the latest updates, check the [GitHub repository](https://github.com/ConcealNetwork/conceal-guardian) and [releases page](https://github.com/ConcealNetwork/conceal-guardian/releases).*
