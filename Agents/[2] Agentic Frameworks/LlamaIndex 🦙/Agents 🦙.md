#ReAct #RAG #multi-agent

>An Agent is a system that leverages an AI model to interact with its environment to achieve a user-defined objective. It combines reasoning, planning, and action execution (often via external tools) to fulfill tasks.

LlamaIndex supports **three main types of reasoning agents**:
1. **Function Calling Agents** -> these work with AI models that can call specific functions.
2.  **ReAct Agents** -> these can work with any AI that does chat or text endpoint and deal with complex reasoning tasks.
3. **Advanced Custom Agents** -> these use more complex methods to deal with more complex tasks and workflows.
### Initializing Agents
Let’s look at how to **create an agent** with some basic tools...

```python
from llama_index.llms.huggingface_api import HuggingFaceInferenceAPI
from llama_index.core.agent.workflow import AgentWorkflow
from llama_index.core.tools import FunctionTool

# define sample Tool -- type annotations, function names, and docstrings, are all included in parsed schemas!
def multiply(a: int, b: int) -> int:
    """Multiplies two integers and returns the resulting integer"""
    return a * b

# initialize llm
llm = HuggingFaceInferenceAPI(model_name="Qwen/Qwen2.5-Coder-32B-Instruct")

# initialize agent
agent = AgentWorkflow.from_tools_or_functions(
    [FunctionTool.from_defaults(multiply)],
    llm=llm
)
```

**Agents are stateless by default**, add remembering past interactions is opt-in using a `Context` object. This might be useful if you want to use an agent that needs to remember previous interactions, like a chatbot.

```python
# stateless
response = await agent.run("What is 2 times 2?")

# remembering state
from llama_index.core.workflow import Context

ctx = Context(agent)

response = await agent.run("My name is Bob.", ctx=ctx)
response = await agent.run("What was my name again?", ctx=ctx)
```

You’ll notice that **agents in `LlamaIndex` are async** because they use Python’s `await` operator. If you are new to async code in Python, or need a refresher, they have an [excellent async guide](https://docs.llamaindex.ai/en/stable/getting_started/async_python/).
### Creating RAG Agents with `QueryEngineTools`
**Agentic RAG** is a powerful way to use agents to answer questions about your data. For this, we will need to wrap the `QueryEngine` we created in the *Components* note, as a tool for our agent...

```python
from llama_index.core.tools import QueryEngineTool

# as shown in the 'Components' note...
query_engine = index.as_query_engine(llm=llm, similarity_top_k=3)

# It is important to define name and description, for the LLM to use this information to correctly use the tool.
query_engine_tool = QueryEngineTool.from_defaults(
    query_engine=query_engine,
    name="name",
    description="a specific description",
    return_direct=False,
)

query_engine_agent = AgentWorkflow.from_tools_or_functions(
    [query_engine_tool],
    llm=llm,
    system_prompt="You are a helpful assistant that has access to a database containing persona descriptions. "
)
```
### Creating Multi-agent systems
The `AgentWorkflow` class directly supports multi-agent systems. By giving each agent a name and description, **the system maintains a single active speaker, with each agent having the ability to hand off to another agent**.

```python
from llama_index.core.agent.workflow import (
    AgentWorkflow,
    FunctionAgent,
    ReActAgent,
)

# Define some tools
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b


def subtract(a: int, b: int) -> int:
    """Subtract two numbers."""
    return a - b

# Create agent configs
# NOTE: we can use FunctionAgent or ReActAgent here.
# FunctionAgent works for LLMs with a function calling API.
# ReActAgent works for any LLM.
calculator_agent = ReActAgent(
    name="calculator",
    description="Performs basic arithmetic operations",
    system_prompt="You are a calculator assistant. Use your tools for any math operation.",
    tools=[add, subtract],
    llm=llm,
)

query_agent = ReActAgent(
    name="info_lookup",
    description="Looks up information about XYZ",
    system_prompt="Use your tool to query a RAG system to answer information about XYZ",
    tools=[query_engine_tool],
    llm=llm
)

# Create and run the workflow
agent = AgentWorkflow(
    agents=[calculator_agent, query_agent], root_agent="calculator"
)

# Run the system
response = await agent.run(user_msg="Can you add 5 and 3?")
```

---
**Resources**:
- [`AgentWorkflow`  basic Introduction](https://docs.llamaindex.ai/en/stable/examples/agent/agent_workflow_basic/)
- [Building an Agent](https://docs.llamaindex.ai/en/stable/understanding/agent/) 