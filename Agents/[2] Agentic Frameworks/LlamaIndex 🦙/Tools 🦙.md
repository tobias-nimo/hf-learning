#tools

There are **four main types of tools in LlamaIndex**:
1. `FunctionTool` -> convert any Python function into a tool that an agent can use.
2. `QueryEngineTool` -> a tool that lets agents use query engines.
3. `Toolspecs` -> set of tools created by the community.
4. `Utility Tools` -> special tools that help handle large amounts of data from other tools.
### Creating a FunctionTool
A FunctionTool provides a simple way to wrap any Python function and make it available to an agent.

```python
from llama_index.core.tools import FunctionTool

def get_weather(location: str) -> str:
    """Useful for getting the weather for a given location."""
    print(f"Getting weather for {location}")
    return f"The weather in {location} is sunny"

tool = FunctionTool.from_defaults(
    get_weather,
    name="my_weather_tool",
    description="Useful for getting the weather for a given location.",
)
tool.call("New York")
```
### Creating a QueryEngineTool
The `QueryEngine` we defined in the *Components* note can be easily transformed into a tool using the `QueryEngineTool` class.

```python
from llama_index.core import VectorStoreIndex
from llama_index.core.tools import QueryEngineTool
from llama_index.llms.huggingface_api import HuggingFaceInferenceAPI
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.vector_stores.chroma import ChromaVectorStore

embed_model = HuggingFaceEmbedding("BAAI/bge-small-en-v1.5")

db = chromadb.PersistentClient(path="./alfred_chroma_db")
chroma_collection = db.get_or_create_collection("alfred")
vector_store = ChromaVectorStore(chroma_collection=chroma_collection)

index = VectorStoreIndex.from_vector_store(vector_store, embed_model=embed_model)

llm = HuggingFaceInferenceAPI(model_name="Qwen/Qwen2.5-Coder-32B-Instruct")
query_engine = index.as_query_engine(llm=llm)
tool = QueryEngineTool.from_defaults(query_engine, name="some useful name", description="some useful description")
```
### Creating Toolspecs
Think of `ToolSpecs` as collections of tools that work together harmoniously - like a well-organized professional toolkit. 

For example, an accounting agent’s `ToolSpec` might elegantly integrate spreadsheet capabilities, email functionality, and calculation tools to handle financial tasks with precision and efficiency.

```python
pip install llama-index-tools-google
```

```python
from llama_index.tools.google import GmailToolSpec

tool_spec = GmailToolSpec()
tool_spec_list = tool_spec.to_tool_list()

# Get a detailed view of the tools
[(tool.metadata.name, tool.metadata.description) for tool in tool_spec_list]
```
### Utility Tools
Oftentimes, directly **querying an API can return an excessive amount of data**, some of which may be irrelevant, overflow the context window of the LLM, or unnecessarily increase the number of tokens that you are using. 

These are the two main utility tools:
1. `OnDemandToolLoader`
2. `LoadAndSearchToolSpec`
--- 