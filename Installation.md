# Installation Guide

This guide covers installing Conceal Node Guardian on all supported platforms.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Platform-Specific Instructions](#platform-specific-instructions)
  - [Windows](#windows)
  - [Ubuntu 22.04 / 24.04 / 26.04](#ubuntu-2204--2404--2604)
  - [macOS](#macos)
- [Post-Installation Setup](#post-installation-setup)
- [Next Steps](#next-steps)

## Prerequisites

- **Node.js (source installs only)**: Version **22.23.4** or higher — required when running from source (`node index.js`); enforced by `package.json` `engines` and a startup check. The prebuilt `guardian-linux64` SEA binary is self-contained (embeds its own Node.js runtime) and needs no Node.js installation on the host (glibc only: Ubuntu 22.04 / 24.04 / 26.04 as shipped)
- **Operating System**: Windows 10+, Ubuntu 22.04+, Ubuntu 24.04+, Ubuntu 26.04+, or macOS 10.15+
- **Memory**: Minimum 2GB RAM (4GB recommended)
- **Storage**: 10GB free space

## Platform-Specific Instructions

### Windows

#### Node.js Method
##### Prerequisites
- **Node.js**: Version 22.23.4 or higher

1. **Install Node.js**
   - Download Node.js 22.x LTS from [nodejs.org](https://nodejs.org/) (22.23.4+)
   - Run the installer
   - Verify installation: `node --version`

2. **Clone and Install**
   ```cmd
   git clone https://github.com/ConcealNetwork/conceal-guardian.git
   cd conceal-guardian
   npm install
   ```

3. **Run Setup**
   ```cmd
   node index.js --setup
   ```

4. **Start Guardian**
   ```cmd
   node index.js
   ```

#### Precompiled Binary Method
1. **Download and Extract**
   - Download `guardian-win64.zip` from [releases](https://github.com/ConcealNetwork/conceal-guardian/releases)
   - **Important**: Right-click the zip file → Properties → Security → Unblock
   - Extract to preferred location

2. **Run Setup**
   ```cmd
   guardian-win64.exe --setup
   ```

3. **Start Guardian**
   ```cmd
   guardian-win64.exe
   ```

### Ubuntu 22.04 / 24.04 / 26.04

Pick the release archive that matches your OS (examples use `22`; substitute `24` or `26`):

- `guardian-linux64-ubuntu-22.tar.gz`
- `guardian-linux64-ubuntu-24.tar.gz`
- `guardian-linux64-ubuntu-26.tar.gz`

#### Node.js Method
1. **Install Node.js 22.23.4+**
   ```bash
   # nvm (recommended)
   nvm install 22.23.4

   # or NodeSource
   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
   sudo apt-get install -y nodejs
   node --version   # must be >= 22.23.4
   ```

2. **Clone and Install**
   ```bash
   git clone https://github.com/ConcealNetwork/conceal-guardian.git
   cd conceal-guardian
   npm install
   ```

3. **Run Setup**
   ```bash
   node index.js --setup
   ```

4. **Start Guardian**
   ```bash
   node index.js
   ```

#### Precompiled Binary Method
1. **Download and Extract** (example: Ubuntu 22.04; change `22` → `24` or `26` as needed)
   ```bash
   wget https://github.com/ConcealNetwork/conceal-guardian/releases/download/v0.7.10/guardian-linux64-ubuntu-22.tar.gz
   tar -xzf guardian-linux64-ubuntu-22.tar.gz
   cd guardian-linux64-ubuntu-22
   ```

2. **Run Setup**
   ```bash
   ./guardian-linux64 --setup
   ```

3. **Start Guardian**
   ```bash
   ./guardian-linux64
   ```

> The SEA binary embeds Node.js — no separate Node.js install is required for the binary method.

### macOS

#### Node.js Method (Recommended)
1. **Install Node.js**
   ```bash
   # Using Homebrew / nvm — ensure 22.23.4+
   brew install node@22
   # or: nvm install 22.23.4

   # Or download from nodejs.org
   ```

2. **Clone and Install**
   ```bash
   git clone https://github.com/ConcealNetwork/conceal-guardian.git
   cd conceal-guardian
   npm install
   ```

3. **Run Setup**
   ```bash
   node index.js --setup
   ```

4. **Start Guardian**
   ```bash
   node index.js
   ```


## Post-Installation Setup

### Configuration

The setup process will ask you several questions:

- **Daemon Path**: Path to `conceal-daemon` (legacy name `conceald` is still accepted; leave empty for auto-download / auto-detect)
- **Node Name**: Public name for your node
- **Fee-based Node**: Whether to run as a fee-based remote node
- **Fee Address**: CCX address for fee collection (if applicable)
- **External Access**: Whether the node should be accessible from the internet
- **Auto Update**: Enable automatic daemon updates
- **Pool Registration**: Register with the Conceal network pool
- **Notifications**: Configure Discord and email notifications

With an empty daemon path, Guardian looks next to itself for `conceal-daemon`, then legacy `conceald`, then for `conceal-daemon` in `/usr/bin` and on `PATH`. A set path is used as given. Packaged binaries under `/usr/bin` are started in place and are not overwritten by Guardian downloads.

### Configuration File Location

- config.json

### Basic Configuration Example

```json
{
  "node": {
    "path": "",
    "port": 16000,
    "name": "MyNode",
    "bindAddr": "127.0.0.1",
    "feeAddr": "",
    "autoUpdate": true,
    "args": [
      "--enable-blockchain-indexes",
      "--enable-autosave"
    ]
  },
  "api": {
    "port": 8080,
    "bindAddr": "127.0.0.1"
  },
  "pool": {
    "notify": {
      "url": "https://explorer.conceal.network/pool/update",
      "interval": 60
    }
  }
}
```

### Verification

1. **Check Guardian Status**
   ```bash
   # Node.js method
   ps aux | grep "node index.js"

   # Binary method
   sudo systemctl status ccx-guardian
   ```

2. **Check Logs**
   ```bash
   # Node.js method
   tail -f ~/.local/share/ccxNodeGuard/debug.log

   # Binary method
   sudo journalctl -u ccx-guardian -f
   ```

3. **Test API**
   ```bash
   curl http://localhost:8080/getInfo
   ```

## Next Steps

- **[Usage Guide](Usage)** - Learn how to manage and monitor your guardian
- **[Troubleshooting](Troubleshooting)** - Solve common issues
