# Test Get Plan File Documentation

This document explains the pytest test file `backend/tests/test_get_plan.py`, which tests the plan retrieval API endpoint.

## Overview

The `test_get_plan.py` file contains a pytest test function that verifies the `/plan/{id}` GET endpoint works correctly. It creates a test plan in the database, then retrieves it via the API and validates that the returned data matches what was stored.

## Implementation

### File: `test_get_plan.py`

```python
import json
from uuid import uuid4
from fastapi.testclient import TestClient
from app.main import app
from app.models.db_models import PlanDB

client = TestClient(app)

def test_get_plan_by_id(get_test_session):
    session = get_test_session

    plan = PlanDB(
        id=uuid4(),
        project_name="Test Project",
        description="Test Description",
        tech_stack=json.dumps(["Python", "FastAPI"]),
        summary="Mocked summary",
        phases=json.dumps([{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]),
    )
    session.add(plan)
    session.commit()
    session.refresh(plan)

    response = client.get(f"/plan/{plan.id}")
    assert response.status_code == 200

    data = response.json()
    assert data["summary"] == "Mocked summary"
    assert data["phases"] == [{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]
```

## Key Components

### Imports

```python
import json
from uuid import uuid4
from fastapi.testclient import TestClient
from app.main import app
from app.models.db_models import PlanDB
```

- **json**: For JSON serialization/deserialization of complex data
- **uuid4**: Generates unique identifiers for test plans
- **TestClient**: FastAPI's testing client for HTTP requests
- **app**: The FastAPI application instance
- **PlanDB**: Database model for plans

### Test Client Setup

```python
client = TestClient(app)
```

- **TestClient**: Creates a client for testing FastAPI endpoints
- **App Instance**: Uses the main application with test overrides
- **Scope**: Module-level client for reuse across tests

### Test Function

```python
def test_get_plan_by_id(get_test_session):
```

- **Naming**: Follows pytest convention (test_ prefix)
- **Parameter**: Uses `get_test_session` fixture from conftest.py
- **Scope**: Tests plan retrieval by ID functionality

### Database Session

```python
session = get_test_session
```

- **Fixture Usage**: Gets test database session
- **Isolation**: Each test gets a clean database state
- **Context**: Session automatically cleaned up after test

### Test Plan Creation

```python
plan = PlanDB(
    id=uuid4(),
    project_name="Test Project",
    description="Test Description",
    tech_stack=json.dumps(["Python", "FastAPI"]),
    summary="Mocked summary",
    phases=json.dumps([{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]),
)
```

- **UUID Generation**: Creates unique plan identifier
- **Data Serialization**: Tech stack and phases stored as JSON strings
- **Realistic Data**: Represents actual plan structure
- **Complete Record**: All required fields populated

### Database Operations

```python
session.add(plan)
session.commit()
session.refresh(plan)
```

- **Add**: Stages plan for database insertion
- **Commit**: Saves plan to test database
- **Refresh**: Updates plan object with database-generated values

### HTTP Request

```python
response = client.get(f"/plan/{plan.id}")
```

- **Method**: GET request for plan retrieval
- **Endpoint**: `/plan/{id}` with actual plan ID
- **Dynamic URL**: Uses f-string with plan ID
- **Client**: TestClient handles the request

### Status Code Assertion

```python
assert response.status_code == 200
```

- **Success Verification**: Confirms endpoint returns 200 OK
- **API Contract**: Validates successful retrieval
- **Error Detection**: Fails if plan not found or server error

### Response Validation

```python
data = response.json()
assert data["summary"] == "Mocked summary"
assert data["phases"] == [{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]
```

- **JSON Parsing**: Converts response to Python dictionary
- **Data Integrity**: Verifies returned data matches stored data
- **Structure Check**: Ensures correct response format

## How It Works

### Test Execution Flow

1. **Setup**: Get test database session
2. **Create**: Build PlanDB object with test data
3. **Persist**: Save plan to test database
4. **Request**: GET request to `/plan/{id}` endpoint
5. **Process**: FastAPI retrieves and formats plan data
6. **Validate**: Assertions check response correctness

### Database Integration

The test uses the test database setup from `conftest.py`:

```python
# Test database is SQLite file-based
TEST_SQLITE_URL = "sqlite:///./test.db"
engine = create_engine(TEST_SQLITE_URL, echo=False)
```

- **Isolation**: Separate database for testing
- **Persistence**: Data survives within test but cleaned between tests
- **Real SQL**: Uses actual database operations, not mocks

### API Endpoint Flow

The test exercises this data flow:

1. **HTTP GET** → `/plan/{id}`
2. **Router** → `planner.py` get_plan function
3. **Database Query** → Retrieve PlanDB by ID
4. **Data Transformation** → Convert DB model to API response
5. **JSON Response** → Return formatted plan data

## Test Coverage

### What It Tests

- **Database Retrieval**: Plan lookup by ID works
- **Data Serialization**: JSON fields properly deserialized
- **API Response**: Correct response format and status
- **Data Integrity**: Stored data matches retrieved data
- **Error Handling**: Implicit 404 testing (would fail if not found)

### What It Doesn't Test

- **Plan Creation**: Focuses on retrieval, not creation
- **Invalid IDs**: Only tests valid ID scenario
- **Authentication**: No access control testing
- **Performance**: No timing or load testing
- **Edge Cases**: Empty plans, large datasets, etc.

## Running the Test

### Individual Test Execution

```bash
# Run this specific test
pytest tests/test_get_plan.py::test_get_plan_by_id -v

# Run with verbose output
pytest tests/test_get_plan.py -v

# Run with coverage
pytest tests/test_get_plan.py --cov=app --cov-report=term
```

### Full Test Suite

```bash
# Run all tests
pytest

# Run tests directory
pytest tests/
```

### Expected Output

```
tests/test_get_plan.py::test_get_plan_by_id PASSED
```

## Test Data

### PlanDB Structure

The test creates a plan with this structure:

```python
PlanDB(
    id=UUID('...'),  # Auto-generated
    project_name="Test Project",
    description="Test Description", 
    tech_stack='["Python", "FastAPI"]',  # JSON string
    summary="Mocked summary",
    phases='[{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]'  # JSON string
)
```

### Expected API Response

```json
{
  "summary": "Mocked summary",
  "phases": [
    {
      "name": "Phase 1",
      "tasks": ["Task 1", "Task 2"]
    }
  ]
}
```

### Data Transformation

- **Database Storage**: Complex data as JSON strings
- **API Response**: Parsed JSON objects
- **Type Conversion**: String → List/Dict

## Assertions Explained

### Status Code Assertion

```python
assert response.status_code == 200
```

- **Purpose**: Verify successful retrieval
- **Expected**: 200 OK when plan exists
- **Contract**: API promises 200 for found plans

### Summary Assertion

```python
assert data["summary"] == "Mocked summary"
```

- **Purpose**: Verify summary field integrity
- **Direct Comparison**: Exact string match
- **Data Preservation**: Ensures no corruption in storage/retrieval

### Phases Assertion

```python
assert data["phases"] == [{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]
```

- **Purpose**: Verify complex data structure
- **JSON Parsing**: Confirms proper deserialization
- **Nested Structure**: Validates array of objects with arrays

## Error Scenarios

### Common Test Failures

#### Database Connection Issues

```
sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) no such table: plans
```

**Causes**:
- Test database not initialized
- conftest.py fixtures not running
- Database schema issues

#### Plan Not Found

```
AssertionError: assert 404 == 200
```

**Causes**:
- Plan ID not properly committed
- Session rollback issues
- Database transaction problems

#### Data Serialization Errors

```
json.decoder.JSONDecodeError: Expecting ',' delimiter
```

**Causes**:
- Invalid JSON in database fields
- Encoding issues with special characters
- Data corruption during storage

#### Response Structure Mismatch

```
AssertionError: assert [{'name': 'Phase 1', 'tasks': ['Task 1']}] == [{'name': 'Phase 1', 'tasks': ['Task 1', 'Task 2']}]
```

**Causes**:
- API response transformation changed
- Database data doesn't match expectations
- JSON parsing differences

## Best Practices

### Test Data Management

- **Realistic Data**: Use representative test data
- **Unique IDs**: Always generate unique identifiers
- **Complete Records**: Populate all required fields
- **Serializable Data**: Ensure JSON fields are valid

### Database Testing

- **Transaction Management**: Use proper commit/refresh patterns
- **Cleanup**: Rely on conftest.py for database cleanup
- **Isolation**: Each test should be independent
- **Performance**: Keep database operations minimal

### Assertion Strategy

- **Exact Matching**: Verify exact data integrity
- **Type Checking**: Ensure correct data types
- **Structure Validation**: Check nested object structures
- **Minimal Assertions**: Focus on critical data fields

## Integration with Test Suite

### Related Tests

- **test_create_plan.py**: Tests plan creation (opposite operation)
- **test_list_plans.py**: Tests plan listing (bulk retrieval)
- **conftest.py**: Provides database fixtures

### Shared Components

Uses multiple conftest.py fixtures:

- **Database Engine**: SQLite test database
- **Session Management**: Test database sessions
- **Schema Setup**: Automatic table creation/cleanup
- **Dependency Overrides**: Mock AI services

### Test Categories

- **Database Tests**: Tests database operations
- **API Tests**: Tests HTTP endpoints
- **Integration Tests**: Tests full request-response cycle

## Maintenance

### Updating Test Data

When database schema changes:

```python
# Add new fields to test plan
plan = PlanDB(
    id=uuid4(),
    project_name="Test Project",
    description="Test Description",
    tech_stack=json.dumps(["Python", "FastAPI"]),
    summary="Mocked summary",
    phases=json.dumps([{"name": "Phase 1", "tasks": ["Task 1", "Task 2"]}]),
    # Add new fields here
    created_at=datetime.utcnow(),
    updated_at=datetime.utcnow()
)
```

### Adding Test Variations

```python
def test_get_plan_minimal_data():
    # Test with minimal required fields
    pass

def test_get_plan_complex_phases():
    # Test with multiple complex phases
    pass

def test_get_plan_not_found():
    # Test 404 response for non-existent plan
    pass
```

### Response Format Changes

When API response format changes:

```python
# Update assertions to match new format
assert data["data"]["summary"] == "Mocked summary"  # If nested under 'data'
assert data["phases"][0]["title"] == "Phase 1"  # If field renamed
```

## Future Enhancements

### Additional Test Cases

```python
def test_get_plan_with_metadata():
    # Test plans with additional metadata fields
    pass

def test_get_plan_large_dataset():
    # Test with many phases/tasks
    pass

def test_get_plan_unicode_content():
    # Test with international characters
    pass
```

### Error Testing

```python
def test_get_plan_invalid_id():
    # Test with malformed UUID
    response = client.get("/plan/invalid-id")
    assert response.status_code == 422  # Validation error

def test_get_plan_not_found():
    # Test with non-existent but valid UUID
    fake_id = uuid4()
    response = client.get(f"/plan/{fake_id}")
    assert response.status_code == 404
```

### Performance Validation

```python
def test_get_plan_performance():
    # Test retrieval speed
    import time
    start = time.time()
    response = client.get(f"/plan/{plan.id}")
    duration = time.time() - start
    assert duration < 0.05  # Should be very fast
```

### Data Integrity Checks

```python
def validate_retrieved_plan(original_plan, retrieved_data):
    """Comprehensive validation of retrieved plan"""
    assert retrieved_data["summary"] == original_plan.summary
    assert retrieved_data["phases"] == json.loads(original_plan.phases)
    # Additional validations...
```

This test file provides critical coverage for the plan retrieval functionality, ensuring that data stored in the database can be correctly retrieved and formatted through the API endpoints.