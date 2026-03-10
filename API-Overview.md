# API Folder Overview

This document provides an overview of the `backend/app/api/` directory, which contains the FastAPI route definitions for the AI Project Planner Agent backend.

## Purpose

The `api/` folder implements the REST API endpoints, organized into logical routers. It serves as the interface between external clients and the application's business logic.

## Directory Structure

```
api/
├── health.py       # Health check endpoints
└── planner.py      # Project planning endpoints
```

## Modules

### `health.py` - Health Check Router

- **Router**: `APIRouter()` (no prefix)
- **Endpoints**:
  - `GET /`: Basic health check
- **Response**: `{"status": "AI Project Planner Backend Running"}`
- **Purpose**: 
  - Service monitoring and availability checks
  - Load balancer health probes
  - Basic connectivity verification
- **Dependencies**: None (minimal router)

### `planner.py` - Planning Router

- **Router**: `APIRouter(prefix="/plan", tags=["Planner"])`
- **Endpoints**:
  - `POST /plan/`: Generate new project plan
  - `GET /plan/{plan_id}`: Retrieve specific plan by UUID
  - `GET /plan/`: List all stored plans
- **Dependencies**:
  - `Session` from `database.py` (via dependency injection)
  - `AIPlanner` from `ai_services.py` (via dependency injection)
- **Features**:
  - Input validation using `PlanRequest` model
  - AI-powered plan generation
  - Database persistence and retrieval
  - Error handling with HTTP exceptions
  - JSON serialization for complex data

## Request/Response Models

### PlanRequest
```python
{
    "project_name": str,
    "description": str,
    "tech_stack": list[str]
}
```

### PlanResponse
```python
{
    "summary": str,
    "phases": [
        {
            "name": str,
            "tasks": list[str]
        }
    ]
}
```

## Error Handling

- **404 Not Found**: When retrieving a non-existent plan
- **Validation Errors**: Automatic via Pydantic models
- **Internal Errors**: Logged and handled gracefully

## Authentication & Security

Currently no authentication implemented - endpoints are open. In production, consider adding:

- API key authentication
- JWT tokens
- Rate limiting
- CORS configuration

## API Design Principles

- **RESTful**: Standard HTTP methods and resource-based URLs
- **Stateless**: No server-side session state
- **Versioned**: Ready for API versioning (currently v1 implicit)
- **Documented**: Auto-generated OpenAPI/Swagger docs via FastAPI

## Testing

- **Health Check**: Simple connectivity test
- **Planner Endpoints**: 
  - Unit tests with mocked AI service
  - Integration tests with test database
  - API contract validation

## Future Enhancements

- API versioning with URL prefixes
- Pagination for list endpoints
- Filtering and search capabilities
- WebSocket support for real-time updates
- GraphQL alternative implementation

This API layer provides a clean, maintainable interface for the planning functionality while following FastAPI best practices.