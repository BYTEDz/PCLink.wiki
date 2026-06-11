# Web UI

The PCLink Web UI is a modern, responsive management interface served directly by the PCLink server. It provides a centralized control panel for server configuration, device pairing, and real-time system management.

You can access it by opening a web browser and navigating to `https://localhost:38080` (or the port configured in your settings).

### Key Features

-   **Secure First-Time Setup**: On the first launch, the Web UI guides you through creating a secure administrator password. This activates "secure mode," enabling the mobile API and network discovery services.
-   **Centralized Dashboard**: A real-time overview of the server's health, local network identity (IP/Port), and the current status of connected devices.
-   **Device Pairing & Management**: 
    -   **Pairing**: Generates a secure QR code for instant mobile app connection.
    -   **Management**: A dedicated "Devices" tab to monitor paired hardware, view platform details, and revoke access.
-   **Advanced System Control**:
    -   **Service Center**: Granular control over which server features (e.g., Terminal, File Browser) are active.
    -   **System Diagnostics**: An interactive tool to analyze platform support for screen capture, display servers, and hardware encoders.
    -   **Factory Reset**: A secure, local-only option to completely purge all server data and credentials.
-   **File & Resource Management**:
    -   **Phone File Explorer**: A mobile-optimized browser to manage files directly on connected devices.
    -   **Share Links**: A management tab to create, track, and revoke secure, token-based share links for files, featuring live expiration countdowns.
-   **Automation & Streaming**:
    -   **Macro Dashboard**: A comprehensive editor to create, run, and manage automated task chains with JSON persistence.
    -   **Desktop Streaming**: A real-time preview of the host desktop powered by the FerrumCast engine.
-   **Developer & Support Tools**:
    -   **Live Logs**: A real-time stream of server logs for debugging.
    -   **Guide Tab**: A built-in quick-start guide with common CLI commands and setup tips.

### Technical Architecture

The Web UI has evolved from a static site to a dynamic, templated application to support complex features and better maintainability.

#### Backend Rendering (Jinja2)
The server uses the **Jinja2** templating engine to render pages dynamically. This allows for a consistent layout across the application while injecting real-time data into specific views.
-   **Layouts**: Common elements like the sidebar and header are defined in `src/pclink/web_ui/templates/layout/`.
-   **Tabs**: Each major feature (e.g., `macros.html`, `links_management.html`) is isolated in its own template within `src/pclink/web_ui/templates/tabs/`.
-   **Modals**: Reusable UI components for confirmations, editors, and alerts are stored in `src/pclink/web_ui/templates/modals/`.

#### Frontend Logic (Modular JS)
The frontend has been modularized to prevent monolithic script files. Each feature is handled by a dedicated JavaScript module:
-   **`core.js`**: The central orchestrator that handles authentication, session management, and global UI updates.
-   **Feature Modules**: Dedicated files in `src/pclink/web_ui/static/js/` (e.g., `links.js`, `macros.js`, `devices.js`, `phone.js`) contain the logic specific to their respective tabs.
-   **Styling**: A unified `style.css` provides a modern, dark-themed aesthetic with responsive design for various screen sizes.

### User Flow

1.  **Authentication**: The user logs in via `auth.html`. The server issues a secure session cookie to maintain the session.
2.  **Navigation**: The user utilizes the sidebar to switch between different management tabs.
3.  **Interaction**: When a user interacts with a feature (e.g., creating a share link), the corresponding JS module makes an asynchronous request to the [API Endpoints](API-Endpoints), and the UI is updated dynamically without a full page reload.
4.  **Pairing**: The user navigates to the "Pairing" tab, scans the QR code with the mobile app, and approves the resulting pairing request via a confirmation modal.
