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

Prompt Engineering
So, how are these nonreasoning LLMs able to output reasoning traces? Prompt engineering plays a vital role in this process, with a technique called Chain-of-Thought (CoT). This is one of the first techniques to elicit reasoning in LLMs that were not trained for reasoning tasks

What makes prompting special in the context of nonreasoning LLMs is that nonreasoning LLMs do have reasoning capabilities hidden somewhere in their parameters. It’s a matter of prompting it in an elegant way to extract those capabilities

---- 
### Search against Verifieries
search against verifiers typically consists of three steps:
1. Sampling multiple reasoning processes and/or answers. 
2. A reward model (verifier) scores the generated output. 
3. The best answer based on the generated scores is chosen.

The verifier is typically an LLM, fine-tuned for either judging the outcome (ORM) or the process (PRM). This fine-tuning can be through actual training or by creating a specialized prompt with fewshot examples, as we explored before

low temperatures focus on high-probability tokens and tend to generate similar texts, while high temperatures allow for more creative and different texts to be generated

Self-Consistency
One of the first methods for search against verifiers is called self consistency and actually does not use a reward model or verifier.10 Instead, it samples a user-defined number of answers and performs a majority vote to select the most frequent answer

![[Pasted image 20261129175333.png]]

To generate many different reasoning traces and answers, a high temperature is usually combined with Chain-of-Thought-like prompting.

Self-consistency can then easily be scaled by generating more answers, each with reasoning steps.

Best-of-N Samples 
A common and straightforward method for using a verifier is called Best-of-N samples.11 In this method, the LLM generates N candidate answers, typically using a high or varying temperature to encourage diversity. Then, a verifier evaluates each answer and selects the highest-scoring one. 

There are two main forms of Best-of-N samples, using: 
Outcome Reward Models (ORM) 
Only the answers are scored using a verifier (e.g., LLM, unit tests, compiler) and the highest scoring answer is chosen. 

Process Reward Models (PRM) 
Only the processes (thoughts) are scored using verifiers. When there are multiple reasoning traces for a given question, each trace is scored and averaged. The answer that has traces with the highest scores is selected

![[Pasted image 20261129175955.png]]
Let’s go through an example on how we could verify the output of an LLM and choose the best one through sampling.

We will ask the model to generate a function that converts Roman numerals (e.g., IV) to integers (e.g., 4). There are many different ways you can verify this output, such as using another LLM, creating tests, or checking whether the code compiles.

Checking if the code compiles is a great first step but does not check the correctness of the output.

Let’s assume that we have a couple of test cases. With those, we can create a simple verification function that checks how many test cases pass

From 10 samples we have found only one answer that is correct. Without having a verify function and without sampling, it’s unlikely the model would have gotten the correct answer.

The great thing about the Best-of-N samples method is that it allows for a wide degree of creativity and flexibility in how you structure the application of these verifiers.

For instance, we can also weigh each answer candidate by the Process Reward Model and use that to create an aggregate score for answers that appear multiple times

![[Pasted image 20261129180813.png]]

----
Modifying Proposal Distribution
The second category of scaling testtime compute is called modifying proposal distribution and is a popular method of creating reasoning LLMs.

Instead of searching for the correct reasoning steps with verifiers (output-focused), the model is trained to demonstrate advanced reasoning steps (input-focused).

The term “modifying proposal distribution” refers to the distribution from which tokens are sampled

![[Pasted image 20261129180933.png]]

However, some of the tokens in this distribution are not a direct answer but instead the start of reasoning behavior.

if we choose a token that answers the question directly, then it immediately generates a stop token

However, if a token is chosen that is the start of reasoning, then it completes its reasoning until it reaches an answer. As such, you can view them as “answer” and “reason” tokens, respectively

![[Pasted image 20261129181046.png]]

When we modify the proposal distribution (the token probability distribution), we are essentially making it so that the model reranks the distribution such that “reasoning” tokens are selected more frequently

![[Pasted image 20261129181736.png]]

We can achieve modifying or reranking this distribution by training the LLM. Two common methods of training are: 

Supervised fine-tuning (SFT)
Reasoning behavior is mimicked through supervised fine tuning, where the LLM is asked to reproduce pre-defined reasoning traces. The model learns to approximate the reasoning patterns present in the training data. 

Reinforcement learning (RL) 
The LLM discovers reasoning itself through a reward system. During training, the LLM discovers good reasoning strategies by being rewarded for generating high-quality responses.

Conclusion:
- SFT stabilizes the model outputs by serving as a memory process to uncover learned reasoning behavior
- reinforcement learning enables self-learning and generalization.

Supervised Fine-Tuning 
The most straightforward method for enabling reasoning behavior in LLMs is to apply supervised fine-tuning.

the model is exposed to triplet-like data, which contains the user’s query, a reasoning trace, and an answer.

Altough using SFT is quite straightforward
collecting these large amounts of reasoning traces is quite difficult, as they generally have to be manually created by potentially labeling hundreds of thousands of samples

RL
The model, however, still had a significant drawback. By skipping over supervised fine-tuning and going directly to reinforcement learning, the model suffered from a “cold start” problem. Without any initial guidance, the model started to mix languages (e.g., mixing English and French in its reasoning traces) and showed poor readability because it lacked Markdown formatting to highlight answers for users. This is an interesting perspective because they assumed that any reasoning trace should also be readable by users and not merely used to improve its own output.

DeepSeek-R1 
Using the lessons learned from DeepSeek-R1-Zero, the authors come up with the following five training steps to create DeepSeek R1:

1. Cold start prevention 
2. Reasoning-oriented reinforcement learning 
3. Rejection sampling 
4. Supervised fine-tuning 
5. Reinforcement learning for all scenarios

In step 1, to prevent the cold start problem, DeepSeek-V3-Base was fine-tuned with a small but high-quality reasoning dataset containing about 5,000 samples with long Chain-of-Thought traces

This supervised fine-tuning initialization acts as a reliable starting point to improve readability and monolingual  consistency before the model enters the reinforcement learning training.

In step 2, DeepSeek-V3-1 was further fine-tuned using GRPO, much like was done in DeepSeek-R1-Zero. To further prevent mixing languages in the reasoning traces, a reward was added to ensure the target language remains consistent

In step 4, this dataset of 800,000 samples was used to perform supervised fine-tuning of the DeepSeek-V3-Base model. This was done, in part, to resolve the cold start problem and to expose the model to these kinds of reasoning traces

Finally, in step 5, reinforcement learning was done on the first version of DeepSeek-R1 so it could develop its own reasoning traces instead of mimicking them from the data.
