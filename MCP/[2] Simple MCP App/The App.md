In this unit, we’ll build a complete **MCP application from scratch**, focusing on creating a server with **Gradio** and connecting it with multiple clients.

We’ll build a 😊 **sentiment analysis tool** 😠 that can be used by AI models. This consists of three main parts: the server, the client, and the deployment.

 ```mermaid
 graph LR
    subgraph Host
        Client
    end
    Client <--> Server
    Server <--> Tool

    %% Styling
    style Client fill:#ccffcc,stroke:#333,stroke-width:1px
    style Server fill:#ccddff,stroke:#333,stroke-width:1px
    style Host fill:none,stroke:#000,stroke-width:2px,rx:10,ry:10
    style Tool fill:pink,stroke:#333,stroke-width:1px

    %% Dashed arrows with labels
    linkStyle 0 stroke-dasharray: 5,5
    linkStyle 1 stroke-dasharray: 5,5
```
#### Server Side
- Uses Gradio to create a web interface and MCP server via `gr.Interface`
- Implements a sentiment analysis tool using `TextBlob`
- Exposes the tool through both HTTP and MCP protocols
#### Client Side
- Implements a `HuggingFace.js` client
- Or, creates a smolagents Python client
- Demonstrates how to use the same server with different client implementations
#### Deployment
- Deploys the server to Hugging Face Spaces 🤗
- Configures the clients to work with the deployed server
#### Road Map
1. [[Gradio Server]]
2. [[MCP Clients]]
3. [[Gradio Client]]
4. [[MCP/[2] Simple MCP App/Tiny Agents 🤏🏼|Tiny Agents 🤏🏼]]
---
