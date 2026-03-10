# Planner API Endpoints Documentation

This document explains the planner endpoints implemented in `backend/app/api/planner.py`, which provide the core functionality for generating and managing AI-powered project plans.

## Overview

The planner API enables users to create, retrieve, and list project plans using AI assistance. It integrates with Azure OpenAI to generate structured project plans based on user input.

## Implementation

### File: `planner.py`

The file defines a FastAPI router with three main endpoints for plan management.

## Endpoints

### 1. Generate Plan

**Endpoint**: `POST /plan/`

**Purpose**: Creates a new project plan using AI based on user specifications.

**Request Body**:
```json
{
  "project_name": "E-commerce Platform",
  "description": "Build a modern e-commerce website with payment integration",
  "tech_stack": ["Python", "FastAPI", "React", "PostgreSQL"]
}
```

**Response**:
```json
{
  "summary": "A comprehensive e-commerce platform with modern web technologies",
  "phases": [
    {
      "name": "Planning & Design",
      "tasks": [
        "Define requirements and user stories",
        "Create system architecture diagram",
        "Design database schema"
      ]
    },
    {
      "name": "Backend Development",
      "tasks": [
        "Set up FastAPI project structure",
        "Implement user authentication",
        "Create product and order APIs"
      ]
    }
  ]
}
```

**Process**:
1. Validates input using `PlanRequest` model
2. Calls `AIPlanner.generate_plan()` with user input
3. Parses AI response into structured format
4. Saves plan to database with generated UUID
5. Returns plan data to client

### 2. Get Specific Plan

**Endpoint**: `GET /plan/{plan_id}`

**Purpose**: Retrieves a specific project plan by its unique identifier.

**Parameters**:
- `plan_id`: UUID of the plan (URL path parameter)

**Response**: Same format as generate plan response

**Error Responses**:
- `404 Not Found`: If plan with given ID doesn't exist

### 3. List All Plans

**Endpoint**: `GET /plan/`

**Purpose**: Returns a list of all stored project plans.

**Response**:
```json
[
  {
    "summary": "E-commerce platform summary...",
    "phases": [...]
  },
  {
    "summary": "Mobile app summary...",
    "phases": [...]
  }
]
```

## Data Models

### PlanRequest
```python
class PlanRequest(BaseModel):
    project_name: str
    description: str
    tech_stack: list[str]
```

### PlanResponse
```python
class PlanResponse(BaseModel):
    summary: str
    phases: List[Phase]

class Phase(BaseModel):
    name: str
    tasks: List[str]
```

## Dependencies

The endpoints use FastAPI's dependency injection system:

- **`get_session`**: Provides database session for data persistence
- **`get_ai_planner`**: Provides AIPlanner instance for plan generation

## AI Integration

### Prompt Engineering

The AI receives a structured prompt including:
- Project name, description, and tech stack
- Instructions to return JSON with summary and phases
- Specific format requirements

### Error Handling

- AI service errors are logged and fallback responses provided
- JSON parsing errors handled gracefully
- Database errors result in HTTP 500 responses

## Database Storage

Plans are stored in SQLite using SQLModel:

- **Table**: `PlanDB`
- **Fields**:
  - `id`: UUID primary key
  - `project_name`: String
  - `description`: String
  - `tech_stack`: JSON string (array)
  - `summary`: String
  - `phases`: JSON string (array of objects)

## Usage Examples

### Create a Plan

```bash
curl -X POST "http://localhost:8000/plan/" \
  -H "Content-Type: application/json" \
  -d '{
    "project_name": "Task Manager App",
    "description": "A web app for managing daily tasks",
    "tech_stack": ["Python", "Django", "React"]
  }'
```

### Get a Plan

```bash
curl "http://localhost:8000/plan/123e4567-e89b-12d3-a456-426614174000"
```

### List All Plans

```bash
curl "http://localhost:8000/plan/"
```

## Error Handling

### Validation Errors
- Missing required fields
- Invalid data types
- Automatic Pydantic validation

### Business Logic Errors
- Plan not found (404)
- AI service unavailable (500)
- Database connection issues (500)

## Performance Considerations

- AI calls are synchronous (may take 5-30 seconds)
- Database queries are optimized with SQLModel
- Consider implementing caching for frequently accessed plans
- Rate limiting may be needed for AI endpoints

## Testing

### Unit Tests
- Mock AI service for fast testing
- Test input validation
- Test error scenarios

### Integration Tests
- Full request/response cycle
- Database persistence verification
- AI service integration (with test credentials)

## Security Considerations

- Input sanitization via Pydantic
- No authentication currently implemented
- Consider API keys for production use
- Rate limiting for AI generation endpoints

## Future Enhancements

- **Plan Updates**: `PUT /plan/{id}` for modifying plans
- **Plan Deletion**: `DELETE /plan/{id}`
- **Filtering**: Query parameters for filtering plans
- **Pagination**: Limit/offset for large result sets
- **Plan Templates**: Pre-defined plan structures
- **Export Options**: PDF/JSON export formats

This API provides a complete CRUD interface for AI-generated project plans with robust error handling and data validation.