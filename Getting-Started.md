# Getting Started

This guide will help you get started with PCLink, whether you're installing it for the first time or setting it up for development.

## Installation

### Option 1: Install from Release (Recommended for Users)

Download the latest release for your platform from the [releases page](https://github.com/BYTEDz/PCLink/releases):

**Windows:**

- Download `PCLink-X.X.X-windows-x86_64-installer.exe`
- Run the installer and follow the setup wizard
- PCLink will be added to your Start Menu

**Linux (Automated Installer - Recommended):**

The fastest way to install PCLink on any supported Linux distribution is using our automated script:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/BYTEDz/PCLink/main/install.sh)
```

**Linux (Manual Package Installation):**

- **Debian/Ubuntu/Mint**: Download and install the `.deb` package using `sudo dpkg -i`.
- **Fedora/RHEL/CentOS**: Download and install the `.rpm` package using `sudo dnf install`.

#### 📦 Managing RPM Packages (Fedora)

**Updating or Reinstalling:**
If you try to install the _same_ version again, `dnf install` will do nothing. Use one of these methods instead:

1.  **Reinstall (Recommended):**
    ```bash
    sudo dnf reinstall ./pclink-X.X.X-1.x86_64.rpm
    ```

2.  **Force Update (Offline/No-Deps):**
    ```bash
    sudo rpm -Uvh --replacepkgs ./pclink-X.X.X-1.x86_64.rpm
    ```

**Troubleshooting:**
- **Infinite Loading in GUI:** If you double-click the RPM file and the Software Center hangs, use the terminal commands above.
- **"Bad Interpreter" error:** Ensure you are using PCLink v3.1.0+, which fixes compatibility issues with script line endings.

#### ⚠️ Upgrading from v2.3.0 or earlier (Linux Only)

If you have PCLink v2.3.0 or earlier installed, you **must** uninstall it before upgrading due to changes in the packaging system:

```bash
# Download and run the force purge script
wget https://raw.githubusercontent.com/BYTEDz/PCLink/main/force-purge-pclink.sh
chmod +x force-purge-pclink.sh
sudo ./force-purge-pclink.sh
```

### Option 2: Install from PyPI

```bash
pip install pclink
```

### Option 3: Install from Source (For Developers)

```bash
# Clone the repository
git clone https://github.com/BYTEDz/PCLink.git
cd pclink

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install in development mode
pip install -e ".[dev]"
```

## First Run

### 1. Launch PCLink

**From Installed Application:**
- Windows: Search for "PCLink" in Start Menu
- Linux: Run `pclink` from terminal or find it in your application menu

**From Source:**
```bash
python -m pclink
```

### 2. Initial Setup

On first launch, PCLink will:
1. Generate a self-signed SSL certificate for secure communication.
2. Create configuration files in your app data directory.
3. Open the Web UI in your default browser at `https://localhost:38080`.

**Note:** Your browser will show a security warning because of the self-signed certificate. This is normal and safe for local use. Click "Advanced" and proceed to the site.

### 3. Create Web UI Password

The Web UI will prompt you to create a password (minimum 8 characters). This password:
- Secures access to the Web UI dashboard.
- Enables the mobile API and discovery service.
- Is required for all future Web UI access.

### 4. Pair Your Mobile Device

After setting up the password:
1. Navigate to the **Pairing** tab in the Web UI.
2. A QR code will be displayed containing connection information.
3. Open the PCLink mobile app on your phone and scan the QR code.
4. A pairing request will appear in the Web UI; click **Approve** to authorize the device.

Your mobile device is now connected and can control your PC!

## Basic Usage

### Web UI Dashboard
Access the dashboard at `https://localhost:38080` to:
- **View server status** - Check if the API is running.
- **Manage devices** - See connected devices, assign roles, and revoke access.
- **Generate QR codes** - Pair new devices.
- **Manage Share Links** - Create and revoke secure file-sharing tokens.
- **Control Macros** - Create and run automated task chains.
- **Desktop Streaming** - View a real-time preview of your host screen.
- **View logs** - Monitor server activity.
- **Configure settings** - Adjust server preferences and global service toggles.
- **Access Guide** - View quick-start CLI commands and tips.

### System Tray
PCLink runs in your system tray with quick access to:
- **Open Web UI** - Launch the dashboard.
- **Server Status** - See if the server is running.
- **Start/Stop Server** - Control the API server.
- **Settings** - Quick access to preferences.
- **Exit** - Close PCLink.

### Mobile App
Once paired, use the mobile app to:
- Control mouse and keyboard.
- Browse and manage files (including phone storage).
- View system information and diagnostics.
- Control media playback.
- Manage running processes.
- Access terminal/shell.
- Take screenshots and sync clipboard.
- Use custom macros for automation.

## Configuration

### Server Settings
Configure PCLink through the Web UI Settings page:
- **Server Port** - Change the HTTPS port (default: 38080).
- **Auto-start** - Launch PCLink on system startup.
- **Discovery Service** - Enable/disable network discovery.
- **Global Service Toggles** - Enable or disable specific features (e.g., Terminal, File Browser) for all devices.

### Configuration Files
PCLink stores configuration in platform-specific locations:

**Windows:** `C:\Users\<username>\AppData\Local\PCLink\`
**Linux:** `~/.local/share/PCLink/`
**macOS:** `~/Library/Application Support/PCLink/`

Files include:
- `config.json` - Server settings.
- `devices.db` - Paired devices database.
- `cert.pem` / `key.pem` - SSL certificates.
- `pclink.log` - Application logs.

### Linux specific notes
- **GNOME Desktop**: Install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension to see the tray icon.
- **Wayland**: PCLink supports screenshots and clipboard on Wayland via `gnome-screenshot` and `wl-clipboard`.
- **X11**: For full remote mouse and keyboard control on Linux, an X11-based session is currently recommended.

## Command Line Options

```bash
# Run in GUI mode (default)
python -m pclink

# Run in headless/background mode
python -m pclink --startup

# Show help
python -m pclink --help
```

## Troubleshooting

### Cannot Access Web UI
1. Check that PCLink is running (look for tray icon).
2. Verify the port in Settings (default: 38080).
3. Try `https://localhost:38080` (note the `https://`).
4. Check firewall settings.

### Mobile App Cannot Connect
1. Ensure both devices are on the same network.
2. Check that the server is running (Web UI shows "Running").
3. Verify firewall allows incoming connections on port 38080.
4. Try re-pairing the device with a new QR code.

### Certificate Warnings
Self-signed certificates will trigger browser warnings. This is normal for local use. Click "Advanced" and "Proceed to localhost".

### 🛡️ Security & Antivirus alerts
Because PCLink includes powerful features like remote shell access and mouse/keyboard simulation, it can occasionally be flagged by heuristic Antivirus scanners. **These are False Positives.** PCLink is fully Open Source. To resolve this, use the official installer or add `PCLink.exe` to your exclusion list.

### Port Already in Use
If port 38080 is already in use, change the server port in the Web UI Settings and restart the server.

### 🛡️ Extensions Safe Mode
If the server crashes during startup three times in a row, it will automatically disable the extension system.
**How to Reset:** Remove the problematic extension, go to Web UI → Settings, re-enable the extension system, and restart the server.

## Next Steps
- Read the [Server Architecture](Server-Architecture) to understand how PCLink works.
- Explore the [API Endpoints](API-Endpoints) for available functionality.
- Check out [Building and Development](Building-and-Development) if you want to contribute.
- See [Contributing](Contributing) for guidelines on submitting changes.

## Getting Help
- **Issues**: Report bugs on [GitHub Issues](https://github.com/BYTEDz/PCLink/issues).
- **Documentation**: Browse this wiki for detailed information.
- **Contact**: Email support@bytedz.com for support.

---

Welcome to PCLink! 🎉
