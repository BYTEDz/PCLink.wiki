# Server Architecture

The PCLink server is a Python application built with a modular and robust architecture. The source code is organized into distinct directories, each with a specific responsibility. The primary technologies used are **FastAPI** for the web framework and **Uvicorn** as the ASGI server to run it.

The project structure is primarily divided into three main parts:

### `src/pclink/core/`

This directory contains the foundational logic and services that orchestrate the entire application. It is independent of the web-serving layers and manages the application's state and lifecycle.

-   **`controller.py`**: The central "brain" of the application. The `Controller` class is responsible for starting, stopping, and restarting the Uvicorn server, managing the discovery service, and handling events from the system tray.
-   **`config.py`**: Manages all persistent application settings. It reads from and writes to a `config.json` file, providing a simple way to manage settings like the server port and auto-start preferences.
-   **`device_manager.py`**: Handles the registration, approval, and storage of paired mobile devices using an SQLite database (`devices.db`).
-   **`web_auth.py`**: Manages the authentication flow for the [Web UI](Web-UI), including first-time password setup, session validation, and password hashing.
-   **`system_tray.py`**: Provides cross-platform system tray icon integration, allowing users to control the server from the OS tray.
-   **`singleton.py`**: Ensures that only one instance of the PCLink server can run at a time on a given machine.
-   **`state.py`**: Manages global application state, including connected devices and server status.
-   **`update_checker.py`**: Handles automatic update checking and notifications.
-   **`utils.py`**: General utility functions used throughout the application.
-   **`validators.py`**: Input validation and sanitization functions.
-   **`version.py`**: Application version information and metadata.

### `src/pclink/api_server/`

This is the interface layer for remote control. It's a **FastAPI** application that exposes endpoints for mobile clients and the Web UI.

-   **`api.py`**: The application assembly point. It initializes FastAPI, applies middleware, and merges the modular routers.
-   **`middleware.py`**: Handles authentication (X-API-Key and Web Sessions), rate limiting, and security headers.
-   **`routers/`**: Feature-specific API controllers. Each module (e.g., `file_browser.py`, `devices.py`) handles a specific domain.
-   **`ws_manager.py`**: Orchestrates high-frequency WebSocket streams for real-time control and server-sent updates.

### `src/pclink/services/`

The business logic layer. Services here are platform-agnostic (mostly) and can be used by any part of the application.

-   **`discovery_service.py`**: Handles UDP-based network presence and device discovery.
-   **`transfer_service.py`**: Manages complex, stateful file operations like resumable chunked uploads.
-   **`system_service.py`**: Abstracted OS-level interactions (Power, Volume, Processes).
-   **`input_service.py`**: Orchestrates low-level HID simulation (Keyboard/Mouse) across platform drivers.

For a complete breakdown of all available endpoints, please see the [API Endpoints](API-Endpoints) documentation.

### `src/pclink/web_ui/`

This directory contains the simple, standalone web interface used for server setup and management.

-   **`router.py`**: A FastAPI router responsible for serving the static HTML, CSS, and JavaScript files. It serves `index.html` as the main entry point.
-   **`static/`**: This subdirectory holds all the assets for the web interface, including:
    -   `index.html` & `auth.html`: The main pages for the dashboard and the login/setup flow.
    -   `app.js` & `auth.js`: The client-side JavaScript that handles all interactions, from making API calls to managing the WebSocket connection for real-time updates.
    -   `style.css`: The stylesheet for the web interface.

### Entry Points

-   **`__main__.py`**: Module entry point for running PCLink as a Python module (`python -m pclink`).
-   **`main.py`**: The main entry point for the application. It handles command-line arguments (like `--startup`, `--no-browser`), ensures only a single instance is running, and initializes the application in either headless or web mode.
-   **`headless.py`**: Contains the `HeadlessApp` class for running PCLink in background/headless mode with system tray integration.
-   **`launcher.py`**: A wrapper script primarily used for standalone (frozen) builds created with tools like PyInstaller. It sets up the environment, handles Windows-specific configurations like DPI awareness and firewall rules, and then calls the main entry point.