# 🔌 PCLink Extension Development Guide

PCLink Extensions allow you to extend the engine's capabilities without modifying the core server. They can expose REST APIs, serve Web UIs to the mobile client, and interface directly with host system hardware.

---

## 🏗️ Technical Architecture

Each extension is a self-contained module residing in the `extensions/` directory.

### Structural Requirements
```text
my-extension/
├── extension.yaml       # Manifest (Identity, Permissions, Categories)
├── extension.py         # Entry point (Python logic)
├── templates/           # Web UI Layer (HTML)
│   └── index.html
├── static/              # Persistent Assets (JS, CSS, SVGs)
└── lib/                 # Isolated Python dependencies
```

---

## 🚀 The Manifest (`extension.yaml`)

The manifest defines the extension's lifecycle, security requirements, and classification.

```yaml
name: network-guard              # Internal ID (unique, kebab-case)
display_name: "Network Guard"    # User-facing label
version: "1.0.0"                 # Extension version
author: "PCLink Team"            # Developer attribution
description: "Real-time firewall and monitor."
category: "Security"             # Classification (Security, Utility, Media, etc.)
min_server_version: "3.2.0"      # Minimum PCLink Server required
entry_point: "extension.py"      # Main Python logic file
ui_entry: "templates/index.html" # Web UI entry point
icon: "icon.svg"                 # Extension icon
theme_aware_icon: true           # Tint monochrome SVGs with app primary color
supported_platforms:             # Runtime compatibility
  - windows
  - linux
  - macos
permissions:                     # Declared capabilities
  - system
```

### Classification Categories
Available categories for the Marketplace:
- `Utility`: General tools and system helpers.
- `Media`: Audio, video, and streaming controls.
- `Security`: Firewalls, monitors, and protection.
- `Productivity`: Note-taking, clipboards, and workflow tools.
- `Developer`: Git integration, script runners, and debuggers.

---

## 🐍 Python Implementation (`extension.py`)

Extensions must subclass `ExtensionBase`. PCLink provides a `router` and a `context` for system interaction.

```python
from fastapi import APIRouter
from pathlib import Path
from typing import Dict
from pclink.core.extension_base import ExtensionBase, ExtensionMetadata
from pclink.core.extension_context import ExtensionContext

class Extension(ExtensionBase):
    def __init__(self, metadata: ExtensionMetadata, extension_path: Path, config: Dict, context: ExtensionContext):
        super().__init__(metadata, extension_path, config, context)
        self.setup_routes()

    def setup_routes(self):
        """Standard FastAPI routing via self.router"""
        @self.router.get("/status")
        async def get_status():
            return {
                "status": "online",
                "engine": "PCLink v" + self.context.pclink_version
            }

    def initialize(self) -> bool:
        """Lifecycle hook: Called when the extension is activated."""
        self.logger.info(f"Extension {self.metadata.name} live.")
        return True

    def cleanup(self):
        """Lifecycle hook: Called during shutdown or deactivation."""
        self.logger.info("Releasing hardware locks...")
```

---

## 🎨 Web UI & Premium Theming

PCLink provides a **Theme Sync SDK (v2.0)** that automatically synchronizes the extension's look and feel with the mobile app.

### Integration
Include the SDK in your `<head>`. It handles typography, core colors, and base component styling automatically.

```html
<head>
    <script src="/ui/static/extension-theme.js"></script>
</head>
```

### Provided CSS Tokens
The SDK injects the following tokens into the runtime environment:

| Token | Use Case |
| :--- | :--- |
| `var(--bg)` | App background |
| `var(--surface)` | Card and container background |
| `var(--primary)` | Brand accent color |
| `var(--primary-muted)` | Low-opacity accent for subtle hovers |
| `var(--radius)` | Global corner roundness (User-customizable) |
| `var(--success)` | Semantic green for safe operations |
| `var(--error)` | Semantic red for destructive actions |
| `var(--card-shadow)` | Adaptive depth shadow |

### Native-Like Components
The SDK applies standard PCLink styling to native HTML elements:
- **`<body>`**: Inherits correct background, text colors, and font stack.
- **`<button>`**: Styled as a premium PCLink button with scale effects on tap.
- **`.card`**: Use this class for standard glassmorphism containers.

---

## 📚 Core Engine Libraries

The following libraries are built into the PCLink binary and do not need to be bundled:

- **Routing**: `fastapi`, `pydantic`, `websockets`
- **System**: `psutil`, `pyperclip`, `mss`, `keyboard`, `pyautogui`
- **Utilities**: `requests`, `cryptography`, `PyYAML`, `qrcode`, `Pillow`
- **Windows Only**: `pycaw`, `pywin32`, `comtypes`, `winsdk`

---

## 📦 Distribution & Testing
1. **Packaging**: Zip the extension folder. Ensure `extension.yaml` is at the root.
2. **Development**: Use `$env:PCLINK_EXTENSIONS_PATH` to point the server to your source directory for hot-reloading.
3. **Validation**: Use the Mobile App's **Extension Console** to view real-time Python output and error traces.
