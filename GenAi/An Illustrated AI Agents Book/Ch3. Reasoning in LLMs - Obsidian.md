---
title: Reasoning in LLMs
aliases:
  - Reasoning Language Models
  - Test-Time Compute in LLMs
tags:
  - ai
  - llms
  - reasoning
  - test-time-compute
  - machine-learning
created: 2026-11-29
status: learning-note
---

# Reasoning in LLMs

> [!abstract] Big picture
> A **reasoning LLM** spends additional computation generating intermediate reasoning steps before producing an answer. This makes it possible to solve a problem more deliberately, explore alternatives, and sometimes catch mistakes that a model producing an immediate answer might miss.
>
> A major shift in LLM development has been from focusing mainly on **train-time compute** to also scaling **test-time compute**: spending more computation when the model is answering a question.

## 1. What does reasoning mean in an LLM?

Reasoning in LLMs refers to generating intermediate tokens or reasoning steps before giving a final answer. These steps may help the model break a difficult task into smaller parts, connect pieces of information, consider alternatives, and reach a conclusion.

![[Pasted image 20261102191133.png]]

### Non-reasoning LLMs vs. reasoning LLMs

A useful analogy is the distinction between **System 1** and **System 2** thinking:

| Type | Thinking analogy | Typical behavior |
|---|---|---|
| **Non-reasoning LLM** | System 1 | Produces an answer quickly, relying heavily on patterns learned during training. It does not usually generate an explicit, extended sequence of reasoning steps. |
| **Reasoning LLM** | System 2 | Works through a problem more deliberately, generating intermediate steps before reaching a conclusion. |

> [!note] An analogy, not an exact equivalence
> System 1 and System 2 come from a model of human thinking. They are useful ways to understand the difference in behavior, but an LLM does not literally think in the same way a human does.

The important distinction is not simply that one model is faster and the other is slower. A reasoning model uses additional inference-time computation to work through a task before answering.

### Why reasoning matters for AI agents

Reasoning is especially useful in [[AI Agents]] because an agent often needs to do more than answer a single question. It may need to:

1. **Plan** what it should do.
2. **Choose actions** that move it toward its goal.
3. **Evaluate results** after taking those actions.
4. **Adjust its plan** when the results are different from what it expected.

In other words, reasoning helps an agent plan its behavior, decide which actions to take, and reflect on the outcomes of those actions.

---

## 2. The paradigm shift: Train-Time Compute → Test-Time Compute

Earlier approaches to improving LLMs focused heavily on increasing the resources used to train the model. More recent reasoning approaches also focus on increasing the computation used **when the model is answering a question**.

This is the shift from scaling [[Train-Time Compute]] to scaling [[Test-Time Compute]].

### 2.1 Train-time compute

To improve an LLM during pre-training, developers traditionally focused on increasing three main resources:

1. **Model size** — the number of parameters.
2. **Dataset size** — the number of training tokens.
3. **Training compute** — the computational resources used during training, often measured in floating-point operations (FLOPs).

Together, these resources contribute to **train-time compute**.

The basic idea is:

> More resources spent training a model can lead to a more capable model.

[[Pasted image 20261129212739.png]]

Train-time compute includes resources spent during both:

- **Pre-training:** Learning broad patterns from a large training dataset.
- **Post-training:** Further adapting the model, for example through fine-tuning or reinforcement learning.

During fine-tuning, developers can also choose how many model parameters to update. This changes how much of the model is adjusted during post-training.

Historically, much of the effort to improve LLMs focused on increasing pre-training and post-training resources, while inference often received less attention—especially for models designed to produce immediate answers.

### 2.2 Test-time compute

**Test-time compute** is the computation spent when the model is being used to answer a prompt. It is also called inference-time compute.

Instead of relying only on a larger or better-trained model, we can give the model more computation while it is solving a particular problem.

For reasoning LLMs, one way to do this is to let the model generate more tokens and spend longer working through the problem.

![[Pasted image 20261102232234.png]]

The central idea is:

> More useful computation during inference can give the model more opportunity to develop and check its reasoning.

However, simply generating a large number of random or irrelevant tokens does **not** guarantee a better answer. The additional tokens need to contribute something useful, such as:

- New reasoning steps.
- Additional relationships between facts.
- Alternative approaches to the problem.
- Checks that help identify mistakes.

![[Pasted image 20261102232939.png]]

### 2.3 Train-time compute vs. test-time compute

| Aspect | Train-time compute | Test-time compute |
|---|---|---|
| When is computation used? | During pre-training and post-training | During inference, while answering a prompt |
| What is being scaled? | Resources such as data, model size, and training compute | Resources such as inference compute, generated tokens, and search |
| Main goal | Build a more capable model | Give the model more opportunity to solve the current problem |
| Common association | Training and fine-tuning | Reasoning and inference-time search |

![[Pasted image 20261102233025.png]]

> [!tip] Easy way to remember
> - **Train-time compute:** Spend more resources teaching or adapting the model.
> - **Test-time compute:** Spend more resources while the model is answering.

---

## 3. Why did attention shift toward test-time compute?

One important reason is that improvements from scaling training resources can become smaller as the resources increase. This is described by **scaling laws**.

### 3.1 Scaling laws and diminishing returns

Scaling laws describe predictable relationships between a model's scale and its performance as resources such as compute, dataset size, and parameter count increase.

A common pattern is **diminishing returns**:

- Increasing a resource can improve performance.
- But each additional increase may provide a smaller improvement than the previous one.

For example, doubling a resource does not necessarily produce the same performance gain every time you double it.

Research by Jared Kaplan and colleagues described predictable power-law relationships between model performance and factors such as compute, dataset size, and model parameters.

![[Pasted image 20261102234848.png]]

### 3.2 How the best training strategy changed

An early conclusion from scaling-law research was that, for a fixed compute budget, increasing model size and training on as much data as possible—without overfitting—could be an effective strategy.

Later work highlighted that many models were **undertrained**. For a fixed compute budget, it could be better to use a smaller model and train it on substantially more data rather than making the model as large as possible.

This illustrates an important point:

> Model performance does not depend only on increasing parameter count. How compute and data are allocated also matters.

It also encouraged researchers to look for other ways to improve performance beyond simply scaling model size, data, and training compute.

### 3.3 Test-time compute as another scaling opportunity

Test-time compute became an important candidate for continuing to improve LLM performance.

Although the scaling behavior of test-time compute was described in the notes as less explored than traditional training-time scaling, it offered another way to allocate computation.

One comparison discussed by OpenAI framed the two approaches as:

- **Train-time compute:** More reinforcement learning during training.
- **Test-time compute:** More time spent thinking during inference.

The two approaches are not necessarily alternatives. For strong performance, training-time and test-time compute can be increased together.

This contributed to the shift around 2024–2025 toward reasoning models that balance training with inference, rather than focusing only on pre-training and fine-tuning.

> [!important] Do not interpret this as a universal trade-off
> More test-time compute can reduce how much training-time compute is needed for some performance targets or tasks, but it does not mean that test-time compute always replaces training. The two can complement each other.

### 3.4 Test-time compute is more than “thinking longer”

Scaling test-time compute does not necessarily mean making one reasoning trace longer.

Another option is to generate **many different candidate answers** and then choose the best one. For example, the model can produce several solutions and use voting or a verifier to decide which answer is most promising.

So test-time compute can be increased by:

- Generating a longer reasoning trace.
- Generating multiple reasoning traces or answers.
- Searching through candidate solutions.
- Evaluating candidates and selecting the strongest one.

---

## 4. Two broad categories of test-time compute methods

Methods for extending or improving the model's reasoning process can include search-based techniques, reward modeling, and self-improvement.

For this chapter, these ideas are organized into two broad categories:

1. **[[#5. Search Against Verifiers|Search Against Verifiers]]** — generate multiple candidates and select a promising answer using evaluation, voting, or a verifier.
2. **[[#7. Modifying the Proposal Distribution|Modifying the Proposal Distribution]]** — change how the model generates tokens so that stronger reasoning behavior becomes more likely.

| Category | Simple description | Main focus |
|---|---|---|
| Search against verifiers | Generate, evaluate, and select | Finding a good answer among candidates |
| Modifying the proposal distribution | Change what the model is likely to generate | Improving the model's reasoning behavior |

> [!tip] The core distinction
> **Search against verifiers:** Improve the answer by evaluating generated candidates.
>
> **Modifying the proposal distribution:** Improve the generation process so that better reasoning candidates are more likely to be produced.

---

## 5. Search Against Verifiers

### 5.1 Start with the basic idea: proposer + verifier

Imagine asking an LLM:

> What is 17 × 24?

The model might generate several possible reasoning paths:

- **Path A:** \(17 \times 20 + 17 \times 4 = 340 + 68 = 408\)
- **Path B:** \(17 \times 24 = 418\)
- **Path C:** \(17 \times 25 - 17 = 425 - 17 = 408\)

How do we know which path is correct?

We need two components:

1. **Proposer:** Generates possible reasoning paths or answers.
2. **Verifier:** Checks the generated candidates and estimates whether they are correct or high quality.

![[Pasted image 20261129165501.png]]

A useful analogy is a student and a teacher:

- The student proposes a solution.
- The teacher checks the solution.
- If it is incorrect, the student tries another approach.
- The process continues until a good solution is found or the search budget runs out.

### 5.2 What does “search against verifiers” mean?

**Search against verifiers** is a group of techniques in which the LLM samples multiple answers and/or reasoning traces, and an evaluation mechanism helps identify the best candidate.

The goal is not to accept the first answer generated by the model. The system explores a space of possible reasoning paths and uses feedback to guide selection.

A typical process has three steps:

1. **Generate:** Sample multiple reasoning processes and/or final answers.
2. **Score:** Use a reward model or verifier to evaluate the generated candidates.
3. **Select:** Choose the candidate with the strongest score or other selection signal.

### 5.3 What can a verifier check?

A verifier can take different forms:

| Verifier type | What it checks | Example |
|---|---|---|
| **Rule-based verifier** | Whether the result follows specified rules | Mathematical checks or logical constraints |
| **Outcome verifier** | Whether the final answer is correct | Checking a final numeric answer against a known answer |
| **Process verifier** | Whether the intermediate reasoning steps are valid | Scoring each step in a mathematical derivation |
| **Learned verifier** | Uses a trained model to estimate correctness or quality | A fine-tuned LLM that judges an answer or reasoning trace |

Two especially important types are:

- **Outcome verification:** Checks the final answer, without necessarily evaluating how the model reached it.
- **Process verification:** Checks the reasoning steps that lead to the final answer.

### 5.4 Reward models: ORM vs. PRM

A **reward model** assigns a score to an LLM-generated answer or reasoning trace. It may be a fine-tuned language model or, in some settings, a rule-based system can provide a verification signal.

There are two key reward-model categories:

#### Outcome Reward Model (ORM)

An **Outcome Reward Model (ORM)** judges the final result.

It focuses on whether the answer is correct or desirable, rather than evaluating every reasoning step that led to it.

For example, if a model solves a maths problem and produces the answer `408`, an ORM evaluates the final answer. It may not care whether the model used a short derivation, a long derivation, or several intermediate steps.

#### Process Reward Model (PRM)

A **Process Reward Model (PRM)** evaluates the process that leads to the final answer.

For reasoning LLMs, this means evaluating the intermediate reasoning steps, not only the final result.

| Aspect | ORM | PRM |
|---|---|---|
| Evaluates | Final outcome | Reasoning process / intermediate steps |
| Main question | “Is the answer correct?” | “Are the reasoning steps good?” |
| What it can overlook | Mistakes in the path if the final answer happens to be right | It may still need a separate outcome check to establish final correctness |

> [!example] A simple distinction
> Suppose two models both answer `408`.
> - An **ORM** focuses on whether `408` is correct.
> - A **PRM** examines how each model reached `408` and scores the reasoning steps.

A verifier is often an LLM fine-tuned to judge outcomes (ORM-style) or processes (PRM-style). It can also be guided through a specialized prompt containing few-shot examples. Rule-based tools, such as unit tests, can also verify particular properties of an output.

### 5.5 Sampling diversity: temperature

When generating multiple candidates, we often want them to be different enough to explore alternative approaches.

**Temperature** controls the randomness of token sampling:

- **Low temperature:** The model favors higher-probability tokens and tends to produce more similar outputs.
- **High temperature:** The model samples more broadly and tends to produce more diverse outputs.

For example:

- A temperature such as `0.1` usually produces more predictable, similar generations.
- A temperature such as `1.0` generally allows more variation.

A higher temperature can help generate different reasoning traces, but diversity alone does not guarantee correctness. That is why selection or verification can be useful.

### 5.6 Self-consistency

**Self-consistency** is an early and straightforward way to improve the reliability of an answer by sampling multiple reasoning traces and using a **majority vote**.

An important detail: self-consistency does **not** require a separate reward model or verifier. Instead, it selects the most frequent answer among the generated candidates.

![[Pasted image 20261129175333.png]]

A typical self-consistency process is:

1. Prompt the model to reason through the problem, often using [[Chain-of-Thought (CoT)]]-style prompting.
2. Generate several reasoning traces, often using a higher temperature to encourage diversity.
3. Extract the final answer from each trace.
4. Count how often each answer appears.
5. Select the most frequent answer.

> [!example] Majority voting
> Imagine the model generates seven answers to the same problem:
>
> `408, 408, 418, 408, 408, 418, 408`
>
> The answer `408` appears five times, so self-consistency selects `408`.

Self-consistency can be scaled by generating more candidate answers. More samples provide more opportunities for different reasoning paths, although they also require more inference computation.

### 5.7 Best-of-N sampling

**Best-of-N** is a common method that explicitly uses a verifier or reward model to choose among multiple candidates.

The process is:

1. Ask the LLM to generate **N** candidate answers or reasoning traces.
2. Use a verifier to score each candidate.
3. Select the candidate with the highest score.

The model may use a high or varying temperature to encourage diversity between candidates.

![[Pasted image 20261129175955.png]]

There are two main forms, depending on what is scored:

#### Best-of-N with an ORM

- Generate N candidate answers.
- Score the **final answers** using an outcome reward model or another verifier.
- Select the answer with the highest outcome score.

Possible verification tools include another LLM, unit tests, or a compiler—depending on the task.

#### Best-of-N with a PRM

- Generate multiple reasoning traces.
- Score the **reasoning processes** using a process reward model.
- Use the process scores to identify the strongest trace or answer.

When several traces lead to the same final answer, their process scores can be aggregated—for example, by averaging—to produce a score for that answer.

| Method | What is generated? | What is evaluated? | How is the winner chosen? |
|---|---|---|---|
| Self-consistency | Multiple answers / reasoning traces | Frequency of final answers | Majority vote |
| Best-of-N with ORM | N candidate answers | Final answers | Highest outcome score |
| Best-of-N with PRM | N reasoning traces | Reasoning steps or traces | Highest process score or aggregate score |

### 5.8 Example: verifying generated code

Suppose we ask an LLM to write a function that converts Roman numerals into integers:

- Input: `IV`
- Expected output: `4`

There are several ways to evaluate the generated code:

1. Ask another LLM to review it.
2. Check whether the code compiles.
3. Run a set of test cases.

Checking whether the code compiles is a useful first step, but compilation alone does **not** prove that the function behaves correctly. The code may compile and still return incorrect values.

A better verification function can run multiple test cases and measure how many pass. The verifier can then assign a score based on the results.

For example, if we generate ten candidate implementations and only one passes the tests, Best-of-N can select that implementation using the test results as its verification signal.

![[Pasted image 20261129180813.png]]

The strength of Best-of-N is its flexibility: the verifier can be adapted to the task. It might use tests, formal rules, an LLM judge, a PRM, or a combination of signals.

---

## 6. Prompt engineering and Chain-of-Thought

Prompt engineering was one of the early ways to encourage non-reasoning LLMs to produce explicit reasoning traces.

A key technique is [[Chain-of-Thought (CoT)]] prompting.

The idea is to prompt the model to work through a problem step by step rather than immediately outputting a final answer. This can help elicit reasoning-like behavior that the model may be capable of producing but does not normally show in a direct response.

> [!note] What prompting does—and does not do
> Prompting can encourage a model to produce reasoning traces. It does not necessarily mean that the model's underlying parameters have been retrained. Training methods such as supervised fine-tuning and reinforcement learning aim to change the model's learned behavior more directly.

---

## 7. Modifying the Proposal Distribution

The second major category of test-time reasoning methods is **modifying the proposal distribution**.

Instead of generating many candidates and relying mainly on a verifier to find the best one, this approach aims to change the model's generation behavior so that it is more likely to produce useful reasoning steps in the first place.

This is why the distinction is often summarized as:

- **Search against verifiers:** Output-focused — generate candidates, evaluate them, and select.
- **Modifying the proposal distribution:** Generation-focused — shape how the model produces its candidates.

The phrase **input-focused** is sometimes used in the notes for the second category. Here, it means focusing on the model's generation policy, rather than literally changing the user's prompt.

![[Pasted image 20261129180933.png]]

### 7.1 What is a proposal distribution?

An LLM generates tokens according to a probability distribution. At each step, the model assigns probabilities to possible next tokens, and a token is selected from that distribution.

This distribution determines what the model is likely to generate next.

We can represent the idea with:

\[
q_\theta(x \mid P)
\]

Where:

- \(P\) is the prompt or problem.
- \(x\) is a generated sequence, such as an answer or reasoning trace.
- \(q_\theta\) is the model's proposal distribution, determined by its parameters \(\theta\).

For example, given the question:

> What is 12 × 12?

The model might assign probabilities to candidate answers like these:

| Candidate answer | Illustrative probability |
|---|---:|
| `144` | 60% |
| `124` | 20% |
| `142` | 15% |
| `154` | 5% |

These probabilities illustrate the model's **proposal distribution**: they describe which outputs are more likely to be generated.

> [!tip] Remember
> The proposal distribution is not just a list of final-answer probabilities. It describes the probabilities used to generate the sequence token by token, including tokens that form intermediate reasoning.

### 7.2 Why does the proposal distribution matter for reasoning?

Some generated sequences move directly toward a short answer. Other sequences begin with reasoning behavior and continue through intermediate steps before reaching a final answer.

Conceptually, we can think of two possible generation paths:

- **Direct-answer path:** The model starts producing the answer immediately and then stops.
- **Reasoning path:** The model starts producing intermediate reasoning tokens, continues working through the problem, and eventually produces an answer.

![[Pasted image 20261129181046.png]]

This is a simplified way to understand the idea. It does not mean that every model has two literal, separate tokens named `answer` and `reason`. Rather, different token choices can lead the generation into different kinds of continuations.

### 7.3 What does modifying the distribution mean?

Modifying the proposal distribution means changing the probabilities that guide token generation.

The objective is to make the model more likely to select tokens and sequences associated with useful reasoning behavior.

In other words, we want to **rerank the generation possibilities** so that reasoning-oriented continuations become more likely when the task requires them.

![[Pasted image 20261129181736.png]]

### 7.4 How can we modify the proposal distribution?

Two common training approaches are:

1. Supervised Fine-Tuning (SFT)
2. Reinforcement Learning (RL)

#### A. Supervised fine-tuning (SFT)

With **supervised fine-tuning**, the model is trained on examples that already contain desired reasoning behavior.

A typical training example has three parts:

1. The user's query.
2. A reasoning trace.
3. The final answer.

The model learns to reproduce or approximate the reasoning patterns shown in the training data.

This can teach the model to produce structured reasoning traces more consistently.

**The main difficulty:** Collecting a large amount of high-quality reasoning data can be expensive and difficult. Such datasets may require extensive human creation, review, or labeling.

#### B. Reinforcement learning (RL)

With **reinforcement learning**, the model is encouraged to discover useful reasoning strategies through a reward signal.

For example:

- Correct or high-quality response → positive reward.
- Incorrect or low-quality response → lower or negative reward.

The model is updated based on these rewards. Over time, it can learn generation strategies that produce higher-quality responses.

The key difference is:

- **SFT:** The model learns from examples of reasoning that have already been provided.
- **RL:** The model explores possible behaviors and learns from the rewards it receives.

| Aspect | SFT | RL |
|---|---|---|
| Learning signal | Demonstrations of desired reasoning | Rewards for generated behavior |
| Main idea | Mimic examples in the training data | Discover strategies that receive higher rewards |
| Data requirement | Requires suitable reasoning examples | Requires a reward signal and an effective training setup |
| Role in reasoning models | Provides an initial reasoning pattern | Can improve and generalize reasoning behavior through feedback |

> [!important] A useful summary
> - **SFT** can stabilize and teach a model explicit reasoning patterns by showing it examples.
> - **RL** can encourage the model to develop and improve strategies by rewarding high-quality behavior.

---

## 8. The cold-start problem and DeepSeek-R1

### 8.1 Why can starting with RL alone be difficult?

A model that goes directly into reinforcement learning without an initial reasoning foundation can experience a **cold-start problem**.

The notes describe this issue in the context of DeepSeek-R1-Zero. Without an initial supervised fine-tuning stage, the model could develop reasoning behavior that was difficult for people to read. Examples included:

- Mixing languages, such as English and French, within reasoning traces.
- Poor readability and inconsistent presentation.
- Missing formatting that helps users distinguish reasoning from final answers.

This highlights an important point: a model's reasoning behavior may improve, but its output may still need guidance to become consistent and readable.

### 8.2 DeepSeek-R1: a five-stage training process

Using lessons from DeepSeek-R1-Zero, the DeepSeek-R1 training process described in these notes uses five stages:

1. **Cold-start prevention**
2. **Reasoning-oriented reinforcement learning**
3. **Rejection sampling**
4. **Supervised fine-tuning**
5. **Reinforcement learning for all scenarios**

#### Step 1 — Cold-start prevention

To reduce the cold-start problem, DeepSeek-V3-Base was fine-tuned using a small but high-quality reasoning dataset.

The notes describe this dataset as containing approximately **5,000 samples** with long Chain-of-Thought traces.

This supervised fine-tuning initialization provides a starting point intended to improve:

- Readability.
- Consistency in the language used.
- The model's ability to produce structured reasoning traces.

#### Step 2 — Reasoning-oriented reinforcement learning

The initialized model was further trained using **GRPO**, a reinforcement-learning method.

The notes describe an additional reward intended to encourage the model to keep its reasoning traces in the target language and reduce language mixing.

#### Step 3 — Rejection sampling

Rejection sampling is listed as the third stage in the training sequence.

> [!note] Scope of this note
> The original material lists rejection sampling as a stage but does not explain its mechanics in detail. Keep this as a topic to expand in a separate note rather than assuming details that are not covered here.

#### Step 4 — Supervised fine-tuning

The notes describe using a dataset of approximately **800,000 samples** for another supervised fine-tuning stage.

This stage exposed the model to additional reasoning examples and helped address the cold-start issue by reinforcing the desired reasoning patterns and presentation.

#### Step 5 — Reinforcement learning for all scenarios

Finally, reinforcement learning was applied to the first version of DeepSeek-R1.

The goal was to let the model further develop its reasoning behavior through reward-based learning, rather than relying only on copying reasoning traces from the training data.

### 8.3 What is the overall lesson from DeepSeek-R1?

The training sequence illustrates how supervised fine-tuning and reinforcement learning can play complementary roles:

- **SFT provides a starting point:** It teaches the model examples of structured, readable reasoning.
- **RL improves behavior through feedback:** It encourages the model to discover and refine useful strategies.
- **Combining them can address weaknesses:** Starting with some high-quality examples can reduce cold-start problems before further reinforcement learning.

---

## 9. Putting everything together

The chapter has introduced two ways to improve reasoning LLMs, both connected to scaling test-time compute and training models to reason more effectively.

![[Pasted image 20261129170544.png]]

### The full comparison

| Question | Search against verifiers | Modifying the proposal distribution |
|---|---|---|
| What happens? | The model generates multiple candidates and evaluates them | The model's generation behavior is shaped to produce better reasoning |
| Main mechanism | Sampling, scoring, voting, and selection | SFT and RL modify learned generation behavior |
| Main focus | Finding the best candidate | Making good candidates more likely to be generated |
| Typical examples | Self-consistency, Best-of-N | Reasoning-oriented SFT, reinforcement learning |
| Helpful mental model | Generate → evaluate → select | Train → change generation behavior → reason |

![[Pasted image 20261129170821.png]]

![[Pasted image 20261129172003.png]]

> [!summary] The central idea
> **Search against verifiers is output-focused:** it improves the selected answer by evaluating candidate outputs.
>
> **Modifying the proposal distribution is generation-focused:** it changes the model's learned behavior so that useful reasoning traces are more likely to be generated.
>
> These approaches can complement each other. A model can be trained to reason more effectively and can also use inference-time search or verification to improve the answer to a particular problem.

---

## 10. Quick revision sheet

### Key terms

| Term | Meaning |
|---|---|
| **Reasoning LLM** | An LLM that uses additional inference-time computation to generate intermediate reasoning before answering. |
| **Train-time compute** | Computation used during pre-training and post-training. |
| **Test-time compute** | Computation used during inference to answer a prompt. |
| **Scaling laws** | Relationships describing how model performance changes as training resources and model scale increase. |
| **Proposal distribution** | The probability distribution from which the model samples the next tokens and generated sequences. |
| **Proposer** | The model component that generates candidate answers or reasoning traces. |
| **Verifier** | A component that evaluates candidate answers or reasoning traces. |
| **ORM** | Outcome Reward Model; evaluates the final answer. |
| **PRM** | Process Reward Model; evaluates the reasoning process. |
| **Self-consistency** | Samples multiple answers and selects the most frequent one by majority vote. |
| **Best-of-N** | Samples N candidates, scores them with a verifier, and selects the highest-scoring candidate. |
| **SFT** | Supervised Fine-Tuning; trains a model using examples of desired behavior. |
| **RL** | Reinforcement Learning; trains a model using reward feedback. |
| **Cold-start problem** | Difficulty that can occur when a model begins reinforcement learning without enough initial guidance. |
| **GRPO** | The reinforcement-learning method named in the DeepSeek-R1 training sequence. |

### Remember these distinctions

- **Train-time vs. test-time:** Are we spending compute while training the model, or while it is answering?
- **ORM vs. PRM:** Are we judging the final answer, or the steps leading to it?
- **Self-consistency vs. Best-of-N:** Are we choosing by majority vote, or by verifier score?
- **SFT vs. RL:** Is the model learning from demonstrations, or from reward feedback?
- **Search vs. proposal distribution:** Are we selecting better candidates, or changing how candidates are generated?
