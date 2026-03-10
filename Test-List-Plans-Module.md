# Test List Plans File Documentation

This document explains the pytest test file `backend/tests/test_list_plans.py`, which tests the plan listing API endpoint.

## Overview

The `test_list_plans.py` file contains a pytest test function that verifies the `/plan/` GET endpoint (without ID parameter) works correctly. It creates multiple test plans in the database, then retrieves all plans via the API and validates that the returned list contains the expected plans with correct data.

## Implementation

### File: `test_list_plans.py`

```python
import json
from fastapi.testclient import TestClient
from uuid import uuid4
from app.main import app
from app.models.db_models import PlanDB

client = TestClient(app)

def test_list_plans(get_test_session):
    session = get_test_session

    # Create multiple plans
    plans = [
        PlanDB(
            id=uuid4(),
            project_name=f"Project {i}",
            description="Desc",
            tech_stack=json.dumps(["Python"]),
            summary=f"Summary {i}",
            phases=json.dumps([{"name": f"Phase {i}", "tasks": ["Task 1"]}]),
        )
        for i in range(2)
    ]
    session.add_all(plans)
    session.commit()

    response = client.get("/plan/")
    assert response.status_code == 200

    data = response.json()
    assert isinstance(data, list)
    assert len(data) == 2
    for i, plan in enumerate(data):
        assert plan["summary"] == f"Summary {i}"
        assert plan["phases"] == [{"name": f"Phase {i}", "tasks": ["Task 1"]}]
```

## Key Components

### Imports

```python
import json
from fastapi.testclient import TestClient
from uuid import uuid4
from app.main import app
from app.models.db_models import PlanDB
```

- **json**: For JSON serialization of complex data fields
- **TestClient**: FastAPI's testing client for HTTP requests
- **uuid4**: Generates unique identifiers for test plans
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
def test_list_plans(get_test_session):
```

- **Naming**: Follows pytest convention (test_ prefix)
- **Parameter**: Uses `get_test_session` fixture from conftest.py
- **Scope**: Tests plan listing functionality

### Database Session

```python
session = get_test_session
```

- **Fixture Usage**: Gets isolated test database session
- **Isolation**: Each test gets a clean database state
- **Context**: Session automatically managed and cleaned up

### Multiple Plan Creation

```python
# Create multiple plans
plans = [
    PlanDB(
        id=uuid4(),
        project_name=f"Project {i}",
        description="Desc",
        tech_stack=json.dumps(["Python"]),
        summary=f"Summary {i}",
        phases=json.dumps([{"name": f"Phase {i}", "tasks": ["Task 1"]}]),
    )
    for i in range(2)
]
```

- **List Comprehension**: Creates multiple PlanDB objects
- **Unique IDs**: Each plan gets a unique UUID
- **Parameterized Data**: Uses loop variable for differentiation
- **JSON Serialization**: Complex fields stored as JSON strings

### Bulk Database Insertion

```python
session.add_all(plans)
session.commit()
```

- **add_all**: Stages multiple plans for insertion
- **Bulk Operation**: More efficient than individual adds
- **Commit**: Saves all plans to test database
- **Transaction**: All-or-nothing operation

### HTTP Request

```python
response = client.get("/plan/")
```

- **Method**: GET request for plan listing
- **Endpoint**: `/plan/` without ID parameter (list all)
- **Query**: Retrieves all plans from database
- **Client**: TestClient handles the request

### Status Code Assertion

```python
assert response.status_code == 200
```

- **Success Verification**: Confirms endpoint returns 200 OK
- **API Contract**: Validates successful listing operation
- **Error Detection**: Fails if database issues or server errors

### Response Validation

```python
data = response.json()
assert isinstance(data, list)
assert len(data) == 2
for i, plan in enumerate(data):
    assert plan["summary"] == f"Summary {i}"
    assert plan["phases"] == [{"name": f"Phase {i}", "tasks": ["Task 1"]}]
```

- **JSON Parsing**: Converts response to Python list
- **Type Check**: Verifies response is a list
- **Count Validation**: Ensures correct number of plans returned
- **Data Integrity**: Validates each plan's content matches stored data

## How It Works

### Test Execution Flow

1. **Setup**: Get test database session
2. **Create**: Build multiple PlanDB objects with varied data
3. **Persist**: Save all plans to test database in bulk
4. **Request**: GET request to `/plan/` endpoint
5. **Process**: FastAPI queries all plans and formats response
6. **Validate**: Assertions check response structure and content

### Database Integration

The test uses the test database setup from `conftest.py`:

```python
# Test database with automatic cleanup
@pytest.fixture(scope="function", autouse=True)
def clean_db():
    SQLModel.metadata.drop_all(engine)
    SQLModel.metadata.create_all(engine)
```

- **Clean State**: Database reset before each test
- **Bulk Operations**: Efficient for multiple record testing
- **Isolation**: No interference between tests

### API Endpoint Flow

The test exercises this data flow:

1. **HTTP GET** → `/plan/` (no ID)
2. **Router** → `planner.py` list_plans function
3. **Database Query** → SELECT all PlanDB records
4. **Data Transformation** → Convert DB models to API responses
5. **JSON Response** → Return list of formatted plan data

## Test Coverage

### What It Tests

- **Bulk Retrieval**: Listing all plans works
- **Data Consistency**: Multiple plans returned correctly
- **JSON Deserialization**: Complex fields properly parsed
- **API Response Format**: Correct list structure and status
- **Database Queries**: Bulk SELECT operations function

### What It Doesn't Test

- **Single Plan Retrieval**: Focuses on listing, not individual lookup
- **Filtering/Pagination**: No query parameter testing
- **Empty Results**: Only tests populated database
- **Sorting**: No order validation
- **Performance**: No load or timing testing

## Running the Test

### Individual Test Execution

```bash
# Run this specific test
pytest tests/test_list_plans.py::test_list_plans -v

# Run with verbose output
pytest tests/test_list_plans.py -v

# Run with coverage
pytest tests/test_list_plans.py --cov=app --cov-report=term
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
tests/test_list_plans.py::test_list_plans PASSED
```

## Test Data

### Multiple Plans Structure

The test creates plans with this pattern:

```python
[
    PlanDB(
        id=UUID('...'),
        project_name="Project 0",
        description="Desc",
        tech_stack='["Python"]',
        summary="Summary 0",
        phases='[{"name": "Phase 0", "tasks": ["Task 1"]}]'
    ),
    PlanDB(
        id=UUID('...'),
        project_name="Project 1", 
        description="Desc",
        tech_stack='["Python"]',
        summary="Summary 1",
        phases='[{"name": "Phase 1", "tasks": ["Task 1"]}]'
    )
]
```

### Expected API Response

```json
[
  {
    "summary": "Summary 0",
    "phases": [{"name": "Phase 0", "tasks": ["Task 1"]}]
  },
  {
    "summary": "Summary 1", 
    "phases": [{"name": "Phase 1", "tasks": ["Task 1"]}]
  }
]
```

### Data Transformation

- **Database Storage**: JSON strings for complex fields
- **API Response**: Parsed objects in list format
- **Bulk Processing**: Multiple records transformed together

## Assertions Explained

### Response Type Assertion

```python
assert isinstance(data, list)
```

- **Purpose**: Verify response is a list of plans
- **Type Safety**: Ensures correct data structure
- **API Contract**: List endpoint should return array

### Length Assertion

```python
assert len(data) == 2
```

- **Purpose**: Verify correct number of plans returned
- **Data Integrity**: All created plans should be retrieved
- **Completeness**: No plans lost in storage/retrieval

### Individual Plan Assertions

```python
for i, plan in enumerate(data):
    assert plan["summary"] == f"Summary {i}"
    assert plan["phases"] == [{"name": f"Phase {i}", "tasks": ["Task 1"]}]
```

- **Loop Validation**: Checks each plan in the response
- **Parameterized Testing**: Uses index for expected values
- **Data Matching**: Verifies stored data matches retrieved data

## Error Scenarios

### Common Test Failures

#### Database Issues

```
sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) unable to open database file
```

**Causes**:
- Test database not accessible
- File permissions issues
- Concurrent access problems

#### Incorrect Plan Count

```
AssertionError: assert 1 == 2
```

**Causes**:
- Plans not committed properly
- Database cleanup removing data
- Transaction rollback issues

#### Data Structure Mismatch

```
AssertionError: assert 'Summary 0' == 'Summary 1'
```

**Causes**:
- Response order different than expected
- Data corruption during storage
- JSON parsing issues

#### Type Errors

```
TypeError: object of type 'dict' has no len()
```

**Causes**:
- API returning object instead of list
- Response format changed
- Serialization issues

## Best Practices

### Bulk Data Testing

- **Realistic Volume**: Test with representative data sizes
- **Varied Data**: Use different values for each record
- **Unique Identifiers**: Ensure no conflicts between plans
- **Consistent Patterns**: Make data predictable for assertions

### List Endpoint Testing

- **Empty State**: Consider testing with no plans
- **Large Datasets**: Test performance with many records
- **Sorting**: Verify consistent ordering
- **Pagination**: Test with query parameters if supported

### Database Bulk Operations

- **Transaction Management**: Use proper commit patterns
- **Bulk Inserts**: Prefer add_all for multiple records
- **Cleanup**: Rely on fixtures for database reset
- **Isolation**: Keep tests independent

## Integration with Test Suite

### Related Tests

- **test_create_plan.py**: Tests single plan creation
- **test_get_plan.py**: Tests single plan retrieval
- **conftest.py**: Provides database and session fixtures

### Shared Components

Uses conftest.py fixtures:

- **Database Setup**: SQLite test database
- **Session Management**: Isolated test sessions
- **Cleanup**: Automatic database reset between tests
- **Dependency Overrides**: Mock AI services

### Test Categories

- **Database Tests**: Tests bulk database operations
- **API Tests**: Tests list endpoint functionality
- **Integration Tests**: Tests full data flow from storage to API

## Maintenance

### Scaling Test Data

When testing larger datasets:

```python
# Create more plans for performance testing
plans = [
    PlanDB(
        id=uuid4(),
        project_name=f"Project {i}",
        description=f"Description {i}",
        tech_stack=json.dumps(["Python", "FastAPI"]),
        summary=f"Summary {i}",
        phases=json.dumps([{"name": f"Phase {i}", "tasks": [f"Task {j}" for j in range(3)]}]),
    )
    for i in range(10)  # Increase for larger tests
]
```

### Adding Test Variations

```python
def test_list_plans_empty():
    # Test with no plans in database
    response = client.get("/plan/")
    assert response.status_code == 200
    data = response.json()
    assert data == []

def test_list_plans_large_dataset():
    # Test with many plans
    plans = [PlanDB(...) for _ in range(100)]
    session.add_all(plans)
    session.commit()
    # Test performance and correctness
```

### Response Format Changes

When API response format changes:

```python
# Update assertions for new format
for i, plan in enumerate(data):
    assert plan["data"]["summary"] == f"Summary {i}"  # If nested
    assert plan["metadata"]["phase_count"] == 1  # If metadata added
```

## Future Enhancements

### Advanced List Testing

```python
def test_list_plans_with_filtering():
    # Test query parameters for filtering
    pass

def test_list_plans_pagination():
    # Test pagination with limit/offset
    pass

def test_list_plans_sorting():
    # Test different sorting options
    pass
```

### Performance Testing

```python
def test_list_plans_performance():
    # Create many plans and test retrieval speed
    plans = [PlanDB(...) for _ in range(1000)]
    session.add_all(plans)
    session.commit()
    
    import time
    start = time.time()
    response = client.get("/plan/")
    duration = time.time() - start
    assert duration < 1.0  # Should handle 1000 records quickly
```

### Data Consistency Validation

```python
def validate_plan_list(original_plans, response_data):
    """Comprehensive validation of plan list"""
    assert len(response_data) == len(original_plans)
    for original, retrieved in zip(original_plans, response_data):
        assert retrieved["summary"] == original.summary
        assert retrieved["phases"] == json.loads(original.phases)
```

### Edge Case Testing

```python
def test_list_plans_special_characters():
    # Test with unicode content
    plan = PlanDB(
        id=uuid4(),
        project_name="项目 🚀",  # Unicode characters
        description="Test with special chars: àáâãäå",
        tech_stack=json.dumps(["Python"]),
        summary="Summary with émojis 🎉",
        phases=json.dumps([{"name": "Phase 🌟", "tasks": ["Task ✨"]}])
    )
    session.add(plan)
    session.commit()
    
    response = client.get("/plan/")
    # Validate unicode handling
```

This test file provides essential coverage for the plan listing functionality, ensuring that multiple plans can be correctly stored and retrieved through the API endpoints with proper data integrity and performance.