# AI Services File Documentation

This document explains the AI services implementation in `backend/app/services/ai_services.py`, which provides the core AI-powered planning functionality for the AI Project Planner Agent.

## Overview

The `ai_services.py` file contains the `AIPlanner` class that integrates with Azure OpenAI to generate structured project plans. It handles prompt engineering, API communication, response parsing, and error management.

## Implementation

### File: `ai_services.py`

```python
import re
import logging
import json
from app.core.config import get_settings
from openai import AzureOpenAI

# Setup logging
logging.basicConfig(level=logging.ERROR)

# Load settings
settings = get_settings()

class AIPlanner:
    def __init__(self):
        # Initialize Azure OpenAI client
        self.client = AzureOpenAI(
            api_key=settings.azure_openai_api_key,
            azure_endpoint=settings.azure_openai_endpoint,
            api_version=settings.azure_openai_api_version,
        )
        self.deployment_name = settings.azure_openai_deployment

    def _parse_ai_response(self, ai_output: str):
        """
        Safely parse AI JSON output.
        """
        try:
            data = json.loads(ai_output)
            summary = data.get("summary", "")
            phases = data.get("phases", [])
            return {"summary": summary, "phases": phases}
        except json.JSONDecodeError as e:
            logging.error(f"JSON parsing failed: {e}")
            return {"summary": "AI returned an invalid response", "phases": []}

    def generate_plan(self, project_name: str, description: str, tech_stack: list[str]):
        try:
            # Build the prompt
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

            # Call AzureOpenAI chat endpoint
            response = self.client.chat.completions.create(
                model=self.deployment_name,
                messages=[
                    {
                        "role": "system",
                        "content": "You are a senior software architect.",
                    },
                    {"role": "user", "content": prompt},
                ],
                # max_tokens=1000,
                temperature=0.7,
                response_format={"type": "json_object"}
            )

            ai_output = response.choices[0].message.content

            # Parse the JSON response
            return self._parse_ai_response(ai_output)

        except Exception as e:
            # Log error for developers
            logging.error(f"AIPlanner Error: {e}")

            # Safe fallback response for user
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

## Class Structure

### AIPlanner Class

The main service class that encapsulates AI planning functionality.

#### Attributes

- **`client`**: AzureOpenAI client instance
- **`deployment_name`**: Configured model deployment name

#### Methods

- **`__init__()`**: Initialize the service
- **`generate_plan()`**: Main public method for plan generation
- **`_parse_ai_response()`**: Private method for response parsing

## Initialization

### Constructor

```python
def __init__(self):
    self.client = AzureOpenAI(
        api_key=settings.azure_openai_api_key,
        azure_endpoint=settings.azure_openai_endpoint,
        api_version=settings.azure_openai_api_version,
    )
    self.deployment_name = settings.azure_openai_deployment
```

- **Loads configuration** from settings module
- **Creates Azure OpenAI client** with credentials
- **Stores deployment name** for API calls

## Main Method: generate_plan()

### Signature

```python
def generate_plan(self, project_name: str, description: str, tech_stack: list[str]) -> dict
```

### Parameters

- **`project_name`**: String title of the project
- **`description`**: Detailed project description
- **`tech_stack`**: List of technologies/frameworks

### Process Flow

1. **Prompt Construction**: Build structured prompt with project details
2. **AI API Call**: Send request to Azure OpenAI
3. **Response Parsing**: Extract and validate JSON response
4. **Return Result**: Structured plan data or fallback

### Prompt Engineering

The prompt is carefully crafted to:

- **Set Context**: "You are an expert software architect"
- **Define Task**: "Generate a high-level software project plan"
- **Provide Data**: Project name, description, tech stack
- **Specify Format**: Strict JSON structure requirements
- **Control Output**: No markdown, explanations, or extra content

### AI API Configuration

```python
response = self.client.chat.completions.create(
    model=self.deployment_name,
    messages=[
        {
            "role": "system",
            "content": "You are a senior software architect.",
        },
        {"role": "user", "content": prompt},
    ],
    temperature=0.7,
    response_format={"type": "json_object"}
)
```

- **Model**: Uses configured deployment
- **System Message**: Sets AI role and expertise
- **User Message**: Contains the detailed prompt
- **Temperature**: 0.7 for creative but consistent output
- **Response Format**: JSON mode for structured responses

## Response Parsing

### _parse_ai_response() Method

```python
def _parse_ai_response(self, ai_output: str) -> dict:
    try:
        data = json.loads(ai_output)
        summary = data.get("summary", "")
        phases = data.get("phases", [])
        return {"summary": summary, "phases": phases}
    except json.JSONDecodeError as e:
        logging.error(f"JSON parsing failed: {e}")
        return {"summary": "AI returned an invalid response", "phases": []}
```

- **Safe Parsing**: Handles malformed JSON gracefully
- **Default Values**: Provides fallbacks for missing fields
- **Error Logging**: Records parsing failures for debugging

## Error Handling

### Exception Handling

The `generate_plan` method catches all exceptions and:

- **Logs Errors**: Records issues for developers
- **Provides Fallback**: Returns safe default plan structure
- **Maintains API Contract**: Always returns expected format

### Fallback Response

When AI fails, returns a minimal but valid plan:

```python
{
    "summary": "Could not generate plan due to an internal error.\n"
              "Please try again later.",
    "phases": [
        {"name": "Setup", "tasks": ["Initialize project"]},
        {"name": "Development", "tasks": ["Implement features"]},
        {"name": "Deployment", "tasks": ["Deploy application"]}
    ]
}
```

## Expected AI Response Format

The AI is instructed to return JSON with this exact structure:

```json
{
  "summary": "2 sentence summary of the project",
  "phases": [
    {
      "name": "Phase name",
      "tasks": ["task 1", "task 2"]
    }
  ]
}
```

- **Summary**: Brief project overview (2 sentences)
- **Phases**: Array of phase objects
- **Phase Structure**: Name and tasks array

## Usage Examples

### Basic Usage

```python
from app.services.ai_services import AIPlanner

planner = AIPlanner()
result = planner.generate_plan(
    project_name="E-commerce App",
    description="Online shopping platform",
    tech_stack=["Python", "FastAPI", "React"]
)

print(result["summary"])
for phase in result["phases"]:
    print(f"{phase['name']}: {phase['tasks']}")
```

### Integration with API

```python
@app.post("/plan/")
async def create_plan(request: PlanRequest, ai_planner: AIPlanner = Depends(get_ai_planner)):
    result = ai_planner.generate_plan(
        request.project_name,
        request.description,
        request.tech_stack
    )
    # Save to database and return
```

## Testing

### Unit Testing

```python
def test_parse_ai_response():
    planner = AIPlanner()
    
    # Valid JSON
    result = planner._parse_ai_response('{"summary": "test", "phases": []}')
    assert result["summary"] == "test"
    
    # Invalid JSON
    result = planner._parse_ai_response('invalid json')
    assert "invalid response" in result["summary"]
```

### Mocking AI Calls

```python
@patch('app.services.ai_services.AzureOpenAI')
def test_generate_plan(mock_client):
    mock_response = Mock()
    mock_response.choices[0].message.content = '{"summary": "test", "phases": []}'
    mock_client.return_value.chat.completions.create.return_value = mock_response
    
    planner = AIPlanner()
    result = planner.generate_plan("test", "desc", ["tech"])
    assert result["summary"] == "test"
```

### Error Testing

```python
@patch('app.services.ai_services.AzureOpenAI')
def test_ai_error_handling(mock_client):
    mock_client.return_value.chat.completions.create.side_effect = Exception("API Error")
    
    planner = AIPlanner()
    result = planner.generate_plan("test", "desc", ["tech"])
    assert "internal error" in result["summary"]
    assert len(result["phases"]) == 3  # Fallback phases
```

## Performance Considerations

### Response Time

- **Typical**: 5-30 seconds for AI generation
- **Factors**: Prompt complexity, model load, network latency
- **Optimization**: Consider async processing for long requests

### Cost Management

- **Token Usage**: Monitor API costs
- **Caching**: Cache similar requests
- **Rate Limiting**: Prevent abuse

## Security Considerations

### Input Validation

- **Sanitization**: Clean user inputs before AI processing
- **Length Limits**: Restrict prompt size
- **Content Filtering**: Validate appropriate content

### API Key Security

- **Environment Variables**: Never hardcode credentials
- **Access Control**: Limit service instantiation
- **Logging**: Avoid logging sensitive data

## Monitoring and Logging

### Logging Levels

- **ERROR**: AI failures and parsing errors
- **INFO**: Could log successful generations (with caution)
- **DEBUG**: Detailed request/response logging

### Metrics

- **Request Count**: Number of plan generations
- **Success Rate**: Percentage of successful AI calls
- **Response Time**: Average generation time
- **Error Types**: Categorize failure reasons

## Future Enhancements

### Advanced Prompting

```python
# Multi-step prompting
# Plan refinement iterations
# Context-aware suggestions
```

### Response Validation

```python
# JSON schema validation
# Content quality checks
# Plan completeness scoring
```

### Caching and Optimization

```python
# Redis caching for similar requests
# Background processing for long prompts
# Model fine-tuning for domain-specific plans
```

This AI service provides robust, production-ready integration with Azure OpenAI while maintaining error resilience and clean API design.