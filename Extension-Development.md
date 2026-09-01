# PCLink Extension Development Guide

PCLink Extensions allow developers to build remote controls, hardware monitors, dashboard widgets, and automation tools. The architecture supports four distinct runtime models ranging from pure serverless JavaScript leveraging the Host Broker API to isolated background worker processes in Python, Node.js, or compiled native binaries.

---

## Architectural Overview

Extensions are modular packages containing a declarative Manifest v2 (`manifest.json`), client-rendered views or widgets, and an optional backend runtime.

```text
my-extension/
├── manifest.json        # Extension Manifest v2
├── extension.py         # Python worker (if runtime is "python")
├── main.js              # Node.js worker (if runtime is "node")
├── bin/                 # Compiled binary worker (if runtime is "binary")
│   └── worker.exe
├── templates/           # Web views & dashboard widgets
│   ├── index.html       # Primary Tab View
│   └── widget.html      # Dashboard Widget View
├── static/              # Static Assets (CSS, client JS, SVG icons)
└── lib/                 # Bundled libraries
```

---

## Backend Runtime Models

The `backend.runtime` field in `manifest.json` defines how the extension executes:

```json
"backend": {
  "runtime": "none" | "python" | "node" | "binary",
  "entry_point": "extension.py:Extension",
  "isolated": true,
  "resource_limits": {
    "max_memory_mb": 256,
    "max_cpu_percent": 50,
    "execution_timeout_sec": 30
  }
}
```

### 1. Pure JavaScript / Broker API (`runtime: "none"`)

No backend process is spawned on the host. The frontend HTML/JavaScript running in the client webview executes host operations directly through the **PCLink Host Broker API** (`pclink-sdk.js`).

- **Resource footprint**: Zero memory overhead on the host server while idle.
- **Use cases**: Media controllers, presentation remotes, browser decks, power profile switchers, and local notes.
- **Examples**: `media-master`, `energy-pulse`, `ppt-controller`, `quick-notes`, `web-controller`.

```json
{
  "manifest_version": 2,
  "id": "quick-notes",
  "name": "Quick Notes",
  "version": "2.0.0",
  "pclink_version": ">=4.9.0",
  "min_server_version": "4.8.0",
  "permissions": ["storage.local"],
  "declared_permissions": ["storage.local"],
  "contributes": {
    "views": [
      {
        "id": "quick-notes-main",
        "title": "Quick Notes",
        "icon": "edit-3",
        "entry_point": "templates/index.html",
        "target": "main_tab"
      }
    ]
  },
  "backend": {
    "runtime": "none"
  }
}
```

Frontend logic directly utilizes host storage without a backend worker:

```javascript
// Reading from isolated server storage
const notes = await pclink.storage.get('notes', []);

// Writing back to server storage
await pclink.storage.set('notes', updatedNotes);
```

---

### 2. Python Worker (`runtime: "python"`)

The server spawns an isolated Python subprocess that subclasses `ExtensionBase`. The worker runs an embedded ASGI router and communicates with the host server via bidirectional IPC.

- **Use cases**: Hardware sensor inspection, active socket monitoring, persistent background workers, COM/PipeWire audio APIs, and long-running background tasks.
- **Examples**: `audio-mixer`, `clipboard-history`, `gamer-hud`, `file-downloader`, `speed-test`, `vessel-forge`.

```json
{
  "manifest_version": 2,
  "id": "audio-mixer",
  "name": "Audio Mixer Pro",
  "version": "2.1.0",
  "pclink_version": ">=4.9.0",
  "min_server_version": "4.8.0",
  "permissions": ["media.control", "media.read", "system.exec", "storage.local"],
  "declared_permissions": ["media.control", "media.read", "system.exec", "storage.local"],
  "backend": {
    "runtime": "python",
    "entry_point": "extension.py:Extension",
    "isolated": true,
    "resource_limits": {
      "max_memory_mb": 256,
      "max_cpu_percent": 50,
      "execution_timeout_sec": 30
    }
  }
}
```

Backend implementation (`extension.py`):

```python
# SPDX-License-Identifier: AGPL-3.0-or-later
# Copyright (C) 2025 AZHAR ZOUHIR / BYTEDz

import logging
from pathlib import Path
from typing import Any, Dict
from fastapi import APIRouter, Body
from pclink.core.extension_base import ExtensionBase, ExtensionMetadata
from pclink.core.extension_context import ExtensionContext

log = logging.getLogger(__name__)

class Extension(ExtensionBase):
    def __init__(
        self,
        metadata: ExtensionMetadata,
        extension_path: Path,
        config: Dict[str, Any],
        context: ExtensionContext,
    ):
        super().__init__(metadata, extension_path, config, context)
        self.setup_routes()

    def setup_routes(self):
        @self.router.get("/metrics")
        async def get_metrics():
            return {"status": "ok", "samples": []}

    def initialize(self) -> bool:
        self.logger.info(f"{self.metadata.name} worker initialized.")
        return True

    def cleanup(self):
        self.logger.info(f"{self.metadata.name} worker stopping.")

    def get_routes(self) -> APIRouter:
        return self.router
```

---

### 3. Node.js Worker (`runtime: "node"`)

The server verifies the presence of `node` on the host system and spawns a background worker process executing the JavaScript entry point.

- **Use cases**: Extensions using the Node.js ecosystem (npm packages, JavaScript server tooling).
- **Requirements**: Node.js runtime installed on the host machine.

```json
{
  "manifest_version": 2,
  "id": "node-service",
  "name": "Node Service Extension",
  "version": "1.0.0",
  "pclink_version": ">=4.9.0",
  "min_server_version": "4.8.0",
  "backend": {
    "runtime": "node",
    "entry_point": "server.js",
    "isolated": true,
    "resource_limits": {
      "max_memory_mb": 256,
      "max_cpu_percent": 40,
      "execution_timeout_sec": 30
    }
  }
}
```

---

### 4. Compiled Native Binary (`runtime: "binary"`)

The server executes a pre-compiled native binary (written in Rust, Go, C++, etc.) packaged directly inside the extension bundle.

- **Use cases**: High-performance streaming, kernel drivers, proprietary CLI utilities, or native low-overhead monitoring.
- **Requirements**: Target executable matching the host platform and architecture.

```json
{
  "manifest_version": 2,
  "id": "custom-agent",
  "name": "Native Agent",
  "version": "1.0.0",
  "pclink_version": ">=4.9.0",
  "min_server_version": "4.8.0",
  "supported_platforms": ["windows", "linux"],
  "supported_architectures": ["x86_64", "arm64"],
  "backend": {
    "runtime": "binary",
    "entry_point": "bin/agent_daemon",
    "isolated": true,
    "resource_limits": {
      "max_memory_mb": 128,
      "max_cpu_percent": 30,
      "execution_timeout_sec": 20
    }
  }
}
```

---

## Security & Capability Model

The server enforces an authorization barrier on all extension operations.

### Permission Reference

| Permission | Description | Classification |
| :--- | :--- | :--- |
| `storage.local` | Scoped key-value storage on the host server disk. | Standard |
| `net.fetch` | Outbound HTTP requests from the host server. | Standard |
| `media.read` | Read system audio/video playback state and track metadata. | Standard |
| `media.control` | Control playback, skip tracks, adjust volume. | Standard |
| `notifications` | Dispatch desktop and client notifications. | Standard |
| `fs.read` | Read files within the isolated extension directory. | Standard |
| `fs.write` | Write files within the isolated extension directory. | Dangerous |
| `fs.all` | Unrestricted filesystem read/write across all disk mounts. | Dangerous |
| `system.exec` | Execute arbitrary host shell commands or processes. | Dangerous |
| `input.inject` | Simulate hardware keystrokes and mouse movement. | Dangerous |
| `power.control` | Issue shutdown, restart, sleep, or lock commands. | Dangerous |

### Security Quarantine Gate

When an extension requires dangerous permissions or a custom backend process (`python`, `node`, `binary`), it is installed in a quarantined state (`quarantine_reason: "SECURITY_CONSENT_REQUIRED"`). The host administrator must approve the extension via the Web UI or CLI before execution begins.

---

## Host Broker JavaScript SDK (`pclink-sdk.js`)

Frontend templates load the Host Broker SDK via `<script src="/extensions/sdk/pclink-sdk.js"></script>`.

### Client APIs

```javascript
// System execution (requires system.exec)
const result = await pclink.system.exec({ command: 'docker ps -a', timeout: 10 });
console.log(result.stdout, result.exit_code);

// Isolated persistent storage (requires storage.local)
await pclink.storage.set('settings', { dark_mode: true });
const settings = await pclink.storage.get('settings', {});

// Filesystem I/O (requires fs.read / fs.write)
await pclink.fs.writeText('config.json', JSON.stringify({ active: true }));
const content = await pclink.fs.readText('config.json');
const items = await pclink.fs.listDir('.');

// Input injection (requires input.inject)
await pclink.input.pressKey('f5');
await pclink.input.mouseClick('left', 1);
await pclink.input.mouseMove(10, -5);

// Media controls (requires media.control / media.read)
const state = await pclink.media.getState();
await pclink.media.playPause();

// System power (requires power.control)
await pclink.power.lock();

// Client UI & Haptic feedback
pclink.ui.haptic('selection'); // 'selection' | 'success' | 'error'
await pclink.notifications.show('Backup Complete', 'All files synced', 'success');
```

---

## UI Views and Dashboard Widgets

Extensions register presentation entry points under `contributes` in `manifest.json`.

### Contribution Points

```json
"contributes": {
  "views": [
    {
      "id": "my-main-view",
      "title": "Control Deck",
      "icon": "sliders",
      "entry_point": "templates/index.html",
      "target": "main_tab"
    }
  ],
  "dashboard_widgets": [
    {
      "id": "my-quick-widget",
      "title": "Quick Status",
      "type": "webview",
      "entry_point": "templates/widget.html",
      "size": {
        "w": 1,
        "h": 2
      }
    }
  ]
}
```

### Injected Theme Variables

The host automatically applies theme styling to the webview:

| CSS Variable | Description |
| :--- | :--- |
| `var(--bg)` | Transparent or client background color. |
| `var(--surface)` | Surface background color for cards and panels. |
| `var(--surface-hover)` | Active hover overlay. |
| `var(--primary)` | Accent color. |
| `var(--primary-muted)` | Accent color with 20% opacity. |
| `var(--on-primary)` | High-contrast foreground color on primary elements. |
| `var(--text)` | Primary typography color. |
| `var(--text-muted)` | Secondary/subtext typography color. |
| `var(--danger)` | Destructive/error semantic color. |
| `var(--card-border)` | Standard 1px container border. |
| `var(--card-shadow)` | Elevation shadow. |
| `var(--radius)` | User-configured corner radius in pixels. |
| `var(--safe-area-inset-top)` | Top safe area inset for mobile notches. |
| `var(--safe-area-inset-bottom)` | Bottom safe area inset for navigation bars. |

---

## Packaging and Distribution (`.pclink`)

Extensions are packaged as `.pclink` bundles (standard ZIP archives containing `manifest.json` at the root directory level).

### Creating a Package

```bash
cd extensions/my-extension
zip -r -q ../../dist/my-extension-2.0.0.pclink .
```

### Installation Methods

1. **Web UI Upload**: Drag and drop the `.pclink` file into the Web UI (**Extensions** tab).
2. **Direct URL**: Provide a direct HTTP/HTTPS link to a `.pclink` release asset in the Web UI.
3. **Local Testing**: Place the unpacked extension directory directly into:
   - **Linux**: `~/.config/pclink/extensions/<extension-id>/`
   - **Windows**: `%APPDATA%\PCLink\extensions\<extension-id>\`
   - **macOS**: `~/Library/Application Support/PCLink/extensions/<extension-id>/`
