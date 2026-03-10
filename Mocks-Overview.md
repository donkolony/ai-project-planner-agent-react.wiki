# Mocks Folder Overview

This document provides an overview of the `backend/tests/mocks/` directory, which contains mock implementations for testing the AI Project Planner Agent backend.

## Purpose

The `mocks/` folder provides test doubles that simulate external dependencies, enabling fast, reliable, and isolated unit testing. Mocks replace real services with predictable implementations that don't require external resources.

## Directory Structure

```
mocks/
└── mock_ai_planner.py   # Mock implementation of AIPlanner service
```

## Mocking Strategy

### Why Use Mocks?

- **Speed**: Tests run instantly without waiting for AI API calls
- **Reliability**: Predictable responses eliminate flaky external dependencies
- **Isolation**: Tests focus on code logic, not external service availability
- **Cost**: Avoid API usage costs during development/testing
- **Control**: Test specific scenarios and edge cases

### Types of Test Doubles

- **Mocks**: Objects with pre-programmed behavior and expectations
- **Stubs**: Objects that return fixed responses
- **Fakes**: Simplified implementations of real functionality
- **Spies**: Objects that record interactions for later verification

## Key Files

### mock_ai_planner.py

**Purpose**: Mock implementation of the `AIPlanner` service class

**Replaces**: Real Azure OpenAI API calls with instant, predictable responses

**Benefits**:
- No network calls required
- Consistent test results
- Fast execution
- Easy to configure for different test scenarios

## Implementation Details

### MockAIPlanner Class

```python
class MockAIPlanner:
    def __init__(self):
        # No external dependencies
        pass
    
    def generate_plan(self, project_name, description, tech_stack):
        # Return predictable mock data
        return {
            "summary": f"Mock plan for {project_name}",
            "phases": [
                {
                    "name": "Planning",
                    "tasks": ["Define requirements", "Create architecture"]
                },
                {
                    "name": "Development", 
                    "tasks": ["Implement features", "Write tests"]
                }
            ]
        }
```

### Key Characteristics

- **Deterministic**: Same input always produces same output
- **Fast**: No I/O operations
- **Configurable**: Can be extended for different test scenarios
- **Compatible**: Same interface as real `AIPlanner`

## Usage in Tests

### Basic Mocking

```python
from tests.mocks.mock_ai_planner import MockAIPlanner

def test_plan_creation():
    mock_planner = MockAIPlanner()
    result = mock_planner.generate_plan("Test", "Desc", ["Tech"])
    
    assert result["summary"] == "Mock plan for Test"
    assert len(result["phases"]) == 2
```

### Dependency Injection

```python
@pytest.fixture
def mock_ai_planner():
    return MockAIPlanner()

def test_api_with_mock(mock_ai_planner):
    # Use mock in place of real service
    result = mock_ai_planner.generate_plan(...)
    # Test API behavior
```

### Pytest Monkeypatch

```python
def test_with_monkeypatch(monkeypatch):
    from tests.mocks.mock_ai_planner import MockAIPlanner
    
    def mock_get_ai_planner():
        return MockAIPlanner()
    
    monkeypatch.setattr("app.api.planner.get_ai_planner", mock_get_ai_planner)
    # Test API endpoint
```

## Mock Data Design

### Realistic but Predictable

Mock responses should:
- **Match real structure**: Same JSON schema as AI responses
- **Be identifiable**: Clearly indicate mock data
- **Be consistent**: Same inputs produce same outputs
- **Cover edge cases**: Support testing error scenarios

### Example Mock Responses

#### Success Case
```python
{
    "summary": "Mock plan for E-commerce App",
    "phases": [
        {"name": "Setup", "tasks": ["Initialize project"]},
        {"name": "Development", "tasks": ["Build features"]}
    ]
}
```

#### Error Simulation
```python
class MockAIPlannerWithErrors:
    def generate_plan(self, project_name, description, tech_stack):
        if project_name == "error_case":
            raise Exception("Simulated AI error")
        return normal_mock_response
```

## Advanced Mocking Techniques

### Configurable Mocks

```python
class ConfigurableMockAIPlanner:
    def __init__(self, response_type="success"):
        self.response_type = response_type
    
    def generate_plan(self, project_name, description, tech_stack):
        if self.response_type == "success":
            return success_response
        elif self.response_type == "error":
            raise Exception("Mock error")
        elif self.response_type == "empty":
            return {"summary": "", "phases": []}
```

### State-Based Mocks

```python
class StatefulMockAIPlanner:
    def __init__(self):
        self.call_count = 0
        self.call_history = []
    
    def generate_plan(self, project_name, description, tech_stack):
        self.call_count += 1
        self.call_history.append({
            "project_name": project_name,
            "tech_stack": tech_stack
        })
        
        return mock_response
```

## Integration with Test Framework

### pytest Fixtures

```python
# conftest.py
@pytest.fixture
def mock_ai_planner():
    from tests.mocks.mock_ai_planner import MockAIPlanner
    return MockAIPlanner()

@pytest.fixture
def mock_ai_planner_error():
    return MockAIPlannerWithErrors()
```

### Test Organization

```python
class TestPlanAPI:
    def test_success_case(self, client, mock_ai_planner):
        # Test with normal mock
        
    def test_error_case(self, client, mock_ai_planner_error):
        # Test with error mock
```

## Maintenance

### When to Update Mocks

- **API Changes**: When real service interface changes
- **New Features**: When adding new mock scenarios
- **Bug Fixes**: When fixing mock behavior issues
- **Test Requirements**: When tests need new mock capabilities

### Mock vs Real Service Sync

Ensure mocks stay in sync with real implementations:
- Same method signatures
- Compatible return types
- Updated when real service changes

## Best Practices

### Mock Design

- **Minimal**: Only implement needed methods
- **Focused**: One mock per service
- **Extensible**: Easy to add new scenarios
- **Documented**: Clear what each mock does

### Test Usage

- **Appropriate**: Use mocks for unit tests, real services for integration
- **Clear**: Make it obvious when mocks are used
- **Isolated**: Don't share state between tests
- **Fast**: Keep mock operations instant

## Future Enhancements

### Additional Mocks

```python
# mock_database.py - Mock database operations
# mock_config.py - Mock configuration loading
# mock_external_api.py - Mock other external services
```

### Advanced Features

- **Dynamic Responses**: Mocks that adapt based on input
- **Recording**: Mocks that record interactions for verification
- **Assertion Helpers**: Utilities to verify mock usage
- **Factory Pattern**: Generate different mock configurations

### Mock Libraries

Consider using established mocking libraries:
- **unittest.mock**: Python standard library
- **responses**: HTTP request mocking
- **freezegun**: Time mocking
- **factory_boy**: Test data generation

This mocks directory enables robust, fast, and reliable testing by providing controlled test environments that isolate code under test from external dependencies.