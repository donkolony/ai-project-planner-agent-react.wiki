# Test AI Planner File Documentation

This document explains the test script in `backend/tests/test_ai_planner.py`, which demonstrates the AIPlanner service functionality.

## Overview

The `test_ai_planner.py` file is a standalone test script that demonstrates how to use the `AIPlanner` service to generate project plans. Unlike the other test files in the tests directory that use pytest, this is a simple Python script that can be run directly to see the AI planner in action.

## Implementation

### File: `test_ai_planner.py`

```python
from app.services.ai_services import AIPlanner

# Create an instance of AIPlanner
planner = AIPlanner()

# Sample project data
project_name = "AI Project Planner Agent"
description = "An AI agent that generates project plans"
tech_stack = ["Python", "FastAPI", "React", "Tailwind"]

# Generate plan
result = planner.generate_plan(project_name, description, tech_stack)

# Print results
print("Summary:", result["summary"])
print("Phases:")
for phase in result["phases"]:
    print("-", phase)
```

## Key Components

### AIPlanner Import

```python
from app.services.ai_services import AIPlanner
```

- **Import**: Brings in the `AIPlanner` class from the services module
- **Purpose**: Access the AI planning functionality

### AIPlanner Instance

```python
planner = AIPlanner()
```

- **Instantiation**: Creates a new instance of the AI planner
- **Initialization**: Sets up the AI service connection (Azure OpenAI)

### Sample Project Data

```python
project_name = "AI Project Planner Agent"
description = "An AI agent that generates project plans"
tech_stack = ["Python", "FastAPI", "React", "Tailwind"]
```

- **Project Name**: Name of the project to plan
- **Description**: Brief description of the project
- **Tech Stack**: List of technologies to be used

### Plan Generation

```python
result = planner.generate_plan(project_name, description, tech_stack)
```

- **Method Call**: Invokes the `generate_plan` method
- **Parameters**: Passes project details to the AI service
- **Return Value**: Dictionary containing plan summary and phases

### Result Display

```python
print("Summary:", result["summary"])
print("Phases:")
for phase in result["phases"]:
    print("-", phase)
```

- **Summary**: Prints the AI-generated project summary
- **Phases**: Lists all the project phases in order

## How It Works

### Execution Flow

1. **Import**: Load the AIPlanner class
2. **Initialize**: Create planner instance with AI service
3. **Prepare Data**: Define project parameters
4. **Generate Plan**: Call AI service to create plan
5. **Display Results**: Print the generated plan

### AI Integration

The script demonstrates the integration with Azure OpenAI:

- **Prompt Engineering**: The AIPlanner constructs prompts for the AI model
- **API Calls**: Makes requests to Azure OpenAI service
- **Response Processing**: Parses and structures the AI response
- **Error Handling**: Manages potential API failures

## Usage

### Running the Script

```bash
# From the backend directory
python tests/test_ai_planner.py
```

### Expected Output

```
Summary: This is an AI-powered project planning agent built with modern web technologies...
Phases:
- Project Setup and Architecture Design
- Backend Development with FastAPI
- Frontend Development with React
- Integration and Testing
- Deployment and Documentation
```

### Prerequisites

- **Environment Variables**: Azure OpenAI credentials must be configured
- **Dependencies**: All required packages must be installed
- **Network**: Internet connection for AI API calls

## Purpose and Use Cases

### Demonstration

- **Showcase Functionality**: Demonstrates the AI planner capabilities
- **Quick Testing**: Manual verification of AI service integration
- **Development Aid**: Helps developers understand the service interface

### Development Workflow

- **Integration Testing**: Verify AI service works with sample data
- **Debugging**: Test AI responses with known inputs
- **Documentation**: Example of how to use the AIPlanner service

### Comparison with Unit Tests

Unlike `test_create_plan.py` and other pytest files, this script:

- **Not Automated**: Requires manual execution
- **Real AI Calls**: Uses actual Azure OpenAI (not mocks)
- **Interactive**: Shows real output for verification
- **Educational**: Demonstrates service usage patterns

## Configuration

### Environment Variables

The script relies on environment variables set in the AIPlanner:

```python
# Required environment variables
AZURE_OPENAI_API_KEY=your_api_key
AZURE_OPENAI_ENDPOINT=your_endpoint
AZURE_OPENAI_DEPLOYMENT=your_deployment
```

### Custom Test Data

```python
# Modify for different test scenarios
project_name = "Custom Project Name"
description = "Custom project description"
tech_stack = ["Tech1", "Tech2", "Tech3"]
```

## Error Handling

### Common Issues

#### Missing Environment Variables

```
Error: Azure OpenAI credentials not found
```

**Solution**: Set required environment variables

#### Network Issues

```
Error: Connection timeout
```

**Solution**: Check internet connection and Azure service status

#### Invalid Tech Stack

```
Error: Invalid technology stack provided
```

**Solution**: Ensure tech_stack is a list of strings

## Best Practices

### Test Data Selection

- **Realistic**: Use realistic project names and descriptions
- **Varied**: Test different tech stacks and project types
- **Edge Cases**: Include unusual or complex project scenarios

### Output Validation

- **Manual Review**: Always review AI-generated content
- **Consistency**: Check if phases make logical sense
- **Completeness**: Ensure all required sections are present

### Performance Monitoring

- **Response Time**: Note how long AI calls take
- **Cost Tracking**: Monitor Azure OpenAI usage costs
- **Rate Limits**: Be aware of API rate limiting

## Integration with Test Suite

### Complementary Testing

This script complements the pytest suite:

- **Unit Tests**: `test_create_plan.py` tests API endpoints with mocks
- **Integration Tests**: This script tests real AI integration
- **Manual Verification**: Human validation of AI outputs

### Test Data Consistency

```python
# Use same test data as pytest fixtures for consistency
test_data = {
    "project_name": "AI Project Planner Agent",
    "description": "An AI agent that generates project plans", 
    "tech_stack": ["Python", "FastAPI", "React", "Tailwind"]
}
```

## Future Enhancements

### Enhanced Output

```python
# Add more detailed output
print("Estimated Duration:", result.get("duration"))
print("Risk Factors:", result.get("risks"))
print("Resource Requirements:", result.get("resources"))
```

### Multiple Scenarios

```python
# Test multiple project types
scenarios = [
    {"name": "Web App", "tech": ["React", "Node.js"]},
    {"name": "Mobile App", "tech": ["React Native", "Firebase"]},
    {"name": "Data Science", "tech": ["Python", "Jupyter", "Pandas"]}
]
```

### Automated Validation

```python
# Add basic validation checks
def validate_plan(result):
    assert "summary" in result
    assert "phases" in result
    assert len(result["phases"]) > 0
    print("Plan validation passed!")
```

This test script serves as a practical demonstration of the AIPlanner service, providing developers with a quick way to see the AI planning capabilities in action and verify that the integration with Azure OpenAI is working correctly.