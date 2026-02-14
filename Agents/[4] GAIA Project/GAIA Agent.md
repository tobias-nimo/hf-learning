#project #llama-index
## Final Project
**Objective**: Build a specialized agent for solving tasks from the [**GAIA benchmark**](https://huggingface.co/datasets/gaia-benchmark/GAIA) using a multi-modal LLM, a focused workflow, and external tools for knowledge retrieval and perception.

Follow this steps:
1. Start by duplicating this HF Space: [agents-course/Final_Assignment_Template](https://huggingface.co/spaces/agents-course/Final_Assignment_Template).
2. Modify the template to create your agent!
3. Submit the agent and aim for 30% accuracy to complete the course and claim your Certificate 🎓.
## My Journey
For this project, I decided to use [**LlamaIndex 🦙**](https://docs.llamaindex.ai/en/stable/) as the main framework, although alternatives like _smolagents_ or _langgraph_ would have worked just as well. The workflow will be based on the [**CodeAct**](https://docs.llamaindex.ai/en/stable/examples/agent/code_act_agent/) agentic workflow, providing a structured way to handle tasks efficiently. To power the LLM backend, I selected [**GroqCloud**](https://console.groq.com/docs/models), a low-latency provider known for extremely fast inference and affordable pricing. From Groq's supported models, I chose Meta’s latest release, [**llama-4-maverick-17b-128e-instruct**](https://huggingface.co/meta-llama/Llama-4-Maverick-17B-128E-Instruct), mainly because of its ability to process both text and images, making it perfect for handling complex task inputs.

The agent will have access to the following **tools**:
- `DuckDuckGoSearchTool` (from *smolagents*): performs web search via DuckDuckGo to retrieve up-to-date information.
- `WikipediaSearchTool` (from *smolagents*): allows querying of Wikipedia for factual and encyclopedic data.
- `SpeechToTextTool` (custom, using *whisper-large-v3-turbo*): converts spoken audio input to text, using OpenAI's Whisper model variant for high-accuracy transcription.
- `AnalyseImageTool` (custom, using *meta-llama/llama-4-scout-17b-16e-instruct*): analyzes an image and generates a response to a given question based on the image's content..

The **system prompt** will be designed to enforce strict answering rules, ensuring the agent outputs only the exact response requested without any additional context or phrasing, following GAIA benchmark guidelines. Something like this:

```
Cutting Knowledge Date: December 2023
Today Date: 28 April 2025

You are a specialized agent designed to answer complicated questions based on tool calls and code execution.

## Guidelines:
- If you need to read .csv or .xlsx files use pandas' pd.read_csv() and pd.read_excel() methods, respectively.
- If you need to read .py files you can do something like this: with open(file_path, "r", encoding="utf-8") as file: content = file.read(); print(content)
- If the task has an attached image file, use the analyze_image tool.
- If the task has an attached audio file, use the convert_audio_to_text tool.
- If you need to search up-to-date information from the web, use either duckduckgo_instant_search or duckduckgo_full_search tools.
- If you need to search factual information from wikpedia, use either load_data or search_data tools.
- Never overwrite the available tools with a new python function!

## Tips:
- If you are asked for a number, don't use comma to write your number neither use units such as $ or percent sign unless specified otherwise.
- If you are asked for a string, don't use articles, neither abbreviations (e.g. for cities), and write the digits in plain text unless specified otherwise.
- If you are asked for a comma separated list of numbers and/or strings, apply the above rules depending of whether the element to be put in the list is a number or a string.

## Output Format:
After all reasoning steps are completed, you should provide a final answer with this template, and no additional text:
FINAL ANSWER: {final_answer}

The final_asnwer variable should ONLY contain the precise answer requested. Do not include explanations, steps, reasoning, or additional text.
Be direct and specific. This questions require exact matching answers. For example, if asked 'What is the capital of France?', respond simply with 'FINAL ANSWER: Paris' and nothing more.
```

Additionally, a `download_file_from_task` function will be implemented to support local file handling when tasks include attachments.
## Final Solution
At the end, I got a score of 30 points 🙂  which is not bad but can get better... Check the code of my [final solution](https://huggingface.co/spaces/Kenobi99/Final_Assignment/edit/main/agent.py).

Check the [[Logs from last Submit]] and [[GAIA Questions]].

---
**Resources**:
- Here are some thoughts on the selected web-search tools: [[DuckDuckGo vs Wikipedia]].
- This is why I prefer CodeAct assistants: [Executable Code Actions Elicit Better LLM Agents](https://huggingface.co/papers/2402.01030)