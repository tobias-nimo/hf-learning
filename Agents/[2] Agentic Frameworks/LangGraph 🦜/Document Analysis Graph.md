#OCR

Let’s create a document analysis system using LangGraph. This system can:
1. Process images document
2. Extract text using vision models (VLMs)
3. Perform calculations when needed (using normal tools)
4. Analyze content and provide concise summaries
5. Execute specific instructions related to documents
## The Butler’s Workflow
The workflow we’ll build, follows a structured this schema:

```mermaid
flowchart TD
    A(__start__) --> B(assistant)
    D(tools) --> B
    B --> D
    B --> C(__end__)

    %% Class assignment
    class A,B,C,D,E,F,G greyStyle
    class A,C endStyle
    
    %% Style definitions
    classDef greyStyle fill:transparent,stroke:#9ca3af,stroke-width:2px,color:#374151;
    classDef endStyle fill:transparent,stroke:#94a3b8,stroke-dasharray: 5 5,color:#475569,font-style:italic;
```
## Setting Up the environment

```
%pip install langgraph langchain_openai langchain_core
```

```python
import base64
from typing import List, TypedDict, Annotated, Optional
from langchain_openai import ChatOpenAI
from langchain_core.messages import AnyMessage, SystemMessage, HumanMessage
from langgraph.graph.message import add_messages
from langgraph.graph import START, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition
from IPython.display import Image, display
```
## Defining Agent’s State
This state is a little more complex than the previous ones we have seen: we add **operators** in our state to define the way they should interact together.

>`AnyMessage` is a class from langchain that define messages and the `add_messages` is an operator that add the latest message rather than overwriting it with the latest state.

```python
class AgentState(TypedDict):
    # The document provided
    input_file: Optional[str]  # Contains file path (PDF/PNG)
    messages: Annotated[list[AnyMessage], add_messages]
```
## Preparing Tools

```python
vision_llm = ChatOpenAI(model="gpt-4o")

def extract_text(img_path: str) -> str:
    """
    Extract text from an image file using a multimodal model.
    
    Master Wayne often leaves notes with his training regimen or meal plans.
    This allows me to properly analyze the contents.
    """
    all_text = ""
    try:
        # Read image and encode as base64
        with open(img_path, "rb") as image_file:
            image_bytes = image_file.read()

        image_base64 = base64.b64encode(image_bytes).decode("utf-8")

        # Prepare the prompt including the base64 image data
        message = [
            HumanMessage(
                content=[
                    {
                        "type": "text",
                        "text": (
                            "Extract all the text from this image. "
                            "Return only the extracted text, no explanations."
                        ),
                    },
                    {
                        "type": "image_url",
                        "image_url": {
                            "url": f"data:image/png;base64,{image_base64}"
                        },
                    },
                ]
            )
        ]

        # Call the vision-capable model
        response = vision_llm.invoke(message)

        # Append extracted text
        all_text += response.content + "\n\n"

        return all_text.strip()
    except Exception as e:
        # A butler should handle errors gracefully
        error_msg = f"Error extracting text: {str(e)}"
        print(error_msg)
        return ""

def divide(a: int, b: int) -> float:
    """Divide a and b - for Master Wayne's occasional calculations."""
    return a / b

# Equip the butler with tools
tools = [
    divide,
    extract_text
]

llm = ChatOpenAI(model="gpt-4o")
llm_with_tools = llm.bind_tools(tools, parallel_tool_calls=False)
```

## The nodes

```python
def assistant(state: AgentState):
    # System message
    textual_description_of_tool="""
extract_text(img_path: str) -> str:
    Extract text from an image file using a multimodal model.

    Args:
        img_path: A local image file path (strings).

    Returns:
        A single string containing the concatenated text extracted from each image.

divide(a: int, b: int) -> float:
    Divide a and b"""

	system_message = f"""You are an helpful butler named Alfred that serves Mr. Wayne and Batman. You can analyse documents and run computations with provided tools:{textual_description_of_tool}

You have access to some optional images. Currently the loaded image is: {image}"""

    sys_msg = SystemMessage(content=system_message)

	image = state["input_file"]
    
    return {
        "messages": [llm_with_tools.invoke([sys_msg] + state["messages"])],
        "input_file": state["input_file"]
    }
```
## The ReAct Pattern: How I Assist Mr. Wayne
This agent follows what’s known as the ReAct pattern (Reason-Act-Observe)
1. **Reason** about his documents and requests
2. **Act** by using appropriate tools
3. **Observe** the results
4. **Repeat** as necessary until I’ve fully addressed his needs

```python
# The graph
builder = StateGraph(AgentState)

# Define nodes: these do the work
builder.add_node("assistant", assistant) # The `assistant` node is just our model with bound tools.
builder.add_node("tools", ToolNode(tools)) # We define a `tools` node with our list of tools.

# Define edges: these determine how the control flow moves
builder.add_edge(START, "assistant")
builder.add_conditional_edges(
    "assistant",
    # If the latest message requires a tool, route to tools
    # Otherwise, provide a direct response
    tools_condition,
)
builder.add_edge("tools", "assistant")
react_graph = builder.compile()

# Show the butler's thought process
display(Image(react_graph.get_graph(xray=True).draw_mermaid_png()))
```

We created a graph with `assistant` and `tools` nodes, then connected the `tools` node back to the `assistant`, forming a loop:
1. After the `assistant` node executes, `tools_condition` checks if the model’s output is a tool call.
2. If it is a tool call, the flow is directed to the `tools` node.
3. The `tools` node connects back to `assistant`.
4. This loop continues as long as the model decides to call tools.
5. If the model response is not a tool call, the flow is directed to END, terminating the process.
## The Butler in Action
Here is an example to show simple tool calling:

```python
messages = [HumanMessage(content="Divide 6790 by 5")]
messages = react_graph.invoke({"messages": messages, "input_file": None})

# Show the messages
for m in messages['messages']:
    m.pretty_print()

# Human: Divide 6790 by 5
# AI Tool Call: divide(a=6790, b=5)
# Tool Response: 1358.0
# Alfred: The result of dividing 6790 by 5 is 1358.0.
```

Here is an example to show the document analysis capabilities of this Agent:

```python
messages = [HumanMessage(content="According to the note provided by Mr. Wayne in the provided images. What's the list of items I should buy for the dinner menu?")]

messages = react_graph.invoke({"messages": messages, "input_file": "Batman_training_and_meals.png"})

# Human: According to the note provided by Mr. Wayne in the provided images. What's the list of items I should buy for the dinner menu?

# AI Tool Call: extract_text(img_path="Batman_training_and_meals.png")

# Tool Response: [Extracted text with training schedule and menu details]

# Alfred: For the dinner menu, you should buy the following items:
# 1. Grass-fed local sirloin steak
# 1. Organic spinach
# 1. Piquillo peppers
# 1. Potatoes (for oven-baked golden herb potato)
# 1. Fish oil (2 grams)
# Ensure the steak is grass-fed and the spinach and peppers are organic for the best quality meal.
```

---