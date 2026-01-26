# Getting Started

This guide will help you get started with PCLink, whether you're installing it for the first time or setting it up for development.

## Installation

### Option 1: Install from Release (Recommended for Users)

Download the latest release for your platform from the [releases page](https://github.com/BYTEDz/PCLink/releases):

**Windows:**

- Download `PCLink-X.X.X-windows-x86_64-installer.exe`
- Run the installer and follow the setup wizard
- PCLink will be added to your Start Menu

**Linux (Debian/Ubuntu/Mint):**

```bash
# Download the .deb package
wget https://github.com/BYTEDz/PCLink/releases/download/vX.X.X/pclink_X.X.X_amd64.deb

# Install
sudo dpkg -i pclink_X.X.X_amd64.deb

# If you see "dependency problems", run this to fix them:
sudo apt-get install -f
```

**Linux (Fedora/RHEL/CentOS):**

```bash
# Download the .rpm package
wget https://github.com/BYTEDz/PCLink/releases/download/vX.X.X/pclink-X.X.X-1.x86_64.rpm

# Install (Recommended: Automatically handles dependencies)
sudo dnf install ./pclink-X.X.X-1.x86_64.rpm
```

#### 📦 Managing RPM Packages (Fedora)

**Updating or Reinstalling:**
If you try to install the _same_ version again, `dnf install` will do nothing. Use one of these methods instead:

1.  **Reinstall (Recommended):**

    ```bash
    sudo dnf reinstall ./pclink-X.X.X-1.x86_64.rpm
    ```

2.  **Force Update (Offline/No-Deps):**
    If you have internet issues or just want to overwrite the package immediately:
    ```bash
    sudo rpm -Uvh --replacepkgs ./pclink-X.X.X-1.x86_64.rpm
    ```

**Troubleshooting:**

- **Infinite Loading in GUI:** If you double-click the RPM file and the Software Center hangs indefinitely, it is likely waiting for a repository metadata refresh that is failing due to a slow or broken internet connection. **Solution:** Use the terminal commands above.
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

1. Generate a self-signed SSL certificate for secure communication
2. Create configuration files in your app data directory
3. Open the Web UI in your default browser at `https://localhost:38080`

**Note:** Your browser will show a security warning because of the self-signed certificate. This is normal and safe for local use. Click "Advanced" and proceed to the site.

### 3. Create Web UI Password

The Web UI will prompt you to create a password (minimum 8 characters). This password:

- Secures access to the Web UI dashboard
- Enables the mobile API and discovery service
- Is required for all future Web UI access

### 4. Pair Your Mobile Device

After setting up the password:

1. Navigate to the **Pairing** tab in the Web UI
2. A QR code will be displayed containing connection information
3. Open the PCLink mobile app on your phone
4. Scan the QR code with the app
5. A pairing request will appear in the Web UI
6. Click **Approve** to authorize the device

Your mobile device is now connected and can control your PC!

## Basic Usage

### Web UI Dashboard

Access the dashboard at `https://localhost:38080` to:

- **View server status** - Check if the API is running
- **Manage devices** - See connected devices and revoke access
- **Generate QR codes** - Pair new devices
- **View logs** - Monitor server activity
- **Configure settings** - Adjust server preferences

### System Tray

PCLink runs in your system tray with quick access to:

- **Open Web UI** - Launch the dashboard
- **Server Status** - See if the server is running
- **Start/Stop Server** - Control the API server
- **Settings** - Quick access to preferences
- **Exit** - Close PCLink

### Mobile App

Once paired, use the mobile app to:

- Control mouse and keyboard
- Browse and manage files
- View system information
- Control media playback
- Manage running processes
- Access terminal/shell
- Take screenshots
- Sync clipboard

## Configuration

### Server Settings

Configure PCLink through the Web UI Settings page:

- **Server Port** - Change the HTTPS port (default: 38080)
- **Auto-start** - Launch PCLink on system startup
- **Discovery Service** - Enable/disable network discovery
- **Shell Access** - Allow terminal access from mobile app

### Configuration Files

PCLink stores configuration in platform-specific locations:

**Windows:**

```
C:\Users\<username>\AppData\Local\PCLink\
```

**Linux:**

```
~/.local/share/PCLink/
```

**macOS:**

```
~/Library/Application Support/PCLink/
```

### Linux specific notes

- **GNOME Desktop**: GNOME does not support system tray icons out of the box. Install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension to see the PCLink tray icon.
- **Wayland**: PCLink supports screenshots and clipboard on Wayland via `gnome-screenshot` and `wl-clipboard`. These are automatically installed by the Fedora RPM.
- **X11**: For full remote mouse and keyboard control on Linux, an X11-based session (like Cinnamon, XFCE, or GNOME on Xorg) is currently recommended.

Files include:

- `config.json` - Server settings
- `devices.db` - Paired devices database
- `cert.pem` / `key.pem` - SSL certificates
- `api_key.txt` - Main API key
- `pclink.log` - Application logs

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

1. Check that PCLink is running (look for tray icon)
2. Verify the port in Settings (default: 38080)
3. Try `https://localhost:38080` (note the `https://`)
4. Check firewall settings

### Mobile App Cannot Connect

1. Ensure both devices are on the same network
2. Check that the server is running (Web UI shows "Running")
3. Verify firewall allows incoming connections on port 38080
4. Try re-pairing the device with a new QR code

### Certificate Warnings

Self-signed certificates will trigger browser warnings. This is normal for local development. To proceed:

1. Click "Advanced" or "Show Details"
2. Click "Proceed to localhost" or "Accept Risk"

For production use, consider using a proper certificate.

### 🛡️ Security & Antivirus alerts

Because PCLink includes powerful features like remote shell access, mouse/keyboard simulation, and a dynamic extension system, it can occasionally be flagged by **Heuristic** (AI-based) Antivirus scanners (e.g., `Wacatac.B!ml` in Windows Defender).

**These are False Positives.** PCLink is fully Open Source and contains no malicious code. To resolve this:

1. **Use the Installer:** We recommend the `.exe` installer (InnoSetup) over the raw one-file executable, as it is much less prone to false flags.
2. **Allow-list:** If your AV blocks the app, you can manually add the `PCLink.exe` file to your Antivirus exclusion list.
3. **Verify:** Check the latest release's VirusTotal scan result (accessible via the badge in our main README).

### Port Already in Use

If port 38080 is already in use:

1. Open Web UI Settings
2. Change the server port to another value (e.g., 38081)
3. Restart the server
4. Update mobile app connection settings

### 🛡️ Extensions Safe Mode

PCLink includes a crash recovery system called **Safe Mode**. If the server crashes during startup three times in a row (usually due to a buggy extension), it will automatically disable the extension system to allow the server to start successfully.

**Signs of Safe Mode:**

- You see the message `"Safe Mode Active: Extensions disabled due to repeated crashes"` in the logs.
- The "Extensions" screen in the mobile app shows the system as disabled.

**How to Reset Safe Mode:**

1.  Identify and remove the problematic extension from the `extensions/` folder.
2.  Go to the PCLink Web UI → **Settings**.
3.  Re-enable the **Enable extension system** toggle.
4.  Restart the PCLink server.
5.  If the server starts successfully and doesn't crash, the crash counter will reset automatically.

## Next Steps

- Read the [Server Architecture](Server-Architecture) to understand how PCLink works
- Explore the [API Endpoints](API-Endpoints) for available functionality
- Check out [Building and Development](Building-and-Development) if you want to contribute
- See [Contributing](Contributing) for guidelines on submitting changes

## Getting Help

- **Issues**: Report bugs on [GitHub Issues](https://github.com/BYTEDz/PCLink/issues)
- **Documentation**: Browse this wiki for detailed information
- **Contact**: Email support@bytedz.com for support

---

Welcome to PCLink! 🎉
