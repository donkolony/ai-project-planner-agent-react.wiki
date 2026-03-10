# Mock AI Planner File Documentation

This document explains the mock implementation in `backend/tests/mocks/mock_ai_planner.py`, which provides a test double for the AIPlanner service.

## Overview

The `mock_ai_planner.py` file contains a `MockAIPlanner` class that simulates the behavior of the real `AIPlanner` service without making actual API calls to Azure OpenAI. This enables fast, reliable, and predictable testing.

## Implementation

### File: `mock_ai_planner.py`

```python
"""
A mock generate_plan() function to replace the real AI service during tests
"""


class MockAIPlanner:
    def generate_plan(self, project_name, description, tech_stack):
        return {
            "summary": "Mock summary",
            "phases": [
                {"name": "Mock phase 1", "tasks": ["Task A", "Task B"]},
                {"name": "Mock phase 2", "tasks": ["Task C"]},
            ],
        }
```

## Class Structure

### MockAIPlanner Class

A simple mock implementation that mimics the interface of the real `AIPlanner` class.

#### Methods

- **`generate_plan()`**: Main method that returns mock plan data

#### Constructor

- **No parameters**: Simple instantiation without external dependencies
- **No side effects**: No network calls, file operations, or external state

## Method Details

### generate_plan()

**Signature**:
```python
def generate_plan(self, project_name: str, description: str, tech_stack: list[str]) -> dict
```

**Parameters**:
- `project_name`: Ignored (not used in mock response)
- `description`: Ignored (not used in mock response)
- `tech_stack`: Ignored (not used in mock response)

**Return Value**:
```python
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

**Characteristics**:
- **Deterministic**: Always returns the same data
- **Fast**: No processing delay
- **Valid**: Matches the expected response schema
- **Simple**: Minimal implementation

## Purpose in Testing

### Replace External Dependencies

The mock replaces the real AI service which would:
- Make HTTP requests to Azure OpenAI
- Wait for API responses (5-30 seconds)
- Cost money per API call
- Require internet connectivity
- Depend on external service availability

### Enable Isolated Testing

- **Unit Tests**: Test code logic without external dependencies
- **Fast Execution**: Tests run in milliseconds instead of seconds
- **Predictable Results**: No flaky tests due to network issues
- **Offline Development**: Work without internet or API keys

## Usage Examples

### Basic Usage

```python
from tests.mocks.mock_ai_planner import MockAIPlanner

# Create mock instance
mock_planner = MockAIPlanner()

# Use like real service
result = mock_planner.generate_plan(
    "My Project",
    "Project description", 
    ["Python", "FastAPI"]
)

print(result["summary"])  # "Mock summary"
print(len(result["phases"]))  # 2
```

### In pytest Fixtures

```python
# conftest.py
@pytest.fixture
def mock_ai_planner():
    from tests.mocks.mock_ai_planner import MockAIPlanner
    return MockAIPlanner()

# test file
def test_plan_creation(mock_ai_planner):
    result = mock_ai_planner.generate_plan("Test", "Desc", ["Tech"])
    assert result["summary"] == "Mock summary"
    assert len(result["phases"]) == 2
```

### Dependency Injection Override

```python
def test_api_endpoint(client, monkeypatch):
    from tests.mocks.mock_ai_planner import MockAIPlanner
    
    def mock_get_ai_planner():
        return MockAIPlanner()
    
    # Replace the real service with mock
    monkeypatch.setattr(
        "app.api.planner.get_ai_planner", 
        mock_get_ai_planner
    )
    
    # Test API endpoint
    response = client.post("/plan/", json={...})
    assert response.status_code == 200
```

## Mock Data Characteristics

### Response Structure

The mock returns data that matches the real AI service format:

- **Summary**: String field (always "Mock summary")
- **Phases**: Array of phase objects
- **Phase Structure**: Each phase has `name` and `tasks` array

### Validation Compatibility

The mock data passes all the same validations as real responses:
- Pydantic model validation
- API response serialization
- Database storage requirements

## Limitations

### Not Realistic

- **Generic Content**: Doesn't reflect actual project details
- **Fixed Structure**: Always returns 2 phases with specific tasks
- **No Variation**: Same response for all inputs

### Missing Features

- **Error Simulation**: Doesn't test error handling paths
- **Dynamic Responses**: No configuration for different scenarios
- **Logging**: No mock logging or metrics

## Extensions

### Configurable Mock

```python
class ConfigurableMockAIPlanner:
    def __init__(self, summary="Mock summary", phase_count=2):
        self.summary = summary
        self.phase_count = phase_count
    
    def generate_plan(self, project_name, description, tech_stack):
        return {
            "summary": self.summary,
            "phases": [
                {"name": f"Phase {i+1}", "tasks": [f"Task {i+1}"]}
                for i in range(self.phase_count)
            ]
        }
```

### Error-Simulating Mock

```python
class MockAIPlannerWithErrors:
    def __init__(self, should_error=False):
        self.should_error = should_error
    
    def generate_plan(self, project_name, description, tech_stack):
        if self.should_error:
            raise Exception("Mock AI service error")
        return normal_mock_response
```

## Best Practices

### When to Use

- **Unit Tests**: Testing individual functions/methods
- **Fast Feedback**: During development and debugging
- **CI/CD**: Automated testing pipelines
- **Offline Work**: Development without internet

### When NOT to Use

- **Integration Tests**: When testing real AI service integration
- **Performance Tests**: When measuring actual response times
- **End-to-End Tests**: When validating complete workflows

### Maintenance

- **Keep Simple**: Don't over-engineer mock implementations
- **Stay Compatible**: Update when real service interface changes
- **Document**: Clearly indicate mock usage in tests
- **Isolate**: Don't share state between test cases

## Testing with Mocks

### Example Test

```python
def test_plan_api_with_mock(client, monkeypatch):
    # Setup mock
    from tests.mocks.mock_ai_planner import MockAIPlanner
    monkeypatch.setattr(
        "app.api.planner.get_ai_planner",
        lambda: MockAIPlanner()
    )
    
    # Test API
    response = client.post("/plan/", json={
        "project_name": "Test Project",
        "description": "Test description",
        "tech_stack": ["Python"]
    })
    
    # Verify
    assert response.status_code == 200
    data = response.json()
    assert data["summary"] == "Mock summary"
    assert len(data["phases"]) == 2
```

## Future Enhancements

### Advanced Mock Features

- **Dynamic Responses**: Based on input parameters
- **Multiple Scenarios**: Different mock responses for different tests
- **State Tracking**: Record method calls for verification
- **Configuration Files**: Load mock data from external files

### Mock Ecosystem

- **Mock Database**: For testing data persistence
- **Mock Configuration**: For testing different settings
- **Mock External APIs**: For testing other integrations

This mock implementation provides a reliable foundation for testing while keeping the test suite fast and maintainable.