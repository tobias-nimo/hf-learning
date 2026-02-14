Let’s look at how LLMs structure their generations through chat templates...

**Chat templates** structure the communication by using special tokens to delimit where the user and assistant turns start and end.
## Messages: The Underlying System of LLMs
#### System prompts  
They serve as **persistent instructions**, guiding every subsequent interaction.

```python
messages = {
    "role": "system",
    "content": "You are a helpful AI assistant."
}
```

>When using Agents, the system prompt also gives information about the **available tools, provides instructions to the model on how to format the actions to take, and includes guidelines on how the thought process should be segmented.**
#### User and Assistant Messages 
A conversation consists of alternating messages between a human (user) and an LLM (assistant).

```python
messages = [
	{"role": "system", "content": "You are a helpful AI assistant."},
    {"role": "user", "content": "Hi!"},
    {"role": "assistant", "content": "Hi, what can help you with?"},
    {"role": "user", "content": "I need you to write a rap song for me."},
]
```

**The chat template converts all the messages inside this Python list into a prompt, which is just a string input that contains all the messages.**

For example, this is how the **Llama 3.2** chat template would format the previous exchange into a prompt:

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

Cutting Knowledge Date: December 2023
Today Date: 10 Feb 2025

You are a helpful AI assistant.
<|eot_id|><|start_header_id|>user<|end_header_id|>

Hi!<|eot_id|><|start_header_id|>assistant<|end_header_id|>

Hi, what can help you with?<|eot_id|><|start_header_id|>user<|end_header_id|>

I need you to write a rap song for me.<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```
## Chat-Templates
Because **each instruct model uses different conversation formats and special tokens**, chat templates are implemented to ensure that we correctly format the prompt the way each model expects.

The easiest way to ensure your LLM receives a conversation correctly formatted is to call `apply_chat_template` from the `transformers` library...

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.3-70B-Instruct")
rendered_prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
```

---