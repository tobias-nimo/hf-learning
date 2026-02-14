First, we will study the **fundamental building blocks** that make up a LangGraph application.

An application in LangGraph starts from an **entrypoint**, and depending on the execution, the flow may go to one function or another until it reaches the **END**.

```mermaid
graph LR;
    Start((Start)):::startStyle --> Node1((Node 1)):::nodeStyle
    Node1 --> Node2((Node 2)):::nodeStyle
    Node1 --> Node3((Node 3)):::nodeStyle
    Node2 --> End((End)):::endStyle
    Node3 --> End((End)):::endStyle

    classDef startStyle fill:#90EE90,stroke:#000,stroke-width:2px;
    classDef nodeStyle fill:#87CEFA,stroke:#000,stroke-width:2px;
    classDef endStyle fill:#FFD700,stroke:#000,stroke-width:2px;
```
## 1. State
This is the central concept in LangGraph. It represents all **the information that flows through your application**.

```python
from typing_extensions import TypedDict

class State(TypedDict):
    graph_state: str
```

The state is **User defined**, hence the fields should carefully be crafted to contain all data needed for decision-making process!

>***Tip:** 💡  Think carefully about what information your application needs to track between steps.*
## 2. Nodes
The nodes are just **python functions**. Each node:
1. Takes the state as input
2. Performs some operation
3. Returns updates to the state

```python
def node_1(state):
    print("---Node 1---")
    return {"graph_state": state['graph_state'] +" I am"}

def node_2(state):
    print("---Node 2---")
    return {"graph_state": state['graph_state'] +" happy!"}

def node_3(state):
    print("---Node 3---")
    return {"graph_state": state['graph_state'] +" sad!"}
```

For example, Nodes can contain:
- **LLM calls** -> generate text or make decisions
- **Tool calls** -> interact with external systems
- **Conditional logic** -> determine next steps
- **Human intervention** -> get input from users
## 3. Edges
These **connect nodes** and define the possible paths through your graph.

```python
import random
from typing import Literal

def decide_mood(state) -> Literal["node_2", "node_3"]:
    
    # Often, we will use state to decide on the next node to visit
    user_input = state['graph_state'] 
    
    # Here, let's just do a 50 / 50 split between nodes 2, 3
    if random.random() < 0.5:

        # 50% of the time, we return Node 2
        return "node_2"
    
    # 50% of the time, we return Node 3
    return "node_3"
```

Edges can be:
- **Direct** -> always go from node A to node B
- **Conditional** -> choose the next node based on the current state
## 4. StateGraph
 `StateGraph` is the container that **holds your entire agent workflow**.

```python
from IPython.display import Image, display
from langgraph.graph import StateGraph, START, END

# Build graph
builder = StateGraph(State)
builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2)
builder.add_node("node_3", node_3)

# Logic
builder.add_edge(START, "node_1")
builder.add_conditional_edges("node_1", decide_mood)
builder.add_edge("node_2", END)
builder.add_edge("node_3", END)

# Add
graph = builder.compile()
```

```python
# View
display(Image(graph.get_graph().draw_mermaid_png()))
```

```python
# Invoke
graph.invoke({"graph_state" : "Hi, this is Lance."})

# Output:
# ---Node 1---
# ---Node 3---
# {'graph_state': 'Hi, this is Lance. I am sad!'}
```
---