#ReAct #smolagents 

`smolagents` is a Hugging Face 🤗 library; check the [official documentation](https://huggingface.co/docs/smolagents/index) and [`Github repo`](https://github.com/huggingface/smolagents).

There are two main types of agents in `smolagents`:
- `CodeAgent`
- `ToolCallingAgent`

Both are based on the `MultiStepAgent` class, which is an abstraction of the ReAct framework. This class operates in a structured cycle where various variables and knowledge are logged at different stages:
1. **SystemPromptStep** -> stores the system prompt.
2. **TaskStep** -> logs the user query and any provided input.
3. **ActionStep** -> captures logs from the agent’s actions and results.

`CodeAgents` are the primary type of agent in [[smolagents 😎]]. Instead of generating JSON or text, these agents **produce Python code to perform actions**. This library also supports Tool-Calling, Retrieval, Vision, Browser and Multi-System agents.
### When to use smolagents?
smolagents is ideal when you want:
- a **lightweight and minimal solution.**
- to **experiment quickly** without complex configurations.
- to build an **application with straightforward logic.**
---
**Links**:
- [[Code Agents]] 
- [[Tool-Calling Agents]]
- [[Tools 😎]]
- [[Retrieval Agents]]
- [[Multi-Agent Systems]]