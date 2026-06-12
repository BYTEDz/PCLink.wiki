# PCLink Server

PCLink Server is a powerful, cross-platform Python application that allows you to securely control and manage your computer remotely (Windows and Linux). It acts as the backbone for the PCLink ecosystem, serving requests from companion mobile applications.

The server is designed with a modular, scalable architecture:

1.  **API Backend**: A comprehensive FastAPI server that exposes a wide range of endpoints for remote control. This allows the mobile app to perform actions like moving the mouse, sending keyboard input, browsing files, managing system processes, executing automated macros, and viewing real-time desktop streams (powered by the [`ferrumcast`](https://github.com/BYTEDz/ferrumcast) engine). For a full list of capabilities, see the [API Endpoints](API-Endpoints) documentation.

2.  **Web UI**: A modern, responsive web interface served locally on your machine. Its primary purpose is to guide you through a secure first-time setup, display a QR code for easy mobile device pairing, and provide a comprehensive dashboard for managing the server, connected devices, and secure file-sharing links. Learn more about it on the [Web UI](Web-UI) page.

This wiki provides detailed information about the server's design, setup process, and core components.

## Getting Started

-   **New to PCLink?** Start with the [Getting Started](Getting-Started) guide for installation and first-time setup.
-   **Want to contribute?** Check out the [Contributing](Contributing) guide for development workflow and coding standards.
-   **Building from source?** See [Building and Development](Building-and-Development) for build instructions.
-   **Need quick info?** The [Quick Reference](Quick-Reference) has common commands and key concepts.

## Architecture and Components

-   To understand how the different parts of the application fit together, start with the [Server Architecture](Server-Architecture) page.
-   For instructions on getting the server running, see [Setup and Running](Setup-and-Running).
-   To dive into the core logic, check out the [Core Services and Configuration](Core-Services-and-Configuration) page.
-   For a complete list of available endpoints, see the [API Endpoints](API-Endpoints) documentation.
-   Learn about the web interface on the [Web UI](Web-UI) page.
-   **Extensibility**: Create your own features using the [Extension Development](Extension-Development) system.
