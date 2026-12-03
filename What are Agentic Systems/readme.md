# What Are Agentic Systems

**Lecture 1 · Foundations and Landscape**

| | |
|---|---|
| Video | [Watch on YouTube](https://youtu.be/DGI4vucR71w) |
| Slides | [lecture01.pdf](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) |
| Instructors | Diyi Yang, Michael Ryan, John Yang |
| Readings | [Compound AI Systems (Zaharia et al., 2024)](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/) · [LLM Powered Autonomous Agents (Weng, 2023)](https://lilianweng.github.io/posts/2023-06-23-agent/) · [AI Agents That Matter (Kapoor et al., 2024)](https://arxiv.org/abs/2407.01502) |

---

## Contents

- [Mind map](#mind-map)
- [Big picture](#big-picture)
- [A short history of agents](#a-short-history-of-agents)
- [Anatomy of an agent](#anatomy-of-an-agent)
- [Reasoning and planning](#reasoning-and-planning)
- [Memory](#memory)
- [Tools](#tools)
- [Compound AI systems](#compound-ai-systems)
- [Key challenges](#key-challenges)
- [Key terms](#key-terms)
- [Self-check](#self-check)
- [Mini build](#mini-build)

---

## Mind map

```mermaid
mindmap
  root((Agentic Systems))
    History
      Actor model 1973
      Society of Mind 1986
      Russell and Norvig 1995
      RL agent loop
      LLM era
        MRKL
        ReAct
        AutoGPT
    Anatomy
      LLM core
      Planning and reasoning
      Memory
      Tools
      Environment
    Reasoning
      ReAct
      Self-Consistency
      Reflexion
      Multi-agent debate
      Orchestrators
    Memory types
      Episodic
      Semantic
      Procedural
    Compound AI
      System
      Data
      Evals
      Workflows vs agents
      RAG
      Tool use
      MCP
    Challenges
      Reliability
      Training
      Long horizon
      Safety
      Evaluation
```

---

## Big picture

The course looks at agents from two angles at once: **modeling** (what the LLM can do) and **systems** (the code you wrap around it).

A model on its own just maps text in to text out. What turns it into something that can actually do work is the layer around it, often called the **scaffold** or **harness**. That layer connects the model to tools, memory and a control loop.

```mermaid
flowchart LR
    U[User goal] --> H
    subgraph H[Scaffold / Harness]
        direction TB
        L[LLM] <--> T[Tools]
        L <--> M[Memory]
        L <--> C[Control loop]
    end
    H --> E[Environment]
    E -->|observations| H
```

> **My takeaway:** "Building an agent" is mostly building the harness. The model is one component.

---

## A short history of agents

The word comes from the Latin *agens*: "one who acts". The idea is much older than LLMs.

```mermaid
timeline
    title From actors to LLM agents
    1973 : Actor formalism by Hewitt, Bishop and Steiger
    1980 : Contract Net Protocol, agents negotiate tasks
    1986 : Minsky, Society of Mind
    1994-1995 : Maes on autonomous agents
              : Wooldridge and Jennings on agent properties
              : Russell and Norvig, sensors and actuators
    1998 : Sutton and Barto, agent environment loop
    2015 : DQN plays Atari
    2022 : MRKL, modular reasoning plus tools
         : ReAct in October
         : ChatGPT in November
    2023 : GPT-4 in March
         : BabyAGI and AutoGPT
```

**Classic definitions worth remembering**

| Source | An agent is... |
|---|---|
| Wooldridge and Jennings (1995) | Something with autonomy, social ability, reactivity and proactivity |
| Russell and Norvig (1995) | Anything that perceives its environment through sensors and acts on it through actuators |
| Sutton and Barto (1998) | The learner in a loop: observe state, take action, receive reward |
| Weng (2023), Sumers and Yao (2024) | An LLM plus planning, memory and tool use |

---

## Anatomy of an agent

Five components working in a loop. The agent **acts** on the environment and **observes** what happened.

```mermaid
flowchart TB
    LLM((LLM core))
    P[Planning and reasoning]
    M[Memory]
    T[Tools]
    E[Environment<br/>desktop, browser, mobile apps,<br/>games, databases]

    LLM <--> P
    LLM <--> M
    LLM <--> T
    LLM -->|act: tool calls, UI actions,<br/>replies to user| E
    E -->|observe: results, new state| LLM
```

- **Actions** can be tool calls, interactions with an interface, or responses to the user.
- **Environments** include operating systems, web browsers, mobile apps, games and databases.

---

## Reasoning and planning

For an agent, reasoning means **internal actions**: steps that update the agent's own state without touching the outside world.

Why it matters:
- **Generalization:** reasoning lets the agent adapt when the plan breaks. The slide example is a cooking agent that runs out of salt and decides soy sauce will work instead.
- **Alignment:** visible reasoning makes it easier to see why the agent did something.

### ReAct (Yao et al., 2022)

ReAct interleaves **Thought → Action → Observation** until the task is done.

```mermaid
sequenceDiagram
    participant A as Agent (LLM)
    participant Env as Tools / Environment
    A->>A: Thought: what do I need to find?
    A->>Env: Action: search[query]
    Env-->>A: Observation: results (or nothing useful)
    A->>A: Thought: that failed, try a different query
    A->>Env: Action: search[better query]
    Env-->>A: Observation: useful result
    A->>A: Thought: I have enough
    A->>A: Action: finish[answer]
```

How it compares:

| Approach | What it does | Weakness |
|---|---|---|
| Act only | Calls tools, no reasoning | Gets lost, can't recover from failed lookups |
| Reason only (CoT) | Thinks step by step, no tools | Hallucinates facts it can't check |
| **ReAct** | Thinks and acts in turns | Beats act-only and cuts CoT hallucination |

### Other reasoning patterns

| Pattern | Idea |
|---|---|
| **Self-Consistency** (Wang et al., 2023) | Sample many reasoning paths, take the answer most of them agree on |
| **Reflexion** (Shinn et al., 2023) | After a failure, the agent writes a verbal reflection and reuses it as a hint next time |
| **Multi-agent debate** (Du et al., 2023) | Several agents argue and refine each other's answers |
| **Orchestrator** (e.g. Magentic-One) | One lead agent plans and hands sub-tasks to specialist agents |

---

## Memory

Why agents need memory: the context window can't hold every event, and even when it can, the model struggles to attend to the right parts. **Generative Agents** (Park et al., 2023) is the reference example.

Memory types are borrowed from how human long-term memory is described:

```mermaid
flowchart LR
    M[Agent memory] --> EP[Episodic<br/>experiences]
    M --> SE[Semantic<br/>knowledge]
    M --> PR[Procedural<br/>skills]
```

| Type | Stores | How it's written | How it's read |
|---|---|---|---|
| Episodic | What happened | Append-only event stream | Retrieval by heuristic scores (recency, relevance, importance) |
| Semantic | Facts and knowledge | LLM reasons over events and extracts facts | Retrieval |
| Procedural | Skills | Saved as code | Embedding retrieval (e.g. Voyager) |

---

## Tools

Tools let the model reach beyond what it knows.

- **Toolformer:** the model learns which API to call, when, with what arguments, and how to use the result. Tools include a calculator, QA, search, translation and a calendar.
- **Gorilla** (Patil et al., 2023): connects LLMs to very large API collections.

Putting all the parts together gives the full agent skeleton: an LLM that reasons, reads and writes memory, calls tools, and loops against an environment.

---

## Compound AI systems

### The three layers of agent engineering

```mermaid
flowchart TB
    S[System<br/>architecture, components, control flow]
    D[Data<br/>examples, demonstrations, context]
    V[Evals<br/>tasks, metrics, graders]
    S --- D --- V --- S
```

This framing comes back through the whole course.

### Workflows vs agents

Based on the BAIR compound AI systems post (Zaharia et al., 2024):

```mermaid
flowchart LR
    subgraph W[Workflow: code decides the steps]
        direction TB
        w1[Step 1] --> w2[Step 2] --> w3[Step 3]
    end
    subgraph A[Agent: the LLM decides the steps]
        direction TB
        a1[LLM] -->|choose next action| a2[Tool]
        a2 -->|result| a1
    end
```

| | Workflow | Agent |
|---|---|---|
| Who picks the steps | Your code | The LLM |
| Examples | Agentless, AlphaCode 2 | SWE-agent |
| Strength | Predictable, cheaper | Flexible, handles open-ended tasks |

**AlphaCode 2** is a nice workflow example: fine-tuned LLMs sample up to a million candidate programs, then a code execution module filters and scores them.

### RAG in three stages

```mermaid
flowchart LR
    Q[Question] --> R[Retrieve<br/>search documents]
    R --> A[Augment<br/>add context to the prompt]
    A --> G[Generate<br/>answer from retrieved facts]
```

### Anatomy of a tool call

```mermaid
flowchart LR
    S[1. Select<br/>pick a tool from the<br/>schemas in context] --> A[2. Arguments<br/>fill typed fields]
    A --> V[3. Validate<br/>schema check or<br/>constrained decoding]
    V --> X[4. Execute<br/>run in a sandbox,<br/>result goes back to context]
```

Example: `read_file` with `{"path": "test.py"}`.

### Model Context Protocol (MCP)

MCP is a standard way to plug tools and data sources into any LLM app, so you write a tool server once and reuse it across clients. Covered in depth in Lecture 4. Docs: [modelcontextprotocol.io](https://modelcontextprotocol.io/).

---

## Key challenges

| Challenge | Core problem |
|---|---|
| **Reliability** | Small errors compound across many steps |
| **Training** | Rewards are sparse, horizons are long, rollouts are expensive |
| **Long horizon** | Context keeps growing and drifting |
| **Safety** | Finishing the task is not the same as behaving safely |
| **Evaluation** | Deciding what to measure and how |

### Reliability is more than accuracy

- **Consistency:** same task, same result across runs
- **Robustness:** small realistic changes to prompts or tools shouldn't break it
- **Predictable failures:** when it fails, can you see why and recover?

Princeton's HAL reliability dashboard shows a **capability-reliability gap**: agents that can solve a task often can't solve it every time.

### Safety and security examples from the lecture

- **Task completion vs safety compliance:** an agent can complete a task while breaking rules along the way.
- **Pop-up attacks** (Zhang, Yu and Yang, 2024): distracting pop-ups pulled agents off task with about an 87% attack success rate.
- **Privacy:** PrivacyLens (Shao et al., 2024) tests whether agents respect privacy norms in their actions.
- **Misalignment and sycophancy:** Anthropic's reward tampering research.
- **Multi-agent collusion:** agents working together in unintended ways.

---

## Key terms

| Term | My definition |
|---|---|
| Agent | An LLM in a loop that plans, uses tools and memory, and acts on an environment |
| Scaffold / harness | The code around the model that connects it to tools, memory and control flow |
| Compound AI system | A system built from several interacting parts (LLMs, retrievers, tools), not one model |
| Workflow | A fixed sequence of steps defined in code |
| ReAct | A loop of thought, action, observation |
| Reflexion | Learning from failures by writing reflections the agent reads next time |
| Episodic memory | A log of past experiences |
| Semantic memory | Extracted facts and knowledge |
| Procedural memory | Stored skills, often as code |
| MCP | An open protocol for connecting tools and data to LLM apps |
| Capability-reliability gap | The difference between "can do it once" and "does it every time" |

---

## Self-check

<details>
<summary>1. What is the difference between a workflow and an agent?</summary>

In a workflow, your code decides the sequence of steps. In an agent, the LLM decides which step to take next based on what it observes.
</details>

<details>
<summary>2. Why does ReAct beat chain of thought alone on knowledge tasks?</summary>

CoT can only use what the model already knows, so it hallucinates. ReAct can look things up and check facts through actions, then reason over real observations.
</details>

<details>
<summary>3. Name the three memory types and one way each is read.</summary>

Episodic (retrieval by recency, relevance, importance), semantic (retrieval of extracted facts), procedural (embedding retrieval of saved skills).
</details>

<details>
<summary>4. What are the four steps of a tool call?</summary>

Select the tool, fill the arguments, validate against the schema, execute in a sandbox and return the result to context.
</details>

<details>
<summary>5. Why is reliability harder for agents than for single LLM calls?</summary>

Agents take many steps, and each step can introduce an error. Errors compound, so a small per-step failure rate becomes a large task failure rate.
</details>

---

## Mini build

**Build a ReAct loop from scratch, no frameworks.** See [`react_loop.py`](./react_loop.py).

It uses a fake "LLM" policy and two tools (a calculator and a tiny knowledge base) so you can run it with no API key and see the Thought, Action, Observation cycle. Swap `fake_llm` for a real API call when you're ready.

```bash
python react_loop.py
```

**Stretch goals**
- Replace the fake model with a real chat completion call
- Add a `max_steps` stop rule and log every step to a JSON trace file
- Add a Reflexion step: after a failure, save a one-line lesson and include it in the next run's prompt

---

[← Back to course home](../README.md) · [Next: LLMs for Builders →](../LLMs%20for%20Builders)
