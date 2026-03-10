# Architecture Overview

This document provides a high-level overview of the AI Project Planner Agent backend architecture. The application is built as a modular FastAPI-based web service that leverages AI to generate software project plans.

## High-Level Architecture

The backend follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────┐
│   API Layer     │  (FastAPI routers)
├─────────────────┤
│ Services Layer  │  (Business logic, AI integration)
├─────────────────┤
│  Models Layer   │  (Data models, validation)
├─────────────────┤
│   Core Layer    │  (Configuration, database)
└─────────────────┘
```

## Components

### API Layer (`app/api/`)

The API layer handles HTTP requests and responses using FastAPI routers. It includes:

- **`health.py`**: Basic health check endpoint
- **`planner.py`**: Main planning endpoints
  - `POST /plan/`: Generate a new project plan using AI
  - `GET /plan/{id}`: Retrieve a specific plan by ID
  - `GET /plan/`: List all stored plans

Endpoints use dependency injection for database sessions and AI services.

### Services Layer (`app/services/`)

Contains business logic and external integrations:

- **`ai_services.py`**: `AIPlanner` class
  - Integrates with Azure OpenAI to generate project plans
  - Parses AI responses into structured data
  - Handles errors gracefully with fallback responses

### Models Layer (`app/models/`)

Defines data structures and validation:

- **`plan.py`**: Pydantic models for API requests/responses
  - `PlanRequest`: Input for plan generation
  - `PlanResponse`: Output with summary and phases
  - `Phase`: Individual project phases with tasks

- **`db_models.py`**: SQLModel database schemas
  - `PlanDB`: Database table for storing plans
  - Uses UUID primary keys and JSON storage for complex data

### Core Layer (`app/core/`)

Infrastructure and configuration:

- **`config.py`**: Application settings using Pydantic
  - Environment variables for Azure OpenAI configuration
  - App metadata (name, version, environment)

- **`database.py`**: Database setup and session management
  - SQLite database with SQLModel ORM
  - Session dependency for API endpoints

## Data Flow

1. **Request**: Client sends `POST /plan/` with project details
2. **Validation**: Pydantic validates input data
3. **AI Processing**: `AIPlanner` calls Azure OpenAI with structured prompt
4. **Response Parsing**: AI JSON output parsed into `PlanResponse` format
5. **Persistence**: Plan saved to SQLite database via SQLModel
6. **Response**: Structured plan returned to client

For retrieval (`GET` endpoints):
1. **Query**: Database queried using SQLModel
2. **Serialization**: DB records converted to API response format
3. **Response**: Plan data returned as JSON

## Technologies Used

- **Framework**: FastAPI (ASGI web framework)
- **ORM**: SQLModel (SQLAlchemy + Pydantic integration)
- **Database**: SQLite (file-based, suitable for development/demo)
- **AI Integration**: Azure OpenAI (GPT models via REST API)
- **Validation**: Pydantic (data validation and serialization)
- **Dependency Management**: uv (modern Python package manager)
- **Testing**: pytest (unit and integration tests)

## Database Schema

The main entity is `PlanDB`:

```sql
CREATE TABLE plandb (
    id UUID PRIMARY KEY,
    project_name TEXT NOT NULL,
    description TEXT NOT NULL,
    tech_stack TEXT NOT NULL,  -- JSON array as string
    summary TEXT NOT NULL,
    phases TEXT NOT NULL       -- JSON array as string
);
```

- `tech_stack` and `phases` stored as JSON strings for flexibility
- UUID primary keys for uniqueness
- No foreign keys (single table design)

## Deployment and Running

- **Development**: Run with `uvicorn app.main:app --reload`
- **Database**: Auto-initialized on first run via `init_db()`
- **Environment**: Requires Azure OpenAI credentials via environment variables
- **Packaging**: Managed via `pyproject.toml` with uv

The architecture is designed for simplicity and scalability, with clear boundaries between layers allowing for easy testing and maintenance.