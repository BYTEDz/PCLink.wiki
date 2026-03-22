# API Endpoints

The PCLink API is a comprehensive set of endpoints built with **FastAPI** that allows mobile clients and the Web UI to interact with the host computer.

**Authentication**: 
- **Mobile Clients**: Must use a per-device `X-API-Key` assigned during the pairing flow. Legacy Master API Keys are **NOT** supported.
- **Web UI**: Access is protected via Session Cookies (`WEB_AUTH`). Management endpoints (prefixed with `/ui/`) require a valid session.

### Core & Management (`api.py`, `server.py`, `pairing.py`)

These endpoints handle discovery, pairing, and server-level management.

-   `WEBSOCKET /ws`: Primary socket for mobile clients (Mouse/Keyboard/Sensors).
-   `WEBSOCKET /ws/ui`: Real-time updates for the Web UI (Pairing alerts, logs).
-   `GET /qr-payload`: Connection parameters for discovery (IP, Port, Cert Fingerprint).
-   `POST /pairing/request`: Mobile-initiated pairing. Returns a per-device `api_key` upon approval.
-   `GET /status`: Server version and uptime status.
-   `GET /heartbeat`: Lightweight health check.
-   `POST /auth/login` & `/logout`: Web UI session management.
-   `POST /ui/pairing/approve` & `/ui/pairing/deny`: Web UI signaling for pending requests.
-   `GET /ui/pairing/list`: List all currently pending pairing requests.

### Devices & Permissions (`devices.py`)

Granular control over client access and security policies.

-   `GET /ui/devices`: List all connected and authorized devices.
-   `POST /ui/devices/{device_id}/permissions`: Update specific permissions for a single device.
-   `POST /ui/devices/revoke`: Revoke a device's access (invalidates its token).
-   `POST /ui/devices/ban`: Disconnect and permanently ban a device based on Hardware ID.
-   `POST /ui/devices/unban`: Remove a Hardware ID from the blacklist.
-   `GET /ui/devices/blacklist`: View currently banned Hardware IDs.
-   `GET /ui/devices/settings/defaults/permissions`: View the "New Device Policy" (auto-granted permissions).
-   `POST /ui/devices/settings/defaults/permissions`: Update the default permission set for future pairings.

### Applications Router (`applications.py`)

-   `GET /applications`: Discover installed desktop applications.
-   `POST /applications/launch`: Launch a specific application by command.
-   `GET /applications/icon`: Fetch application icons (platform-specific).

### File Browser & Transfers (`file_browser.py`, `transfers.py`)

-   `GET /files/browse`: List directories and drives.
-   `POST /files/upload/initiate` & `DOWNLOAD`: Chunked, resumable file transfers.
-   `POST /phone/files/.browse`: WebDAV-like browsing for connected mobile storage.
-   `POST /files/open`: Open a file on the host using its default app.
-   `POST /files/delete`, `PATCH /rename`: Basic file operations.
-   `POST /transfers/cleanup/execute`: Manually trigger cleanup of stale transfer metadata.

### System & Control (`system.py`, `info.py`, `process.py`)

-   `GET /info/system`: Real-time CPU, RAM, and Battery stats.
-   `POST /system/power/{command}`: Power actions (`shutdown`, `reboot`, `lock`).
-   `POST /system/volume/set/{level}`: Adjust system audio.
-   `GET /system/processes`: List active system processes with resource usage.
-   `POST /system/processes/kill`: Terminate a process by PID.

### Input & Interaction (`input.py`, `media.py`, `terminal.py`)

-   `POST /input/keyboard`: Send text or key combinations.
-   `POST /media/command`: Play, Pause, Next, Prev, etc.
-   `WEBSOCKET /terminal/ws`: Full interactive shell (Requires Terminal Permission).

### Extensions Management (`extension_router.py`)

-   `GET /api/extensions`: List and manage installed server extensions.
-   `POST /api/extensions/install`: Install new extensions via ZIP.
-   `ANY /extensions/{id}/api/*`: Dynamic routing to extension-specific logic.