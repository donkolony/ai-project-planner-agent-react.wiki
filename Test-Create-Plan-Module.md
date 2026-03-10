# Test Create Plan File Documentation

This document explains the pytest test file `backend/tests/test_create_plan.py`, which tests the plan creation API endpoint.

## Overview

The `test_create_plan.py` file contains a single pytest test function that verifies the `/plan/` POST endpoint works correctly. It uses FastAPI's TestClient to simulate HTTP requests and validates that the endpoint returns the expected response structure and status code.

## Implementation

### File: `test_create_plan.py`

```python
import json
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_plan():
    payload = {
        "project_name": "Test Project",
        "description": "Test Description",
        "tech_stack": ["Python", "FastAPI"]
    }

    response = client.post("/plan/", json=payload)
    assert response.status_code == 200

    data = response.json()
    # The AIPlanner is mocked, so the returned summary is fixed
    assert data["summary"] == "Mock summary"
    assert data["phases"] == [
        {"name": "Mock phase 1", "tasks": ["Task A", "Task B"]},
        {"name": "Mock phase 2", "tasks": ["Task C"]},
    ]
```

## Key Components

### Imports

```python
import json
from fastapi.testclient import TestClient
from app.main import app
```

- **json**: Standard library for JSON handling (though not directly used here)
- **TestClient**: FastAPI's testing client for simulating HTTP requests
- **app**: The FastAPI application instance from main.py

### Test Client Setup

```python
client = TestClient(app)
```

- **TestClient**: Creates a client that can make requests to the FastAPI app
- **App Instance**: Uses the main FastAPI application
- **Scope**: Module-level client reused across tests

### Test Function

```python
def test_create_plan():
```

- **Naming Convention**: Follows pytest naming (test_ prefix)
- **Scope**: Tests the plan creation functionality
- **Isolation**: Each test runs independently

### Test Payload

```python
payload = {
    "project_name": "Test Project",
    "description": "Test Description", 
    "tech_stack": ["Python", "FastAPI"]
}
```

- **Project Name**: Sample project name for testing
- **Description**: Brief project description
- **Tech Stack**: List of technologies (matches API expectations)

### HTTP Request

```python
response = client.post("/plan/", json=payload)
```

- **Method**: POST request to create a new plan
- **Endpoint**: `/plan/` route
- **Data**: JSON payload with project details
- **Client**: Uses the TestClient instance

### Status Code Assertion

```python
assert response.status_code == 200
```

- **Success Check**: Verifies the endpoint returns HTTP 200 OK
- **API Contract**: Confirms successful plan creation
- **Error Detection**: Fails if endpoint returns error status

### Response Validation

```python
data = response.json()
# The AIPlanner is mocked, so the returned summary is fixed
assert data["summary"] == "Mock summary"
assert data["phases"] == [
    {"name": "Mock phase 1", "tasks": ["Task A", "Task B"]},
    {"name": "Mock phase 2", "tasks": ["Task C"]},
]
```

- **JSON Parsing**: Converts response to Python dictionary
- **Mock Validation**: Checks against known mock responses
- **Structure Verification**: Ensures correct response format

## How It Works

### Test Execution Flow

1. **Setup**: TestClient created with FastAPI app
2. **Request**: POST to `/plan/` with test payload
3. **Processing**: FastAPI routes to planner endpoint
4. **AI Service**: MockAIPlanner returns fixed response
5. **Response**: JSON response returned to client
6. **Validation**: Assertions check status and content

### Mock Integration

The test relies on the mock setup in `conftest.py`:

```python
# From conftest.py
app.dependency_overrides[get_ai_planner] = lambda: MockAIPlanner()
```

- **Dependency Override**: Replaces real AI service with mock
- **Predictable Results**: Mock returns consistent test data
- **Fast Execution**: No network calls to Azure OpenAI

### API Endpoint Flow

The test exercises this endpoint chain:

1. **HTTP Request** → `/plan/` POST
2. **Router** → `planner.py` create_plan function
3. **Service** → `ai_services.py` AIPlanner.generate_plan
4. **Mock** → `MockAIPlanner` returns fixed response
5. **Response** → JSON with plan data

## Test Coverage

### What It Tests

- **HTTP Status**: Endpoint returns 200 on success
- **Request Processing**: JSON payload is accepted
- **Response Format**: Correct JSON structure returned
- **Mock Integration**: Dependency injection works
- **Data Flow**: Request → Service → Response chain

### What It Doesn't Test

- **Real AI Calls**: Uses mocks, not actual Azure OpenAI
- **Database Operations**: Focuses on API, not persistence
- **Error Cases**: Only tests successful scenario
- **Authentication**: No auth testing
- **Validation**: Assumes valid input data

## Running the Test

### Individual Test Execution

```bash
# Run this specific test
pytest tests/test_create_plan.py::test_create_plan -v

# Run with coverage
pytest tests/test_create_plan.py --cov=app --cov-report=html
```

### Full Test Suite

```bash
# Run all tests
pytest

# Run tests in tests directory
pytest tests/
```

### Expected Output

```
tests/test_create_plan.py::test_create_plan PASSED
```

## Test Data

### Mock Response Structure

The test expects this exact response from the mock:

```json
{
  "summary": "Mock summary",
  "phases": [
    {
      "name": "Mock phase 1",
      "tasks": ["Task A", "Task B"]
    },
    {
      "name": "Mock phase 2", 
      "tasks": ["Task C"]
    }
  ]
}
```

### Test Payload Variations

```python
# Alternative test payloads
payload_minimal = {
    "project_name": "Minimal",
    "description": "Basic test",
    "tech_stack": ["Python"]
}

payload_complex = {
    "project_name": "Complex Enterprise App",
    "description": "Large-scale application with multiple technologies",
    "tech_stack": ["Python", "FastAPI", "React", "PostgreSQL", "Docker"]
}
```

## Assertions Explained

### Status Code Assertion

```python
assert response.status_code == 200
```

- **Purpose**: Verify successful HTTP response
- **Expected**: 200 OK for successful creation
- **Alternatives**: Could check 201 Created, but API uses 200

### Summary Assertion

```python
assert data["summary"] == "Mock summary"
```

- **Purpose**: Verify response contains summary field
- **Value**: Matches MockAIPlanner return value
- **Type**: String field validation

### Phases Assertion

```python
assert data["phases"] == [
    {"name": "Mock phase 1", "tasks": ["Task A", "Task B"]},
    {"name": "Mock phase 2", "tasks": ["Task C"]},
]
```

- **Purpose**: Verify phases array structure
- **Structure**: List of phase objects with name and tasks
- **Content**: Exact match with mock data

## Error Scenarios

### Common Test Failures

#### Wrong Status Code

```
AssertionError: assert 400 == 200
```

**Causes**:
- Invalid request payload
- Missing required fields
- Server error in endpoint

#### Missing Response Fields

```
KeyError: 'summary'
```

**Causes**:
- API response structure changed
- Mock not returning expected format
- Serialization issues

#### Wrong Mock Data

```
AssertionError: assert 'Different summary' == 'Mock summary'
```

**Causes**:
- MockAIPlanner changed its return values
- Test expectations not updated
- Version mismatch

## Best Practices

### Test Design

- **Single Responsibility**: One test per endpoint/behavior
- **Descriptive Names**: Clear test function names
- **Independent Tests**: No test dependencies
- **Fast Execution**: Keep tests quick to run

### Assertion Strategy

- **Minimal Assertions**: Test what's important, not everything
- **Clear Messages**: Use descriptive assertion messages
- **Type Checking**: Verify data types when relevant
- **Boundary Testing**: Test edge cases separately

### Mock Usage

- **Consistent Mocks**: Use same mock data across related tests
- **Realistic Data**: Mock data should resemble real responses
- **Version Control**: Keep mocks in sync with real implementations
- **Documentation**: Document mock behavior and limitations

## Integration with Test Suite

### Related Tests

- **test_get_plan.py**: Tests plan retrieval
- **test_list_plans.py**: Tests plan listing
- **test_ai_planner.py**: Manual AI service testing

### Shared Fixtures

Uses fixtures from `conftest.py`:

- **Database Setup**: Test database initialization
- **Dependency Overrides**: Mock service injection
- **Session Management**: Database session handling

### Test Categories

- **Unit Tests**: Isolated function testing
- **Integration Tests**: API endpoint testing (this file)
- **End-to-End Tests**: Full user workflow testing

## Maintenance

### Updating Test Expectations

When the API response format changes:

```python
# Update test expectations to match new format
assert data["summary"] == "New mock summary format"
assert data["phases"][0]["name"] == "Updated phase name"
```

### Adding New Test Cases

```python
def test_create_plan_minimal():
    # Test with minimal required fields
    pass

def test_create_plan_validation_error():
    # Test with invalid data
    pass

def test_create_plan_duplicate():
    # Test duplicate plan handling
    pass
```

### Mock Synchronization

Keep mock responses in sync with real AI responses:

```python
# Update MockAIPlanner to match real service
class MockAIPlanner:
    def generate_plan(self, name, desc, tech):
        return {
            "summary": f"Plan for {name}",
            "phases": [...]  # Realistic phase structure
        }
```

## Future Enhancements

### Additional Test Cases

```python
def test_create_plan_with_metadata():
    # Test plans with additional metadata
    pass

def test_create_plan_large_tech_stack():
    # Test with many technologies
    pass

def test_create_plan_special_characters():
    # Test with unicode/special characters
    pass
```

### Response Validation

```python
def validate_plan_response(data):
    """Validate response structure and types"""
    assert isinstance(data["summary"], str)
    assert isinstance(data["phases"], list)
    for phase in data["phases"]:
        assert "name" in phase
        assert "tasks" in phase
        assert isinstance(phase["tasks"], list)
```

### Performance Testing

```python
def test_create_plan_performance():
    """Test response time"""
    import time
    start = time.time()
    response = client.post("/plan/", json=payload)
    duration = time.time() - start
    assert duration < 0.1  # Should respond within 100ms
```

This test file provides essential coverage for the plan creation API endpoint, ensuring that the core functionality works correctly with mocked dependencies for fast, reliable testing.