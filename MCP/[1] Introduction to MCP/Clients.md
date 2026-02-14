[[MCP]] Clients are crucial components that act as the bridge between AI applications (**Hosts**) and external capabilities provided by **MCP Servers**. 

Think of the Host as your main application (like an AI assistant or IDE) and the Client as a specialized module within that Host responsible for handling MCP communications.
## Configuring MCP Clients
MCP hosts use an **MCP Configuration File** to manage server connections. These file defines which servers are available and how to connect to them.

The standard configuration file for MCP is named `mcp.json`. Here’s the **basic structure**:
```json
{
  "servers": [
	{
	  "name": "Server Name",
	  "transport": {
		"type": "stdio|sse",
		// Transport-specific configuration
	  }
	}
  ]
}
```

In this example, we have a single server with a name and a transport type. The transport type is either `stdio` or `sse`. 
#### Configuration for stdio Transport
For **local servers** using stdio transport, the configuration includes the command and arguments to launch the server process. 
```json
{
  "servers": [
	{
	  "name": "File Explorer",
	  "transport": {
		"type": "stdio",
		"command": "python",
		"args": ["/path/to/file_explorer_server.py"]
	  }
	}
  ]
}
```
Here, we have a server called 'File Explorer' that is a local script.
#### Configuration for HTTP+SSE Transport
For **remote servers** using HTTP+SSE transport, the configuration includes the server URL:
```json
{
  "servers": [
	{
	  "name": "Remote API Server",
	  "transport": {
		"type": "sse",
		"url": "https://example.com/mcp-server"
	  }
	}
  ]
}
```
#### Environment Variables in Configuration
**Environment variables** can be passed to server processes using the `env` field. Here’s how to access them in your server code:
```python
import os

# Access environment variables
github_token = os.environ.get("GITHUB_TOKEN")
if not github_token:
	raise ValueError("GITHUB_TOKEN environment variable is required")

# Use the token in your server code
def make_github_request():
	headers = {"Authorization": f"Bearer {github_token}"}
	# ... rest of your code
```
The corresponding configuration in `mcp.json` would look like this:
```json
{
  "servers": [
	{
	  "name": "GitHub API",
	  "transport": {
		"type": "stdio",
		"command": "python",
		"args": ["/path/to/github_server.py"],
		"env": {
		  "GITHUB_TOKEN": "your_github_token"
		}
	  }
	}
  ]
}
```
---