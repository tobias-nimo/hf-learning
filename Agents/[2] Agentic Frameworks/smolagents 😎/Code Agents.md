The main abstraction for agents in smolagents is a `MultiStepAgent`, which serves as the core building block.

`MultiStepAgent` ->  `CodeAgent`

`CodeAgent` is a specialized `MultiStepAgent` that uses **multi-step reasoning to iteratively generate, modify, and execute code**. `CodeAgent.run()` orchestrates this process, refining solutions based on intermediate results.

A `CodeAgent` performs actions through a **cycle of steps**, with existing variables and knowledge being incorporated into the agent’s context, which is kept in an execution log:
1. The system prompt is stored in a `SystemPromptStep`, and the user query is logged in a `TaskStep`.
2. Then, the following while loop is executed:

    2.1 Method `agent.write_memory_to_messages()` writes the agent’s logs into a list of LLM-readable chat messages.
    
    2.2 These messages are sent to a `Model`, which generates a completion.
    
    2.3 The completion is parsed to extract the action, which, in our case, should be a code snippet since we’re working with a `CodeAgent`.
    
    2.4 The action is executed.
    
    2.5 The results are logged into memory in an `ActionStep`.

At the end of each step, if the agent includes any function calls (in `agent.step_callback`), they are executed.

---
**Colab notebooks 🤝**:
- [CodeAgents.ipynb](https://colab.research.google.com/drive/1mp1fADGUs11fV6_bczmOQTd1-R3SNXZ1)
- [vision-agents.ipynb](https://colab.research.google.com/drive/1Mp8vzcgjaRP-1TBkZoNjZQdlsRSif5L1)

**Resources:**
- [Building Effective Agents - Anthropic](https://www.anthropic.com/research/building-effective-agents) - Agent design principles