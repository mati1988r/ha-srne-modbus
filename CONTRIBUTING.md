# Contributing to HA SRNE Modbus

Thank you for your interest in contributing to the Home Assistant SRNE Modbus Integration! This document provides guidelines and instructions for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)
- [Reporting Bugs](#reporting-bugs)
- [Requesting Features](#requesting-features)

## Code of Conduct

This project follows the [Home Assistant Code of Conduct](https://www.home-assistant.io/code_of_conduct/). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/ha-srne-modbus.git
   cd ha-srne-modbus
   ```
3. **Add upstream remote:**
   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/ha-srne-modbus.git
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## How to Contribute

### Ways to Contribute

- **Code contributions:** New features, bug fixes, performance improvements
- **Documentation:** Improve README, add examples, write tutorials
- **Testing:** Test on different inverter models, report compatibility
- **Register mapping:** Document register addresses for different models
- **Translations:** Help translate the integration
- **Bug reports:** Report issues with detailed information
- **Feature requests:** Suggest new features or improvements

## Development Setup

### Prerequisites

- Python 3.11 or higher
- Home Assistant development environment
- SRNE inverter with Modbus support (or ability to test)
- RS485 to USB/Ethernet adapter

### Setting Up Development Environment

1. **Install Home Assistant Core** (for development):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install homeassistant
   ```

2. **Install development dependencies:**
   ```bash
   pip install -r requirements_dev.txt
   ```

3. **Install pre-commit hooks:**
   ```bash
   pip install pre-commit
   pre-commit install
   ```

4. **Copy the integration to your HA config:**
   ```bash
   # Create custom_components directory in your HA config
   mkdir -p ~/.homeassistant/custom_components
   ln -s $(pwd)/custom_components/ha_srne_modbus ~/.homeassistant/custom_components/
   ```

## Coding Standards

### Python Style Guide

This project follows:
- [PEP 8](https://www.python.org/dev/peps/pep-0008/) - Python Style Guide
- [PEP 257](https://www.python.org/dev/peps/pep-0257/) - Docstring Conventions
- [Home Assistant Developer Guidelines](https://developers.home-assistant.io/)

### Code Formatting

We use the following tools:

- **Black** for code formatting:
  ```bash
  black custom_components/ha_srne_modbus
  ```

- **isort** for import sorting:
  ```bash
  isort custom_components/ha_srne_modbus
  ```

- **Pylint** for code quality:
  ```bash
  pylint custom_components/ha_srne_modbus
  ```

- **mypy** for type checking:
  ```bash
  mypy custom_components/ha_srne_modbus
  ```

### Running All Checks

```bash
# Format code
black custom_components/ha_srne_modbus
isort custom_components/ha_srne_modbus

# Run linting
pylint custom_components/ha_srne_modbus
mypy custom_components/ha_srne_modbus

# Or use pre-commit to run all checks
pre-commit run --all-files
```

## Testing

### Manual Testing

1. Load the integration in Home Assistant
2. Configure it with your SRNE inverter
3. Verify all sensors are working correctly
4. Check logs for errors

### Automated Testing

```bash
# Run unit tests
pytest tests/

# Run tests with coverage
pytest --cov=custom_components.ha_srne_modbus tests/
```

### Testing Checklist

Before submitting a PR, verify:

- [ ] Code passes all linting checks
- [ ] All existing tests pass
- [ ] New features have tests
- [ ] Integration loads without errors
- [ ] Sensors update correctly
- [ ] Documentation is updated
- [ ] CHANGELOG is updated

## Submitting Changes

### Pull Request Process

1. **Update your fork:**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Make your changes** following the coding standards

3. **Commit your changes** with clear, descriptive messages:
   ```bash
   git add .
   git commit -m "Add support for XYZ feature"
   ```

4. **Push to your fork:**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create a Pull Request** on GitHub

### Commit Message Guidelines

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**

```
feat(sensors): Add support for MPPT2 voltage sensor

Added new sensor entity for tracking second MPPT voltage
on models that support dual MPPT controllers.

Closes #123
```

```
fix(modbus): Correct battery current register address

The battery current register was incorrectly mapped to 0x0103
instead of 0x0102, causing incorrect readings.

Fixes #456
```

### Pull Request Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How has this been tested?

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests added/updated
- [ ] All tests pass

## Related Issues
Closes #(issue number)
```

## Reporting Bugs

### Before Submitting a Bug Report

1. **Check existing issues** to avoid duplicates
2. **Update to the latest version** of the integration
3. **Verify it's not a configuration issue**
4. **Collect debug logs** (see below)

### Bug Report Template

```markdown
**Description**
Clear description of the bug

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What you expected to happen

**Actual Behavior**
What actually happened

**Environment**
- Home Assistant version:
- Integration version:
- SRNE inverter model:
- Connection type (USB/Ethernet):
- RS485 adapter model:

**Configuration**
```yaml
# Your modbus configuration (remove sensitive data)
```

**Logs**
```
# Relevant log entries with debug enabled
```

**Additional Context**
Any other relevant information
```

### Collecting Debug Logs

Enable debug logging in `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.ha_srne_modbus: debug
    homeassistant.components.modbus: debug
    pymodbus: debug
```

## Requesting Features

### Feature Request Template

```markdown
**Is your feature request related to a problem?**
Clear description of the problem

**Describe the solution you'd like**
What you want to happen

**Describe alternatives you've considered**
Other solutions you've thought about

**Additional context**
- Would this work for all SRNE models or specific ones?
- Do you have documentation about this feature?
- Are you willing to help implement it?
```

## Adding Support for New Models

If you have a different SRNE inverter model:

1. **Document your model:**
   - Model name and number
   - Firmware version
   - Modbus protocol version

2. **Test and document registers:**
   - Create a register map for your model
   - Test each register and document its behavior
   - Note any differences from other models

3. **Share your findings:**
   - Open an issue with your register map
   - Or submit a PR with model-specific configuration

4. **Register map template:**
   ```markdown
   ## Model: SRNE HF-XXXX

   ### PV Registers
   | Address | Description | Type | Unit | Scale |
   |---------|-------------|------|------|-------|
   | 0x0006  | PV Voltage  | uint16 | V  | 0.1   |

   ### Battery Registers
   ...
   ```

## Documentation Contributions

Documentation improvements are always welcome!

### Areas for Documentation

- Installation guides for different platforms
- Wiring diagrams for different adapters
- Configuration examples for different use cases
- Troubleshooting guides
- Model-specific guides
- FAQ
- Translations

## Community

- **GitHub Discussions:** Ask questions, share ideas
- **GitHub Issues:** Report bugs, request features
- **Pull Requests:** Submit code contributions

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project documentation

## License

By contributing, you agree that your contributions will be licensed under the same [MIT License](LICENSE) that covers this project.

## Questions?

If you have questions about contributing, feel free to:
- Open a GitHub Discussion
- Open an issue with the `question` label
- Contact the maintainers

Thank you for contributing to HA SRNE Modbus!
