Reasoning in LLMs attempts to mimic human thinking by generating thoughts through tokens before giving a final answer.

Reasoning steps or thought processes

![[Pasted image 20261102191133.png]]

Nonreasoning LLMs operate much like System 1 thinking and generate responses quickly based on patterns they learned during training. They produce immediate answers without step-by-step (explicit) thinking

Reasoning LLMs operate much like System 2 thinking and generate more deliberate step-by-step analyses before reaching conclusions. They explicitly work through problems and catch errors that a nonreasoning LLM might miss.

Reasoning is critical in AI agents because it allows them to plan out behavior, decide which actions to take, and reflect on the actions they have taken

AI agents need reasoning to devise a plan, decide on the actions they take, and reflect on the results. This is especially true for planning out actions and reflecting on them.

we uncover the history of reasoning LLMs through an important paradigm shift from training to inference and explore various methods for creating reasoning LLMs.

### The paradigm shift from TrainTime Compute to TestTime Compute
we changed our focus from scaling traintime compute to testtime compute

To improve the performance of LLMs during pre-training, developers used to focus on three main factors:
- Inc model size (num of params)
- Inc dataset size (num of tokens)
- Inc compute (num of floating point operations per second --- FLOPS)

This combination of factors called -> traintime compute
basic principle is that more pre training resources lead to a better , more powerful model

- You can see how both data and compute can also be increased to improve its performance. 
- When you fine-tune a model, you can often decide how many of its parameters you would like to update. 
- In a way, even during post-training, you can increase the “model size.

TrainTime compute means a focus on inc pre-training and post-training resources and little attention is spent on inference, especially non reasoning LLMs

![[Pasted image 20261102232037.png]]

- In contrast, testtime compute focuses more on scaling inference instead of pre-training and post-training. 
- Scaling inference generally applies to reasoning LLMs and allows them to “think longer” during inference.

![[Pasted image 20261102232234.png]]

- The underlying idea is that the more tokens you generate, the better the resulting performance will be. 
- However, you cannot just produce many random tokens to get a better output. 
- Instead, tokens need to be generated that, for instance, contain additional relationships and new thoughts about the original problem.

![[Pasted image 20261102232939.png]]

To sum up
- traintime compute focuses on scaling resources (e.g., data and compute) spent during pre-training and post-training,
- while testtime compute focuses on scaling resources (e.g., compute) spent during inference

![[Pasted image 20261102233025.png]]

Why has there been a paradigm shift from scaling traintime compute to testtime compute?

Scaling Laws
the relationshhs between the model scale and performance follow the scalling lows and power laws 
power laws say that each doubling of soemthing gives smaller gain than the previous doubling

Jared Kaplan found that a model’s performance improves predictably as you increase compute, dataset size, and parameters, but with diminishing returns. It follows the same powerlaw form just described.

For a fixed compute budget, the best strategy was to keep increasing the model size and train on as much data as possible without overfitting.

they showed that models were often undertrained and that for a fixed compute budget, it’s better to use a smaller model and train it on much more data

Performance of models can be improved with things other than compute, data, and model sizes

![[Pasted image 20261102234848.png]]

testtime compute turned out to be a prime candidate to continue scaling LLMs. Although scaling laws for testtime compute are relatively unexplored, there are several interesting sources comparing scaling traintime compute with testtime compute

First, a post by OpenAI detailed that increasing testtime compute might affect performance the same as increasing traintime compute. 
- They defined the traintime compute as more reinforcement learning (RL)
- the testtime compute as more time spent thinking

Likewise, for the best performance, both forms of compute should be increased together

That made the paradigm shift that happend in 2024/25 all point that the signifcant beneift of scaling testtime compute, instead of focusing purely on traintime compute (pre-training and fine tuning), these reasoning models intead balance training with inference''

more test-time compute -> less train-time compute needed

Testtime compute doesn’t necessarily mean scaling-only thinking; it refers to scaling time and compute spent on inference. Instead of thinking longer, we could also generate many different answers and vote on the best one. By creating more answers, we could likewise scale time to run inference, and stabilize and improve on the output.

### Categories of TestTime Compute
Exploring methodologies in scaling testtime compute:
- focus on extending and improving the thinking process of LLMs

Many methods are like:
- Search based Techniques
- Reward Modeling
- Self-improvement

Which will be put into 2 categories that will be used throughout this chapter:
- Search against verifiers
Sampling generations and selecting the best answer

- Modifying proposal distribution
Trained “thinking” process

search against verfiiers is a set of techniques that revolve around sampling many answers and/or reasong traces and selecting the best answer is done through a reward model

Modifiying proposal distribution involves tuning or prompting the mdoel in such a way that it ouptut improved reasoning steps. 
The proposal distribuiton is commonly referred to the token probabilites , which say which the tokens to generate next

This distrubution from which tokens are sampled is modified to show more advanced reasoning traces

---
In reasoning LLMs, **Search Against Verifiers** and **Modifying the Proposal Distribution** are two important ideas related to improving how a model solves difficult problems.

Both are connected to a broder idea , instead of generating one answer and hoping its correct , we generate multiple solutions and evaluate them and improve the search process

# **1. First, understand the basic idea**

Imagine asking an LLM:

> What is 17 × 24?

The model might generate several possible reasoning paths:

- Path A: 17 x 20 + 17 x 4 = 340 + 68 = 408.
    
- Path B: 17 x 24 = 418.
    
- Path C:  17 x 25 - 17 = 425 - 17 = 408.

How do we know which path is correct?
We need two componenets:
1. Proposer: Generates possible reasoning paths
2. Verifier: Checks where those paths are correct

![[Pasted image 20261129165501.png]]

### Search Against Verifiers
It means generating multiple candidate reasoning paths and using a verifier to evaluate them during search process

**The goal is to find the best reasoning path, rather than simply accepting the first answer generated by the LLM.**

Think of it like a student solving a difficult mathematics problem:
- The student proposes a solution.
- A teacher checks the solution.
- If it is incorrect, the student tries another approach.
- The process continues until a correct solution is found.

What is the role of the verifier?
A verifier can evaluate reasoning in several ways :

|Verifier type|What it checks|
|---|---|
|Rule-based verifier|Mathematical or logical rules|
|Outcome verifier|Whether the final answer is correct|
|Process verifier|Whether each reasoning step is valid|
|Learned verifier|Uses a trained model to estimate correctness|

- **Outcome verifier:** Checks whether the final answer is correct.
    
- **Process verifier:** Checks whether the reasoning steps leading to the answer are correct.

## **Why is it called search?**
Because the model explores a space of possible reasoning paths.

----
### Modifying Proposal Distribution 

#### **First, what is a proposal distribution?**
An LLM generates tokens according to probabilities.

or example, given the prompt:

> What is 12 × 12?

The model might generate:

|Candidate answer|Probability|
|---|---|
|144|60%|
|124|20%|
|142|15%|
|154|5%|

These probabilities represent the model's **proposal distribution**.

****The proposal distribution determines which reasoning paths the LLM is likely to generate.****

#### **What does modifying it mean?**
Modifying the proposal distribution means changing the probabilities of generating different reasoning paths so that the model generates more promising candidates.

![[Pasted image 20261129170242.png]]

#### **How can we modify the proposal distribution?**

There are several techniques.

**1. Temperature adjustment**

Temperature controls how random the model's generation is.

- Low temperature: More predictable outputs.
    
- High temperature: More diverse outputs.
    

For example:

- Temperature = 0.1: The model tends to generate similar reasoning paths.
    
- Temperature = 1.0: The model explores more diverse possibilities.
    

However, lower temperature does not automatically mean higher correctness.

**2. Verifier-guided sampling**

Generate several reasoning paths, evaluate them using a verifier, and favor paths with higher verifier scores.

If a reasoning path gets a high verifier score, its probability increases.

If it gets a low score, its probability decreases.

**3. Reinforcement learning**
We can train the LLM using rewards from a verifier.

For example:
- Correct reasoning → Positive reward.
    
- Incorrect reasoning → Negative reward.

Over time, the model learns to generate better reasoning paths.

|Aspect|Search Against Verifiers|Modifying Proposal Distribution|
|---|---|---|
|Main idea|Search through candidates using a verifier|Change the probabilities of generating candidates|
|Focus|Finding the best solution|Improving candidate generation|
|Verifier role|Evaluates candidates during search|Provides feedback to influence generation|
|Main objective|Select a good reasoning path|Make good reasoning paths more likely|
**An easy way to remember:**

- Search Against Verifiers = Generate, evaluate, and select.
    
- Modifying Proposal Distribution = Change what the model is likely to generate.

These two ideas can complement each other.

Imagine building a reasoning LLM that solves difficult mathematical problems.

![[Pasted image 20261129170544.png]]

The key idea:
- search can improve the answer at inference time
- modifying the proposal distribution can improve the quality of future candidate generations.

![[Pasted image 20261129170821.png]]
- Searching against verifiers is output-focused
- Modifying the proposal distribution is input focused

![[Pasted image 20261129172003.png]]

Reward Models Reward models are used to score the LLM-generated reasoning traces and answers. They can be many things but are generally (fine-tuned) LLMs or rule-based systems. LLMs can be used to judge the reasoning traces, whereas rule-based systems, like unit tests, can be used to test the output

Two types of them are:
- Outcome Reward Model (ORM)
- Process Reward Model (PRM)

the Outcome Reward Model judges only the outcome of the LLM and ignores any reasoning steps and the number of reasoning traces created and their quality is not taken into account when judging the quality of the final answer.

The Process Reward Model tends to focus on the processes that lead to a given outcome, In the context of reasoning models, those processes are the reasoning steps leading to the final answer

