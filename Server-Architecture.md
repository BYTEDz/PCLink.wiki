# Server Architecture

The PCLink server is a Python application built with a modular and robust architecture. The source code is organized into distinct directories, each with a specific responsibility. The primary technologies used are **FastAPI** for the web framework and **Uvicorn** as the ASGI server to run it.

The project structure is primarily divided into four main parts:

### `src/pclink/core/`

This directory contains the foundational logic and services that orchestrate the entire application. It manages the application's state, lifecycle, and cross-platform utilities.

-   **`server_controller.py`**: Manages the high-level lifecycle of the server, including starting and stopping the API server and coordinating with the system tray.
-   **`startup.py`**: Implements the `StartupManager` to handle cross-platform boot persistence and initial environment setup.
-   **`config.py`**: Manages all persistent application settings via `config.json`.
-   **`device_manager.py`**: Handles the registration, approval, and storage of paired mobile devices using an SQLite database (`devices.db`).
-   **`share_manager.py`**: Manages secure file-sharing tokens, expiration, and persistence for temporary and permanent share links.
-   **`web_auth.py`**: Manages the authentication flow for the [Web UI](Web-UI), including first-time password setup and session validation.
-   **`system_tray.py`**: Provides cross-platform system tray icon integration.
-   **`extension_manager.py`**: Orchestrates the loading, unloading, and lifecycle of dynamic extensions.
-   **`state.py`**: Manages global application state, including connected devices and server status.
-   **`update_checker.py`**: Handles automatic update checking and notifications.
-   **`singleton.py`**: Ensures that only one instance of the PCLink server can run at a time.
-   **`logging.py`**: Centralized logging configuration, including the `fatal.log` hook for crash traces.
-   **`utils.py` & `validators.py`**: General utility functions and input validation logic.
-   **`version.py`**: Application version information and metadata.

### `src/pclink/api_server/`

This is the interface layer for remote control. It's a **FastAPI** application that exposes endpoints for mobile clients and the Web UI.

-   **`api.py`**: The application assembly point. It initializes FastAPI, applies middleware, and merges the modular routers.
-   **`middleware.py`**: Implements the `service_enforcement_middleware` for global and device-specific permission checks, as well as authentication and rate limiting.
-   **`ws_manager.py`**: Centralizes WebSocket lifecycle management for both Mobile and Web UI clients.
-   **`routers/`**: The API is organized into discrete routers for better maintainability:
    -   `auth.py`, `pairing.py`: Handle device authentication and secure pairing.
    -   `devices.py`, `info.py`: Manage paired devices and report system information.
    -   `file_browser.py`, `transfers.py`, `phone_files.py`: Handle file management, resumable transfers, and mobile storage access.
    -   `input.py`, `macros.py`: Control keyboard/mouse input and execute automated task chains.
    -   `system.py`, `processes.py`, `terminal.py`: Manage system power, process execution, and remote shell access.
    -   `media.py`, `media_streaming.py`, `desktop_streaming.py`: Handle media control, file streaming, and real-time desktop previews.
    -   `extensions.py`, `services_management.py`: Manage dynamic extensions and core service toggles.

### `src/pclink/services/`

The business logic layer. Services here are platform-agnostic abstractions that implement the actual functionality requested by the API routers.

-   **`discovery_service.py`**: Handles UDP-based network presence and device discovery.
-   **`transfer_service.py`**: Manages complex, stateful file operations like resumable chunked uploads.
-   **`system_service.py`**: Abstracted OS-level interactions (Power, Volume, Processes).
-   **`input_service.py`**: Orchestrates low-level HID simulation across platform drivers (including Wayland/evdev support).
-   **`desktop_streaming_service.py`**: Interfaces with the FerrumCast engine for real-time screen capture and streaming.
-   **`macro_service.py`**: Handles the creation, persistence, and execution of macro chains.
-   **`extension_service.py`**: Provides the runtime environment for dynamic extensions.
-   **`media_service.py`**: Manages cross-platform media playback and metadata retrieval.
-   **`terminal_service.py`**: Manages remote shell sessions and terminal emulation.

### `src/pclink/web_ui/`

The web interface used for server setup and management.

-   **`router.py`**: Serves the Web UI assets and handles page routing.
-   **`templates/`**: Uses **Jinja2** for dynamic page rendering, with a modular structure for layouts, modals, and feature-specific tabs.
-   **`static/`**: Contains the frontend assets:
    -   `style.css`: The global stylesheet.
    -   `js/`: A modular JavaScript architecture where each feature (e.g., `links.js`, `macros.js`, `devices.js`) has its own dedicated logic file, coordinated by `core.js`.

### Screen Streaming Architecture

PCLink integrates with **FerrumCast**, a high-performance Rust-based streaming daemon, to provide ultra-low latency screen capture and transmission. The integration is designed to separate the high-level control logic from the resource-intensive media processing.

#### Integration Model
The `pclink-server` incorporates the `ferrumcast` library during its build process, allowing it to manage the streaming engine as a tightly coupled but out-of-process component. This ensures that a crash in the media pipeline does not bring down the entire management server.

#### Control vs. Data Plane
The architecture follows a strict separation of concerns:
- **Control Plane (PCLink Server)**: Handles authentication, session management, and user requests. It communicates with the FerrumCast engine via an optimized IPC signaling socket (UNIX Domain Sockets on Linux, Named Pipes on Windows).
- **Data Plane (FerrumCast Engine)**: Manages the physical media pipelines using GStreamer. It handles GPU-accelerated capture (DXGI/PipeWire), hardware encoding (NVENC/QSV/VA-API), and network transmission (RTP/SRTP).

#### Streaming Workflow
1. **Request**: A mobile client requests a screen stream via the PCLink API.
2. **Signaling**: `desktop_streaming_service.py` sends a `RESTART_PIPELINE` or `CONFIGURE_STREAM` JSON payload over the IPC socket to the FerrumCast daemon.
3. **Execution**: FerrumCast orchestrates the GStreamer pipeline to capture the desktop and stream it directly to the client's IP address.
4. **Monitoring**: The server monitors the engine's status and can force keyframes or stop the stream based on API commands.

### Entry Points

-   **`__main__.py`**: Module entry point for running PCLink as a Python module (`python -m pclink`).
-   **`main.py`**: The main entry point. It handles command-line arguments, ensures single-instance execution, and initializes the application.
-   **`launcher.py`**: A wrapper script for standalone builds. It handles environment setup, DPI awareness, and OS-specific configurations (like firewall rules) before calling the main entry point.
