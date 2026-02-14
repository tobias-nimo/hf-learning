MCP Servers offer **four core capabilities** to Clients, each with distinct roles and use cases...
## Tools
Tools are **executable functions or actions** that the AI model can invoke.

Key characteristics:
- Typically **model-controlled**.
- Typically require explicit **user approval**.

For example, a weather tool that fetches current weather data for a given location:
```python
def get_weather(location: str) -> dict:
    """Get the current weather for a specified location."""
    # Connect to weather API and fetch data
    return {
        "temperature": 72,
        "conditions": "Sunny",
        "humidity": 45
    }
```
Other common use cases may be: sending messages, creating tickets, querying APIs, performing calculations.
## Resources
Resources provide **read-only access to data sources**, allowing the AI model to retrieve context without executing complex logic.

Key characteristics:
- **Application-controlled**, meaning the Host application typically decides when to access them.

For example, a resource that provides access to file contents:
```python
def read_file(file_path: str) -> str:
    """Read the contents of a file at the specified path."""
    with open(file_path, 'r') as f:
        return f.read()
```
Other common use cases may be: accessing file contents, retrieving database records, reading configuration information.
## Prompts
Prompts are **predefined templates or workflows** that guide the interaction between the user, the AI model, and the Server’s capabilities.

Key characteristics:
- **User-controlled**, often presented as options in the Host application’s UI.
- They structure interactions for optimal use of available Tools and Resources.

For example, a prompt template for generating a code review:
```python
def code_review(code: str, language: str) -> list:
    """Generate a code review for the provided code snippet."""
    return [
        {
            "role": "system",
            "content": f"You are a code reviewer examining {language} code. Provide a detailed review highlighting best practices, potential issues, and suggestions for improvement."
        },
        {
            "role": "user",
            "content": f"Please review this {language} code:\n\n```{language}\n{code}\n```"
        }
    ]
```
Other common use cases may be: common workflows, specialized task templates, guided interactions.
## Sampling
Sampling allows Servers to request the Client (specifically, the Host application) to perform LLM interactions. It enables **server-driven agentic behaviors** and potentially recursive or multi-step interactions.

Key characteristics:
- Sampling is **Server-initiated** but requires Client/Host facilitation.
- Typically require **user approval**.

For example, a Server might request the Client to analyze data it has processed:
```python
def request_sampling(messages, system_prompt=None, include_context="none"):
    """Request LLM sampling from the client."""
    # In a real implementation, this would send a request to the client
    return {
        "role": "assistant",
        "content": "Analysis of the provided data..."
    }
```
Other common use cases may be: complex multi-step tasks, autonomous agent workflows, interactive processes.
## How Capabilities Work Together
These capabilities are designed to work together in complementary ways:
1. A user might select a **Prompt** to start a specialized workflow
2. The Prompt might include context from **Resources**
3. During processing, the AI model might call **Tools** to perform specific actions
4. For complex operations, the Server might use **Sampling** to request additional LLM processing

---

