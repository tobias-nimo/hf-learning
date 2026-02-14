>Gradio is a popular Python **library for quickly creating customizable web interfaces** for machine learning models.

Combining Gradio with [[MCP]] allows you to create both human-friendly interfaces and AI-accessible tools with minimal code.
## Prerequisites
To use Gradio with MCP support, you’ll need to **install Gradio** with the MCP extra:
```bash
pip install "gradio[mcp]"
```

You’ll also need an LLM application that supports tool calling using the MCP protocol, a.k.a an **MCP Hosts, such as Cursor**.
## Creating an MCP
Let’s walk through a basic example of creating an MCP Server using Gradio:
```python
import gradio as gr

def letter_counter(word: str, letter: str) -> int:
    """
    Count the number of occurrences of a letter in a word or text.

    Args:
        word (str): The input text to search through
        letter (str): The letter to search for

    Returns:
        int: The number of times the letter appears in the text
    """
    word = word.lower()
    letter = letter.lower()
    count = word.count(letter)
    return count

# Create a standard Gradio interface
demo = gr.Interface(
    fn=letter_counter,
    inputs=["textbox", "textbox"],
    outputs="number",
    title="Letter Counter",
    description="Enter text and a letter to count how many times the letter appears in the text."
)

# Launch both the Gradio web interface and the MCP server
if __name__ == "__main__":
    demo.launch(mcp_server=True)
```

With this setup, your letter counter function is now accessible through:
1. A traditional **Gradio web interface** for direct human interaction
2. An **MCP Server** that can be connected to compatible clients

The MCP server will be accessible at: `http://your-server:port/gradio_api/mcp/sse`.

---
For more information on the **Gradio <> MCP Integration**, check [this](https://huggingface.co/learn/mcp-course/unit1/gradio-mcp#how-it-works-behind-the-scenes).
