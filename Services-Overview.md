# Services Folder Overview

This document provides an overview of the `backend/app/services/` directory, which contains the business logic and external integrations for the AI Project Planner Agent backend.

## Purpose

The `services/` folder implements the application's business logic and handles external service integrations. It acts as an intermediary between the API layer and external dependencies, encapsulating complex operations and providing a clean interface for the rest of the application.

## Directory Structure

```
services/
└── ai_services.py   # AI planning service
```

## Modules

### `ai_services.py` - AI Planning Service

- **Purpose**: Integrates with Azure OpenAI to generate project plans
- **Key Class**: `AIPlanner`
- **Responsibilities**:
  - Construct AI prompts from user input
  - Call Azure OpenAI API
  - Parse and validate AI responses
  - Handle errors gracefully with fallbacks
- **Dependencies**: Azure OpenAI credentials from configuration

## Service Layer Architecture

### Role in Application

The services layer sits between the API controllers and external systems:

```
API Layer (FastAPI routes)
    ↓
Services Layer (Business Logic)
    ↓
External Services (AI, Database, etc.)
```

### Design Patterns

- **Service Pattern**: Encapsulates business logic in service classes
- **Dependency Injection**: Services are injected into API endpoints
- **Error Handling**: Centralized error handling with fallbacks
- **Configuration**: External settings passed via constructor

## AIPlanner Service Details

### Class Structure

```python
class AIPlanner:
    def __init__(self):
        # Initialize Azure OpenAI client
        # Load configuration

    def generate_plan(self, project_name, description, tech_stack):
        # Main business logic
        # Returns structured plan data
```

### Key Methods

#### `__init__()`
- Initializes Azure OpenAI client
- Loads API credentials from settings
- Sets up deployment configuration

#### `generate_plan()`
- **Input**: Project details (name, description, tech stack)
- **Process**:
  1. Constructs structured prompt
  2. Calls Azure OpenAI chat completion
  3. Parses JSON response
  4. Returns formatted plan data
- **Output**: Dictionary with `summary` and `phases`

#### `_parse_ai_response()`
- **Purpose**: Safely parse AI JSON output
- **Features**:
  - JSON validation
  - Error handling for malformed responses
  - Fallback data structure

### AI Integration

#### Prompt Engineering

The service crafts detailed prompts for the AI:

```python
prompt = f"""
You are an expert software architect.

Generate a high-level software project plan.

Project Name: {project_name}
Description: {description}
Tech Stack: {", ".join(tech_stack)}

Return the result strictly as JSON in the following format:
{{
    "summary": "2 sentence summary of the project",
    "phases": [
        {{
            "name": "Phase name",
            "tasks": ["task 1", "task 2"]
        }}
    ]
}}

Do not include any markdown formatting.
Do not include explanations.
Return valid JSON only.
"""
```

#### Azure OpenAI Configuration

- **Model**: Configured deployment name
- **API Version**: Specified version for compatibility
- **Temperature**: Set to 0.7 for creative but consistent output
- **Response Format**: JSON mode for structured output

### Error Handling

#### AI Service Errors

- **Network issues**: Logged and fallback response provided
- **API limits**: Graceful degradation
- **Invalid responses**: JSON parsing errors handled
- **Authentication**: Configuration validation

#### Fallback Behavior

When AI fails, returns safe default:

```python
return {
    "summary": "Could not generate plan due to an internal error.\n"
              "Please try again later.",
    "phases": [
        {"name": "Setup", "tasks": ["Initialize project"]},
        {"name": "Development", "tasks": ["Implement features"]},
        {"name": "Deployment", "tasks": ["Deploy application"]}
    ]
}
```

## Usage in Application

### Dependency Injection

```python
from app.services.ai_services import AIPlanner

def get_ai_planner():
    return AIPlanner()

@app.post("/plan/")
async def create_plan(
    request: PlanRequest,
    ai_planner: AIPlanner = Depends(get_ai_planner)
):
    result = ai_planner.generate_plan(...)
```

### Service Lifecycle

- **Instantiation**: Created per request (could be singleton for performance)
- **Configuration**: Loads settings on creation
- **Execution**: Processes requests synchronously
- **Cleanup**: Automatic garbage collection

## Testing Considerations

### Unit Testing

```python
def test_ai_planner_initialization(mock_settings):
    planner = AIPlanner()
    assert planner.client is not None
    assert planner.deployment_name == "test-deployment"

def test_generate_plan_success(mock_openai_response):
    planner = AIPlanner()
    result = planner.generate_plan("Test", "Desc", ["Python"])
    assert "summary" in result
    assert "phases" in result
```

### Mocking External Services

```python
@patch('app.services.ai_services.AzureOpenAI')
def test_ai_service_mocking(mock_client):
    mock_client.return_value.chat.completions.create.return_value = Mock(
        choices=[Mock(message=Mock(content='{"summary": "test", "phases": []}'))]
    )
    planner = AIPlanner()
    result = planner.generate_plan(...)
    # Test without actual API calls
```

### Integration Testing

```python
def test_ai_planner_integration():
    # Test with real AI service (requires credentials)
    # Use test deployment with lower rate limits
    planner = AIPlanner()
    result = planner.generate_plan(...)
    validate_plan_structure(result)
```

## Performance Considerations

### Synchronous Processing

- **Current**: AI calls block the request
- **Impact**: Response time 5-30 seconds
- **Considerations**: Timeout handling, user feedback

### Optimization Opportunities

- **Async Processing**: Background job processing
- **Caching**: Cache similar plan requests
- **Streaming**: Real-time response streaming
- **Rate Limiting**: Prevent API abuse

## Security Considerations

### API Key Management

- **Storage**: Environment variables, not code
- **Access**: Limited to service instances
- **Rotation**: Support for key rotation

### Input Validation

- **Sanitization**: Clean user input before AI processing
- **Limits**: Restrict input length and complexity
- **Monitoring**: Log suspicious requests

### Output Validation

- **JSON Schema**: Validate AI response structure
- **Content Filtering**: Check for inappropriate content
- **Size Limits**: Prevent extremely large responses

## Monitoring and Observability

### Logging

```python
logging.info(f"Generating plan for project: {project_name}")
logging.error(f"AI service error: {e}")
```

### Metrics

- **Request Count**: Number of plan generation requests
- **Response Time**: AI service latency
- **Error Rate**: Failed AI calls percentage
- **Token Usage**: AI API consumption tracking

## Future Enhancements

### Additional Services

```python
class PlanValidator:
    # Validate plan completeness
    pass

class PlanExporter:
    # Export plans to different formats
    pass

class PlanAnalytics:
    # Track plan usage and success metrics
    pass
```

### Advanced AI Features

- **Plan Refinement**: Iterative improvement of plans
- **Multi-modal Input**: Support for diagrams, documents
- **Plan Comparison**: Compare multiple plan versions
- **Collaborative Planning**: Multi-user plan creation

### Service Improvements

- **Circuit Breaker**: Handle AI service outages
- **Retry Logic**: Automatic retry for transient failures
- **Load Balancing**: Multiple AI service instances
- **Caching Layer**: Redis for plan caching

This services layer provides the core business logic while maintaining clean separation from API and data concerns.