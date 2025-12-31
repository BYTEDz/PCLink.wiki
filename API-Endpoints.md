# API Endpoints

The PCLink API is a comprehensive set of endpoints built with **FastAPI** that allows a mobile client to securely interact with and control the host computer.

**Authentication**: All endpoints (unless otherwise noted) are protected and require a valid API key to be sent in the `X-API-Key` header. This key is either the main server key or a unique key assigned to an approved device.

### Main API (`api.py`)

These endpoints are defined at the root of the API and handle core functionality like pairing, authentication, and real-time communication.

-   `WEBSOCKET /ws`: The primary WebSocket for real-time, low-latency communication from the mobile client. It handles mouse and keyboard control commands.
-   `WEBSOCKET /ws/ui`: A dedicated WebSocket for the [Web UI](Web-UI). It pushes real-time updates like server status changes and pairing requests to the web dashboard.
-   `POST /pairing/request`: Initiates a pairing request from a new mobile device. The server broadcasts this request to the Web UI for approval.
-   `POST /pairing/approve` & `POST /pairing/deny`: Endpoints used by the Web UI to respond to a pairing request.
-   `GET /qr-payload`: Generates a JSON payload containing all necessary connection details (local IP, port, API key, certificate fingerprint) for creating a pairing QR code.
-   `GET /status`: Provides the current status of the server, including whether the mobile API is enabled.
-   `/auth/*`: A set of endpoints for managing the [Web UI](Web-UI) session, including `/auth/setup`, `/auth/login`, `/auth/logout`, and `/auth/change-password`.
-   `/server/*`: Endpoints used by the Web UI to control the server itself, including `/server/start`, `/server/stop`, `/server/restart`, and `/server/shutdown`.

### Applications Router (`applications_router.py`)

-   **Purpose**: Discover and launch applications installed on the host system.
-   `GET /applications`: Returns a list of applications discovered from locations like the Windows Start Menu or Linux `.desktop` files.
-   `POST /applications/launch`: Launches an application using its command path.
-   `GET /applications/icon`: Retrieves the icon for a given application (platform-dependent).

### File Browser (`file_browser.py`)

-   **Purpose**: Provides a complete remote file explorer.
-   `GET /files/browse`: Lists the contents of a specified directory or system drives.
-   `POST /files/upload/initiate`, `POST /files/upload/chunk/{id}`, `POST /files/upload/complete/{id}`: A set of endpoints to handle reliable, chunked file uploads that are resumable.
-   `POST /files/download/initiate`, `GET /files/download/chunk/{id}`: Endpoints for reliable, chunked file downloads.
-   `POST /files/open`: Opens a file or directory on the server with its default application.
-   `POST /files/delete`, `PATCH /files/rename`, `POST /files/create-folder`, `POST /files/paste`: A full suite of endpoints for remote file and folder management.
-   `POST /files/compress`, `POST /files/extract`: Endpoints for creating and extracting ZIP archives.

### Info Router (`info_router.py`)

-   **Purpose**: Supplies real-time information about the system.
-   `GET /info/system`: Returns detailed system stats, including OS, CPU usage, RAM usage, and network speed.
-   `GET /info/disks`: Provides a list of all mounted disk partitions and their usage.
-   `GET /info/media`: Returns information about the currently playing media (title, artist, status), if available.
-   `GET /info/version`: Returns the current PCLink server version.

### Input Router (`input_router.py`)

-   **Purpose**: Handles direct text and key combination inputs.
-   `POST /input/keyboard`: Sends keyboard input to the system. It can either type a string of text or press a specific key with modifiers (e.g., Ctrl, Shift, Alt).

### Macro Router (`macro_router.py`)

-   **Purpose**: Allows for the execution of a sequence of actions (a "macro").
-   `GET /macro/available-actions`: Returns a list of all possible action types that can be combined into a macro (e.g., `launch_app`, `delay`, `power`).
-   `POST /macro/execute`: Receives and executes a macro, which is a JSON array of action objects.

### Media Router (`media_router.py`)

-   **Purpose**: Provides fine-grained control over media playback.
-   `GET /media`: Gets detailed information about the current media session (status, title, artist, duration, position).
-   `POST /media/command`: Sends media control commands like `play_pause`, `next`, `previous`, and `stop`.
-   `POST /media/seek`: Seeks the currently playing media to a specific timestamp.

### Process Manager (`process_manager.py`)

-   **Purpose**: Manages running processes on the host machine.
-   `GET /system/processes`: Retrieves a list of all currently running processes, including their PID, name, CPU/memory usage, and (on Windows) their icon.
-   `POST /system/processes/kill`: Terminates a specific process by its PID.

### System Router (`system_router.py`)

-   **Purpose**: Exposes endpoints for controlling system-level functions like power and volume.
-   `POST /system/power/{command}`: Executes power commands such as `shutdown`, `reboot`, `sleep`, `lock`, and `logout`.
-   `GET /system/volume`: Gets the current master volume level.
-   `POST /system/volume/set/{level}`: Sets the master volume to a specified level (0-100).
-   `GET /system/wake-on-lan/info`: Retrieves the MAC address needed for Wake-on-LAN functionality.

### Terminal Router (`terminal.py`)

-   **Purpose**: Provides a fully interactive terminal session over a WebSocket.
-   `GET /terminal/shells`: Returns a list of available shells on the system (e.g., `cmd`, `powershell`, `bash`).
-   `WEBSOCKET /terminal/ws`: Establishes a WebSocket connection that streams input and output directly to and from a chosen shell process.

### Utils Router (`utils_router.py`)

-   **Purpose**: Offers miscellaneous utility functions.
-   `POST /utils/command`: Executes a shell command in a "fire-and-forget" manner, useful for launching GUI applications.
-   `GET /utils/clipboard` & `POST /utils/clipboard`: Gets or sets the system's clipboard content.
-   `GET /utils/screenshot`: Captures a screenshot of the primary monitor and returns it as a PNG image.

### Extension Manager (`extension_router.py`)

-   **Purpose**: Manage and interact with PCLink extensions.
-   `GET /api/extensions`: Returns a list of all installed extensions and their status.
-   `POST /api/extensions/install`: Installs a new extension from an uploaded ZIP file.
-   `DELETE /api/extensions/{id}`: Uninstalls an extension.
-   `POST /api/extensions/{id}/toggle`: Enables or disables an extension.
-   `GET /api/extensions/{id}/logs`: Retrieves the recent logs for a specific extension.
-   `GET /extensions/{id}/ui/*`: Serves the Web UI for a specific extension.
-   `GET /extensions/{id}/static/*`: Serves static assets for a specific extension.
-   `ANY /extensions/{id}/api/*`: Routes API requests to an extension's internal router.