# Contributing to PCLink

Thank you for considering contributing to PCLink! This guide will help you get started and ensure contributions remain consistent and high-quality.

## Code of Conduct

Please treat others with respect and professionalism. We welcome contributions from developers of all backgrounds and skill levels.

### Our Standards

- Be respectful and kind
- Be inclusive and helpful to newcomers
- Provide constructive feedback
- Be patient with others' learning pace

## Getting Started

### Prerequisites

- Python 3.8+
- Git
- Basic knowledge of **Python**, **Web Development**, and **FastAPI**

### Development Setup

1. **Fork & Clone**
   ```bash
   git clone https://github.com/YOUR_USERNAME/pclink.git
   cd pclink
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate       # Linux/Mac
   venv\Scripts\activate          # Windows
   ```

3. **Install Dependencies**
   ```bash
   pip install -e ".[dev]"
   pre-commit install
   ```

4. **Run Tests**
   ```bash
   pytest
   ```

## Development Workflow

### 1. Branching

```bash
git checkout -b feature/awesome-feature
# or
git checkout -b fix/bug-description
```

### 2. Make Changes

- Follow code style guidelines
- Add docstrings & comments
- Update documentation if needed

### 3. Quality Checks

```bash
pytest
black src tests
isort src tests
pre-commit run --all-files
```

### 4. Commit

Use [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git commit -m "feat: add secure device pairing"
git commit -m "fix: resolve connection timeout issue"
git commit -m "docs: update API documentation"
```

### 5. Push & PR

```bash
git push origin feature/awesome-feature
```

Then open a Pull Request on GitHub.

## Coding Standards

### Python

- Follow **PEP 8** style guide
- Use type hints for function parameters and return values
- Keep functions small and focused
- Write docstrings for all public functions and classes

### Example

```python
class ServerController:
    """Handles server lifecycle and state management.
    
    This class orchestrates the API server, manages device connections,
    and coordinates between the GUI and backend services.
    """

    def __init__(self, config: dict):
        """Initialize the controller with configuration.
        
        Args:
            config: Dictionary containing server configuration
        """
        self.config = config
        self.is_running = False

    def start(self) -> None:
        """Start the server if not already running.
        
        Raises:
            RuntimeError: If server is already running
        """
        if self.is_running:
            raise RuntimeError("Server already running")
        self.is_running = True
```

### Web UI Development

- Follow modern web standards (HTML5, CSS3, ES6+)
- Separate UI logic from business logic
- Support dark theme and responsive design
- Test UI with different screen sizes and browsers
- Use WebSocket for real-time updates

### API Development

- Follow REST conventions
- Use correct HTTP status codes
- Validate all input data
- Document endpoints with OpenAPI/Swagger
- Include proper error handling

## Testing

### Test Structure

```
tests/
├── unit/         # Unit tests for individual components
├── integration/  # API and workflow integration tests
├── gui/          # GUI component tests
└── fixtures/     # Shared test data and fixtures
```

### Running Tests

```bash
pytest                  # All tests
pytest tests/unit/      # Unit tests only
pytest --cov=src        # With coverage report
pytest -v               # Verbose output
```

### Writing Tests

```python
def test_server_starts():
    """Test that server starts successfully."""
    controller = ServerController(config={})
    controller.start()
    assert controller.is_running

def test_server_start_fails_when_already_running():
    """Test that starting an already running server raises error."""
    controller = ServerController(config={})
    controller.start()
    
    with pytest.raises(RuntimeError):
        controller.start()
```

## Internationalization

### Adding Translations

1. Add translations in `src/pclink/web_ui/static/` JavaScript files
2. Test UI with the new language
3. Submit PR with screenshots showing the translated UI

### Guidelines

- Keep translations concise
- Test layout with longer text
- Use gender-neutral phrasing when possible
- Maintain consistent terminology

## Documentation

### Code Documentation

- Add docstrings for all public functions and classes
- Include parameter types and return values
- Explain complex logic with inline comments

### User Documentation

- Update README.md for new user-facing features
- Add wiki pages for major features
- Include screenshots for UI changes

### API Documentation

- Ensure OpenAPI/Swagger docs are accurate
- Document all endpoints, parameters, and responses
- Include example requests and responses

## Bug Reports

### Template

```markdown
**Bug Description**
Clear description of what went wrong

**Steps to Reproduce**
1. Start the application
2. Navigate to...
3. Click on...
4. Observe error

**Expected Behavior**
What should happen instead

**Environment**
- OS: Windows 11 / Ubuntu 22.04 / macOS 13
- Python: 3.11.2
- PCLink: 2.4.0

**Additional Context**
Logs, screenshots, or other relevant information
```

## Feature Requests

### Template

```markdown
**Feature**
Brief description of the feature

**Use Case**
Why this feature would be useful

**Proposed Solution**
How it could be implemented

**Alternatives**
Other approaches considered
```

## Release Process

### Versioning

We follow **Semantic Versioning** (SemVer):

- `MAJOR`: Breaking changes
- `MINOR`: New features (backward compatible)
- `PATCH`: Bug fixes

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Version number bumped
- [ ] CHANGELOG.md updated
- [ ] Release notes prepared
- [ ] Builds tested on all platforms

## Contribution Areas

### High Priority

- Mobile app integration improvements
- Security enhancements
- Performance optimizations
- Cross-platform testing and bug fixes

### Medium Priority

- UI/UX improvements
- Plugin architecture
- Additional language translations
- Documentation improvements

### Low Priority

- Code refactoring
- Development tooling improvements
- Example applications and demos

## Support

- **Issues**: For bug reports and feature requests
- **Discussions**: For Q&A and general ideas
- **Pull Requests**: All PRs are reviewed by maintainers

## Recognition

Contributors are credited in:

- README.md contributors section
- Release notes
- Documentation

---

🎉 Thank you for helping improve **PCLink**!
