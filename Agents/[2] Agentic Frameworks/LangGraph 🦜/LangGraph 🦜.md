#langgraph 

[`LangGraph`](https://github.com/langchain-ai/langgraph) is a framework that allows you to build **production-ready applications** by helping you structure and orchestrate **complex LLM workflows**.

In this unit, you’ll discover:
- What is LangGraph, and when to use it?
- [[Fundamental Blocks]] of LangGraph
- [[Building a LangGraph]]
- [[Document Analysis Graph]]
## What is LangGraph?
`LangGraph` is a framework developed by [LangChain](https://www.langchain.com/) **to manage the control flow of applications that integrate an LLM**.

> ***Is LangGraph different from LangChain?***
> 
> LangChain provides a standard interface to interact with models and other components, useful for retrieval, LLM calls and tools calls. The classes from LangChain might be used in LangGraph, but do not HAVE to be used. The packages are different and can be used in isolation, but, in the end, all resources you will find online use both packages hand in hand.
## When should I use LangGraph ?
#### Control vs freedom
The trade-off in AI application design is between:
- **Freedom** -> allows LLMs to be more creative and handle unexpected problems
- **Control** -> ensures predictability and guardrails.

Code Agents, like those in _smolagents_, offer high freedom but can be unpredictable. In contrast, ***LangGraph*** prioritizes control, making it ideal for applications requiring structured, step-by-step orchestration while still leveraging LLM capabilities.

As an example, let’s say we want to build an **LLM assistant for answering document-based questions**, you must first convert complex modalities like charts and tables into text, with the approach varying based on the document type:

```mermaid
graph TB;
    A[User Question] -->C{Check Document Type?};
    B[Input Document] -->C;
    C -->|PDF/TXT| D{Check for Images/Tables?};
    C -->|XLS| E[Use CodeAgent with pandas];
    D -->|Yes| F[OCR + LLM];
    D -->|No| G[LLM on Text];

    %% Class assignment
    class A,B,C,D,E,F,G greyStyle
    
    %% Style definitions
    classDef greyStyle fill:transparent,stroke:#9ca3af,stroke-width:2px,color:#374151;
```

While this branching is **deterministic**, you can also design branching that are conditioned on the output of an LLM making them **undeterministic**.

The key scenarios where LangGraph excels include:
- **Multi-step reasoning processes** that need explicit control on the flow
- **Applications requiring persistence of state** between steps
- **Systems that combine deterministic logic with AI capabilities**
- **Workflows that need human-in-the-loop interventions**
- **Complex agent architectures** with multiple components working together
#### How does LangGraph work?
At its core, `LangGraph` uses a **directed graph** structure to define the flow of your application. This are the fundamental **blocks**:
- **Nodes** -> represent individual processing steps (like calling an LLM, using a tool, or making a decision).
- **Edges** -> define the possible transitions between steps.
- **State** -> is user defined and maintained and passed between nodes during execution. When deciding which node to target next, this is the current state that we look at.
---
**Resources**:
- This is an introduction to `langGraph` and more advances topics can be discovered in the  [full langChain academy course](https://academy.langchain.com/courses/intro-to-langgraph).
- [LangGraph Agents](https://langchain-ai.github.io/langgraph/) - Examples of LangGraph agent
- Exploring the [official LangGraph documentation](https://github.com/langchain-ai/langgraph).