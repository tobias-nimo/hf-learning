Actions are the concrete steps an **AI agent takes to interact with its environment**.
## The Stop and Parse Approach
This method ensures that the agent’s output is structured and predictable:
1. **Generation in a Structured Format**: the agent outputs its intended action in JSON or code.
2. **Halting Further Generation**: the agent stops generating additional tokens.
3. **Parsing the Output**: an external framework determines which Tool to call, and extracts the required parameters.

For example, an agent needing to check the weather might output:

```
Thought: I need to check the current weather for New York.
Action :
{
  "action": "get_weather",
  "action_input": {"location": "New York"}
}
```

The framework can then easily parse the name of the function to call and the arguments to apply.

This clear, machine-readable format minimizes errors and enables external tools to accurately process the agent’s command.

> Function-calling agents operate similarly by structuring each action so that a designated function is invoked with the correct arguments.

---
