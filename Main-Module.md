# Main Application File Documentation

This document explains the main application entry point implemented in `backend/app/main.py`, which initializes and configures the FastAPI application for the AI Project Planner Agent.

## Overview

The `main.py` file serves as the central entry point for the FastAPI application. It follows the principle of keeping the main file minimal by focusing only on application creation and route registration, delegating all business logic to specialized modules.

## Implementation

### File: `main.py`

```python
from fastapi import FastAPI
from app.core.config import get_settings
from app.api.health import router as health_router
from app.api.planner import router as planner_router

"""
This module should:
    - Create app
    - Register routes
    - Nothing else (all endpoints live in api/)
"""

settings = get_settings()

app = FastAPI(title=settings.app_name, version="0.1.0")

app.include_router(health_router)
app.include_router(planner_router)
```

## Code Structure

### Imports

- **`FastAPI`**: The main web framework class
- **`get_settings`**: Configuration loader from core module
- **Router imports**: API route handlers from api module

### Application Creation

```python
settings = get_settings()
app = FastAPI(title=settings.app_name, version="0.1.0")
```

- **Settings loading**: Retrieves application configuration
- **FastAPI instance**: Creates the main application object
- **Metadata**: Sets title and version from configuration

### Router Registration

```python
app.include_router(health_router)
app.include_router(planner_router)
```

- **Health router**: Basic monitoring endpoint
- **Planner router**: Main business logic endpoints

## Design Principles

### Single Responsibility

The main file has one clear responsibility: **application bootstrap**. It:

- ✅ Creates the FastAPI application
- ✅ Registers API routes
- ❌ Does NOT implement endpoints
- ❌ Does NOT handle business logic
- ❌ Does NOT manage database connections

### Separation of Concerns

- **Configuration**: Handled by `core/config.py`
- **Routes**: Defined in `api/` modules
- **Business Logic**: Implemented in `services/` modules
- **Data Models**: Defined in `models/` modules
- **Database**: Managed in `core/database.py`

### Minimalism

The file contains ~15 lines of actual code, focusing on:
- Essential imports
- App instantiation
- Route registration

This approach makes the codebase:
- **Maintainable**: Easy to modify routing
- **Testable**: Each component can be tested independently
- **Scalable**: New routes can be added without touching main.py

## FastAPI Application Features

### Automatic Features

When `FastAPI()` is called, it automatically provides:

- **OpenAPI Documentation**: `/docs` and `/redoc` endpoints
- **Request Validation**: Via Pydantic models
- **Response Serialization**: Automatic JSON conversion
- **Error Handling**: Standardized error responses
- **CORS Support**: Configurable cross-origin settings

### Configuration Integration

```python
app = FastAPI(
    title=settings.app_name,      # From config
    version="0.1.0",             # Hardcoded for now
    # Future: add more from settings
    # description=settings.description,
    # docs_url=settings.docs_url,
)
```

## Router Registration Details

### Health Router

- **Prefix**: None (routes at root level)
- **Endpoints**: `GET /` (health check)
- **Purpose**: Application monitoring

### Planner Router

- **Prefix**: `/plan` (configured in router)
- **Endpoints**:
  - `POST /plan/` (create plan)
  - `GET /plan/{id}` (get specific plan)
  - `GET /plan/` (list all plans)
- **Purpose**: Core business functionality

## Server Startup

### Development Server

```bash
# From backend directory
uvicorn app.main:app --reload
```

- **`app.main:app`**: Module path to FastAPI instance
- **`--reload`**: Auto-restart on file changes

### Production Deployment

```python
# Programmatic startup (for containers)
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Application Lifecycle

### Startup Events

FastAPI supports startup/shutdown events:

```python
@app.on_event("startup")
async def startup_event():
    # Initialize database
    # Start background tasks
    # Load ML models
    pass

@app.on_event("shutdown")
async def shutdown_event():
    # Close database connections
    # Cleanup resources
    pass
```

### Middleware

Common middleware can be added:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Configure properly for production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Configuration Options

### FastAPI Parameters

The `FastAPI()` constructor accepts many options:

```python
app = FastAPI(
    title="AI Project Planner",
    description="AI-powered project planning API",
    version="0.1.0",
    docs_url="/api/docs",          # Custom docs URL
    redoc_url="/api/redoc",        # Custom redoc URL
    openapi_url="/api/openapi.json", # Custom OpenAPI URL
    debug=settings.debug,          # Debug mode
)
```

### Environment-Specific Config

```python
# Development
if settings.environment == "development":
    app.debug = True
    app.docs_url = "/docs"

# Production
else:
    app.debug = False
    app.docs_url = None  # Disable docs in production
```

## Testing

### Application Testing

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health_endpoint():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"status": "AI Project Planner Backend Running"}
```

### Router Testing

```python
def test_planner_routes_registered():
    # Verify routes are registered
    routes = [route.path for route in app.routes]
    assert "/plan/" in routes
    assert "/plan/{plan_id}" in routes
```

## Best Practices

### Main File Organization

- **Keep it minimal**: Only essential setup code
- **Clear imports**: Group related imports
- **Documentation**: Add docstrings and comments
- **Configuration**: Use settings for all configurable values

### Application Structure

- **Modular design**: Separate concerns into modules
- **Dependency injection**: Use FastAPI's DI system
- **Error handling**: Centralized error handling
- **Logging**: Configure appropriate log levels

## Future Enhancements

### Extended Configuration

```python
app = FastAPI(
    title=settings.app_name,
    version=settings.version,
    description=settings.description,
    contact={
        "name": "Support",
        "email": "support@example.com",
    },
    license_info={
        "name": "MIT",
    },
)
```

### Advanced Features

```python
# Custom exception handlers
@app.exception_handler(CustomException)
async def custom_exception_handler(request, exc):
    return JSONResponse(
        status_code=400,
        content={"error": str(exc)},
    )

# Background tasks
@app.on_event("startup")
async def startup():
    # Start background services
    pass

# WebSocket support
from fastapi import WebSocket

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    # Handle WebSocket connections
```

### Multi-App Support

```python
# Support multiple FastAPI apps
def create_app(settings):
    app = FastAPI(title=settings.app_name)
    # Configure app
    return app

app = create_app(settings)
```

This main file provides a clean, maintainable entry point that follows FastAPI best practices and enables easy testing and deployment.