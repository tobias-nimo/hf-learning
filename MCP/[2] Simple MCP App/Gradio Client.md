> Gradio is best suited to the creation of UI clients and MCP servers, but it is also possible to use it as an MCP Client and expose that as a UI.
## MCP Client in Gradio
#### Connect to an example MCP Server
Let’s connect to an example MCP Server that is already running on Hugging Face. We’ll use [this one](https://huggingface.co/spaces/abidlabs/mcp-tool-http) for this example. It’s a space that contains a collection of MCP tools.
```python
from smolagents.mcp_client import MCPClient

with MCPClient(
		{"url": "https://abidlabs-mcp-tool-http.hf.space/gradio_api/mcp/sse"}
    ) as tools:
    
    # Tools from the remote server are available
    print("\n".join(f"{t.name}: {t.description}" for t in tools))
```

Output:
```
prime_factors: Compute the prime factorization of a positive integer.
generate_cheetah_image: Generate a cheetah image.
image_orientation: Returns whether image is portrait or landscape.
sepia: Apply a sepia filter to the input image.
```
#### Connect to the MCP Server from Gradio
Great, now that you’ve connected to an example MCP Server... 

We will create a simple Gradio interface that uses the MCP Client to connect to the MCP Server:

```bash
pip install "smolagents[mcp]" "gradio[mcp]"
```

```python
import gradio as gr
import os

from smolagents import InferenceClientModel, CodeAgent, MCPClient


try:
    mcp_client = MCPClient(
        {"url": "https://abidlabs-mcp-tool-http.hf.space/gradio_api/mcp/sse"}
    )
    tools = mcp_client.get_tools()
    
    # Now that we have the tools, we can use Gradio interface to create a simple agent that uses them to answer questions.

    model = InferenceClientModel(token=os.getenv("HF_TOKEN"))
    agent = CodeAgent(
	    tools=[*tools],
	    model=model,
	    additional_authorized_imports=["json", "ast", "urllib", "base64"]
	)

    demo = gr.ChatInterface(
        fn=lambda message, history: str(agent.run(message)),
        type="messages",
        examples=["Prime factorization of 68"],
        title="Agent with MCP Tools",
        description="This is a simple agent that uses MCP tools to answer questions.",
    )

    demo.launch()
finally:
    mcp_client.disconnect()

# You’ll notice that we’re closing the MCP Client in the `finally` block. This is important because the MCP Client is a long-lived object that needs to be closed when the program exits.
```

And that’s it! We’ve created a simple Gradio interface that uses the MCP Client to connect to the MCP Server and answer questions!!

---