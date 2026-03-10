# Conftest File Documentation

This document explains the pytest configuration in `backend/tests/conftest.py`, which provides shared fixtures and setup for the AI Project Planner Agent test suite.

## Overview

The `conftest.py` file is a special pytest file that configures the testing environment. It provides fixtures, database setup, and dependency overrides that are automatically available to all test files in the tests directory.

## Implementation

### File: `conftest.py`

```python
import pytest
from sqlmodel import SQLModel, Session, create_engine
from app.models.db_models import PlanDB
from app.core.database import get_session
from app.main import app
from tests.mocks.mock_ai_planner import MockAIPlanner
from app.api.planner import get_ai_planner

# In-memory SQLite for testing
TEST_SQLITE_URL = "sqlite:///./test.db"
engine = create_engine(TEST_SQLITE_URL, echo=False)

# Create tables before tests and drop afterwards
@pytest.fixture(scope="session", autouse=True)
def create_test_db():
    SQLModel.metadata.create_all(engine)
    yield
    SQLModel.metadata.drop_all(engine)

@pytest.fixture(scope="function", autouse=True)
def clean_db():
    SQLModel.metadata.drop_all(engine)
    SQLModel.metadata.create_all(engine)

# Fixture to provide a session for tests
@pytest.fixture()
def get_test_session():
    with Session(engine) as session:
        yield session

def get_test_session_override():
    with Session(engine) as session:
        yield session

# Automatically override FastAPI dependency
@pytest.fixture(scope="session", autouse=True)
def override_app_session():
    app.dependency_overrides[get_session] = get_test_session_override
    app.dependency_overrides[get_ai_planner] = lambda: MockAIPlanner()
```

## Key Components

### Database Configuration

#### Test Database Setup

```python
TEST_SQLITE_URL = "sqlite:///./test.db"
engine = create_engine(TEST_SQLITE_URL, echo=False)
```

- **SQLite Database**: File-based SQLite for testing (not in-memory)
- **Echo Disabled**: No SQL logging during tests for cleaner output
- **Isolation**: Separate database file for tests

### Database Fixtures

#### Session-Level Fixture

```python
@pytest.fixture(scope="session", autouse=True)
def create_test_db():
    SQLModel.metadata.create_all(engine)
    yield
    SQLModel.metadata.drop_all(engine)
```

- **Scope**: `session` - Runs once per test session
- **Autouse**: Automatically runs without explicit declaration
- **Purpose**: Creates database schema at start, cleans up at end

#### Function-Level Fixture

```python
@pytest.fixture(scope="function", autouse=True)
def clean_db():
    SQLModel.metadata.drop_all(engine)
    SQLModel.metadata.create_all(engine)
```

- **Scope**: `function` - Runs before each test function
- **Autouse**: Automatically runs for every test
- **Purpose**: Ensures clean database state for each test

### Session Fixtures

#### Test Session Provider

```python
@pytest.fixture()
def get_test_session():
    with Session(engine) as session:
        yield session
```

- **Purpose**: Provides database session for direct database testing
- **Usage**: Inject into test functions that need database access
- **Context Manager**: Automatic cleanup when test ends

#### Dependency Override Function

```python
def get_test_session_override():
    with Session(engine) as session:
        yield session
```

- **Purpose**: Function for FastAPI dependency injection override
- **Same Interface**: Matches the real `get_session()` function
- **Test Database**: Uses test database instead of production

### FastAPI Integration

#### Dependency Overrides

```python
@pytest.fixture(scope="session", autouse=True)
def override_app_session():
    app.dependency_overrides[get_session] = get_test_session_override
    app.dependency_overrides[get_ai_planner] = lambda: MockAIPlanner()
```

- **Session Scope**: Applied once for entire test session
- **Autouse**: Automatically applied to all tests
- **Database Override**: Replaces real database with test database
- **AI Service Override**: Replaces real AI service with mock

## How It Works

### Test Execution Flow

1. **Session Start**: `create_test_db` runs, creates schema
2. **Before Each Test**: `clean_db` runs, resets database
3. **Dependency Injection**: FastAPI uses test database and mock AI
4. **Test Runs**: Tests execute with isolated environment
5. **Session End**: `create_test_db` cleanup runs, drops schema

### Isolation Strategy

- **Database Isolation**: Each test starts with clean database
- **Service Isolation**: AI calls use mocks, not real API
- **State Isolation**: No shared state between tests

## Usage Examples

### Using Test Session

```python
def test_database_operation(get_test_session):
    session = get_test_session
    
    # Create test data
    plan = PlanDB(project_name="Test", ...)
    session.add(plan)
    session.commit()
    
    # Verify
    retrieved = session.get(PlanDB, plan.id)
    assert retrieved.project_name == "Test"
```

### Testing API Endpoints

```python
from fastapi.testclient import TestClient

@pytest.fixture
def client():
    return TestClient(app)

def test_create_plan(client):
    # Dependencies automatically overridden
    response = client.post("/plan/", json={
        "project_name": "Test Project",
        "description": "Test description", 
        "tech_stack": ["Python", "FastAPI"]
    })
    assert response.status_code == 200
```

### Custom Test Database

```python
def test_with_custom_data(get_test_session):
    session = get_test_session
    
    # Setup custom test data
    plan = PlanDB(project_name="Custom", ...)
    session.add(plan)
    session.commit()
    
    # Test logic with custom data
```

## Benefits

### Automatic Setup

- **No Manual Configuration**: Tests work out of the box
- **Consistent Environment**: Same setup for all tests
- **Reduced Boilerplate**: No repeated setup code

### Isolation

- **Clean State**: Each test starts fresh
- **No Interference**: Tests don't affect each other
- **Predictable Results**: No stateful test dependencies

### Fast Execution

- **In-Memory Operations**: SQLite is fast
- **Mock Services**: No network calls
- **Minimal Overhead**: Efficient fixture scoping

## Configuration Options

### Database Options

```python
# Alternative: In-memory SQLite (faster but no file persistence)
TEST_SQLITE_URL = "sqlite:///:memory:"

# Alternative: Use different database for testing
TEST_POSTGRES_URL = "postgresql://test:test@localhost/test_db"
```

### Fixture Scoping

```python
# Module-level database (slower but shared)
@pytest.fixture(scope="module", autouse=True)
def module_db():
    # Setup
    yield
    # Cleanup
```

### Conditional Overrides

```python
@pytest.fixture(scope="session", autouse=True)
def conditional_overrides(request):
    if "integration" in request.keywords:
        # Use real services for integration tests
        pass
    else:
        # Use mocks for unit tests
        app.dependency_overrides[get_ai_planner] = lambda: MockAIPlanner()
```

## Troubleshooting

### Common Issues

#### Database Lock Errors

```python
# Solution: Use different database files or in-memory
TEST_SQLITE_URL = f"sqlite:///./test_{uuid.uuid4()}.db"
```

#### Fixture Conflicts

```python
# Solution: Check fixture names and scopes
pytest --fixtures  # List all available fixtures
```

#### Dependency Override Issues

```python
# Solution: Verify override functions match real signatures
# Check that overrides are applied before tests run
```

## Best Practices

### Fixture Design

- **Appropriate Scope**: Use session for expensive setup, function for isolation
- **Autouse Wisely**: Only autouse when fixture is always needed
- **Clear Names**: Descriptive fixture names
- **Documentation**: Document complex fixtures

### Database Testing

- **Isolation**: Each test should be independent
- **Cleanup**: Always clean up test data
- **Realistic Data**: Use realistic test data
- **Performance**: Keep database operations minimal

### Mock Usage

- **Consistent**: Use same mocks across related tests
- **Minimal**: Only mock what's necessary
- **Verifiable**: Ensure mocks behave as expected

## Future Enhancements

### Advanced Fixtures

```python
@pytest.fixture
def authenticated_client(client, test_user):
    # Client with authentication
    pass

@pytest.fixture
def populated_db(get_test_session):
    # Database with predefined test data
    pass
```

### Test Configuration

```python
@pytest.fixture
def config_override(request):
    # Dynamic configuration based on test markers
    pass
```

### Parallel Testing

```python
# Support for pytest-xdist parallel execution
@pytest.fixture(scope="session")
def engine():
    # Thread-safe database setup
    pass
```

This conftest.py file provides a solid foundation for reliable, fast, and maintainable testing by handling all the common setup and teardown logic in one place.