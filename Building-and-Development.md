# Building and Development

This guide explains how to build **PCLink** from source for development and production.

## Prerequisites

- **Python 3.12+**: Modern Python version required
- **pip**: Python package manager
- **Git**: For version control (development)
- **virtualenv**: Recommended for isolated environments

## Development Setup

### 1. Clone and Setup Environment

```bash
# Clone the repository
git clone https://github.com/BYTEDz/PCLink.git
cd pclink

# Create a virtual environment
python -m venv venv

# Activate virtual environment
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

# Install dependencies in development mode
pip install -e ".[dev]"

# Install pre-commit hooks
pre-commit install
```

### 2. Running from Source

```bash
# Run as a module (recommended)
python -m pclink

# Run in headless/background mode
python -m pclink --startup

# Direct execution
python src/pclink/main.py
```

## Building Executables

### Production Build

The recommended way to build PCLink is using the build script:

```bash
python scripts/build.py
```

### Build Options

```bash
# Portable archive (one-dir build)
python scripts/build.py --format portable

# Single executable file
python scripts/build.py --format onefile

# Windows installer (Windows only)
python scripts/build.py --format installer

# Linux packages (.deb and .rpm)
python scripts/build.py --format nfpm

# Python wheel distribution
python scripts/build.py --format wheel

# Debug build with console output
python scripts/build.py --debug

# Clean build artifacts first
python scripts/build.py --clean
```

### Development Build (Wheel)

```bash
# Build wheel package
python -m build --wheel
```

## Testing

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage report
pytest --cov=src

# Run specific test directory
pytest tests/unit/
pytest tests/integration/
```

### Code Quality Checks

```bash
# Format and lint code with ruff
ruff check --fix src tests
ruff format src tests

# Run all pre-commit checks
pre-commit run --all-files

# Type checking
mypy src
```

## Creating a Release

Use the release script to create a new release:

```bash
python scripts/release.py --version 1.2.0
```

The release script will:
- Update version numbers across the codebase
- Build executables for all platforms
- Generate release notes
- Create distribution packages

## Platform-Specific Notes

### Windows

- **PyInstaller** is the primary build tool
- **Inno Setup** is used for creating installers (see `scripts/installer.iss`)
- Some dependencies like `pywin32`, `pycaw`, and `comtypes` are Windows-specific

### Linux

- **NFPM** is used for creating `.deb` and `.rpm` packages
- Build Linux packages with: `python scripts/build.py --format nfpm`
- Desktop integration files are included (`xyz.bytedz.PCLink.desktop`)
- Systemd user service integration for auto-start

### macOS

- Build process is similar to Linux
- Additional code signing may be required for distribution

## Build Tools

### PyInstaller

PCLink uses PyInstaller to create standalone executables for all platforms. The build configuration is in `scripts/build.py`.

Key features:
- Single-file executable option
- Automatic dependency detection
- Icon and resource embedding
- Platform-specific optimizations

### NFPM (Linux Packages)

For Linux distributions, PCLink uses NFPM (a modern Go-based package builder) to create both `.deb` and `.rpm` packages.

The NFPM build process:
1. Creates a Python wheel from source
2. Stages files in `build/nfpm/staging/`
3. Generates maintainer scripts (postinst, prerm, postrm)
4. Packages everything using `nfpm.yaml` configuration

Build Linux packages with:

```bash
python scripts/build.py --format nfpm
```

This creates both DEB and RPM packages in the `releases/` directory. The RPM build includes smart dependency handling for Fedora and other RPM-based systems.

## Troubleshooting

### Common Issues

**"Python.h: No such file or directory" during installation:**
- **Fedora**: `sudo dnf install python3-devel gcc`
- **Ubuntu**: `sudo apt install python3-dev gcc`

**Import errors during build:**
- Ensure all dependencies are installed: `pip install -e ".[dev]"`
- Check that you're in the correct virtual environment

**Missing modules in executable:**
- Add hidden imports to the build script
- Check PyInstaller warnings during build

**Build artifacts not cleaned:**
- Manually remove `build/` and `dist/` directories
- Use `--no-clean` flag to preserve artifacts for debugging

## Development Workflow

1. **Make changes** to source code
2. **Run tests** to ensure nothing breaks
3. **Format code** with black and isort
4. **Run pre-commit checks**
5. **Test locally** by running from source
6. **Build executable** to test packaged version
7. **Create PR** with your changes

For more details on contributing, see the [Contributing Guide](Contributing).
