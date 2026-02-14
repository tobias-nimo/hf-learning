The Model Context Protocol is built on a **client-server architecture** that enables structured communication between AI models and external systems.

The MCP architecture consists of three primary components, each with well-defined roles and responsibilities:
- **HOST**
	The Host is the **user-facing AI application** that end-users interact with directly.
	
	Hosts initiate connections to MCP Servers and orchestrate the overall flow between user requests, LLM processing, and external tools.
	
	Examples include Anthropic’s Claude Desktop, AI-enhanced IDEs like Cursor, inference libraries like Hugging Face Python SDK, or custom applications built in libraries like LangChain or smolagents. 
- **CLIENT**
	A component within the host application that **manages communication** with a specific MCP Server. 
	
	Each Client maintains a **1:1 connection** with a single Server, handling the protocol-level details of MCP communication and acting as an intermediary between the Host’s logic and the external Server.
- **SERVER**
	An **external program** or service that exposes capabilities (**Tools, Resources, Prompts**) via the MCP protocol.
## Communication Flow
Let’s examine how these components interact in a typical MCP workflow:

```mermaid
%%{ init: {
  "theme": "default",
  "themeVariables": {
    "primaryColor": "#ffffff",
    "primaryTextColor": "#000000",
    "edgeLabelBackground": "transparent",
    "fontSize": "16px",
    "mainBkg": "transparent",
    "nodeBorder": "#000000",
    "clusterBkg": "transparent",
    "clusterBorder": "#cccccc"
  }
}}%%

flowchart LR
    User[User]
    
    %% Layout grouping
    subgraph Host
	    LLM[LLM]
	    Client[Client]
    end

    Server[Server]

    User --> LLM
    LLM --> Client
    Client --> LLM
    Client --> Server
    Server --> Client

    linkStyle 0 stroke:#999,stroke-width:2px,stroke-dasharray: 5 3;
    linkStyle 1 stroke:#d627ff,stroke-width:2px;
    linkStyle 2 stroke:#1f77b4,stroke-width:2px;
    linkStyle 3 stroke:#ff7f0e,stroke-width:2px;
	linkStyle 4 stroke:#2ca02c,stroke-width:2px;
```

1. The user interacts with the Host application, expressing an intent or query.
2. The Host processes the user’s input, potentially using an LLM to understand the request and determine which external capabilities might be needed.
3. The Host directs its Client component to connect to the appropriate Server(s).
4. The Client queries the Server to discover what capabilities (Tools, Resources, Prompts) it offers.
5. Based on the user’s needs or the LLM’s determination, the Host instructs the Client to invoke specific capabilities from the Server.
6. The Server executes the requested functionality and returns results to the Client.
7. The Client relays these results back to the Host, which incorporates them into the context for the LLM or presents them directly to the user.

A key advantage of this architecture is its **modularity**. A single Host can connect to multiple Servers simultaneously via different Clients. New Servers can be added to the ecosystem without requiring changes to existing Hosts. Capabilities can be easily composed across different Servers.

---