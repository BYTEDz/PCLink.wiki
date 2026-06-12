# API Endpoints

The PCLink API is a comprehensive set of endpoints built with **FastAPI** that allows mobile clients and the Web UI to interact with the host computer.

**Authentication**: 
- **Mobile Clients**: Must use a per-device `X-API-Key` assigned during the pairing flow.
- **Web UI**: Access is protected via Session Cookies. Management endpoints (prefixed with `/ui/`) require a valid administrator session.

---

### Core & Management
*Handled by `auth.py`, `pairing.py`, `server.py`, and `info.py`*

-   `WEBSOCKET /ws`: Primary socket for mobile clients (Mouse/Keyboard/Sensors).
-   `WEBSOCKET /ws/ui`: Real-time updates for the Web UI (Pairing alerts, logs).
-   `GET /qr-payload`: Connection parameters for discovery (IP, Port, Cert Fingerprint).
-   `POST /pairing/request`: Mobile-initiated pairing. Returns a per-device `api_key` upon approval.
-   `GET /status`: Server version and uptime status.
-   `GET /heartbeat`: Lightweight health check.
-   `POST /auth/login` & `/logout`: Web UI session management.
-   `POST /ui/pairing/approve` & `/ui/pairing/deny`: Web UI signaling for pending requests.
-   `GET /ui/pairing/list`: List all currently pending pairing requests.
-   `GET /info/system`: Real-time CPU, RAM, and Battery stats.

### Device Management
*Handled by `devices.py`*

-   `GET /ui/devices`: List all connected and authorized devices.
-   `POST /ui/devices/{device_id}/permissions`: Update specific permissions for a single device.
-   `POST /ui/devices/revoke`: Revoke a device's access (invalidates its token).
-   `POST /ui/devices/ban`: Disconnect and permanently ban a device based on Hardware ID.
-   `POST /ui/devices/unban`: Remove a Hardware ID from the blacklist.
-   `GET /ui/devices/blacklist`: View currently banned Hardware IDs.
-   `GET /ui/devices/settings/defaults/permissions`: View the "New Device Policy".
-   `POST /ui/devices/settings/defaults/permissions`: Update the default permission set for future pairings.

### File Browser & Transfers
*Handled by `file_browser.py`, `transfers.py`, and `phone_files.py`*

-   `GET /files/browse`: List directories and drives.
-   `GET /files/thumbnail`: Fetch a thumbnail for an image/video file.
-   `POST /files/upload/initiate` & `DOWNLOAD`: Chunked, resumable file transfers.
-   `POST /files/open`: Open a file on the host using its default application.
-   `POST /files/delete`, `PATCH /rename`, `POST /create-folder`: Basic file operations.
-   `POST /files/batch-rename`: High-performance batch renaming with conflict resolution.
-   `POST /files/paste`: Move or copy files between directories.
-   `POST /files/compress` & `/extract`: ZIP archive management with progress streaming.
-   `POST /phone/files/.browse`: WebDAV-like browsing for connected mobile storage.
-   `POST /transfers/cleanup/execute`: Manually trigger cleanup of stale transfer metadata.

#### Secure File Sharing (v4.3.0+)
-   `POST /files/share`: Create a secure share link (temporary or permanent).
-   `GET /files/shares`: List active share links.
-   `DELETE /files/shares/{share_token}`: Revoke a specific share token.
-   `GET /files/download`: Download a file using a share token (bypasses API key requirement).

### Input & Automation
*Handled by `input.py` and `macros.py`*

-   `POST /input/keyboard`: Send text or key combinations (supports Meta, Super, and Menu keys).
-   `POST /input/mouse`: Move, click, and scroll the mouse.
-   `GET /ui/macros`: List all saved macro chains.
-   `POST /ui/macros/create`: Create a new automated task chain.
-   `POST /ui/macros/run/{macro_id}`: Execute a specific macro.
-   `PATCH /ui/macros/{macro_id}`: Edit an existing macro.
-   `DELETE /ui/macros/{macro_id}`: Delete a macro.

### System & Streaming
*Handled by `system.py`, `processes.py`, `terminal.py`, and `desktop_streaming.py`*

-   `POST /system/power/{command}`: Power actions (`shutdown`, `reboot`, `lock`).
-   `POST /system/volume/set/{level}`: Adjust system audio.
-   `GET /system/processes`: List active system processes with resource usage.
-   `POST /system/processes/kill`: Terminate a process by PID.
-   `WEBSOCKET /terminal/ws`: Full interactive shell (Requires Terminal Permission).
-   `GET /ui/streaming/preview`: Real-time desktop streaming preview. This endpoint triggers the FerrumCast engine to begin capturing and streaming the desktop to the requesting client.
-   `POST /ui/streaming/config`: Configure streaming parameters. This allows the administrator to tune the `ferrumcast` pipeline in real-time, including:
    -   **Bitrate**: Adjust target kbps for network bandwidth optimization.
    -   **Encoder**: Force a specific hardware encoder (e.g., NVENC, QSV, VA-API) or use `auto`.
    -   **Resolution**: Scale the capture width/height to reduce latency.
    -   **FPS**: Throttle the frame rate for lower-end devices.

### Extensions & Services
*Handled by `extensions.py` and `services_management.py`*

-   `GET /api/extensions`: List and manage installed server extensions.
-   `POST /api/extensions/install`: Install new extensions via ZIP.
-   `ANY /extensions/{id}/api/*`: Dynamic routing to extension-specific logic.
-   `GET /ui/services`: List all core services and their current status.
-   `POST /ui/services/toggle`: Enable or disable a specific core service.
-   `GET /ui/diagnostics`: Run system diagnostics for platform compatibility.
