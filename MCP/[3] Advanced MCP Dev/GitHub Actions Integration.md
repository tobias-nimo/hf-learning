**Your mission**: Extend your MCP server with **webhook capabilities** to monitor GitHub Actions.

Building on the foundation you created in the [[Build MCP Server]] module, you’ll add:
- **Webhook server** to receive GitHub Actions events
- **New tools** for monitoring CI/CD status
- **MCP Prompts** that provide consistent workflow patterns
- **Real-time integration** with your GitHub repository

Your current PR agent is static—it analyzes code when asked. This new enhancement will be dynamic—it watches your CI/CD pipeline 24/7 and helps Claude provide real-time insights.
## Prerequisites
- A GitHub repository with **Actions enabled**
- **Cloudflare Tunnel** (cloudflared) installed
## Architecture
Your MCP server will run two services:
1. The MCP server (communicates with Claude)
2. A webhook server on port 8080 (receives GitHub events)

This allows Claude to react to real-time CI/CD events!

> Running separate services for MCP communication and webhook handling is a clean separation of concerns. The webhook server handles HTTP complexity while your MCP server focuses on data analysis and Claude integration.
## Key Concepts
- **MCP Prompts**
	Prompts are reusable templates that guide Claude through complex workflows. Unlike Tools (which Claude calls automatically), Prompts are **user-initiated and provide structured guidance**.
- **⚙️ GitHub Actions**
	Actions is a feature built into GitHub that lets you **automate workflows** — sequences of tasks — based on events in your repository.
- **🚀 What is CI/CD?**
	- **CI**: Continuous Integration -> Automatically test and integrate code changes into your main branch.
	- **CD**: Continuous Delivery/Deployment -> Automatically deliver or deploy the app after testing.
- **🪝 Webhook Integration**
	A webhook is a way for one system to **send real-time data** to another system **when an event happens**.

---
## Hands-on!
#### Project Structure
```text
github-actions-integration/
├── starter/          # Your starting point
│   ├── server.py     # Module 1 code + TODOs
│   └── webhook_server.py
│   ├── ...
└── solution/         # Complete implementation
    ├── server.py     # Full webhook + prompts
    └── webhook_server.py
    ├── ...
```
#### Set Up and Run Webhook Server
The starter code includes:
- All your existing **PR analysis tools** from previous module.
- A complete **webhook server** (`webhook_server.py`) - Ready to receive GitHub events

1. Install dependencies:
	```bash
	uv sync
	```   
2. In a separate terminal, start the webhook server:
	```bash
	python webhook_server.py
	```

This server will receive GitHub webhooks and store them in `github_events.json`.

**How webhook event storage works:**
- Each incoming GitHub webhook (push, pull request, workflow completion, etc.) is appended to the JSON file
- Events are stored with timestamps, making it easy to find recent activity
- The file acts as a simple event log that your MCP tools can read and analyze
- No database required - everything is stored in a simple, readable JSON format
#### Connect to Event Storage
Now you’ll connect your MCP server to the webhook data. This is much simpler than handling HTTP requests directly - the webhook server does all the heavy lifting and stores events in a JSON file.

Add the path to read webhook events:
```python
# File where webhook server stores events
EVENTS_FILE = Path(__file__).parent / "github_events.json"
```

The webhook server handles all the HTTP details - you just need to read the JSON file! This separation of concerns keeps your MCP server focused on what it does best.
#### Add GitHub Actions Tools
Here we’ll create **tools for CI/CD analysis**. These tools will work alongside your existing PR analysis tools, giving Claude a complete view of both code changes and build status.

Implement two new tools:
1. `get_recent_actions_events`    
    ```python
    @mcp.tool()
    async def get_recent_actions_events():
    # TODO:
    # - Read from `EVENTS_FILE`
    # - Return the most recent events (up to limit)
    # - Return empty list if file doesn’t exist
	```
2. `get_workflow_status`:
    ```python
    @mcp.tool()
    async def get_workflow_status():
    # TODO:
    # - Read all events from file
    # - Filter for workflow_run events
    # - Group by workflow name and show latest status
	```

These tools let Claude analyze your CI/CD pipeline.
#### Create MCP Prompts
Now you’ll add your first MCP Prompts! Unlike Tools (which Claude calls automatically), Prompts are templates that help users interact with Claude consistently. Think of them as “conversation starters” that guide Claude through complex workflows.

Your task is to implement four prompts that demonstrate different workflow patterns:
1. Comprehensive CI/CD analysis
	```python
	@mcp.prompt()
	async def analyze_ci_results():
	    """Analyze recent CI/CD results and provide insights."""
	    return """...
	    """
	```
2. Team-friendly updates
	```python
	@mcp.prompt()
	async def create_deployment_summary():
	    """Generate a deployment summary for team communication."""
	    return """...
	    """
	```
3. Combined code + CI report
	```python
	@mcp.prompt()
	async def generate_pr_status_report():
	    """Generate a comprehensive PR status report including CI/CD results."""
	    return """...
	    """
	```
4. Systematic debugging
	```python
	@mcp.prompt()
	async def troubleshoot_workflow_failure():
	    """Help troubleshoot a failing GitHub Actions workflow."""
	    return """...
		    """
	```

**Each prompt should return a string with clear instructions for Claude to follow**.
#### Test with Cloudflare Tunnel
Now for the exciting part - testing your expanded MCP server with real GitHub events! You’ll run multiple services together, just like in a real development environment.
1. Start your MCP server:
    ```bash
	uv run server.py
    ```
2. In another terminal, start Cloudflare Tunnel:
    ```bash    
    cloudflared tunnel --url http://localhost:8080
    ```    
3. Configure GitHub webhook with the tunnel URL
4. Test with Claude Code using the prompts
#### More Features
1. **Custom Workflow Prompt**
	Create a new prompt that helps with PR reviews by combining:
	- Code changes from Module 1 tools
	- CI/CD status from Module 2 tools
	- A checklist format for reviewers
2. **Event Filtering**
	Enhance `get_workflow_status` to:
	- Filter by workflow conclusion (success/failure)
	- Group by repository
	- Show time since last run
3. **Notification System**
	Add a tool that:
	- Tracks which events have been “seen”
	- Highlights new failures
	- Suggests which team member to notify

Check **common issues** [here](https://huggingface.co/learn/mcp-course/unit3/github-actions-integration#common-issues).

---
## Additional Resources
- [MCP Prompts Documentation](https://modelcontextprotocol.io/docs/concepts/prompts)
- [GitHub Webhooks Guide](https://docs.github.com/en/developers/webhooks-and-events)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps)
