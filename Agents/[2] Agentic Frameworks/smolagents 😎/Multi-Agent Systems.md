#multi-agent 

A multi-agent system consists of **multiple specialized agents working together under the coordination of an Orchestrator Agent**. This approach enables complex workflows by distributing tasks among agents with distinct roles.

For example, a typical setup might include:

```mermaid
%%{init: {'theme': 'neutral'} }%%
graph TD
    A[**Manager Agent**
    for task delegation] 
    --> B[**Code Interpreter Agent**
    for code execution]
    A --> C[**Web Search Agent**
    for information retrieval]
    C --> D[Web Search Tool]
    C --> E[Visit Webpage Tool]
```

Another example can be a **Multi-Agent RAG system** that integrates:

```mermaid
%%{init: {'theme': 'neutral'} }%%
graph TD
    A[**Manager Agent**] 
	A --> B[**Web Agent**]
    A --> C[**Retriever Agent**]
    A --> D[**Image Generation Agent**]
```

---
**Colab notebooks 🤝**:
- [multi-agent-systems.ipynb](https://colab.research.google.com/drive/1yjoyiU53bIR6VPtQqvO_e-D7GSyelyey)

**Resources:**
- [Multi-Agent Systems](https://huggingface.co/docs/smolagents/main/en/examples/multiagents) – Overview of multi-agent systems.
- [Multi-Agent RAG System 🤖🤝🤖 Recipe](https://huggingface.co/learn/cookbook/multiagent_rag_system) – Step-by-step guide to building a multi-agent RAG system.