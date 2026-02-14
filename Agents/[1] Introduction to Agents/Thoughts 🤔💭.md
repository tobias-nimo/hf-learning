#ReAct 

You can think of **Thoughts as the agent’s internal dialogue**, where it considers the task at hand and strategizes its approach. Through this process, the agent can **break down complex problems into smaller, more manageable steps**.

> In the case of LLMs fine-tuned for function-calling, the thought process is optional.
## The Re-Act Approach
$$\text{Re-Act} = \text{Reasoning}+\text{Acting}$$

ReAct is a simple **prompting technique** that appends *'Let’s think step by step'* before letting the LLM decode the next tokens.

Indeed, prompting the model to think step by step encourages the decoding process toward next tokens **that generate a plan**, rather than a final solution, since the model is encouraged to **decompose the problem into _sub-tasks_**. This leads to better performance than trying to generate the final solution directly.

Here is an examples with SmolLM2 chat template:

```
<|im_start|>system
You are a helpful math assistant<|im_end|>
<|im_start|>user
A car travels 120 miles in 3 hours. What is its average speed?<|im_end|>
<|im_start|>assistant
Let´s think step by step
```
---