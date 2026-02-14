#RAG

While LlamaIndex has many [[Agents/[2] Agentic Frameworks/LlamaIndex 🦙/Components]], we’ll focus specifically on the **`QueryEngine` component**. Why? Because it can be used as a **RAG tool** for an agent.
## Creating a RAG pipeline using components
There are five key stages within RAG:
1. **Loading** -> this refers to getting your data from where it lives — whether it’s text files, PDFs, another website, a database, or an API.
2. **Embedding** -> this means creating numerical representations of the data (vector embeddings).
3. **Storing** -> store the embeddings in a persistent database. 
4. **Indexing** -> this allows for querying the data.
5. **Querying** -> there are many ways to query the vector embeddings database, including sub-queries, multi-step queries and hybrid strategies.
6. **Evaluation** -> provides objective measures of how accurate, faithful and fast the responses are.
#### Loading and embedding documents
LlamaIndex can work on top of your own data, however, before accessing data, we need to load it. **There are three main ways to load data into LlamaIndex**:
1. `SimpleDirectoryReader`: a built-in loader for various file types from a local directory.
2. `LlamaParse`: LlamaIndex’s official tool for PDF parsing, available as a managed API.
3. `LlamaHub`: a registry of hundreds of data-loading libraries to ingest data from any source.

The simplest way to load data is with `SimpleDirectoryReader`. This versatile component can load various file types from a folder and **convert them into `Document` objects** that LlamaIndex can work with...

```python
from llama_index.core import SimpleDirectoryReader

reader = SimpleDirectoryReader(input_dir="path/to/directory")
documents = reader.load_data()
```

After loading our documents, we need to **break them into smaller pieces called `Node` objects**. A `Node` is just a chunk of text from the original document that’s easier for the AI to work with, while it still has references to the original `Document` object.

The `IngestionPipeline` helps us create these nodes through two key transformations.
1. `SentenceSplitter` breaks down documents into manageable **chunks** by splitting them at natural sentence boundaries.
2. `HuggingFaceEmbedding` converts each chunk into **numerical embeddings** - vector representations that capture the semantic meaning in a way AI can process efficiently.

 ```python
from llama_index.core import Document
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.ingestion import IngestionPipeline

# create the pipeline with transformations
pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_overlap=0),
        HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5"),
    ]
)

nodes = await pipeline.arun(documents=[Document.example()])
```
#### Storing and indexing documents
Since we are using an ingestion pipeline, we can directly attach a vector store to the pipeline to populate it. In this case, we will use `Chroma` to **store our documents**.

```python
pip install llama-index-vector-stores-chroma
```

```python
import chromadb
from llama_index.vector_stores.chroma import ChromaVectorStore

db = chromadb.PersistentClient(path="./alfred_chroma_db")
chroma_collection = db.get_or_create_collection("alfred")
vector_store = ChromaVectorStore(chroma_collection=chroma_collection)

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=25, chunk_overlap=0),
        HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5"),
    ],
    vector_store=vector_store,
)
```

All **information is automatically persisted** within the `ChromaVectorStore` object and the passed directory path.

Now let’s see how to **create the index** from our vector store and embedding model:
```python
from llama_index.core import VectorStoreIndex
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")
index = VectorStoreIndex.from_vector_store(vector_store, embed_model=embed_model)
```
#### Querying a `VectorStoreIndex`
Before we can query our index, we need to convert it to a query interface. The most common conversion options are:
- `as_retriever`: for basic document retrieval, returning a list of `NodeWithScore` objects with similarity scores
- `as_query_engine`: for single question-answer interactions, returning a written response
- `as_chat_engine`: for conversational interactions that maintain memory across multiple messages, returning a written response using chat history and indexed context

```python
from llama_index.llms.huggingface_api import HuggingFaceInferenceAPI

llm = HuggingFaceInferenceAPI(model_name="Qwen/Qwen2.5-Coder-32B-Instruct")
query_engine = index.as_query_engine(
    llm=llm,
    response_mode="tree_summarize",
)
query_engine.query("What is the meaning of life?")
# The meaning of life is 42
```

#### Response Processing
Under the hood, the query engine doesn’t only use the LLM to answer the question but also uses a `ResponseSynthesizer` as a **strategy to process the response**. 

There are three main strategies:
- `refine`: create and refine an answer by sequentially going through each retrieved text chunk. This makes a separate LLM call per Node/retrieved chunk.
- `compact` (default): similar to refining but concatenating the chunks beforehand, resulting in fewer LLM calls.
- `tree_summarize`: create a detailed answer by going through each retrieved text chunk and creating a tree structure of the answer.
#### Evaluation
LlamaIndex provides **built-in evaluation tools to assess response quality.** These evaluators leverage LLMs to analyze responses across different dimensions. Let’s look at the three main evaluators available:
- `FaithfulnessEvaluator`: evaluates the faithfulness of the answer by checking if the answer is supported by the context.
- `AnswerRelevancyEvaluator`: evaluate the relevance of the answer by checking if the answer is relevant to the question.
- `CorrectnessEvaluator`: evaluate the correctness of the answer by checking if the answer is correct.

```python
from llama_index.core.evaluation import FaithfulnessEvaluator

llm = # from the previous section
query_engine = # from the previous section

evaluator = FaithfulnessEvaluator(llm=llm)
response = query_engine.query(
    "What battles took place in New York City in the American Revolution?"
)
eval_result = evaluator.evaluate_response(response=response)
eval_result.passing
```
#### Observability
It is very important to **monitor your system´s perforamance**...

We need to set the `PHOENIX_API_KEY` environment variable to our LlamaTrace API key. We can get this by:
- Creating an account at [LlamaTrace](https://llamatrace.com/login)
- Generating an API key in your account settings
- Using the API key in the code below to enable tracing
```python
pip install -U llama-index-callbacks-arize-phoenix
```

```python
import llama_index
import os

PHOENIX_API_KEY = "<PHOENIX_API_KEY>"
os.environ["OTEL_EXPORTER_OTLP_HEADERS"] = f"api_key={PHOENIX_API_KEY}"
llama_index.core.set_global_handler(
    "arize_phoenix",
    endpoint="https://llamatrace.com/v1/traces"
)
```

---
**Resources**:
- [Component Guide](https://docs.llamaindex.ai/en/stable/module_guides/)
- [Introduction to RAG](https://docs.llamaindex.ai/en/stable/understanding/rag/)
