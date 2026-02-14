[LlamaHub](https://llamahub.ai/) is a **registry of hundreds of integrations, agents and tools** that you can use within LlamaIndex.

Let’s see how to find and install the dependencies for the components we need:
### Search
You can search for integrations in [here](https://llamahub.ai/).
### Installation
Most of the installation commands generally follow an easy-to-remember format:

```python
pip install llama-index-{component-type}-{framework-name}
```

For example, let’s install the dependencies for an LLM component using the [Hugging Face inference API integration](https://llamahub.ai/l/llms/llama-index-llms-huggingface-api?from=llms):

```python
pip install llama-index-llms-huggingface-api
```
### Usage
Once the dependencies are installed, you can use the component...

```python
from llama_index.llms.huggingface_api import HuggingFaceInferenceAPI

llm = HuggingFaceInferenceAPI(
    model_name="Qwen/Qwen2.5-Coder-32B-Instruct",
    temperature=0.7,
    max_tokens=100,
    token="hf_xxx",
)

llm.complete("Hello, how are you?")
# I am good, how can I help you today?
```

---


