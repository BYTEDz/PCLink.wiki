# Building and Development

This guide explains how to build **PCLink** from source for development and production.

## Prerequisites

- **Python 3.8+**: Modern Python version required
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
# Debug build with console output
python scripts/build.py --debug

# Skip cleaning build artifacts
python scripts/build.py --no-clean

# Use Nuitka instead of PyInstaller
python scripts/build.py --builder nuitka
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
# Format code with black
black src tests

# Sort imports
isort src tests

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
- Build Linux packages with: `python scripts/build_nfpm.py`
- Desktop integration files are included (`xyz.bytedz.PCLink.desktop`)

### macOS

- Build process is similar to Linux
- Additional code signing may be required for distribution

## Build Tools

### PyInstaller (Primary)

PCLink uses PyInstaller to create standalone executables. The build configuration is in `scripts/build.py`.

Key features:
- Single-file executable option
- Automatic dependency detection
- Icon and resource embedding
- Platform-specific optimizations

### Nuitka (Alternative)

Nuitka can be used as an alternative builder for potentially better performance:

```bash
python scripts/build.py --builder nuitka
```

## Troubleshooting

### Common Issues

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
