#workflow 

Agents work in a continuous cycle of thinking, acting and observing.
## Thought-Act-Observe Cycle
```mermaid
%%{init: { 
  'theme': 'neutral',
  'themeVariables': {
    'edgeLabelBackground': '#e0e0e0'
  }
}}%%
flowchart TD
    Query([Query]) --> Think["**Think**<br>The LLM decides what the next step should be."]
    Think --> Act["**Act**<br>The agent takes an action, by calling the tools with the associated arguments."]
    Act -->|Tool execution| Observe["**Observe**<br>The model reflects on the response from the tool."]
    
    Observe -->|I need to take another action...| Think
    Observe -->|I am finished.| Final(["Final answer"])

    classDef noBackground fill:none,background:none;
    class Query,Think,Act,Observe,Final noBackground;
```
## Alfred, the weather Agent ☔
Let’s take a small example to understand the process...

1. **Query**
	A user asks Alfred for the weather:
		```"What’s the weather like in New York today?"```
2. **[[Thoughts 🤔💭]]**
	Upon receiving the query, Alfred’s internal dialogue might be:
		```"The user needs current weather information for New York. I have access to a tool that fetches weather data. First, I need to call the weather API to get up-to-date details."```
3. **[[Actions ⚔️]]**
	Based on its reasoning and the fact that Alfred knows about a `get_weather`  tool, Alfred prepares a JSON-formatted command that calls the weather API tool.
		```
		{
	     "action": "get_weather",
	     "action_input": {
	       "location": "New York"
	     }
		}
		```
4. **[[Observations 👁️]]**
	After the tool call, Alfred receives an observation.
		```
		{
	     "location": "New York",
	     "weather": "partly cloudy, 15°C, 60% humidity"
		}
		```
	With the observation in hand, Alfred updates its internal reasoning:
		```“Now that I have the weather data for New York, I can compile an answer for the user.”```
5. **Final answer**
	Alfred then generates a final response formatted as we told it to:
		```"The current weather in New York is partly cloudy with a temperature of 15°C and 60% humidity."```

This final action sends the answer back to the user, closing the loop.

---
**Colab notebooks 🤝**:
- [first-smolagent.ipynb](https://colab.research.google.com/drive/1h-CYEnNxoskMmxMeoboUMpu8lY53p7_j)
- [dummy-agent.ipynb](https://colab.research.google.com/drive/1pcqW7H5HF9L249IJcerLoFv1BEutQMmq)