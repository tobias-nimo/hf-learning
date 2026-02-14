#RAG 

**Traditional RAG systems** integrate retrieval and generation models to deliver context-aware responses. A user query is first processed by a search engine, retrieving relevant results that are then fed into the model. Using both the query and retrieved data, the model generates a response.

But traditional systems face key **limitations**, such as relying on a single retrieval step and focusing on direct semantic similarity with the user’s query, which may overlook relevant information. **Agentic RAG** addresses these issues by allowing the agent to autonomously formulate search queries, critique retrieved results, and conduct multiple retrieval steps for a more tailored and comprehensive output.
## Basic Retrieval with `DuckDuckGo`
Let’s build a simple agent that can search the web using `DuckDuckGo`. 

```python
from smolagents import CodeAgent, DuckDuckGoSearchTool, HfApiModel

# Initialize the search tool
search_tool = DuckDuckGoSearchTool()

# Initialize the model
model = HfApiModel()

agent = CodeAgent(
    model=model,
    tools=[search_tool]
)

# Example usage
response = agent.run("Search for luxury superhero-themed party ideas, including decorations, entertainment, and catering.")

print(response)
```

With this tool we would be able to build an agent that follows this process:
1. Analyzes the request
2. Performs retrieval
3. Synthesizes information
4. Stores for future reference
## Custom Knowledge Base Tool
Let’s create a tool that queries a vector database of custom knowledge. Using semantic search, the agent can find the most relevant information for the user’s needs.

```python
from langchain.docstore.document import Document
from langchain.text_splitter import RecursiveCharacterTextSplitter
from smolagents import Tool
from langchain_community.retrievers import BM25Retriever
from smolagents import CodeAgent, HfApiModel

class PartyPlanningRetrieverTool(Tool):
    name = "party_planning_retriever"
    description = "Uses semantic search to retrieve relevant party planning ideas for Alfred’s superhero-themed party at Wayne Manor."
    inputs = {
        "query": {
            "type": "string",
            "description": "The query to perform. This should be a query related to party planning or superhero themes.",
        }
    }
    output_type = "string"

    def __init__(self, docs, **kwargs):
        super().__init__(**kwargs)
        self.retriever = BM25Retriever.from_documents(
            docs,
            k=5  # Retrieve the top 5 documents
        )

    def forward(self, query: str) -> str:
        assert isinstance(query, str), "Your search query must be a string"

        docs = self.retriever.invoke(
            query,
        )
        return "\nRetrieved ideas:\n" + "".join(
            [
                f"\n\n===== Idea {str(i)} =====\n" + doc.page_content
                for i, doc in enumerate(docs)
            ]
        )

# Simulate a knowledge base about party planning
party_ideas = [
    {"text": "A superhero-themed masquerade ball with luxury decor, including gold accents and velvet curtains.", "source": "Party Ideas 1"},
    {"text": "Hire a professional DJ who can play themed music for superheroes like Batman and Wonder Woman.", "source": "Entertainment Ideas"},
    {"text": "For catering, serve dishes named after superheroes, like 'The Hulk's Green Smoothie' and 'Iron Man's Power Steak.'", "source": "Catering Ideas"},
    {"text": "Decorate with iconic superhero logos and projections of Gotham and other superhero cities around the venue.", "source": "Decoration Ideas"},
    {"text": "Interactive experiences with VR where guests can engage in superhero simulations or compete in themed games.", "source": "Entertainment Ideas"}
]

source_docs = [
    Document(page_content=doc["text"], metadata={"source": doc["source"]})
    for doc in party_ideas
]

# Split the documents into smaller chunks for more efficient search
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
    add_start_index=True,
    strip_whitespace=True,
    separators=["\n\n", "\n", ".", " ", ""],
)
docs_processed = text_splitter.split_documents(source_docs)

# Create the retriever tool
party_planning_retriever = PartyPlanningRetrieverTool(docs_processed)

# Initialize the agent
agent = CodeAgent(tools=[party_planning_retriever], model=HfApiModel())

# Example usage
response = agent.run("Find ideas for a luxury superhero-themed party, including entertainment, catering, and decoration options.")

print(response)
```

With this tool we would be able to build an agent that follows this process:
1. First check the documentation for relevant information
2. Combine insights from the knowledge base
3. Maintain conversation context in memory
## Enhanced Retrieval Capabilities
When building agentic RAG systems, the agent can employ sophisticated strategies like:
1. **Query Reformulation** -> Instead of using the raw user query, the agent can craft optimized search terms that better match the target documents.
2. **Multi-Step Retrieval** -> The agent can perform multiple searches, using initial results to inform subsequent queries.
3. **Source Integration** -> Information can be combined from multiple sources like web search and local documentation.
4. **Result Validation** -> Retrieved content can be analyzed for relevance and accuracy before being included in responses.

**Effective agentic RAG systems** require careful consideration of several key aspects:
- The agent should select between available tools based on the query type and context.
- Memory systems help maintain conversation history and avoid repetitive retrievals.
- Having fallback strategies ensures the system can still provide value even when primary retrieval methods fail. 
- Implementing validation steps helps ensure the accuracy and relevance of retrieved information.

---
Remember that in smolagents retrieval agents can be based on either `ToolCallingAgent` and `Code Agent`.

**Resources:**
- [Agentic RAG: turbocharge your RAG with query reformulation and self-query! 🚀](https://huggingface.co/learn/cookbook/agent_rag).
- [What is Agentic RAG?](https://weaviate.io/blog/what-is-agentic-rag) – Introduction to Agentic RAG.