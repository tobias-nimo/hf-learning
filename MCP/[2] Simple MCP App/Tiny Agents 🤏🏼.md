Let’s complete our end-to-end app by building an agent that can seamlessly interact with our sentiment analysis tool. 

This section builds on the project [Tiny Agents](https://huggingface.co/blog/tiny-agents), which demonstrates a super **simple way of deploying MCP clients** that can connect to services like our Gradio sentiment analysis server.
## Installation
Let’s install the necessary packages to build our Tiny Agents.

Let’s install `npx` with `npm`.
```bash
# install npx
npm install -g npx
```

Then, we need to install the `mcp-remote` package.
```bash
npm i mcp-remote
```

For Python, you need to install the latest version of `huggingface_hub` with the `mcp` extra to get all the necessary components.
```python
pip install "huggingface_hub[mcp]>=0.32.0"
```
## Tiny Agents Client in CLI
Tiny Agents can create MCP clients from the command line based on JSON configuration files.

Let’s setup a project with a basic Tiny Agent.
```bash
mkdir my-agent
touch my-agent/agent.json
cd my-agent
```

The JSON file will look like this:
```json
{
	"model": "Qwen/Qwen2.5-72B-Instruct",
	"provider": "nebius",
	"servers": [
		{
			"type": "stdio",
			"config": {
				"command": "npx",
				"args": [
					"mcp-remote", 
					"http://localhost:7860/gradio_api/mcp/sse"
				]
			}
		}
	]
}
```

We can then run the agent with the following command:
```bash
tiny-agents run agent.json
```
## Custom Tiny Agents Client
The beauty of MCP is that it provides a standardized way for agents to interact with any MCP-compatible server, including our Gradio-based sentiment analysis server from earlier sections.
#### Using the Gradio Server with Tiny Agents
To connect our Tiny Agent to the Gradio sentiment analysis server we built earlier, we just need to add it to our list of servers. Here’s how we can modify our agent configuration:
```python
import os

from huggingface_hub import Agent

agent = Agent(
    model="Qwen/Qwen2.5-72B-Instruct",
    provider="nebius",
    servers=[
        {
            "command": "npx",
            "args": [
                "mcp-remote",
                "http://localhost:7860/gradio_api/mcp/sse"  # Gradio MCP server
            ]
        }
    ],
)
```

Now our agent can use the sentiment analysis tool alongside other tools!

> `http://localhost:7860/gradio_api/mcp/sse` points to your local Gradio MCP server. 
> 
> When deploying your Gradio MCP server to Hugging Face Spaces, you’ll need to update the server URL in your agent configuration to point to your deployed space.
## Conclusion
In this unit, we’ve built a complete end-to-end app:
1. We created a Gradio MCP server that exposes a sentiment analysis tool
2. We learned how to connect to this server using MCP clients
3. We built a tiny agent in Python that can interact with our tool

This demonstrates the power of MCP - we can create specialized tools using frameworks we’re familiar with (like Gradio), expose them through a standardized interface (MCP), and then have agents seamlessly use these tools alongside other capabilities.

---