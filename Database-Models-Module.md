# Database Models File Documentation

This document explains the database models implemented in `backend/app/models/db_models.py`, which define the database schema for the AI Project Planner Agent.

## Overview

The `db_models.py` file uses SQLModel to define database tables. SQLModel combines SQLAlchemy's ORM capabilities with Pydantic's data validation, providing a type-safe way to interact with the database.

## Implementation

### File: `db_models.py`

```python
from sqlmodel import SQLModel, Field
from typing import List
import uuid

class PlanDB(SQLModel, table=True):
    id: uuid.UUID = Field(default_factory=uuid.uuid4, primary_key=True)
    project_name: str
    description: str
    tech_stack: str  # JSON array as string
    summary: str
    phases: str  # JSON array as string
```

## Model Definition

### PlanDB Class

- **Inheritance**: `SQLModel, table=True`
  - `SQLModel`: Provides ORM functionality
  - `table=True`: Creates a database table from this class

### Fields

#### `id: uuid.UUID`
- **Type**: UUID (Universally Unique Identifier)
- **Primary Key**: Yes
- **Default**: Auto-generated using `uuid.uuid4()`
- **Purpose**: Unique identifier for each plan
- **Benefits**:
  - Globally unique across systems
  - No collision risk
  - URL-safe for API endpoints

#### `project_name: str`
- **Type**: String
- **Constraints**: Not null (implied by SQLModel)
- **Purpose**: Human-readable project title
- **Usage**: Displayed in UI and API responses

#### `description: str`
- **Type**: String
- **Purpose**: Detailed project description
- **Usage**: Input for AI plan generation

#### `tech_stack: str`
- **Type**: String (JSON array stored as string)
- **Purpose**: List of technologies/frameworks
- **Storage**: JSON-encoded array
- **Example**:
  ```python
  # Python object
  ["Python", "FastAPI", "React", "PostgreSQL"]

  # Stored as JSON string
  '["Python", "FastAPI", "React", "PostgreSQL"]'
  ```

#### `summary: str`
- **Type**: String
- **Purpose**: AI-generated project summary
- **Source**: Azure OpenAI response

#### `phases: str`
- **Type**: String (JSON array stored as string)
- **Purpose**: Structured project phases with tasks
- **Storage**: JSON-encoded array of objects
- **Example**:
  ```python
  # Python object
  [
    {"name": "Planning", "tasks": ["Design", "Setup"]},
    {"name": "Development", "tasks": ["Code", "Test"]}
  ]

  # Stored as JSON string
  '[{"name": "Planning", "tasks": ["Design", "Setup"]}, {"name": "Development", "tasks": ["Code", "Test"]}]'
  ```

## Why JSON Storage?

### SQLite Limitations

SQLite doesn't natively support:
- Arrays/lists
- Nested objects
- Complex data structures

### Solution

Store complex data as JSON strings:
- **Flexibility**: Store any valid JSON structure
- **Simplicity**: Single text column per complex field
- **Performance**: Fast serialization/deserialization
- **Compatibility**: Works with any SQL database

### Trade-offs

**Advantages**:
- Easy to extend data structure
- No schema changes for new fields
- Simple queries for exact matches

**Disadvantages**:
- No SQL queries on JSON content
- Data integrity relies on application code
- Potential for invalid JSON storage

## Database Schema

The model generates this SQLite table:

```sql
CREATE TABLE plandb (
    id TEXT PRIMARY KEY,
    project_name TEXT NOT NULL,
    description TEXT NOT NULL,
    tech_stack TEXT NOT NULL,
    summary TEXT NOT NULL,
    phases TEXT NOT NULL
);
```

## Usage Examples

### Creating Records

```python
from app.models.db_models import PlanDB
import json

# Create new plan
plan = PlanDB(
    project_name="E-commerce App",
    description="Online shopping platform",
    tech_stack=json.dumps(["Python", "Django", "React"]),
    summary="A modern e-commerce solution",
    phases=json.dumps([
        {"name": "Setup", "tasks": ["Init project", "Setup DB"]},
        {"name": "Development", "tasks": ["Build API", "Create UI"]}
    ])
)

# Save to database
session.add(plan)
session.commit()
```

### Querying Records

```python
from sqlmodel import select

# Get all plans
plans = session.exec(select(PlanDB)).all()

# Get specific plan
plan = session.get(PlanDB, plan_id)

# Query by project name
plan = session.exec(
    select(PlanDB).where(PlanDB.project_name == "My Project")
).first()
```

### Converting to API Format

```python
import json

# Convert database record to API response
api_response = {
    "summary": plan.summary,
    "phases": json.loads(plan.phases)  # Parse JSON string back to list
}
```

## Table Creation

### Automatic Creation

```python
from app.core.database import init_db

# Creates all tables defined in db_models.py
init_db()
```

This calls `SQLModel.metadata.create_all(engine)` which:
- Inspects all `table=True` classes
- Generates CREATE TABLE statements
- Executes them on the database

## Relationships

Currently, `PlanDB` is a standalone table with no relationships. Future enhancements could include:

- **User ownership**: Foreign key to user table
- **Plan templates**: Reference to template plans
- **Audit trail**: Link to change history

## Indexing

### Current Indexes

- **Primary Key**: Automatic index on `id`
- **No additional indexes**: Simple queries don't require them

### Potential Future Indexes

```python
# For performance if needed
class PlanDB(SQLModel, table=True):
    # ... fields ...
    __table_args__ = (
        Index('idx_project_name', 'project_name'),
    )
```

## Data Integrity

### Constraints

- **Primary Key**: Ensures unique IDs
- **Not Null**: All fields required (SQLModel default)
- **Type Validation**: SQLModel enforces types

### Application-Level Validation

- JSON validation before storage
- Business rule validation in services
- API-level validation via Pydantic

## Migration Strategy

### Current Approach

- **Simple Schema**: No migrations needed yet
- **Development Focus**: Drop and recreate for schema changes

### Production Migration

For production, consider:
- **Alembic**: SQLAlchemy migration tool
- **Versioned Schemas**: Track schema changes
- **Data Migration**: Transform existing data

## Testing

### Model Testing

```python
def test_plan_creation():
    plan = PlanDB(
        project_name="Test",
        description="Test desc",
        tech_stack='["Python"]',
        summary="Test summary",
        phases='[]'
    )
    assert plan.id is not None
    assert isinstance(plan.id, uuid.UUID)
```

### Database Integration Testing

```python
def test_plan_storage(session):
    plan = PlanDB(project_name="Test", ...)
    session.add(plan)
    session.commit()

    retrieved = session.get(PlanDB, plan.id)
    assert retrieved.project_name == "Test"
```

## Performance Considerations

### Query Performance

- **Simple Queries**: Current usage is efficient
- **No Joins**: Single table queries are fast
- **JSON Storage**: May impact complex filtering

### Optimization Opportunities

- **Indexes**: Add for frequently queried fields
- **Caching**: Cache frequently accessed plans
- **Pagination**: Implement for large result sets

## Future Enhancements

### Extended Schema

```python
class PlanDB(SQLModel, table=True):
    # ... existing fields ...
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
    user_id: uuid.UUID = Field(foreign_key="user.id")
    is_template: bool = Field(default=False)
    tags: str  # JSON array of tags
```

### Advanced Features

- **Full-text search**: On project_name and description
- **Versioning**: Track plan changes over time
- **Soft deletes**: Mark plans as deleted
- **Audit logging**: Track who created/modified plans

This database model provides a solid foundation for storing and retrieving project plans with flexible JSON-based data structures.