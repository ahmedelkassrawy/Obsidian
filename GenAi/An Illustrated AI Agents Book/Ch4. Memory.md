LLMs  are forgetful entities , they dont remember past conversations , nor they remember the actions it took

LLMs are stateless and information not persisted across calls

Memory relates not only to all past actions of an agent, but also external information beyond the agent-environment interactions

Memory is not only the act of remembering information but also storing newly generated information

Likewise, often a choice has to be made on which information to store and how, which information to remember and which parts of the memory to forget or delete. 

All these methodologies and choices have important implications on the agent’s behavior

![[Pasted image 20261129214230.png]]

After all, how would an agent be able to use tools or create plans if it keeps forgetting them?

### Types of Memory
Memory for LLMs tend to follow human memory types , they are **short term** and then **long term (episodic , semantic and procedural memory)**

Working memory is a type of short-term memory that is typically defined as a system with limited capacity that temporarily holds information that we need for things like decision-making and reasoning

For long-term memory, there are three forms described:
Episodic memory
Involves remembering specific events and experiences from one’s past (e.g., your last birthday party). For agents, this typically involves specific actions the agent has taken thus far and their outcomes

Semantic memory
Involves remembering knowledge about the world (e.g., the capital of France). For agents, this may involve querying an external database like Wikipedia or the codebase that you’re working on.

Procedural memory
Involves remembering patterns of how to do things (e.g., writing code in Python). For agents, this can be information hidden in its parameters (also called parametric memory) or the system prompt, which persists across calls

![[Pasted image 20261129214918.png]]

we can also consider the type of memory that the model already has, parametric memory

Without any memory modules, LLMs are trained to a certain extent to retain information. 

If you ask an LLM what the capital of France is, most LLMs will correctly remember that it is Paris.

The answer is therefore contained within the parameters of the model and the model attempts to retrieve it

Conversation Memory
The conversation history of the LLM serves as the context for generating responses. It’s a conversation where the user tells something about themselves, namely that they love flamingos.

when we have a conversation and you ask it about a info you said in the past same conversation , you dont trigger the LLM to recall the past , instead its looking at the history + query and then its passed to the LLM

Moreover, the more information put in the prompt, the more difficult it will be for the LLM to attend to everything

```python
class Memory:
    """Simple memory module to store vonv history"""
    def __init__(self):
        self.messages = []

    def add(self,role:str,content:str,
            tool_call:dict | None = None, **kwargs):
        """Add a message to memory"""
        message = {
            "role": role,
            "content": content
        }

        if tool_call:
            message["tool_calls"] = [tool_call]

        self.messages.append(message)

    def get_messages(self) -> list[dict]:
        return self.messages
```

we have few techniques to provide the conv history without filling up the context windows

1. Trimming
trimming the messages as they grow , whenever the number of messgae grow too large, we can decide to  remove he first few interactins
we can do it easily in code 

```python
class TrimmingMemory(Memory):
    """Mmeory that keeps only the last two/user assitant turns"""
    def add(self,role:str,content:str,**kwargs) -> None:
        # Add the new message first using the parent clase
        super().add(role,content,**kwargs)

        #then keep sys message plus the most recent two turns (4 msgs)
        system = [
            message for message in self.messages
            if message["role"] == "system"
        ]
        turns = [
            message for message in self.messages
            if message["role"] != "system"
        ]
        self.messages = system + turns[-4:]
```

This helps keep the memory to a minimum but might remove important information discussed early in the conversations

It’s important to keep track of the raw conversations in its trajectory since the agent’s memory might be stripped or processed.

### 2. Summarization
A common technique is to employ another LLM to summarize the conversation history. After each conversation turn, the same or another LLM will summarize it and add it to the full summary of the conversation

![[Pasted image 20261129225306.png]]

This summary might still fill the context window over time as summaries are stacked on one another, but it is much slower than filling the context window with the raw conversation history.

Likewise, this can be prevented by summarizing these again but that might compress too much of the original information, which in turn could remove important information. 

Stacking summaries is not the only method of summarization. Instead of adding a summary of the most recent query/answer pair each time, you can instead summarize the conversation history of the last five conversations.

We are going to create a SummarizationMemory module where each time a turn has passed, the turn gets summarized by an LLM.

```python

```