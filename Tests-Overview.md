# Tests Folder Overview

This document provides an overview of the `backend/tests/` directory, which contains the comprehensive test suite for the AI Project Planner Agent backend.

## Purpose

The `tests/` folder implements automated testing to ensure code quality, prevent regressions, and validate functionality. It follows pytest conventions and includes unit tests, integration tests, and mocking utilities.

## Directory Structure

```
tests/
├── conftest.py              # pytest configuration and fixtures
├── test_ai_planner.py       # AIPlanner service tests
├── test_create_plan.py      # Plan creation endpoint tests
├── test_get_plan.py         # Plan retrieval endpoint tests
├── test_list_plans.py       # Plan listing endpoint tests
└── mocks/
    └── mock_ai_planner.py   # Mock implementations for testing
```

## Testing Framework

### pytest

- **Configuration**: `pytest.ini` in parent directory
- **Fixtures**: Shared setup/teardown in `conftest.py`
- **Discovery**: Automatic test discovery (`test_*.py`)
- **Assertions**: Standard `assert` statements

### Test Categories

#### Unit Tests
- Test individual functions/methods in isolation
- Mock external dependencies
- Fast execution, high coverage

#### Integration Tests
- Test API endpoints end-to-end
- Use test database
- Validate data flow between components

#### Service Tests
- Test business logic services
- Mock external APIs (AI, databases)
- Validate service contracts

## Key Files

### conftest.py - Test Configuration

**Purpose**: Shared pytest fixtures and configuration

**Common Fixtures**:
- **Database Session**: Test database setup/teardown
- **Client**: FastAPI test client for API testing
- **Mock Services**: Pre-configured mock instances

**Example**:
```python
@pytest.fixture
def client():
    from app.main import app
    return TestClient(app)

@pytest.fixture
def db_session():
    # Setup test database
    # Yield session
    # Cleanup
```

### Individual Test Files

#### test_ai_planner.py
- **Target**: `AIPlanner` service class
- **Coverage**:
  - Successful plan generation
  - AI API error handling
  - Response parsing
  - Fallback behavior

#### test_create_plan.py
- **Target**: `POST /plan/` endpoint
- **Coverage**:
  - Valid request processing
  - Input validation
  - Database persistence
  - AI service integration

#### test_get_plan.py
- **Target**: `GET /plan/{id}` endpoint
- **Coverage**:
  - Existing plan retrieval
  - Not found error handling
  - Data serialization

#### test_list_plans.py
- **Target**: `GET /plan/` endpoint
- **Coverage**:
  - Multiple plan listing
  - Empty result handling
  - Data consistency

### mocks/ Directory

#### mock_ai_planner.py
- **Purpose**: Mock implementation of AIPlanner for testing
- **Usage**: Replace real AI calls with predictable responses
- **Benefits**:
  - Fast test execution
  - Predictable results
  - No external API dependencies

## Test Patterns

### API Testing

```python
def test_create_plan_success(client, db_session):
    response = client.post("/plan/", json={
        "project_name": "Test Project",
        "description": "Test description",
        "tech_stack": ["Python", "FastAPI"]
    })
    assert response.status_code == 200
    data = response.json()
    assert "summary" in data
    assert "phases" in data
```

### Service Testing

```python
def test_ai_planner_generate_plan(mock_ai_planner):
    result = mock_ai_planner.generate_plan(
        "Test", "Description", ["Tech"]
    )
    assert result["summary"] == "Mock summary"
    assert len(result["phases"]) == 2
```

### Database Testing

```python
def test_plan_persistence(db_session):
    plan = PlanDB(project_name="Test", ...)
    db_session.add(plan)
    db_session.commit()
    
    retrieved = db_session.get(PlanDB, plan.id)
    assert retrieved.project_name == "Test"
```

## Mocking Strategy

### External Dependencies

- **AI Service**: Mocked to avoid API calls and ensure predictability
- **Database**: Test database (SQLite in-memory) for isolation
- **Configuration**: Mock settings for different test scenarios

### Mock Implementation

```python
class MockAIPlanner:
    def generate_plan(self, project_name, description, tech_stack):
        return {
            "summary": f"Mock plan for {project_name}",
            "phases": [
                {"name": "Setup", "tasks": ["Initialize"]},
                {"name": "Development", "tasks": ["Code"]}
            ]
        }
```

## Test Database

### Setup
- **In-Memory SQLite**: Fast, isolated, no cleanup needed
- **Schema Creation**: Automatic table creation per test
- **Data Isolation**: Each test starts with clean database

### Fixtures
```python
@pytest.fixture
def db_session():
    engine = create_engine("sqlite:///:memory:")
    SQLModel.metadata.create_all(engine)
    with Session(engine) as session:
        yield session
```

## Running Tests

### Basic Execution

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_create_plan.py

# Run specific test
pytest tests/test_create_plan.py::test_create_plan_success

# Run with coverage
pytest --cov=app --cov-report=html
```

### Development Workflow

```bash
# Run tests on file changes
pytest-watch

# Run tests in parallel
pytest -n auto

# Debug failing tests
pytest --pdb
```

## Test Organization

### Naming Conventions

- **Files**: `test_*.py`
- **Functions**: `test_*`
- **Classes**: `Test*`

### Test Structure

```python
class TestPlanAPI:
    def test_create_plan_success(self, client):
        # Arrange
        data = {...}
        
        # Act
        response = client.post("/plan/", json=data)
        
        # Assert
        assert response.status_code == 200
```

## Coverage Goals

### Target Coverage

- **Unit Tests**: 80%+ coverage
- **Integration Tests**: Key user flows
- **Edge Cases**: Error conditions, boundary values

### Coverage Measurement

```bash
pytest --cov=app --cov-report=term-missing
# Shows coverage percentage and missing lines
```

## CI/CD Integration

### GitHub Actions Example

```yaml
- name: Run Tests
  run: |
    pytest --cov=app --cov-report=xml
- name: Upload Coverage
  uses: codecov/codecov-action@v3
  with:
    file: ./coverage.xml
```

## Best Practices

### Test Quality

- **Independent**: Tests don't depend on each other
- **Repeatable**: Same results on every run
- **Fast**: Quick execution for development
- **Clear**: Descriptive names and assertions

### Test Data

- **Realistic**: Use realistic test data
- **Minimal**: Only include necessary data
- **Varied**: Test different scenarios

### Maintenance

- **Refactor**: Update tests when code changes
- **Remove**: Delete obsolete tests
- **Document**: Comment complex test logic

## Future Enhancements

### Additional Test Types

- **Load Testing**: Performance under load
- **E2E Testing**: Full user workflows
- **Contract Testing**: API contract validation

### Advanced Features

- **Property-Based Testing**: Generate test cases automatically
- **Visual Testing**: UI component testing
- **Security Testing**: Vulnerability scanning

### Test Infrastructure

- **Test Containers**: Docker-based test environments
- **Parallel Execution**: Distributed test running
- **Test Reporting**: Detailed HTML reports

This test suite ensures the reliability and maintainability of the AI Project Planner Agent through comprehensive automated testing.