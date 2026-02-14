>LLMs are trained on vast datasets to learn general knowledge, but their information can become outdated. **RAG** addresses this by retrieving relevant, up-to-date information from external sources to assist the LLM.
>
>**Agentic RAG** takes this further by using agents that can choose from various tools or processes to answer questions more effectively, rather than relying solely on document retrieval.

```mermaid
graph TD
    A["Agentic RAG Agent"] --> B["RAG"]
    A --> C["External API"]
    A --> D["Web Search"]
    A --> E["LLM"]

    %% Class assignment
    class A,B,C,D,E greyStyle
    
    %% Style definitions
    classDef greyStyle fill:transparent,stroke:#9ca3af,stroke-width:2px,color:#374151;
```

In this unit, we will develop a 'real-world' use case for Agentic RAG:
1. First, we’ll create a [[RAG Tool]] to retrieve up-to-date knowledge, and saved it in `retriever.py`. 
2. Next, we’ll develop  [[Web Search Tools]] to search the web and get weather updates, and saved them in `tools.py`.
3. Finally, we’ll integrate everything to bring our [[Agentic RAG Agent]] to life in `app.py`.
---