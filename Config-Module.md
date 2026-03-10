# Configuration File Documentation

This document explains the configuration system implemented in `backend/app/core/config.py`, which manages application settings and environment variables for the AI Project Planner Agent.

## Overview

The configuration system uses Pydantic's `BaseSettings` to provide type-safe, validated configuration management. It supports loading settings from environment variables and `.env` files, with sensible defaults for development.

## Implementation

### File: `config.py`

```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    app_name: str = "AI Project Planner Agent"
    environment: str = "development"

    azure_openai_endpoint: str | None = None
    azure_openai_api_key: str | None = None
    azure_openai_deployment: str | None = None
    azure_openai_api_version: str | None = None

    model_config = {
        "env_file": ".env",
        "case_sensitive": False
    }

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

## Configuration Fields

### Application Settings

- **`app_name`**: Human-readable application name
  - Default: `"AI Project Planner Agent"`
  - Used in FastAPI app initialization

- **`environment`**: Deployment environment identifier
  - Default: `"development"`
  - Values: `"development"`, `"staging"`, `"production"`

### Azure OpenAI Settings

- **`azure_openai_endpoint`**: Azure OpenAI service endpoint URL
  - Format: `https://your-resource.openai.azure.com/`
  - Required for AI functionality

- **`azure_openai_api_key`**: Authentication key for Azure OpenAI
  - Sensitive: Should be kept secret
  - Required for AI functionality

- **`azure_openai_deployment`**: Name of the deployed model
  - Example: `"gpt-4"`, `"gpt-35-turbo"`
  - Required for AI functionality

- **`azure_openai_api_version`**: API version to use
  - Example: `"2024-02-15-preview"`
  - Required for AI functionality

## Configuration Sources

### Priority Order

1. **Environment Variables** (highest priority)
2. **`.env` file** in project root
3. **Default values** (lowest priority)

### Environment Variables

Set these in your shell or deployment environment:

```bash
export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
export AZURE_OPENAI_API_KEY="your-secret-key"
export AZURE_OPENAI_DEPLOYMENT="gpt-4"
export AZURE_OPENAI_API_VERSION="2024-02-15-preview"
```

### .env File

Create a `.env` file in the `backend/` directory:

```env
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-secret-key
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

## Usage

### Importing Settings

```python
from app.core.config import get_settings

# Get settings instance (cached singleton)
settings = get_settings()

# Access configuration values
app_name = settings.app_name
api_key = settings.azure_openai_api_key
```

### In Application Code

```python
# In main.py
from app.core.config import get_settings

settings = get_settings()
app = FastAPI(title=settings.app_name, version="0.1.0")
```

```python
# In ai_services.py
from app.core.config import get_settings

settings = get_settings()
client = AzureOpenAI(
    api_key=settings.azure_openai_api_key,
    azure_endpoint=settings.azure_openai_endpoint,
    # ...
)
```

## Best Practices

### Security

- **Never commit secrets** to version control
- Use `.env` files only for local development
- Use environment variables in production
- Consider secret management services (Azure Key Vault, AWS Secrets Manager)

### Environment Management

- **Separate configs** for different environments
- **Validate required settings** at startup
- **Document all settings** with examples
- **Use descriptive names** for environment variables

### Development Workflow

```bash
# Create .env file for local development
cp .env.example .env
# Edit .env with your values

# Run with environment variables
AZURE_OPENAI_API_KEY=your-key python -m uvicorn app.main:app
```

## Validation

Pydantic automatically validates:

- **Types**: Ensures correct data types
- **Required fields**: Raises error if required settings missing
- **Formats**: Validates URLs, versions, etc.

### Error Handling

```python
try:
    settings = get_settings()
    # Settings are valid
except ValidationError as e:
    print(f"Configuration error: {e}")
    exit(1)
```

## Caching

The `@lru_cache` decorator ensures:

- **Singleton pattern**: Only one Settings instance created
- **Performance**: No overhead on repeated calls
- **Thread safety**: Safe for concurrent access

## Testing

### Mocking Configuration

```python
from unittest.mock import patch
from app.core.config import get_settings

@patch('app.core.config.get_settings')
def test_with_mock_settings(mock_get_settings):
    mock_settings = Mock()
    mock_settings.app_name = "Test App"
    mock_get_settings.return_value = mock_settings

    # Test code that uses get_settings()
```

### Environment Isolation

```python
import os
from app.core.config import Settings

# Test with specific environment
test_env = {
    "app_name": "Test App",
    "azure_openai_api_key": "test-key"
}

settings = Settings(**test_env)
```

## Production Deployment

### Docker

```dockerfile
ENV AZURE_OPENAI_ENDPOINT=https://prod.openai.azure.com/
ENV AZURE_OPENAI_API_KEY=${AZURE_OPENAI_API_KEY}
# ... other env vars
```

### Kubernetes

```yaml
env:
- name: AZURE_OPENAI_ENDPOINT
  value: "https://prod.openai.azure.com/"
- name: AZURE_OPENAI_API_KEY
  valueFrom:
    secretKeyRef:
      name: openai-secrets
      key: api-key
```

### Azure App Service

```json
{
  "AZURE_OPENAI_ENDPOINT": "https://prod.openai.azure.com/",
  "AZURE_OPENAI_API_KEY": "@Microsoft.KeyVault(SecretUri=https://kv.vault.azure.net/secrets/api-key/)"
}
```

## Troubleshooting

### Common Issues

1. **Missing .env file**
   - Ensure `.env` exists in `backend/` directory
   - Check file permissions

2. **Invalid environment variables**
   - Verify variable names match exactly
   - Check for typos in values

3. **Validation errors**
   - Ensure required fields are provided
   - Check data types and formats

4. **Caching issues**
   - Restart application after config changes
   - Clear LRU cache in tests

### Debugging

```python
settings = get_settings()
print(f"App name: {settings.app_name}")
print(f"Environment: {settings.environment}")
print(f"OpenAI configured: {settings.azure_openai_api_key is not None}")
```

This configuration system provides a robust, type-safe way to manage application settings across different environments.