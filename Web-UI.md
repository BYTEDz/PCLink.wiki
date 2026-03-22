# Web UI

The PCLink Web UI is a simple, self-contained web application served directly by the PCLink server. Its primary purpose is to provide a user-friendly interface for initial server setup, device pairing, and basic server management.

You can access it by opening a web browser and navigating to `https://localhost:38080` (or whichever port the server is running on).

### Key Features

-   **Secure First-Time Setup**: The first time you run the server, the Web UI will guide you through creating a password. This password secures the web interface itself, preventing unauthorized local access. Once the password is set, the server activates its "secure mode," which enables the mobile API and the network discovery service.
-   **Dashboard**: After logging in, you are presented with a dashboard that shows the real-time status of the server, including whether the remote API is running, the server's local IP address and port, and the number of connected devices.
-   **Device Pairing**: The "Pairing" tab is the most important feature for connecting your mobile device. It displays a QR code containing all the necessary connection information. Simply scan this code with the PCLink mobile app to establish a secure connection instantly.
-   **Device Management**: The "Devices" page lists all mobile devices that have been paired with the server. From here, you can see their last known IP address, platform, and last seen time, and you can revoke access for any device.
-   **Server Settings**: A settings page allows you to configure basic server behavior, such as enabling/disabling auto-start with your operating system.
-   **Live Logs**: A "Logs" tab provides a live view of the server's log file, which is useful for troubleshooting.
-   **Security & Permissions**: The Web UI includes a robust [Security and Permissions](Security-and-Permissions) (RBAC) system for granular device-level authorization.

### User Flow

1.  **First Run**: On the first launch, the user visits `https://localhost:38080` and is presented with a setup screen (`auth.html`) to create a password of at least 8 characters.
2.  **Login**: On subsequent launches, the user is presented with a login screen (`auth.html`) to enter the password they created. The server creates a secure session cookie to keep the user logged in.
3.  **Dashboard Access**: After a successful login, the user is redirected to the main dashboard (`index.html`).
4.  **Pairing**: The user navigates to the "Pairing" tab, generates a QR code, and scans it with their mobile device.
5.  **Approve Request**: A modal pops up in the Web UI asking for confirmation to pair the new device. Approving it grants the device an API key and allows it to connect.

The Web UI is built with plain HTML, CSS, and JavaScript, with the core logic contained in `src/pclink/web_ui/static/app.js` and `src/pclink/web_ui/static/auth.js`. It communicates with the server using the specific [API Endpoints](API-Endpoints) designed for it (e.g., `/auth/*`, `/server/*`, `/devices`, and `/pairing/approve`).