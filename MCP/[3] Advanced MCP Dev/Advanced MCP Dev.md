#project
## Building Custom Workflow Servers for Claude Code
Welcome! In this unit, we’ll build a **PR Agent** Workflow Server:
- Suggest the right PR template based on changed files
- Monitor GitHub Actions runs and provide formatted summaries
- Automatically notify team via Slack when deployments succeed/fail
- Guide developers through team-specific review processes based on Actions results
#### Prerequisites
Before starting this unit, ensure you have:
- Access to a **GitHub** repository for testing
- A **Slack** workspace where you can create webhook integration
- **Claude Code** installed to test your MCP server integration

Follow the [official installation guide](https://docs.anthropic.com/en/docs/claude-code/getting-started) to install Claude Code and complete authentication.
#### Module Structure
1. [[Build MCP Server]] - Create a basic server with Tools for PR template suggestions
2. [[GitHub Actions Integration]] - Monitor CI/CD with Cloudflare Tunnel and Prompts
3. [[Slack Notification]] - Team communication integrating all MCP primitives

This unit provides hands-on experience with the core MCP primitives: **Tools**, **Prompts** and **Integration**.

---