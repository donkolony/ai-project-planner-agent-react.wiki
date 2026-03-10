# Core Folder Overview

This document provides an overview of the `backend/app/core/` directory, which contains the foundational infrastructure components for the AI Project Planner Agent backend.

## Purpose

The `core/` folder houses essential services that support the entire application. These components provide configuration management, database connectivity, and other cross-cutting concerns that multiple parts of the application depend on.

## Directory Structure

```
core/
├── config.py        # Application configuration and settings
└── database.py      # Database connection and session management
```

## Modules

### `config.py` - Configuration Management

- **Purpose**: Centralized configuration using Pydantic settings
- **Key Features**:
  - Environment variable loading from `.env` files
  - Type-safe configuration with validation
  - LRU-cached singleton pattern for performance
- **Configuration Classes**:
  - `Settings`: Main configuration class with app metadata and Azure OpenAI credentials
- **Environment Variables**:
  - `app_name`: Application name
  - `environment`: Deployment environment
  - `azure_openai_endpoint`: Azure OpenAI service endpoint
  - `azure_openai_api_key`: Authentication key
  - `azure_openai_deployment`: Model deployment name
  - `azure_openai_api_version`: API version
- **Usage**: Imported throughout the app via `get_settings()` function

### `database.py` - Database Infrastructure

- **Purpose**: Database connection setup and session management
- **Database**: SQLite (file-based, suitable for development/demo)
- **ORM**: SQLModel (SQLAlchemy + Pydantic integration)
- **Key Components**:
  - `DATABASE_URL`: Connection string for SQLite database
  - `engine`: SQLAlchemy engine instance
  - `init_db()`: Function to create database tables
  - `get_session()`: Dependency injection provider for database sessions
- **Features**:
  - Echo mode enabled for development logging
  - Session lifecycle management via context managers
  - Automatic table creation from SQLModel metadata

## Architecture Role

### Configuration Layer

The config module serves as the single source of truth for:

- Application settings
- External service credentials
- Environment-specific configurations
- Feature flags and toggles

### Data Access Layer

The database module provides:

- Connection pooling and management
- Transaction handling
- Session abstraction for API endpoints
- Schema migration support (via SQLModel)

## Dependencies

### External Dependencies

- **Pydantic Settings**: For configuration management
- **SQLModel**: For ORM functionality
- **SQLAlchemy**: Underlying database toolkit

### Internal Dependencies

- Models from `app.models.db_models` (for table creation)
- Used by API endpoints and services throughout the app

## Usage Patterns

### Configuration Access

```python
from app.core.config import get_settings

settings = get_settings()
api_key = settings.azure_openai_api_key
```

### Database Sessions

```python
from app.core.database import get_session

def my_endpoint(session: Session = Depends(get_session)):
    # Use session for database operations
    pass
```

## Initialization

### Database Setup

```python
from app.core.database import init_db

# Call during app startup
init_db()
```

### Configuration Loading

```python
# Automatic loading via Pydantic
# Environment variables or .env file
```

## Best Practices

### Configuration

- Never hardcode sensitive values
- Use environment variables for secrets
- Validate configuration at startup
- Document all configuration options

### Database

- Use dependency injection for sessions
- Handle transactions appropriately
- Log database operations in development
- Consider connection pooling for production

## Testing Considerations

### Configuration Testing

- Mock settings for unit tests
- Test configuration validation
- Verify environment variable loading

### Database Testing

- Use in-memory SQLite for fast tests
- Isolate test data with transactions
- Mock database for service layer tests
- Clean up test data between runs

## Production Considerations

### Configuration

- Use secret management services (Azure Key Vault, AWS Secrets Manager)
- Implement configuration validation
- Support multiple environments (dev/staging/prod)

### Database

- Migrate to production database (PostgreSQL, MySQL)
- Implement connection pooling
- Add database monitoring and metrics
- Consider read replicas for high traffic

## Future Enhancements

### Configuration

- Support for remote configuration (etcd, Consul)
- Configuration hot-reloading
- Encrypted secrets storage
- Configuration versioning

### Database

- Database migration scripts
- Connection health checks
- Query performance monitoring
- Database backup/restore utilities

This core layer provides the stable foundation that enables the rest of the application to function reliably and securely.