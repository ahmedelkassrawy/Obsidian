---
tags: [genai, llm, agents, transformers, post-training]
---
LLMs are what let an agent go from **observations** to **actions**.

## How an LLM generates text

> [!definition] Autoregressive model
> A model that generates text one token at a time. Each predicted token is added back to the input, and the model processes the new, longer input to predict the next token. Text generation is really a loop.

To power an agent, an LLM needs more than plain text prediction. Model creators add these extra capabilities in a later training phase called **post-training**. It teaches the model to read inputs and produce outputs in formats that support what an agent needs to do.

## Capabilities an agent needs

### System prompt

> [!definition] System prompt
> Instructions that describe how the model should behave. They take priority over whatever the end user asks the model.

The system prompt is part of how the model is *used*, not how it's *trained*.

### Multi-turn conversations

The model has to follow a conversation across several back-and-forth turns.

### Tool use

The model has to be able to request a tool call in a structured format the harness can parse.

## Building an LLM wrapper

The first piece of the harness is a `Response` model that holds everything we care about from one model call: the text, any reasoning, an optional tool call, and metadata.

```python
# llm.py
from pydantic import BaseModel

class Response(BaseModel):
    content: str = ""
    reasoning: str | None = None
    tool_call: dict | None = None
    metadata: dict | None = None
```

Next, the `LLM` class sends a chat-completions request to an OpenAI-compatible endpoint (OpenRouter here). A few things to notice:

- `max_tokens` is capped at 256.
- If `think` is `False`, it sets `reasoning_effort` to `"none"`.
- It retries up to 3 times on rate limits (`429`) and gateway errors (`502`, `503`, `504`), waiting `2 ** attempt` seconds between tries.
- It keeps only the **first** tool call if the model returns several.

```python
# llm.py
import json
import time
import urllib.error
import urllib.request

class LLM:
    def __init__(self, model: str,
                 api_key: str,
                 base_url: str = None,
                 think: bool = False):
        self.model = model
        self.api_key = api_key
        self.base_url = base_url
        self.think = think

    def generate(self, messages: list[dict],
                 tools: list | None = None) -> Response:
        # build request body
        body = {
            "model": self.model,
            "messages": messages,
            "max_tokens": 256,
        }

        if tools:
            body["tools"] = tools
        if not self.think:
            body["reasoning_effort"] = "none"

        request = urllib.request.Request(
            f"{self.base_url.rstrip('/')}/chat/completions",
            data=json.dumps(body).encode("utf-8"),
            headers={
                "Content-Type": "application/json",
                "Authorization": "Bearer " + self.api_key,
            }
        )

        for attempt in range(3):
            try:
                with urllib.request.urlopen(request, timeout=60) as response:
                    data = json.loads(response.read())
                break
            except urllib.error.HTTPError as error:
                if error.code not in {429, 502, 503, 504} or attempt == 2:
                    details = error.read().decode("utf-8", errors="replace")
                    raise RuntimeError(
                        f"OpenRouter request failed with HTTP {error.code}: {details}"
                    ) from error
                time.sleep(2 ** attempt)
            except urllib.error.URLError as error:
                if attempt == 2:
                    raise RuntimeError(
                        f"OpenRouter request could not be completed: {error.reason}"
                    ) from error
                time.sleep(2 ** attempt)

        message = data["choices"][0]["message"]
        tool_calls = message.get("tool_calls", None)

        if tool_calls:
            tool_call = tool_calls[0]
        else:
            tool_call = None

        metadata = {
            "model": data["model"],
            "prompt_tokens": data["usage"]["prompt_tokens"],
            "completion_tokens": data["usage"]["completion_tokens"],
        }

        return Response(
            content=message.get("content") or "",
            reasoning=message.get("reasoning") or "",
            tool_call=tool_call,
            metadata=metadata
        )
```

Calling it:

```python
import os

llm = LLM(
    model="google/gemma-4-31b-it:free",
    api_key=os.environ["OPENROUTER_API_KEY"],
    base_url="https://openrouter.ai/api/v1",
    think=False
)

response = llm.generate(
    messages=[
        {
            "role": "user",
            "content": "Hello, how are you? can you tell me what model you are?"
        }
    ],
    tools=None
)
print(response)
```

## Steps and trajectories

We're building an **agentic harness**, and a vital part of any harness is being able to see what happened during inference.

An agent may run for several turns and make a wrong tool call somewhere along the way. To debug that easily, we keep a record of everything the model has done so far.

```python
# trajectory.py
class Step(BaseModel):
    """single step in trajectory"""
    thought: str = ""
    action: dict | None = None
    observation: str | None = None
    answer: str | None = None
    metadata: dict | None = None
```

The fields of a step:

| Field | Meaning |
| --- | --- |
| `thought` | The model's reasoning for this step |
| `action` | A tool call the model made |
| `observation` | The output the tool returned |
| `answer` | The model's final answer — the agent has reached the end of its turn |
| `metadata` | Model name and token counts |

> [!definition] Action
> The book's word for a tool call. Chapter 6 builds loops of **thought → action → observation** that let an agent act on its own.

> [!definition] Trajectory
> The sequence of steps an agent takes, possibly using several actions, to reach its final answer.

We track the trajectory for the same reason as the steps: it makes it easy to find where and why an agent failed.

### Full script

Everything so far in one file, plus the `Trajectory` class and a `TinyAgent` that uses the `LLM` and records each run:

```python
import json
import os
import time
import urllib.error
import urllib.request
from pydantic import BaseModel

class Response(BaseModel):
    content: str = ""
    reasoning: str = ""
    tool_call: dict | None = None
    metadata: dict | None = None

class LLM:
    def __init__(self, model: str,
                 api_key: str,
                 base_url: str = None,
                 think: bool = False):
        self.model = model
        self.api_key = api_key
        self.base_url = base_url
        self.think = think

    def generate(self, messages: list[dict],
                 tools: list | None = None) -> Response:
        # build request body
        body = {
            "model": self.model,
            "messages": messages,
            "max_tokens": 256,
        }

        if tools:
            body["tools"] = tools
        if not self.think:
            body["reasoning_effort"] = "none"

        request = urllib.request.Request(
            f"{self.base_url.rstrip('/')}/chat/completions",
            data=json.dumps(body).encode("utf-8"),
            headers={
                "Content-Type": "application/json",
                "Authorization": "Bearer " + self.api_key,
            }
        )

        for attempt in range(3):
            try:
                with urllib.request.urlopen(request, timeout=60) as response:
                    data = json.loads(response.read())
                break
            except urllib.error.HTTPError as error:
                if error.code not in {429, 502, 503, 504} or attempt == 2:
                    details = error.read().decode("utf-8", errors="replace")
                    raise RuntimeError(
                        f"OpenRouter request failed with HTTP {error.code}: {details}"
                    ) from error
                time.sleep(2 ** attempt)
            except urllib.error.URLError as error:
                if attempt == 2:
                    raise RuntimeError(
                        f"OpenRouter request could not be completed: {error.reason}"
                    ) from error
                time.sleep(2 ** attempt)

        message = data["choices"][0]["message"]
        tool_calls = message.get("tool_calls", None)

        if tool_calls:
            tool_call = tool_calls[0]
        else:
            tool_call = None

        metadata = {
            "model": data["model"],
            "prompt_tokens": data["usage"]["prompt_tokens"],
            "completion_tokens": data["usage"]["completion_tokens"],
        }

        return Response(
            content=message.get("content") or "",
            reasoning=message.get("reasoning") or "",
            tool_call=tool_call,
            metadata=metadata
        )

class Step(BaseModel):
    """single step in trajectory"""
    thought: str = ""
    action: dict | None = None
    observation: str | None = None
    answer: str | None = None
    metadata: dict | None = None

class Trajectory:
    """Manages execution runs, each containing a query and its sequence of steps."""

    def __init__(self):
        self.runs: list[dict] = []

    def initialize(self, query: str):
        """Starts a new run session with the given query and an empty step list."""
        self.runs.append(
            {
                "query": query,
                "steps": []
            }
        )

    def add(self, response: Response, observation: str | None = None):
        """Records a step from the model response, capturing intermediate actions or the final answer."""
        if not self.runs:
            raise RuntimeError("Cannot add a step before calling initialize().")

        # Base fields present in every step (reasoning and metadata).
        # Response is a Pydantic model, so read its attributes directly (it has no .get()).
        step = Step(
            thought=response.reasoning or "",
            metadata=response.metadata,
        )

        # If an observation is present, record the tool action and its result (intermediate step).
        # Otherwise, treat it as the final step containing the completed answer.
        if observation is not None:
            step.action = response.tool_call
            step.observation = observation
        else:
            step.answer = response.content

        # Append the constructed step to the current active run
        self.runs[-1]["steps"].append(step)


class TinyAgent:
    """A minimal, modular and educational agent framework"""
    def __init__(self, llm: LLM):
        self.llm = llm
        self.trajectory = Trajectory()
        self.memory = None
        self.tools = None
        self.planner = None

    def run(self, task: str):
        """Run agent on a task"""
        self.trajectory.initialize(task)
        return self._step(task)

    def _step(self, task: str):
        """Perform a single step: ask the LLM and record the result"""
        response = self.llm.generate(
            messages=[{"role": "user", "content": task}]
        )
        self.trajectory.add(response)
        return response.content

    def _execute_action(self, action: str):
        """Execute an action"""
        #### Implemented in a later chapter
        return f"Executed: {action}"


llm = LLM(
    model="google/gemma-4-31b-it:free",
    api_key=os.environ["OPENROUTER_API_KEY"],
    base_url="https://openrouter.ai/api/v1",
    think=False
)

response = llm.generate(
    messages=[
        {
            "role": "user",
            "content": "Hello, how are you? can you tell me what model you are?"
        }
    ],
    tools=None
)
print(response)
```

### Invoking it as an agent

```python
llm = LLM(
    model="nvidia/nemotron-3-ultra-550b-a55b:free",
    api_key=os.environ["OPENROUTER_API_KEY"],
    base_url="https://openrouter.ai/api/v1",
    think=False
)

agent = TinyAgent(llm=llm)
response = agent.run("What is the capital of France?")
# print(response)
print(agent.trajectory.runs)
```

Example output:

```text
[
    {
        'query': 'What is 2 + 2?',
        'steps': [
            Step(thought='',
                action=None,
                observation=None,
                answer='2 + 2 is 4.',
                metadata={
                    'model': 'gemma4:e4b', 'prompt_tokens': 17,
                    'completion_tokens': 9
                }
            )
        ]
    }
]
```

> [!note]
> The example output comes from a different run (the `2 + 2` query on `gemma4:e4b`), not the France query shown. Your own output will show your query and model.

> [!warning] Fixes vs the book's code
> - `Trajectory.add` originally called `response.get(...)`. `Response` is a Pydantic model with no `.get()`, so that crashed. It now reads `response.reasoning`, `response.content`, etc.
> - The book's `TinyAgent` skeleton took no arguments and had no `trajectory`, so `TinyAgent(llm=llm)` failed. It now takes an `llm`, creates a `Trajectory`, and `_step` calls the LLM and records the step. It sits after `Trajectory` in the script because its type hint needs `LLM` defined first.

### What we built

```text
TinyAgent/
├── agent.py       ← Updated (integrated the LLM into TinyAgent)
├── llm.py         ← New (an LLM wrapper for local or cloud models)
└── trajectory.py  ← New (Step and Trajectory tracking)
```

## Training an LLM

There are two major phases of training:

1. **Pre-training**
2. **Post-training**

LLMs get their name from pre-training, because it trains them on a language-processing task called **language modeling**.

![[Pasted image 20261026180006.png]]

### Pre-training: language modeling

> [!definition] Language modeling
> Showing a model a sequence of words and asking it to predict the word most likely to come next.

This phase needs a vast amount of data and takes up most of the compute spent on training. The data comes from curated mixes of web text, books, and code, each filtered for quality.

How one training step works:

1. Take a span of text and hide its last token.
2. Give the model all the earlier tokens and ask it to predict the next one.
3. Early on, the model almost always guesses wrong — that's expected.
4. Feed the wrong prediction and the correct word into the loss calculation, then update the model's weights so it has a better chance next time.

Repeat this billions of times and you get a **base model**.

### Post-training: SFT

Base models already have strong hidden abilities — reasoning, summarization, translation, code generation — but often need heavy prompt engineering to bring them out.

> [!definition] Supervised fine-tuning (SFT)
> The first step of post-training, also called **instruction-tuning**. It trains the model to follow the instructions we give it in prompts.

Each SFT training example is a **prompt** plus a **completion** that shows how we want the model to respond to that prompt.

The update rule is almost the same as in pre-training, with one key difference:

> [!tip] What SFT trains on
> The prompt tokens are in the input context, but they're **left out of the loss**. The model is trained only on the response tokens.

> [!warning] SFT isn't enough on its own
> SFT teaches the model to follow instructions, but it can't fully capture human preferences about what makes a response genuinely helpful, accurate, or well-reasoned. The reinforcement learning step is what pushes the model toward those preferences.

### Post-training: reinforcement learning

In SFT we *show* the model what the desired output looks like. RL works differently: we **score** the quality of a response the model generated and update the weights based on that score.

> [!definition] Reward
> The quality score given to a model-generated response during RL training.

#### RLHF

> [!definition] Reinforcement Learning from Human Feedback (RLHF)
> RL that uses preference scores collected from humans, or from specialized models called **reward models**.

![[Pasted image 20261027141403.png]]

The RLHF objective is to make the model **more** likely to produce output like the preferred response and **less** likely to produce output like the rejected one.

It's used to polish behaviors like response length, the kind of language the model uses, which completions are safe to generate or avoid, and many more.

![[Pasted image 20261027141600.png]]

#### RLVR

> [!definition] Reinforcement Learning with Verifiable Rewards (RLVR)
> RL where the reward comes from an **automated check** of the output — for example, whether it follows a required format, or whether its final answer matches a correct answer we already know (as with math problems).

In an RLVR training step:

1. Take a problem and pass it to the model, along with instructions about the output format we want.
2. The model generates its output.
3. Automatically check whether it followed the format and whether it reached the correct solution.
4. Combine both scores into one reward signal and use it to update the weights.

![[Screenshot 2026-10-27 142408.png]]

The two kinds of reward:

| Reward | What it checks | Score |
| --- | --- | --- |
| Format reward | Did the model use the correct format (e.g. the right tags)? | 0.3 if correct, 0 if not |
| Accuracy reward | Does the final result match the actual answer? | 0.7 if correct, 0 if not |

#### GRPO

> [!definition] Group Relative Policy Optimization (GRPO)
> An RL algorithm that, instead of scoring a single response, generates a **group** of responses to the same prompt at each training step. A temperature setting keeps the responses diverse.

For example, we generate five answers from the model, give each one a reward, and use those scores to update the model.

![[Pasted image 20261027145447.png]]

## Transformer architecture

A Transformer decoder has three major components:

1. A **tokenizer**
2. A stack of **Transformer blocks**
3. A **language modeling head** (LM head)

> [!definition] Tokenizer
> The software that breaks the input text into tokens. It has a fixed vocabulary size — say, 50,000 tokens.

The model has the same number of **embedding vectors** as there are tokens in the vocabulary — one per token.

> [!definition] Embedding
> A numeric vector that represents a token. Embeddings are what the model actually computes with when it processes its input.

![[Pasted image 20261027150825.png]]

![[Pasted image 20261027151009.png]]

### The LM head

- The final vector is passed to the LM head to interpret.
- The LM head does a simple calculation that produces a **probability score for every token** in its vocabulary.
- Those scores reflect everything the model learned in training. Tokens with high probabilities are the ones most likely to come next.

### Processing through the Transformer blocks

A neural network turns inputs into an output in a **forward pass**: the calculation flows through its layers in order.

The Transformer blocks work exactly this way. The first block processes the input and passes its result to the next block, and so on. The final block hands its result to the LM head, and then decoding happens as described above.

### Context length

> [!definition] Context length (context size)
> The number of "tracks" a model supports — that is, how many tokens can flow through it at once. A model with a 100,000-token context length can only hold that many tokens, which limits its combined input and output.

For agent developers, context length is a key factor when choosing a model. It caps how much information you can put in the model's input.

> [!definition] Context engineering
> The discipline of choosing the most relevant information to fit inside the model's context limit. The book comes back to this repeatedly.

### KV caching

After the first forward pass processes all the input tokens, it's common to **cache** the results. On the next forward pass, the model then only processes the one track for the new token being generated.

> [!definition] KV caching
> Caching the results of earlier forward passes so that only the newest token needs processing. Also called **prompt caching** or **prefix caching**.

## Inside the Transformer block

The first block does some processing on the input vectors and hands its results — the same number and size of vectors — to the next block. This continues block by block until the last block in the stack.

Each Transformer block has two major components:

- A **self-attention** layer
- A **feed-forward neural network** layer

![[Pasted image 20261027152027.png]]

### The feed-forward neural network

This layer does the heavy lifting in predicting the next token, because training shapes it to reproduce the patterns in the training data.

For example, a feed-forward network trained on vast amounts of web data, given the words *"The Shawshank,"* would predict *"Redemption"* next — because the 1994 film is by far the most common place that sequence appears.

> [!definition] Mixture of Experts (MoE)
> An architecture that replaces one large feed-forward network with many smaller, more specialized networks called **experts**. A **router** looks at each input token and decides which expert (or set of experts) is best suited to process it.

The book's example is a basic MoE feed-forward layer with four experts behind a router.

![[Pasted image 20261027152316.png]]

### Self-attention: an overview

Language carries a lot of meaning in **word order** and **context**.

- A word like *bank* can mean a financial institution or a riverbank.
- We can only tell which one is meant by looking at the context around it.
- The self-attention layer is what lets the Transformer make that distinction.

> [!definition] Self-attention
> A layer that enriches a token's vector with information from the most relevant **previous** tokens in the sequence.

![[Pasted image 20261027152601.png]]

Self-attention works in two steps:

1. **Score** how relevant each previous token is.
2. **Combine** the relevant information into the token being processed.

---

## How self-attention works

Self-attention lets the model look at **previous tokens** to enrich the representation of the token it's currently processing.

It takes the current token's vector (pink in the figure) together with the vectors of the tokens before it. The output is an enriched vector for the current position that carries context from the rest of the sequence.

![[Pasted image 20261028181400.png]]

The attention calculation takes in a set of vectors:

- The vector for the **current** position
- The vectors for the **previous** positions

### Queries, keys, and values

A trained model knows what to attend to because of three **projection matrices** it learned during training.

> [!definition] Queries, keys, and values (Q, K, V)
> The three matrices you get by multiplying the input vectors by each of the three learned projection matrices.

![[Pasted image 20261028181620.png]]

### Combining the relevant information

Once the relevance scores are known, self-attention combines information from the previous tokens, **weighted by how relevant each one is**, and merges it into the vector of the current token.

![[Pasted image 20261028182521.png]]

That merged vector is the output of the self-attention layer.

> [!abstract] The full calculation
> 1. Project the current and previous tokens into queries, keys, and values.
> 2. Multiply the query by the keys, scale by √dₖ, and pass the result through a softmax. This gives the **relevance scores**.
> 3. Multiply the relevance scores by the values. This gives the **attention output** for the current position.

![[Pasted image 20261028182602.png]]

## KV caching

Applied naively to text generation, this early form of self-attention does a lot of **redundant work**.

At every generation step, attention is recalculated for the whole sequence, even though the K and V vectors of the earlier tokens were already computed in previous steps.

For example, say the model is processing the attention scores for the tokens "My" and "name." Regular attention would recompute their K and V vectors at every later step, even though it already computed them once.

![[Pasted image 20261028182849.png]]

> [!definition] KV cache
> Storing the K and V vectors of tokens already processed so they can be reused in later decoding steps instead of recomputed. This cuts redundant computation and makes inference much faster.

The query (Q) vectors don't need to be cached, because old queries aren't used again in later steps.

> [!tip] Only one query is needed
> To compute self-attention for the next token, you need only the **query vector of the latest token**, plus the cached keys and values.

![[Pasted image 20261028183059.png]]

> [!warning] The memory trade-off
> A KV cache makes inference much faster, but caching every K and V value takes significantly more memory.

## Multi-head Attention (MHA), from A to Z

> [!info] Added notes, not from the book
> This section is an explainer added on top of the chapter. Paper names, years, and model details are from memory and weren't re-checked against sources.

MHA runs several small attention calculations side by side. Each one learns to look for a different kind of relationship between tokens. It was introduced in the 2017 Transformer paper, *Attention Is All You Need*.

### The problem before it

Before 2017, language models were mostly **RNNs** (recurrent neural networks, including LSTMs). They read a sentence one word at a time and carried a running memory forward. That caused two problems:

- **Slow.** Word 50 can't be processed until word 49 is done, so the work can't be spread across a GPU's cores.
- **Forgetful.** Everything has to squeeze through one running memory, so the start of a long sentence fades by the end.

In 2014–2015, Bahdanau and then Luong added **attention** on top of RNNs. When producing each output word, the model could look back at every input word and weight the useful ones. That fixed much of the forgetting, but the RNN underneath was still slow.

### The first fix: attention alone

The 2017 paper dropped the RNN and kept only attention: the self-attention above, where every token makes a Q, K, and V and you compute softmax(QKᵀ / √dₖ) · V.

Every token can look at every other token directly, and all positions are processed at once. That solves both problems: the work runs in parallel, and there's no memory bottleneck.

### Why one head wasn't enough

A single attention calculation gives each token **one** set of weights, which means one blended average of the other tokens. But language has several relationships at once.

Take "The animal didn't cross the street because **it** was tired." To understand *it*, the model wants to know:

- what *it* refers to (animal),
- which verb goes with it (was),
- what's nearby in position.

One softmax has to squash all of that into one average, so the signals blur together.

### How MHA fixed it

Instead of one big attention, run **h small ones in parallel**, each with its own learned projection matrices:

```text
input x (512 dims)
   │
   ├─ head 1: W_Q1, W_K1, W_V1 → 64-dim Q,K,V → attention → 64-dim output
   ├─ head 2: W_Q2, W_K2, W_V2 → 64-dim Q,K,V → attention → 64-dim output
   ├─ ...
   └─ head 8: W_Q8, W_K8, W_V8 → 64-dim Q,K,V → attention → 64-dim output
                                                     │
                       concat (8 × 64 = 512) → W_O → output (512 dims)
```

1. **Each head has its own Q, K, and V.** So one head can track "which noun does this pronoun mean" while another tracks "the previous word."
2. **The heads are smaller.** The original split 512 dimensions into 8 heads of 64, so total compute is about the same as one full-size head.
3. **The output matrix W_O mixes them back together**, so the next layer gets one vector that combines every head's findings.

Nobody tells a head what to specialize in; it falls out of training. Researchers have found heads that follow grammar, resolve pronouns, look at the previous token, and copy earlier patterns ("induction heads").

> [!note] Three places MHA shows up
> - **Self-attention** (encoder): every word looks at every other word.
> - **Masked self-attention** (decoder): each word looks only at earlier words. This is the GPT style.
> - **Cross-attention**: the decoder looks at the encoder's output, as in translation.

### Pros and cons

**Pros**

- **Parallel.** The whole sequence is processed at once during training, which made huge models practical.
- **Direct long-range links.** Word 1 and word 1,000 are one step apart.
- **Several relationships at once**, at about the cost of one head.
- **General.** It works on text, images, audio, and proteins with almost no changes.

**Cons**

- **Cost grows with the square of the sequence length.** Every token scores every other token, so twice the context means four times the attention work.
- **Big KV cache.** Every head in every layer caches its own K and V for every token.
- **Redundant heads.** Studies in 2019 (Michel et al., Voita et al.) found many heads can be pruned with little loss.

> [!example] How big the KV cache gets
> A Llama-2-7B-sized model: 32 layers × 32 heads × 128 dims per head × 2 (K and V) × 2 bytes (16-bit) ≈ **0.5 MB per token**. A 4,096-token conversation needs about **2 GB** of cache. Generation ends up limited by memory speed, not compute.

### What came next

Each step down this line attacks the KV-cache cost:

| Version | Idea | Cache vs MHA | Used in |
| --- | --- | --- | --- |
| **MQA** (Shazeer, 2019) | All query heads share **one** K and V | ÷ number of heads | PaLM, Falcon |
| **GQA** (Ainslie et al., 2023) | Query heads share K/V **in groups** | ÷ group size | Llama 2 70B, Llama 3, Mistral |
| **MLA** (DeepSeek-V2, 2024) | Compress K/V into a small **latent** vector and cache that | smaller still, quality close to MHA | DeepSeek V2/V3/R1 |

MQA saves the most memory but loses some quality. GQA is the middle ground most open models chose. MLA is covered below.

A separate line of work makes attention cheaper without changing what it computes. **FlashAttention** gives the exact same result while touching GPU memory far less. **Sparse attention** (sliding windows, DSA below) has each token look at only some of the others.

### Where MHA was used

From about 2017 to 2022 it was the default almost everywhere:

- **Translation:** the original Transformer.
- **Understanding text:** BERT (12 heads in the base model), RoBERTa, T5.
- **Generating text:** GPT-2, GPT-3 (96 heads per layer), Llama 1.
- **Images:** Vision Transformer (ViT), CLIP.
- **Speech:** Whisper.
- **Science:** AlphaFold 2 uses attention variants for protein structure.

Today it's still standard in encoders and smaller models. Large chat models have mostly moved to GQA or MLA, because at long context the KV cache is what costs money.

## More efficient self-attention

DeepSeek recently introduced two attention mechanisms that greatly improved the efficiency of attention:

- **Multi-head Latent Attention (MLA)**
- **DeepSeek Sparse Attention (DSA)**

### Multi-head Latent Attention (MLA)

MLA is a major step toward making the KV cache use less memory.

> [!definition] Multi-head Attention (MHA)
> Attention that keeps separate Q, K, and V projection matrices for each **attention head**, so each head produces its own Q, K, and V.

MLA is a variant of Multi-head Attention. It uses **low-rank joint compression** of the keys and values to shrink the KV cache during inference.

At its core, MLA compresses the keys and values into a smaller **latent representation**, and caches that instead of the full K and V.

> [!definition] Quantization
> Reducing the numerical precision of stored values. In practice, MLA's compressed cache is often combined with quantization to save even more memory.

How MLA works, step by step:

1. **Compress.** The input embeddings are compressed into smaller representations called the **latent Q** and **latent KV**. These are much smaller than the full Q and KV, so we cache the latent KV instead of the full K and V.
2. **Add position.** Positional information comes from **Rotary Position Embedding (RoPE)**. It's applied to a separate (decoupled) part of the latent Q, since the latent Q is recomputed at every step anyway.
3. **Split into heads.** The Q, K, and V representations are split across multiple attention heads, just like standard Multi-head Attention.
4. **Attend.** The content and positional parts are concatenated and passed through standard Multi-head Attention.

> [!warning] Why RoPE isn't applied to the latent K
> If RoPE were applied to the cached latent K, that cached K would have to be recomputed at every step, which defeats the point of caching. So positional information is carried by a separate small key instead.

![[Pasted image 20261028184006.png]]

In short, MLA is Multi-head Attention with a **compressed KV cache** that holds the latent KV.

This compression shrinks the KV cache a lot and allows much faster inference. It's also more efficient than earlier methods such as Grouped-Query Attention.

> [!note] GQA and MQA
> **Grouped-Query Attention (GQA)** and **Multi-Query Attention (MQA)** save KV-cache memory by sharing K and V across query heads, but they tend to be less accurate.

![[Pasted image 20261028190004.png]]

---

### DeepSeek Sparse Attention (DSA)

DSA is built on top of MLA. It's an extra module that selects **which tokens to attend to** more efficiently.

It has two main components:

- A **lightning indexer**
- A **Top-K selector**

> [!definition] Lightning indexer
> Scores how relevant each preceding token is to the current query. It uses Q and K values that both have RoPE applied, plus a scalar weight parameter *w* that helps it decide which tokens to pass to full attention.

> [!definition] Top-K selector
> Takes the lightning indexer's scores and retrieves only the KV entries for the top-K scoring tokens.

The result: the attention output is computed from the query token and only a **subset** of KV entries.

![[Pasted image 20261028190333.png]]

Together, the lightning indexer and Top-K selector cut the number of tokens to attend to down to K. That drastically reduces the computation attention needs.

> [!note] MLA inside DSA uses MQA
> Because DSA sits on MLA, it already gets a large memory saving from the compressed KV cache. In DeepSeek's version of MLA here, the core attention mechanism is **MQA instead of MHA**. The authors said they optimized for computational efficiency, which fits MQA, since it uses fewer keys and values than MHA.

## Mixture of Experts (MoE)

MoE is an increasingly mainstream technique for building more efficient LLMs. It uses several sub-models, called **experts**, to improve both quality and efficiency.

The two main components of MoE:

| Component | What it does |
| --- | --- |
| Experts | Each feed-forward neural network in the LLM is replaced by a set of experts |
| Router (gate network) | Decides which tokens are sent to which experts |

### Experts

A typical Transformer-based LLM uses self-attention followed by a feed-forward neural network (FFNN).

> [!definition] Dense model
> A model where everything is activated for every token. In a dense Transformer block, the FFNN is active for every single token that passes through.

![[Pasted image 20261028190719.png]]

> [!definition] Sparse model
> A model that uses several feed-forward networks instead of one. Each is typically smaller than a regular FFNN, but together they tend to be bigger.

Each of these networks is called an **expert**, because during training each one learns different information and may specialize in processing certain tokens.

For instance, one expert might handle numbers while another handles verbs. It's still not entirely clear what experts learn. Some research suggests they specialize in fine-grained information (like verbs vs. numbers) rather than each learning a whole different domain.

### The router

If every expert is used for every token, there's no efficiency gain. To pick a subset of experts during inference, we use the **router**.

> [!definition] Router (gate network)
> A small feed-forward neural network trained to choose an expert for a given token. The router plus the experts make up the **MoE layer**.

The router is arguably the most important part, since the experts themselves are just small feed-forward networks.

![[Pasted image 20261028192633.png]]

![[Pasted image 20261028192644.png]]

How the router chooses an expert:

1. The router has its own weight matrix, which it multiplies by the input token embeddings.
2. A softmax over the output gives a **probability distribution over the experts**.
3. Each probability is the likelihood that an expert is chosen for that token.

![[Pasted image 20261028192740.png]]

### Load balancing

Any number of experts can be selected, but usually a fixed number is used for training and inference.

> [!warning] Undertrained experts
> If the same experts are always chosen during training and inference, all the other experts end up undertrained.

> [!definition] Load balancing
> The router dynamically balancing which experts it chooses and when, so training is spread across all experts.

Two main techniques keep one expert from dominating training: **expert capacity** and **auxiliary loss**.

#### Expert capacity

> [!definition] Expert capacity
> A limit on how many tokens each expert in the MoE layer can process.

- Instead of one expert doing all the work, tokens are spread more evenly.
- Once an expert hits its capacity, any further token routed to it goes to the **next-highest-scoring** expert.

![[Pasted image 20261028192952.png]]

#### Adjusting the router

Instead of limiting the experts, you can adjust the router to account for the imbalance.

A simple technique is to add **Gaussian noise** just before the router produces its probabilities. The noise shifts the distribution slightly, so by chance the router sometimes picks different experts.

#### Auxiliary loss

> [!definition] Auxiliary loss
> Extra loss functions added to the router that reward it for spreading tokens evenly across experts during training, or penalize it when the same expert keeps getting chosen.

### Why MoE is efficient

MoE's main benefit is lower compute. It doesn't make the model smaller, but it runs much faster because only a few experts are active at any moment.

> [!definition] Sparse vs. active parameters
> - **Sparse parameters:** all of an MoE model's parameters. They all have to be loaded into memory.
> - **Active parameters:** the ones actually activated during inference.

![[Pasted image 20261028193141.png]]

### Shared expert (DeepSeek R1)

DeepSeek R1 also has a **shared expert** that bypasses the router and is always chosen. This often lets the model route general knowledge to the shared expert and specialized knowledge to the others.

![[Pasted image 20261028193227.png]]

## MoE, dense vs. sparse, explained

> [!info] Added notes, not from the book
> This section is an explainer added on top of the chapter. Model figures are from memory and weren't re-checked against sources.

In one line: a **dense** model runs all its weights on every token. A **sparse** (MoE) model owns many more weights but runs only a small slice of them per token. You get a big model's knowledge for close to a small model's compute.

### Why MoE targets the FFNN

Each Transformer block has two main parts. Attention mixes information *between* tokens. The FFNN then processes each token *on its own*, and it's often described as where much of the model's stored knowledge lives.

The FFNN also holds most of the parameters (roughly two-thirds in a typical model). That's why MoE replaces the FFNN and leaves attention alone.

### Dense: one doctor sees everyone

```text
token → attention → [ one big FFNN ] → next block
                     (all weights used, every token)
```

Think of a clinic with one general doctor who sees every patient. To make the doctor know more, you make them bigger, and every visit costs more. In a dense model, **more knowledge = more compute per token**. GPT-3, Llama 1–3, and BERT are dense.

### Sparse: a receptionist and specialists

```text
                            ┌─ expert 1
                            ├─ expert 2  ◄── chosen (0.6)
token → attention → router ─┼─ expert 3
                            ├─ expert 4
                            ├─ expert 5  ◄── chosen (0.3)
                            └─ ... expert 8
output = 0.6 × expert2(token) + 0.3 × expert5(token)
```

Now the clinic has 8 specialists and a receptionist (the router), and each patient sees only 2 of them. The clinic knows a lot, but each visit costs about two doctors' time. "Sparse" just means most of the model is switched off for any given token.

> [!tip] Routing happens per token, per layer
> In one sentence, "The" might go to experts 2 and 5 in layer 1, then experts 7 and 1 in layer 2. That's why experts don't become clean "math" or "biology" specialists. They pick up finer patterns like punctuation, numbers, or certain verbs.

### Total vs. active parameters

The book calls all the weights "sparse parameters." Most papers and model cards call them **total parameters**.

- **Total parameters:** every expert. All must sit in GPU memory, because any token might need any expert.
- **Active parameters:** what one token actually uses. This sets the compute cost.

> [!example] Mixtral 8x7B
> 8 experts, top-2 routing. About **47B total** parameters but only about **13B active** per token. (Not 56B, because the experts share attention and embeddings.) It runs about as fast as a 13B dense model while knowing closer to what a 47B model knows.

### Pros and cons

**Pros**

- Much more knowledge for the same compute per token.
- Reaches a given quality with less training compute than a dense model.
- Fast inference for its size.

**Cons**

- **Memory doesn't shrink.** All experts must be loaded. MoE saves compute, not memory.
- **Harder to train.** Load balancing, routing instability, and extra loss terms need tuning.
- **Harder to serve.** Experts are spread across GPUs, and moving tokens between them adds overhead.
- **Fine-tuning can be tricky**, and small batches use the hardware less efficiently.

### Real models

| Model | Type | Total | Active per token |
| --- | --- | --- | --- |
| Llama 3 70B | Dense | 70B | 70B |
| Switch Transformer (Google, 2021) | MoE, top-1 | up to 1.6T | a small fraction |
| Mixtral 8x7B (2023) | MoE, 8 experts, top-2 | ~47B | ~13B |
| DeepSeek-V3 / R1 | MoE, 256 routed + 1 shared, top-8 | 671B | ~37B |

The idea dates to 1991. Shazeer's 2017 paper (*Outrageously Large Neural Networks*) brought it into modern deep learning with noisy top-k routing. It went mainstream once Mixtral and DeepSeek showed open MoE models could match much bigger dense ones.
