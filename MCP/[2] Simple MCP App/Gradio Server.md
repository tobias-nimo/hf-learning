We’ll create our sentiment analysis MCP server using Gradio. 

This server will expose a sentiment analysis tool that can be used by both human users through a web interface and AI models through the MCP protocol.
### Setting Up the Project
First, let’s create a new directory for our project and set up the required dependencies:
```bash
mkdir mcp-sentiment
cd mcp-sentiment
python -m venv venv
source venv/bin/activate
pip install "gradio[mcp]" textblob
```
### Creating the Server
Create a new file called `app.py` with the following code:
```python
import json
import gradio as gr
from textblob import TextBlob

def sentiment_analysis(text: str) -> str:
    """
    Analyze the sentiment of the given text.

    Args:
        text (str): The text to analyze

    Returns:
        str: A JSON string containing polarity, subjectivity, and assessment
    """
    blob = TextBlob(text)
    sentiment = blob.sentiment
    
    result = {
	    # polarity: -1 (negative) to 1 (positive)
        "polarity": round(sentiment.polarity, 2),
        # subjectivity: 0 (objective) to 1 (subjective)
        "subjectivity": round(sentiment.subjectivity, 2),
        # assessment: positive, negative or neutral
        "assessment": "positive" if sentiment.polarity > 0 else "negative" if sentiment.polarity < 0 else "neutral"
    }

    return json.dumps(result)

# Create the Gradio interface
demo = gr.Interface(
    fn=sentiment_analysis,
    inputs=gr.Textbox(placeholder="Enter text to analyze..."),
    outputs=gr.Textbox(),  # Changed from gr.JSON() to gr.Textbox()
    title="Text Sentiment Analysis",
    description="Analyze the sentiment of text using TextBlob"
)

# Launch the interface and MCP server
if __name__ == "__main__":
    demo.launch(mcp_server=True)
```

Start the server by running:
```bash
python app.py
```

You should see output indicating that both the web interface and MCP server are running. The web interface will be available at `http://localhost:7860`, and the MCP server at `http://localhost:7860/gradio_api/mcp/sse`.

You can visit `http://localhost:7860/gradio_api/mcp/schema` to see the MCP tool schema that clients will use.
### Deploying to Hugging Face Spaces
To make your server available to others, you can deploy it to Hugging Face Spaces:
1. Create a new Space on Hugging Face:
    - Go to huggingface.co/spaces
    - Click "Create new Space"
    - Choose "Gradio" as the SDK
    - Name your space (e.g., "mcp-sentiment")
2. Create a `requirements.txt` file:
	```txt    
	gradio[mcp]
	textblob
	```
3. Push your code to the Space:
	```bash
	git init
	git add app.py requirements.txt
	git commit -m "Initial commit"
	git remote add origin https://huggingface.co/spaces/YOUR_USERNAME/mcp-sentiment
	git push -u origin main
	```

Your MCP server will now be available at: `https://YOUR_USERNAME-mcp-sentiment.hf.space/gradio_api/mcp/sse`.

---