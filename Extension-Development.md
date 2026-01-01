# 🔌 PCLink Extension Development Guide

PClink Extensions allow you to add new features to the ecosystem without modifying the core server. They can expose REST APIs, serve Web UIs to the mobile app, and interact with the host system.

---

## 🏗️ Core Architecture
Each extension is a self-contained directory that lives in the `extensions/` folder. At a minimum, every extension requires two files:
1.  **`extension.yaml`**: The manifest (metadata).
2.  **`extension.py`**: The Python logic.

### Folder Structure
```text
my-extension/
├── extension.yaml       # Metadata & Config
├── extension.py         # Entry point (Python)
├── templates/           # Web UI files (HTML)
│   └── index.html
├── static/              # Assets (JS, CSS, Images)
└── lib/                 # Bundled Python dependencies
```

---

## 📚 Available Libraries

PCLink ships with the following libraries. **You do NOT need to bundle these in your `lib/` folder** - just import them directly.

### Core Libraries (All Platforms)

| Library | Version | Use Case |
|---------|---------|----------|
| `fastapi` | ≥0.95.0 | API routing (used via `self.router`) |
| `pydantic` | ≥2.0 | Data validation and serialization |
| `websockets` | ≥12.0 | WebSocket connections |
| `psutil` | ≥5.9.0 | System info (CPU, memory, disk, processes) |
| `pyperclip` | ≥1.8.2 | Clipboard read/write |
| `mss` | ≥9.0.0 | Fast screenshot capture |
| `keyboard` | ≥0.13.5 | Keyboard input and hotkeys |
| `requests` | ≥2.31.0 | HTTP client for external APIs |
| `cryptography` | ≥41.0.0 | Encryption, hashing, certificates |
| `pyautogui` | ≥0.9.54 | Mouse/keyboard automation |
| `pynput` | ≥1.7.6 | Input monitoring |
| `PyYAML` | ≥6.0.0 | YAML parsing |
| `qrcode` | ≥7.3 | QR code generation |
| `aiofiles` | ≥23.0.0 | Async file operations |
| `Pillow` | ≥9.0.0 | Image processing |
| `python-multipart` | ≥0.0.9 | File upload handling |

### Windows-Only Libraries

| Library | Version | Use Case |
|---------|---------|----------|
| `pycaw` | ≥20230330 | Audio session/volume control |
| `pywin32` | ≥306 | Windows API access |
| `comtypes` | ≥1.2.0 | COM interface for Windows |
| `winsdk` | ≥1.0.0b9 | Windows SDK bindings (notifications, etc.) |

> ⚠️ **Important**: Only bundle libraries in `lib/` that are **not** listed above. Bundling duplicates can cause import conflicts.

---

## 🚀 Step 1: The Manifest (`extension.yaml`)
Define your extension's identity and requirements.

```yaml
name: quick-notes              # Unique ID (kebab-case)
display_name: "Quick Notes"     # Human readable name
version: "1.0.0"               # Semantic version
author: "PCLink Team"          # Your Name/Organization
description: "Briefly explain what this does."
entry_point: "extension.py"    # Entry Python file
ui_entry: "templates/index.html" # Entry point for Web UI
pclink_version: ">=3.1.0"      # Minimum PCLink server version
icon: "icon.png"               # Optional: Path to custom icon
supported_platforms:           # OS Compatibility
  - windows
  - linux
  - macos
permissions:                   # Requested capabilities
  - storage
```

### Supported Platforms
The `supported_platforms` field is crucial. It tells the PCLink app where your extension can run.
- `windows`: Desktop Windows (Default)
- `linux`: Desktop Linux (Ubuntu, Fedora, etc.)
- `macos`: Apple macOS

---

## 🐍 Step 2: Python Logic (`extension.py`)
Your extension must define a class named `Extension` inheriting from `ExtensionBase`.

```python
from fastapi import APIRouter
from pathlib import Path
from typing import Dict
from pclink.core.extension_base import ExtensionBase, ExtensionMetadata
from pclink.core.extension_context import ExtensionContext

class Extension(ExtensionBase):
    def __init__(self, metadata: ExtensionMetadata, extension_path: Path, config: Dict, context: ExtensionContext):
        super().__init__(metadata, extension_path, config, context)
        # Use self.router to define API endpoints
        self.setup_routes()

    def setup_routes(self):
        @self.router.get("/status")
        async def get_status():
            return {"status": "running", "platform": self.context.platform}

    def initialize(self) -> bool:
        """Called by PCLink when the extension is loaded."""
        self.logger.info(f"{self.metadata.display_name} is active!")
        return True

    def cleanup(self):
        """Called when PCLink shuts down or extension is disabled."""
        self.logger.info("Cleaning up resources...")
```

---

## 🎨 Step 3: Web UI & Theming
PCLink extensions use a **Shared Theme SDK** to ensure a native look and feel that matches the mobile app.

### 1. Include the SDK
In your `index.html` (inside `templates/`), always include the theme script at the top of your `<head>`:

```html
<head>
    <script src="/ui/static/extension-theme.js"></script>
</head>
```

### 2. Use Theme Variables
The SDK automatically injects CSS variables into your page. Use them instead of hardcoded colors:

| CSS Variable | Purpose |
| :--- | :--- |
| `--bg` | Main background color |
| `--surface` | Color for cards/containers |
| `--primary` | Main accent/brand color |
| `--on-primary` | Readable text color on primary background |
| `--text` | Primary text color |
| `--text-muted` | Secondary/dimmed text |
| `--card-shadow` | Adaptive shadow (differs between light/dark) |
| `--card-border` | Subtle border for containers |

**Modern CSS Example:**
```css
body {
    background: var(--bg);
    color: var(--text);
}

.card {
    background: var(--surface);
    border: var(--card-border);
    box-shadow: var(--card-shadow);
}
```

---

## 📦 Packaging & Testing
1.  **Zip it**: Compress your extension folder. The `extension.yaml` must be at the root of the zip.
2.  **Dev Mode**: Point PCLink to your source code using an environment variable for live development:
    ```powershell
    $env:PCLINK_EXTENSIONS_PATH = "C:\Dev\MyExtensions"
    pclink
    ```
3.  **Logs**: Real-time logs are available in the PCLink Mobile App under **Extension Info > Logs**.

---

## 🛡️ Security & Trust Model

### How It Works
PCLink extensions run **in-process** with the server. This gives them full access to Python's capabilities, which means:

- ✅ **High performance** - No IPC overhead
- ✅ **Full API access** - Use any Python library
- ⚠️ **Full trust required** - Extensions can do anything the server can

### Permission System
The `permissions` field in `extension.yaml` serves as a **declaration of intent**. Extensions requesting dangerous permissions are handled specially:

| Permission | Risk Level | Behavior |
|------------|------------|----------|
| `storage`, `audio`, `theme.read` | 🟢 Safe | Auto-enabled on install |
| `system.exec`, `filesystem.write`, `input.inject` | 🔴 Dangerous | **Disabled by default**, requires user approval |

### For Users
- **Only install extensions from authors you trust**
- Extensions from the official PCLink marketplace are reviewed for safety
- Third-party extensions are the user's responsibility
- If PCLink crashes repeatedly on startup, it will enter **Safe Mode** and disable all extensions

### For Developers
- **Declare all permissions honestly** - users will see them before installing
- **Never collect data** beyond what's needed for functionality
- **Use HTTPS** for any external network requests
- **Validate all input** from API endpoints
