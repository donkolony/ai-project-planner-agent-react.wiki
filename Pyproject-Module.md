# Pyproject.toml File Documentation

This document explains the `backend/pyproject.toml` file, which is the modern Python project configuration file for the AI Project Planner Agent backend.

## Overview

The `pyproject.toml` file is the standard configuration file for Python projects using PEP 518. It defines project metadata, dependencies, build configuration, and tool settings. This file replaces the older `setup.py` and `requirements.txt` files with a single, standardized configuration format.

## Implementation

### File: `pyproject.toml`

```toml
[project]
name = "backend"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.14"
dependencies = [
    "annotated-doc==0.0.4",
    "annotated-types==0.7.0",
    "anyio==4.12.1",
    "azure-identity>=1.25.2",
    "certifi==2026.2.25",
    "click==8.3.1",
    "dnspython==2.8.0",
    "email-validator==2.3.0",
    "fastapi==0.135.1",
    "fastapi-cli==0.0.24",
    "fastapi-cloud-cli==0.14.0",
    "fastar==0.8.0",
    "h11==0.16.0",
    "httpcore==1.0.9",
    "httptools==0.7.1",
    "httpx==0.28.1",
    "idna==3.11",
    "jinja2==3.1.6",
    "markdown-it-py==4.0.0",
    "markupsafe==3.0.3",
    "mdurl==0.1.2",
    "openai>=2.25.0",
    "pydantic==2.12.5",
    "pydantic-core==2.41.5",
    "pydantic-extra-types==2.11.0",
    "pydantic-settings==2.13.1",
    "pygments==2.19.2",
    "python-dotenv==1.2.2",
    "python-multipart==0.0.22",
    "pyyaml==6.0.3",
    "rich==14.3.3",
    "rich-toolkit==0.19.7",
    "rignore==0.7.6",
    "sentry-sdk==2.54.0",
    "shellingham==1.5.4",
    "sqlmodel>=0.0.37",
    "starlette==0.52.1",
    "typer==0.24.1",
    "typing-extensions==4.15.0",
    "typing-inspection==0.4.2",
    "urllib3==2.6.3",
    "uvicorn==0.41.0",
    "uvloop==0.22.1",
    "watchfiles==1.1.1",
    "websockets==16.0",
]

[dependency-groups]
dev = [
    "black>=26.3.0",
    "httpx>=0.28.1",
    "pytest>=9.0.2",
]
```

## Key Components

### Project Section

```toml
[project]
name = "backend"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.14"
```

- **name**: Package name for the project
- **version**: Semantic version of the project
- **description**: Short project description
- **readme**: Path to README file for PyPI
- **requires-python**: Minimum Python version requirement

### Dependencies

The dependencies array lists all production dependencies with pinned versions:

#### Core Web Framework
- **fastapi==0.135.1**: Modern web framework for building APIs
- **starlette==0.52.1**: ASGI framework (FastAPI dependency)
- **uvicorn==0.41.0**: ASGI server for running FastAPI
- **uvloop==0.22.1**: High-performance event loop

#### Data Validation & ORM
- **pydantic==2.12.5**: Data validation and parsing
- **sqlmodel>=0.0.37**: SQLAlchemy + Pydantic ORM

#### AI Integration
- **openai>=2.25.0**: OpenAI Python client
- **azure-identity>=1.25.2**: Azure authentication

#### HTTP & Async
- **httpx==0.28.1**: Async HTTP client
- **anyio==4.12.1**: Async networking library
- **websockets==16.0**: WebSocket support

#### Utilities
- **python-dotenv==1.2.2**: Environment variable management
- **pyyaml==6.0.3**: YAML parsing
- **rich==14.3.3**: Rich text and formatting
- **click==8.3.1**: Command-line interface toolkit

#### Development Tools
- **fastapi-cli==0.0.24**: FastAPI command-line tools
- **fastapi-cloud-cli==0.14.0**: Cloud deployment tools

### Dependency Groups

```toml
[dependency-groups]
dev = [
    "black>=26.3.0",
    "httpx>=0.28.1",
    "pytest>=9.0.2",
]
```

- **dev**: Development dependencies
- **black>=26.3.0**: Code formatter
- **httpx>=0.28.1**: HTTP client for testing
- **pytest>=9.0.2**: Testing framework

## How It Works

### Package Management

The `pyproject.toml` file is used by modern Python package managers:

#### uv (Primary)
```bash
# Install dependencies
uv sync

# Install in development mode
uv pip install -e .

# Add new dependency
uv add package-name

# Add development dependency
uv add --group dev package-name
```

#### pip
```bash
# Install with pip
pip install -e .

# Install with build system
pip install build
python -m build
```

### Dependency Resolution

- **Pinned Versions**: Most dependencies have exact versions (=) for reproducibility
- **Minimum Versions**: Some use >= for flexibility (openai, azure-identity, sqlmodel)
- **Automatic Resolution**: Package managers resolve compatible versions
- **Lock Files**: uv.lock ensures consistent installations

## Purpose and Benefits

### Standardization

- **PEP 518/621**: Follows official Python standards
- **Cross-Platform**: Works on all operating systems
- **Tool Agnostic**: Compatible with multiple package managers

### Dependency Management

- **Single Source**: All dependencies in one file
- **Version Control**: Dependencies tracked in git
- **Reproducibility**: Exact versions ensure consistent environments
- **Security**: Pinned versions prevent unexpected updates

### Development Workflow

- **Fast Installation**: uv provides rapid dependency resolution
- **Development Mode**: Editable installs for development
- **Group Management**: Separate dev and production dependencies

## Configuration Details

### Python Version Requirement

```toml
requires-python = ">=3.14"
```

- **Python 3.14+**: Requires modern Python features
- **Type Hints**: Uses advanced typing features
- **Performance**: Leverages latest performance improvements

### Dependency Categories

#### Production Dependencies

**Web Framework**: FastAPI ecosystem for API development
**Database**: SQLModel for type-safe database operations
**AI Services**: Azure OpenAI integration
**Utilities**: Essential libraries for functionality

#### Development Dependencies

**Testing**: pytest for comprehensive test suite
**Code Quality**: black for consistent formatting
**HTTP Testing**: httpx for API testing

## Usage Examples

### Installing Dependencies

```bash
# Install all dependencies (production + dev)
uv sync

# Install only production dependencies
uv sync --no-dev

# Install additional package
uv add requests

# Install development package
uv add --group dev mypy
```

### Running the Project

```bash
# Development server
uv run uvicorn app.main:app --reload

# Run tests
uv run pytest

# Format code
uv run black .
```

### Building Distribution

```bash
# Build wheel and source distribution
uv build

# Install built package
pip install dist/backend-0.1.0.tar.gz
```

## Maintenance

### Updating Dependencies

```bash
# Update all dependencies
uv lock --upgrade

# Update specific package
uv add --upgrade openai

# Check for outdated packages
uv outdated
```

### Adding New Dependencies

```bash
# Add production dependency
uv add new-package

# Add with specific version
uv add new-package==1.2.3

# Add development dependency
uv add --group dev dev-package
```

### Version Management

```toml
# Update version for release
[project]
version = "0.2.0"
```

## Best Practices

### Version Pinning

- **Production**: Pin exact versions for stability
- **Development**: Use >= for flexibility
- **Security**: Regularly update for security patches
- **Compatibility**: Test updates before committing

### Dependency Organization

- **Minimal**: Only include necessary dependencies
- **Grouped**: Separate dev and production clearly
- **Documented**: Comment complex dependency choices
- **Updated**: Keep dependencies current

### Project Metadata

- **Descriptive**: Clear name and description
- **Accurate**: Correct version numbers
- **Complete**: Include all required fields
- **Maintained**: Update as project evolves

## Troubleshooting

### Common Issues

#### Installation Failures

```
ResolutionImpossible: Cannot resolve dependencies
```

**Solutions**:
- Check Python version compatibility
- Update uv: `uv self update`
- Clear cache: `uv cache clean`

#### Import Errors

```
ModuleNotFoundError: No module named 'package'
```

**Solutions**:
- Reinstall dependencies: `uv sync --reinstall`
- Check virtual environment activation
- Verify package is in dependencies

#### Version Conflicts

```
Conflicting dependencies for package
```

**Solutions**:
- Review dependency specifications
- Use compatible version ranges
- Consider removing conflicting packages

## Future Enhancements

### Additional Configuration

```toml
[tool.black]
line-length = 88

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --cov=app"

[tool.mypy]
strict = true
```

### Build Configuration

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

### Advanced Dependencies

```toml
[dependency-groups]
docs = ["mkdocs", "mkdocs-material"]
lint = ["ruff", "mypy"]
test = ["pytest", "coverage", "pytest-cov"]
```

This pyproject.toml file provides a solid foundation for modern Python project management, ensuring reproducible builds, efficient development workflows, and proper dependency management for the AI Project Planner Agent backend.