#tools

Just like the tools of an Agent, function-calling gives the model the capacity to **take an action on its environment**. However, the function calling capacity **is learned by the model**, and relies **less on prompting than other agents techniques**.

Function-calling has first been introduced in [GPT-4](https://openai.com/index/function-calling-and-other-api-updates/), and was then reproduced in other models.
## How does it works?
In a "typical" conversation with a model, the conversation will alternate between user and assistant messages like this:

```python
messages = [
    {"role": "user", "content": "I need help with my order"},
    {"role": "assistant", "content": "I'd be happy to help. Could you provide your order number?"},
    {"role": "user", "content": "It's ORDER-123"},
]
```

Function-calling brings **2 new roles to the conversation**!
1. **Actions**
2. **Observations**

If we take the [Mistral API](https://docs.mistral.ai/capabilities/function_calling/) as an example, it would look like this:
```python
messages = [
    {
        "role": "user",
        "content": "What's the status of my transaction T1001?"
    },
    {
        "role": "assistant",
        "content": "",
        "function_call": {
            "name": "retrieve_payment_status",
            "arguments": "{\"transaction_id\": \"T1001\"}"
        }
    },
    {
        "role": "tool",
        "name": "retrieve_payment_status",
        "content": "{\"status\": \"Paid\"}"
    },
    {
        "role": "assistant",
        "content": "Your transaction T1001 has been successfully paid."
    }
]
```

The chat template will then represent this as **special tokens** for function-calling.

```
<|user|>
What's the status of my transaction T1001?
<|assistant|>
<|function_call|>{"name": "retrieve_payment_status", "arguments": "{\"transaction_id\": \"T1001\"}"}
<|tool|>
<|name|>retrieve_payment_status
{"status": "Paid"}
<|assistant|>
Your transaction T1001 has been successfully paid.
```
---
**Colab notebooks 🤝**:
- [Fine-Tune Gemma for Function-Calling](https://colab.research.google.com/drive/19xweQHaBRreLBT9jsXt5gNtracoTDFMh)