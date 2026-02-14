A **Software Development Kit** is a collection of tools, libraries, and documentation that helps developers create applications for specific platforms, such as operating systems or programming languages.

[[MCP]] offers an official Python SDK that simplify the implementation of MCP clients and servers in your applications. The SDK handle the low-level protocol details, allowing you to focus on building your app’s capabilities.
## Core Primitives Implementation
Let’s explore how to implement each of the core primitives (Tools, Resources, and Prompts) using the Python SDK.

```python
# server.py

from mcp.server.fastmcp import FastMCP

# Create an MCP server
mcp = FastMCP("Weather Service")

# Tool implementation
@mcp.tool()
def get_weather(location: str) -> str:
    """Get the current weather for a specified location."""
    return f"Weather in {location}: Sunny, 72°F"

# Resource implementation
@mcp.resource("weather://{location}")
def weather_resource(location: str) -> str:
    """Provide weather data as a resource."""
    return f"Weather data for {location}: Sunny, 72°F"

# Prompt implementation
@mcp.prompt()
def weather_report(location: str) -> str:
    """Create a weather report prompt."""
    return f"""You are a weather reporter. Weather report for {location}?"""


# Run the server
if __name__ == "__main__":
    mcp.run()
```

Once you have your server implemented, you can start it by running the server script.
```bash
$ pip install "mcp[cli]"
$ mcp dev server.py
```

This will initialize a development server running the file `server.py`. And log the following output:
```bash
Starting MCP inspector...
⚙️ Proxy server listening on port 6277
Spawned stdio transport
Connected MCP client to backing server transport
Created web app transport
Set up MCP proxy
🔍 MCP Inspector is up and running at http://127.0.0.1:6274 🚀
```

You can then open the MCP Inspector at [http://127.0.0.1:6274](http://127.0.0.1:6274/) to see the server’s capabilities and interact with them.
## MCP SDKs
MCP is designed to be **language-agnostic**, and there are official SDKs available for several popular programming languages. You can find them all [here](https://github.com/modelcontextprotocol).

---