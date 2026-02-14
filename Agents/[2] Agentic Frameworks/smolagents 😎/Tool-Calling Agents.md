While smolagents primarily focuses on `CodeAgents` since [they perform better overall](https://arxiv.org/abs/2402.01030), Function-Calling Agents can be **effective for simple systems** that don’t require variable handling or complex tool calls.

Remember that Function-Calling Agents are a subclass of JSON Agents, that **use the built-in tool-calling capabilities of LLM providers** to generate tool calls as **JSON structures**. This is the standard approach used by OpenAI, Anthropic, and many other providers.
### How do they work?

`MultiStepAgent` ->  `ToolCallingAgent`

Function-Calling Agents are defined with the `ToolCallingAgents` class and follow a **multi-step workflow to generate JSON objects that specify tool names and arguments**. The system then parses these instructions to execute the appropriate tools.

---
**Colab notebooks 🤝**:
- [ToolCallingAgents.ipynb](https://colab.research.google.com/drive/1PAQuCgvpmHJCRJaDibvAg6gC3brty0j5)
- [vision-agents.ipynb](https://colab.research.google.com/drive/1Mp8vzcgjaRP-1TBkZoNjZQdlsRSif5L1)