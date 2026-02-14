**Your mission**: Complete the automation system with intelligent Slack notifications that keep the whole team informed about important developments automatically.

Building on the foundation from module [[GitHub Actions Integration]], you’ll add the final piece of the puzzle:
- **Slack webhook tool** for sending messages to your team channel
- **Two notification prompts** that intelligently format CI events
- **Complete integration** showing all MCP primitives working together

---
## Hands-on!
#### Project Structure
```text
slack-notification/
├── starter/          # Your starting point
│   ├── server.py     # Modules 1+2 code + TODOs
│   ├── webhook_server.py  # From Module 2
│   ├── pyproject.toml
│   └── README.md
└── solution/         # Complete implementation
    ├── server.py     # Full Slack integration
    ├── webhook_server.py
    └── README.md
```
#### Set Up Slack Integration
1. Create a Slack webhook:
	- Go to [Slack API Apps](https://api.slack.com/apps)
	- Create new app → “From scratch” ([Creating an app guide](https://api.slack.com/authentication/basics#creating))
	- App Name: “MCP Course Notifications”
	- Choose your workspace
	- Go to “Features” → ”[Incoming Webhooks](https://api.slack.com/messaging/webhooks)”
	- [Activate incoming webhooks](https://api.slack.com/messaging/webhooks#enable_webhooks)
	- Click “Add New Webhook to Workspace”
	- Choose channel and authorize ([Webhook setup guide](https://api.slack.com/messaging/webhooks#getting_started))
	- Copy the webhook URL
2. Test webhook works (following [webhook posting examples](https://api.slack.com/messaging/webhooks#posting_with_webhooks)):
	```bash
	    curl -X POST -H 'Content-type: application/json' \
	      --data '{"text":"Hello from MCP Course!"}' \
	      YOUR_WEBHOOK_URL
	```
3. Set environment variable:
	```bash
	export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
	```
#### Add Slack Tool
Now that you have a working webhook, you’ll add a new MCP tool `send_slack_notification` to `server.py`:
- Takes a message string parameter
- Reads webhook URL from environment variable
- Sends POST request to Slack webhook
- Returns success/failure message
- Handles basic error cases

This tool will handle sending notifications to Slack by making HTTP requests to the webhook URL.

Add this tool to your `server.py`:
```python
import os
import requests
from mcp.types import TextContent

@mcp.tool()
def send_slack_notification(message: str) -> str:
    """Send a formatted notification to the team Slack channel."""
    webhook_url = os.getenv("SLACK_WEBHOOK_URL")
    if not webhook_url:
        return "Error: SLACK_WEBHOOK_URL environment variable not set"
    
    try:
        # TODO: Send POST request to webhook_url
        # TODO: Include message in JSON payload with "mrkdwn": true
        # TODO: Handle response and return status
        pass
    except Exception as e:
        return f"Error sending message: {str(e)}"
```
#### Create Formatting Prompts
Next, you’ll add MCP Prompts to your server - these prompts will work with Claude to automatically format your GitHub webhook data into well-structured Slack messages. 

> Remember that Prompts provide **reusable instructions** that Claude can use consistently.

Implement two prompts that generate Slack-formatted messages:
1. `format_ci_failure_alert`:
	```python
	@mcp.prompt()
	def format_ci_failure_alert() -> str:
	    """Create a Slack alert for CI/CD failures."""
	    return """Format this GitHub Actions failure as a Slack message:
	
		Use this template:
		:rotating_light: *CI Failure Alert* :rotating_light:
		
		A CI workflow has failed:
		*Workflow*: workflow_name
		*Branch*: branch_name
		*Status*: Failed
		*View Details*: <LOGS_LINK|View Logs>
		
		Please check the logs and address any issues.
		
		Use Slack markdown formatting and keep it concise for quick team scanning."""
	```
2. `format_ci_success_summary`:
	```python
	@mcp.prompt()
	def format_ci_success_summary() -> str:
	    """Create a Slack message celebrating successful deployments."""
	    return """Format this successful GitHub Actions run as a Slack message:
	
		Use this template:
		:white_check_mark: *Deployment Successful* :white_check_mark:
		
		Deployment completed successfully for [Repository Name]
		
		*Changes:*
		- Key feature or fix 1
		- Key feature or fix 2
		
		*Links:*
		<PR_LINK|View Changes>
		
		Keep it celebratory but informative. Use Slack markdown formatting."""
	```
#### Test Complete Workflow
Now comes the exciting part - testing your complete MCP workflow! 
1. Start all services:
	```bash
	# Terminal 1: Start webhook server
	python webhook_server.py
	
	# Terminal 2: Start MCP server
	uv run server.py
	
	# Terminal 3: Start Cloudflare Tunnel  
	cloudflared tunnel --url http://localhost:8080
	```
2. Test the complete integration with Claude Code:
	- **Configure GitHub webhook** with tunnel URL (same as before)
	- **Push changes** to trigger GitHub Actions
	- **Ask Claude** to check recent events and format them using your prompts
	- **Let Claude send** the formatted message using your Slack tool
	- **Verify** notifications appear in your Slack channel

Congratulations! You’ve built a complete end-to-end automation system.

> **Key Learning**: You’ve now built a complete MCP workflow that combines Tools (for external API calls) with Prompts (for consistent formatting). This pattern of Tools + Prompts is fundamental to advanced MCP development and can be applied to many other automation scenarios.

---
## Additional Resources
- [Slack Incoming Webhooks Documentation](https://api.slack.com/messaging/webhooks)
- [Slack Message Formatting Guide](https://api.slack.com/reference/surfaces/formatting)
- [MCP Tools Documentation](https://modelcontextprotocol.io/docs/concepts/tools)
- [MCP Prompts Guide](https://modelcontextprotocol.io/docs/concepts/prompts)