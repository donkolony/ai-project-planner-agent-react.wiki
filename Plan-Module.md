# Plan Models File Documentation

This document explains the Pydantic models implemented in `backend/app/models/plan.py`, which define the API request and response schemas for the AI Project Planner Agent.

## Overview

The `plan.py` file uses Pydantic's `BaseModel` to define data structures for API communication. These models provide automatic validation, serialization, and documentation generation for the planning endpoints.

## Implementation

### File: `plan.py`

```python
from pydantic import BaseModel
from typing import List

class Phase(BaseModel):
    name: str
    tasks: List[str]

class PlanResponse(BaseModel):
    summary: str
    phases: List[Phase]

class PlanRequest(BaseModel):
    project_name: str
    description: str
    tech_stack: list[str]
```

## Model Definitions

### Phase Model

**Purpose**: Represents a single phase in a project plan

**Fields**:
- **`name: str`**: Phase title (e.g., "Planning", "Development")
- **`tasks: List[str]`**: Array of task descriptions

**Example**:
```json
{
  "name": "Backend Development",
  "tasks": [
    "Set up FastAPI project",
    "Implement user authentication",
    "Create database models"
  ]
}
```

### PlanResponse Model

**Purpose**: API response format for plan data

**Fields**:
- **`summary: str`**: AI-generated project summary
- **`phases: List[Phase]`**: Ordered list of project phases

**Example**:
```json
{
  "summary": "A comprehensive e-commerce platform with modern web technologies",
  "phases": [
    {
      "name": "Planning & Design",
      "tasks": ["Define requirements", "Create architecture diagram"]
    },
    {
      "name": "Backend Development",
      "tasks": ["Set up FastAPI", "Implement APIs"]
    }
  ]
}
```

### PlanRequest Model

**Purpose**: Input validation for plan creation requests

**Fields**:
- **`project_name: str`**: Project title
- **`description: str`**: Detailed project description
- **`tech_stack: list[str]`**: List of technologies/frameworks

**Example**:
```json
{
  "project_name": "E-commerce Platform",
  "description": "Build a modern online shopping website",
  "tech_stack": ["Python", "FastAPI", "React", "PostgreSQL"]
}
```

## Validation Rules

### Automatic Validation

Pydantic provides built-in validation for:

- **Type checking**: Ensures correct data types
- **Required fields**: All fields are required (no defaults)
- **String constraints**: Non-empty strings
- **List constraints**: Non-empty lists for `tech_stack`

### Custom Validation

While not implemented here, Pydantic supports custom validators:

```python
class PlanRequest(BaseModel):
    project_name: str
    description: str
    tech_stack: list[str]

    @field_validator('project_name')
    @classmethod
    def validate_project_name(cls, v):
        if len(v.strip()) < 3:
            raise ValueError('Project name must be at least 3 characters')
        return v.strip()
```

## Usage in API

### Request Validation

```python
from app.models.plan import PlanRequest

@app.post("/plan/")
async def create_plan(request: PlanRequest):
    # request is automatically validated
    # Type hints provide IDE support
    # Invalid requests return 422 Unprocessable Entity
    pass
```

### Response Serialization

```python
from app.models.plan import PlanResponse

@app.get("/plan/{plan_id}")
async def get_plan(plan_id: str) -> PlanResponse:
    # Return type hint generates OpenAPI schema
    # Automatic JSON serialization
    return PlanResponse(summary="...", phases=[...])
```

## JSON Schema Generation

Pydantic models automatically generate JSON schemas for API documentation:

```json
{
  "PlanRequest": {
    "type": "object",
    "properties": {
      "project_name": {"type": "string"},
      "description": {"type": "string"},
      "tech_stack": {
        "type": "array",
        "items": {"type": "string"}
      }
    },
    "required": ["project_name", "description", "tech_stack"]
  }
}
```

## Data Transformation

### API Request → Business Logic

```python
# FastAPI automatically parses JSON to PlanRequest
request = PlanRequest(...)  # From client JSON

# Access validated data
project_name = request.project_name
tech_stack = request.tech_stack
```

### Business Logic → API Response

```python
# Create response from business logic data
response = PlanResponse(
    summary=ai_generated_summary,
    phases=[
        Phase(name="Planning", tasks=["Design", "Setup"]),
        Phase(name="Development", tasks=["Code", "Test"])
    ]
)

# FastAPI serializes to JSON automatically
return response
```

## Integration with Database Models

### From API to Database

```python
# API model
request = PlanRequest(...)

# Convert to database model
db_plan = PlanDB(
    project_name=request.project_name,
    description=request.description,
    tech_stack=json.dumps(request.tech_stack),  # List → JSON string
    # ... other fields from AI processing
)
```

### From Database to API

```python
# Database model
db_plan = session.get(PlanDB, plan_id)

# Convert to API model
response = PlanResponse(
    summary=db_plan.summary,
    phases=json.loads(db_plan.phases)  # JSON string → List[Phase]
)
```

## Error Handling

### Validation Errors

Invalid requests return detailed error messages:

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "project_name"],
      "msg": "Field required"
    }
  ]
}
```

### Type Conversion Errors

```json
{
  "detail": [
    {
      "type": "string_type",
      "loc": ["body", "tech_stack"],
      "msg": "Input should be a valid string"
    }
  ]
}
```

## Testing

### Model Validation Testing

```python
def test_plan_request_validation():
    # Valid request
    request = PlanRequest(
        project_name="Test Project",
        description="Test description",
        tech_stack=["Python", "FastAPI"]
    )
    assert request.project_name == "Test Project"

    # Invalid request - missing field
    with pytest.raises(ValidationError):
        PlanRequest(
            description="Missing project_name",
            tech_stack=["Python"]
        )

    # Invalid request - wrong type
    with pytest.raises(ValidationError):
        PlanRequest(
            project_name="Test",
            description="Test",
            tech_stack="not a list"  # Should be list
        )
```

### Serialization Testing

```python
def test_response_serialization():
    response = PlanResponse(
        summary="Test summary",
        phases=[
            Phase(name="Phase 1", tasks=["Task 1", "Task 2"])
        ]
    )

    json_data = response.model_dump()
    assert json_data["summary"] == "Test summary"
    assert len(json_data["phases"]) == 1
```

## Best Practices

### Model Design

- **Descriptive names**: Use clear, descriptive field names
- **Type hints**: Leverage Python typing for better IDE support
- **Documentation**: Add docstrings for complex models
- **Consistency**: Follow consistent naming conventions

### API Design

- **Versioning**: Consider API versioning for breaking changes
- **Pagination**: Add pagination for list responses if needed
- **Filtering**: Support query parameters for filtering
- **Documentation**: Use descriptive field descriptions

## Future Enhancements

### Extended Models

```python
class PlanRequest(BaseModel):
    project_name: str
    description: str
    tech_stack: list[str]
    priority: Literal["low", "medium", "high"] = "medium"
    deadline: date | None = None
    budget: float | None = None

class PlanResponse(BaseModel):
    id: str
    summary: str
    phases: List[Phase]
    created_at: datetime
    estimated_duration: int  # days
    confidence_score: float  # AI confidence 0-1
```

### Advanced Validation

```python
class PlanRequest(BaseModel):
    project_name: str = Field(..., min_length=3, max_length=100)
    description: str = Field(..., min_length=10, max_length=1000)
    tech_stack: list[str] = Field(..., min_items=1, max_items=20)
```

### Nested Models

```python
class Task(BaseModel):
    name: str
    description: str
    estimated_hours: int
    dependencies: List[str] = []

class Phase(BaseModel):
    name: str
    description: str
    tasks: List[Task]
    estimated_days: int
```

These Pydantic models provide robust, type-safe data validation and serialization for the API endpoints.