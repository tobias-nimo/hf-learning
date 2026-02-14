MCP defines a **standardized communication protocol** that enables Clients and Servers to exchange messages in a consistent, predictable way. This standardization is critical for interoperability across the community.
## JSON-RPC
At its core, MCP uses **JSON-RPC 2.0** as the message format for all communication between Clients and Servers. JSON-RPC is a lightweight and well-established remote procedure call protocol encoded in JSON, which makes it human-readable and language-agnostic.

The protocol defines 3 types of messages:
- **REQUESTS**
	Sent from Client to Server to initiate an operation. 
	
	A Request message includes a unique identifier (`id`), the method name to invoke (e.g., `tools/call`) and parameters for the method (if any).
	```json
	{
		"jsonrpc": "2.0",
		"id": 1,
		"method": "tools/call",
		  "params": {
		    "name": "weather",
		    "arguments": {
		      "location": "San Francisco"
			}
		}
	}
	``` 
- **RESPONSES**
	Sent from Server to Client in reply to a Request. A Response message includes: the same `id` as the corresponding Request and either a `result` (for success) or an `error` (for failure).
	```json
	{
		"jsonrpc": "2.0",
		"id": 1,
		  "result": {
		    "temperature": 62,
		    "conditions": "Partly cloudy"
		}
	}
	``` 

	```json
	{
		"jsonrpc": "2.0",
		"id": 1,
		  "error": {
		    "code": -32602,
		    "message": "Invalid location parameter"
		}
	}
	``` 
- **NOTIFICATIONS**
	One-way messages that don’t require a response. Typically sent from Server to Client to provide updates or notifications about events.
	```json
	{
		"jsonrpc": "2.0",
		"method": "progress",
		  "params": {
		    "message": "Processing data...",
		    "percent": 50
		}
	}
	``` 
## Transport Mechanisms
JSON-RPC defines the message format, but MCP also specifies how these messages are transported between Clients and Servers. Two primary transport mechanisms are supported:
- **Standard Input-Output**
	The stdio transport is used for **local communication**, where the Client and Server run on the same machine. Use cases for this transport are local tools like file system access or running local scripts.
- **HTTP + SSE**
	The HTTP+SSE transport is used for **remote communication**, where the Client and Server might be on different machines. Use cases for this transport are connecting to remote APIs, cloud services, or shared resources.
## The Interaction Lifecycle
The MCP protocol defines a structured interaction lifecycle between Clients and Servers:
1. **Initialization**
	1. Client connects to the Server.
	2. Server responds with its supported protocol version and capabilities.
	3. Client confirms the initialization is complete via a notification message.
3. **Discovery**
	1. Client requests information about available capabilities.
	2. Server responds with a list of available tools.
4. **Execution**
	1. Client invokes a tool.
	2. Server responds with tool output.
5. **Termination**
	1. Client sends a shutdown message.
	2. Server acknowledges the shutdown request.
	3. Client sends the final exit message to complete the termination.
---