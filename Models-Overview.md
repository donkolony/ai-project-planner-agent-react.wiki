# Models Folder Overview

This document provides an overview of the `backend/app/models/` directory, which contains data models and schemas for the AI Project Planner Agent backend.

## Purpose

The `models/` folder defines the data structures used throughout the application. It separates data validation (Pydantic models) from data persistence (SQLModel schemas), following clean architecture principles.

## Directory Structure

```
models/
├── db_models.py     # Database table definitions (SQLModel)
└── plan.py          # API request/response models (Pydantic)
```

## Modules

### `db_models.py` - Database Schemas

- **Purpose**: Defines database tables using SQLModel
- **ORM**: SQLModel (combines SQLAlchemy + Pydantic)
- **Tables**:
  - `PlanDB`: Main table for storing project plans
- **Features**:
  - UUID primary keys for uniqueness
  - JSON string storage for complex data structures
  - Automatic table creation via metadata

### `plan.py` - API Data Models

- **Purpose**: Defines request/response schemas for API endpoints
- **Framework**: Pydantic BaseModel
- **Models**:
  - `PlanRequest`: Input validation for plan creation
  - `PlanResponse`: Output format for plan data
  - `Phase`: Structure for project phases
- **Features**:
  - Automatic validation and serialization
  - Type hints for IDE support
  - JSON schema generation for API documentation

## Data Flow

### API Request → Database

1. **Client** sends JSON request
2. **Pydantic** validates and parses into `PlanRequest`
3. **Business Logic** processes the data
4. **SQLModel** converts to `PlanDB` for database storage

### Database → API Response

1. **SQLModel** queries database, returns `PlanDB` instances
2. **Business Logic** processes the data
3. **Pydantic** converts to `PlanResponse` for JSON serialization
4. **FastAPI** returns JSON response to client

## Model Definitions

### Database Model: PlanDB

```python
class PlanDB(SQLModel, table=True):
    id: uuid.UUID = Field(default_factory=uuid.uuid4, primary_key=True)
    project_name: str
    description: str
    tech_stack: str  # JSON array as string
    summary: str
    phases: str      # JSON array as string
```

### API Models

```python
class PlanRequest(BaseModel):
    project_name: str
    description: str
    tech_stack: list[str]

class Phase(BaseModel):
    name: str
    tasks: List[str]

class PlanResponse(BaseModel):
    summary: str
    phases: List[Phase]
```

## Data Transformation

### Storage Format

Complex data (arrays, objects) is stored as JSON strings in SQLite:

```python
# Original data
tech_stack = ["Python", "FastAPI", "React"]
phases = [
    {"name": "Planning", "tasks": ["Design", "Setup"]},
    {"name": "Development", "tasks": ["Code", "Test"]}
]

# Stored as JSON strings
db_plan.tech_stack = json.dumps(tech_stack)
db_plan.phases = json.dumps(phases)
```

### Retrieval Format

JSON strings are parsed back to Python objects:

```python
# Retrieved from database
tech_stack = json.loads(db_plan.tech_stack)
phases = json.loads(db_plan.phases)
```

## Validation Rules

### PlanRequest Validation

- `project_name`: Required string, non-empty
- `description`: Required string, non-empty
- `tech_stack`: Required list of strings, minimum 1 item

### PlanResponse Validation

- `summary`: Required string
- `phases`: Required list of Phase objects
- Each `Phase`: Must have name and tasks list

## Database Schema

The SQLite table structure:

```sql
CREATE TABLE plandb (
    id TEXT PRIMARY KEY,        -- UUID as string
    project_name TEXT NOT NULL,
    description TEXT NOT NULL,
    tech_stack TEXT NOT NULL,   -- JSON string
    summary TEXT NOT NULL,
    phases TEXT NOT NULL        -- JSON string
);
```

## Usage Examples

### Creating a Plan

```python
# API input validation
request = PlanRequest(
    project_name="My App",
    description="A web application",
    tech_stack=["Python", "FastAPI"]
)

# Database storage
db_plan = PlanDB(
    project_name=request.project_name,
    description=request.description,
    tech_stack=json.dumps(request.tech_stack),
    summary=ai_summary,
    phases=json.dumps(ai_phases)
)
```

### Retrieving a Plan

```python
# Database query
db_plan = session.get(PlanDB, plan_id)

# API response
response = PlanResponse(
    summary=db_plan.summary,
    phases=json.loads(db_plan.phases)
)
```

## Testing

### Model Testing

```python
def test_plan_request_validation():
    # Valid request
    request = PlanRequest(
        project_name="Test",
        description="Test desc",
        tech_stack=["Python"]
    )
    assert request.project_name == "Test"

    # Invalid request (missing field)
    with pytest.raises(ValidationError):
        PlanRequest(project_name="Test")  # missing description
```

### Data Transformation Testing

```python
def test_json_storage():
    original = ["Python", "FastAPI"]
    stored = json.dumps(original)
    retrieved = json.loads(stored)
    assert retrieved == original
```

## Best Practices

### Model Design

- **Single Responsibility**: Each model has one clear purpose
- **Type Safety**: Use specific types, avoid `Any`
- **Validation**: Leverage Pydantic's validation features
- **Documentation**: Add docstrings and examples

### Database Design

- **Normalization**: Avoid redundant data
- **Indexing**: Primary keys and foreign keys as needed
- **Constraints**: Use database constraints for data integrity
- **Migrations**: Plan for schema changes

## Future Enhancements

### Additional Models

- **User models**: For authentication and authorization
- **Audit models**: For tracking changes and history
- **Template models**: For reusable plan structures

### Advanced Features

- **Versioning**: Track model changes over time
- **Soft Deletes**: Mark records as deleted instead of removing
- **Relationships**: Foreign keys and joins between tables
- **Caching**: Cache frequently accessed model data

This models layer provides a solid foundation for data handling with clear separation between API contracts and database persistence.