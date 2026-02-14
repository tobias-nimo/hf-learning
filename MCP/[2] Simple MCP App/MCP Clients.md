In this section, we’ll **create clients that can interact with our MCP server** ...
### Configuring MCP Clients
MCP hosts use configuration files to manage server connections. These files define which servers are available and how to connect to them.

The standard configuration file for MCP is named `mcp.json`. Here’s the basic structure:
```json
{
  "servers": [
    {
      "name": "MCP Server",
      "transport": {
        "type": "sse",
        "url": "http://localhost:7860/gradio_api/mcp/sse"
      }
    }
  ]
}
```
In this example, we have a single server configured to use SSE transport, connecting to a **local Gradio server** running on port 7860.

For **remote servers using HTTP+SSE** transport, the configuration includes the server URL:
```json
{
  "servers": [
    {
      "name": "Remote MCP Server",
      "transport": {
        "type": "sse",
        "url": "https://example.com/gradio_api/mcp/sse"
      }
    }
  ]
}
```
### Configuring a UI MCP Client
Here’s how to set up your UI client to communicate with the Gradio MCP server using the MCP protocol...

Create a new file called `config.json` with the following configuration:
```json
{
  "mcpServers": {
    "mcp": {
      "url": "http://localhost:7860/gradio_api/mcp/sse"
    }
  }
}
```
### Configuring an MCP Client within Cursor IDE
Cursor provides built-in MCP support, allowing you to connect your deployed MCP servers directly to your development environment.

Open Cursor settings → MCP tab → Add new global MCP server:
```json
{
  "mcpServers": {
    "sentiment-analysis": {
      "command": "npx",
      "args": [
        "-y", 
        "mcp-remote", 
        "https://YOURUSENAME-mcp-sentiment.hf.space/gradio_api/mcp/sse", 
        "--transport", 
        "sse-only"
      ]
    }
  }
}
```
---