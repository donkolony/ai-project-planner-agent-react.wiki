# App Folder Overview

This document provides a detailed overview of the `backend/app/` directory, which contains the core application logic for the AI Project Planner Agent backend.

## Purpose

The `app/` folder is the heart of the FastAPI application, organized into modular components following clean architecture principles. It separates concerns into API routes, business logic, data models, and infrastructure.

## Directory Structure

```
app/
├── main.py              # Application entry point
├── api/                 # API route definitions
│   ├── health.py        # Health check endpoints
│   └── planner.py       # Project planning endpoints
├── core/                # Core infrastructure
│   ├── config.py        # Configuration management
│   └── database.py      # Database setup and sessions
├── models/              # Data models and schemas
│   ├── db_models.py     # Database table definitions
│   └── plan.py          # API request/response models
└── services/            # Business logic services
    └── ai_services.py   # AI planning service
```

## Modules

### `main.py` - Application Entry Point

- **Purpose**: Initializes the FastAPI application instance
- **Responsibilities**:
  - Creates the `FastAPI` app with title and version
  - Registers API routers (`health_router`, `planner_router`)
  - Imports settings from `core.config`
- **Design**: Minimal file focused only on app creation and routing

### `api/` - API Layer

Handles HTTP requests and responses using FastAPI routers.

#### `health.py`
- **Endpoints**: Basic health check (likely `GET /health`)
- **Purpose**: Monitoring and load balancer health checks
- **Implementation**: Simple router with minimal dependencies

#### `planner.py`
- **Endpoints**:
  - `POST /plan/`: Generate new project plan
  - `GET /plan/{id}`: Retrieve specific plan by UUID
  - `GET /plan/`: List all stored plans
- **Dependencies**: Uses `AIPlanner` service and database sessions
- **Features**: Input validation, error handling, JSON serialization

### `core/` - Infrastructure Layer

Provides foundational services used throughout the application.

#### `config.py`
- **Purpose**: Centralized configuration management
- **Implementation**: Pydantic `BaseSettings` with environment variable support
- **Settings**:
  - App metadata (name, environment)
  - Azure OpenAI credentials and endpoints
- **Features**: LRU-cached singleton pattern for settings access

#### `database.py`
- **Purpose**: Database connection and session management
- **Implementation**: SQLModel with SQLite engine
- **Features**:
  - `init_db()`: Creates database tables
  - `get_session()`: Dependency injection for database sessions
  - Echo mode enabled for development logging

### `models/` - Data Models Layer

Defines data structures for validation and persistence.

#### `plan.py`
- **Purpose**: API request/response schemas
- **Models**:
  - `PlanRequest`: Input for plan generation (project_name, description, tech_stack)
  - `PlanResponse`: Output with summary and phases
  - `Phase`: Individual project phase with name and tasks
- **Implementation**: Pydantic BaseModel for validation and serialization

#### `db_models.py`
- **Purpose**: Database table schemas
- **Models**:
  - `PlanDB`: SQLModel table for storing plans
- **Features**:
  - UUID primary keys
  - JSON string storage for complex data (tech_stack, phases)
  - Automatic table creation via SQLModel metadata

### `services/` - Business Logic Layer

Contains domain logic and external integrations.

#### `ai_services.py`
- **Purpose**: AI-powered project planning
- **Class**: `AIPlanner`
- **Features**:
  - Azure OpenAI integration for plan generation
  - Structured prompt engineering
  - JSON response parsing with error handling
  - Fallback responses for robustness
- **Dependencies**: Requires Azure OpenAI credentials from config

## Architecture Patterns

- **Layered Architecture**: Clear separation between API, services, models, and core
- **Dependency Injection**: FastAPI's dependency system for sessions and services
- **Repository Pattern**: Database operations abstracted through SQLModel
- **Service Layer**: Business logic isolated in service classes

## Data Flow

1. **API Layer** receives HTTP requests
2. **Validation** occurs via Pydantic models
3. **Business Logic** handled by services (AI processing)
4. **Persistence** managed through database models
5. **Response** formatted and returned via API layer

## Testing Considerations

- Each layer can be tested independently
- Services can be mocked for unit testing
- Database operations use test sessions
- API endpoints tested via HTTP client calls

This modular structure enables maintainable, testable, and scalable code organization.