#MCP

The Model Context Protocol **enables LLMs to connect with external data sources, tools, and environments**, allowing for the seamless transfer of information and capabilities between AI systems and the broader digital world.
## The Integration Problem
This problem refers to the challenge of connecting M different AI applications to N different external tools or data sources.

**Without a protocol**, developers would need to create **M×N custom integrations**—one for each possible pairing of an AI application with an external capability.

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
    %% Layout grouping
    subgraph Models
        direction TB
        M1[Model 1]
        M2[Model 2]
        M3[Model 3]
    end

    subgraph External Capabilities
        direction TB
        DB[Database]
        FS[Filesystem]
        CALC[Calculator]
    end

    %% All 9 arrows
    M1 --> DB
    M1 --> FS
    M1 --> CALC

    M2 --> DB
    M2 --> FS
    M2 --> CALC

    M3 --> DB
    M3 --> FS
    M3 --> CALC

    %% Line styling (Blue, Orange, Green)
    linkStyle 0 stroke:#1f77b4,stroke-width:2px;
    linkStyle 1 stroke:#ff7f0e,stroke-width:2px;
    linkStyle 2 stroke:#2ca02c,stroke-width:2px;

    linkStyle 3 stroke:#1f77b4,stroke-width:2px;
    linkStyle 4 stroke:#ff7f0e,stroke-width:2px;
    linkStyle 5 stroke:#2ca02c,stroke-width:2px;

    linkStyle 6 stroke:#1f77b4,stroke-width:2px;
    linkStyle 7 stroke:#ff7f0e,stroke-width:2px;
    linkStyle 8 stroke:#2ca02c,stroke-width:2px;
```
**MCP transforms this into an M+N problem** by providing a standard interface: each AI application implements the client side of MCP once, and each tool/data source implements the server side once.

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
    M2[Model 2]
    MCP[MCP]
    DB[Database]
    FS[Filesystem]
    CALC[Calculator]

    M2 --> MCP
    MCP --> DB
    MCP --> FS
    MCP --> CALC

    linkStyle 0 stroke:#999,stroke-width:2px,stroke-dasharray: 5 3;
    linkStyle 1 stroke:#d627ff,stroke-width:2px;
    linkStyle 2 stroke:#1f77b4,stroke-width:2px;
    linkStyle 3 stroke:#ff7f0e,stroke-width:2px;
```
This dramatically reduces integration complexity and maintenance burden.
## Core MCP Terminology
MCP is a **standard** like HTTP or USB-C, and is a [[Protocol 👔]] for connecting AI applications to external tools and data sources.

Just like client-server relationships in HTTP, MCP has the following [[Components 🧩]]:
- **Host**
- **Client**
- **Server**

MCP’s can connect with any software service, but there are some common [[Capabilities 💪]] that are used for many AI applications:
- **Tools** 
- **Resources**
- **Prompts**
- **Sampling**
---