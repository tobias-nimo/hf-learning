Tiny Agents Clients provide a **simple way to create AI agents that can use tools from MCP servers**.

Tiny Agent can run MCP servers with a command line environment. To do this, we will need to install `npm` and run the server with `npx`.

Let’s install `npx` with `npm`. 
```bash
$ npm install -g npx
```
If you don’t have `npm` installed, check out the [npm documentation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).

Then, we will need to install the `huggingface_hub` package with the MCP support.
```bash
$ pip install "huggingface_hub[mcp]>=0.32.0"
```

Then, we will need to log in to the Hugging Face Hub to access the MCP servers.
```bash
$ huggingface-cli login
```

Now, let’s create an agent configuration file `agent.json`. 
```json
{
    "model": "Qwen/Qwen2.5-72B-Instruct",
    "provider": "nebius",
    "servers": [
        {
            "type": "stdio",
            "config": {
                "command": "npx",
                "args": ["@playwright/mcp@latest"]
            }
        }
    ]
}
```
This example shows a **web-browsing agent** configured to use the [Qwen/Qwen2.5-72B-Instruct](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct) model via Nebius inference provider, and it comes equipped with a playwright MCP server, which lets it use a web browser!

Now you can run the agent:
```bash
tiny-agents run agent.json
```
---