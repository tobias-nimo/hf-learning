**Your Mission**: Build an intelligent **PR Agent** that analyzes code changes and suggests helpful descriptions automatically.

To complete our mission we’ll build an **MCP server** with three essential tools:
1. `analyze_file_changes` - Retrieves git diff information and changed files (data collection)
2. `get_pr_templates` - Lists available PR templates (resource management)
3. `suggest_template` - Allows Claude to recommend the most appropriate template (intelligent decision-making)
## MCP Design Philosophy
Instead of building complex logic into your tools, **provide Claude with rich data and let its intelligence make the decisions**. This makes your code simpler and more flexible than traditional rule-based systems.
## Common Patterns
#### Tool Implementation Pattern
```python
@mcp.tool()
async def tool_name(param1: str, param2: bool = True) -> str:
    """Tool description for Claude.
    
    Args:
        param1: Description of parameter
        param2: Optional parameter with default
    """
    # Your implementation
    result = {"key": "value"}
    return json.dumps(result)
```
#### Error Handling
Always handle potential errors gracefully:
```python
try:
    result = subprocess.run(["git", "diff"], capture_output=True, text=True)
    return json.dumps({"output": result.stdout})
except Exception as e:
    return json.dumps({"error": str(e)})
```

**Always return valid JSON from your tools**, even for errors. Claude needs structured data to understand what went wrong and provide helpful responses to users.
#### Handling Large Outputs
> **MCP tools have a token limit of 25,000 tokens per response**.

This is a critical lesson for production MCP development: **Always design tools with output limits in mind**. Or else, you’ll likely encounter this error:
```
Error: MCP tool response (262521 tokens) exceeds maximum allowed tokens (25000)
```

✅ Best Practices for Handling Large Outputs:
1. **Pagination**  
    Break results into smaller pages to avoid overload.
2. **Filtering Options**  
    Let users request only specific files, directories, or content types.
3. **Summarize First**  
    Start with summaries or statistics before returning full data.
4. **Progressive Disclosure**  
    Show high-level information initially; let users drill down into details as needed.
5. **Sensible Defaults**  
    Default to reasonable limits that work well in most cases.
---
## Hands-On!
> You will need to [install](https://docs.astral.sh/uv/getting-started/installation/) `uv` package manager.
#### Starter Code
Clone the starter code repository:
```bash
git clone https://github.com/huggingface/mcp-course.git
```
Navigate to the starter code directory:
```bash
cd mcp-course/projects/unit3/build-mcp-server/starter
```
Create a virtual environment (optional):
```bash
uv venv .venv
source .venv/bin/activate
```
Install dependencies:
```bash
uv sync --all-extras
```
#### Your Code
Open `server.py` and implement the three tools following the TODO comments:
- `analyze_file_changes` to run git commands and return diff data
	```python
	@mcp.tool()
	async def analyze_file_changes(
	    base_branch: str = "main",
	    include_diff: bool = True,
	    max_diff_lines: int = 500,
	    working_directory: Optional[str] = None
	) -> str:
	    """Get the full diff and list of changed files in the current git repository.
	    
	    Args:
	        base_branch: Base branch to compare against (default: main)
	        include_diff: Include the full diff content (default: true)
	        max_diff_lines: Maximum number of diff lines to include (default: 500)
	        working_directory: Directory to run git commands in (default: current directory)
	    """
	```

- `get_pr_templates` to manage and return PR templates
	```python
	@mcp.tool()
	async def get_pr_templates() -> str:
	    """List available PR templates with their content."""
	```

- `suggest_template` to map change types to templates
	```python
	@mcp.tool()
	async def suggest_template(changes_summary: str, change_type: str) -> str:
	    """Let Claude analyze the changes and suggest the most appropriate PR template.
	    
	    Args:
	        changes_summary: Your analysis of what the changes do
	        change_type: The type of change you've identified (bug, feature, docs, refactor, test, etc.)
	    """
	```
#### Testing Your Implementation
1. Validate Your Code
	Run the validation script to check your implementation:
	```bash
	uv run python validate_starter.py
	```
2. Run Unit Tests
	Test your implementation with the provided test suite:
	```bash
	uv run pytest test_server.py -v
	```
3. Test with Claude Code
	Configure your server directly in Claude Code:
	```bash
	# Add the MCP server to Claude Code
	claude mcp add pr-agent -- uv --directory /absolute/path/to/starter run server.py
	
	# Verify the server is configured
	claude mcp list
	```
	Then:
	1. Make some changes in a git repository
	2. Ask Claude: “Can you analyze my changes and suggest a PR template?”
	3. Watch Claude use your tools to provide intelligent suggestions

---
## Additional Resources
- [MCP Documentation](https://modelcontextprotocol.io/)
- [FastMCP Guide](https://modelcontextprotocol.io/quickstart/server)
- [Solution walkthrough](https://huggingface.co/learn/mcp-course/unit3/build-mcp-server-solution-walkthrough)


