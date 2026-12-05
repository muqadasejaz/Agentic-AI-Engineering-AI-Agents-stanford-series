# Agentic AI - Engineering AI Agents 

### Notes, mind maps and diagrams for Stanford CS329Z (Autumn 2026)

If you build with LLMs every day and want to understand how real agent systems are engineered (not just prompted), Stanford's new **CS329Z: Engineering AI Agents** is one of the best free paths out there. It treats agents as an engineering discipline: the system, the data, and the evals.

This repo is my study log for the course. Every lecture gets its own folder with:

- Clean notes written in my own words
- A mind map of the whole lecture
- Diagrams for the key ideas (architectures, pipelines, loops)
- Key terms, a self-check quiz, and a small build idea
- Links to the video, slides and readings

**Playlist:** [Stanford CS329Z Engineering AI Agents | Autumn 2026](https://www.youtube.com/playlist?list=PLPRcF5HR02_U)
**Course site:** [cs329z.stanford.edu](https://cs329z.stanford.edu/)
**Instructors:** Diyi Yang, Michael Ryan, John Yang

---

## Course map

```mermaid
mindmap
  root((Engineering AI Agents))
    Foundations
      What are agentic systems
      LLMs for builders
    Building blocks
      RAG
      Tool use and MCP
      Frameworks
      Design patterns
    Memory and multi-agent
      Memory architectures
      Multi-agent systems
    Optimization and data
      Prompt and weight optimization
      Data for agents
      Data quality
    Evaluation
      Benchmark design
      LLM as judge
      Terminal-Bench and SWE-bench
    Safety and applications
      Guardrails
      Coding agents
      Proactive agents
```

---

## Lectures

| Lecture | Topic | Video | Slides | Notes |
|---|---|---|---|---|
| 1 | What Are Agentic Systems | [Watch](https://youtu.be/DGI4vucR71w) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) | [Notes](https://github.com/muqadasejaz/Agentic-AI-Engineering-AI-Agents-stanford-series-/tree/main/What%20are%20Agentic%20Systems) |
| 2 | LLMs for Builders | [Watch](https://youtu.be/Vr1NzH8bT44) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf) | [Notes](https://github.com/muqadasejaz/Agentic-AI-Engineering-AI-Agents-stanford-series-/blob/main/Retrieval-Augmented%20Generation%20(RAG)/readme.md) |
| 3 | Retrieval-Augmented Generation (RAG) | [Watch](https://youtu.be/psLc-46GqY0) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) | [Notes](./Retrieval-Augmented%20Generation%20%28RAG%29) |
| 4 | Tool Use and Function Calling | [Watch](https://youtu.be/s0S38lz6O7M) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) | Coming soon |
| 5 | Frameworks and Agent Design | [Watch](https://youtu.be/q0Q-Hy8TTps) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) | Coming soon |
| 6 | Agent Design Patterns and Scaffolds | [Watch](https://youtu.be/JC_pLC5EX_w) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) | Coming soon |
| 7 | Agent Memory Architectures | [Watch](https://youtu.be/qh5tP6PBZ6U) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf) | Coming soon |
| 8 | Multi-Agent Systems | [Watch](https://youtu.be/TlX_ft_PQIM) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) | Coming soon |
| 9 | Optimization | [Watch](https://youtu.be/e_m99aR7_3Q) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf) | Coming soon |
| 10 | Terminal-Bench (Guest Lecture) | [Watch](https://youtu.be/7GW-9ug2nvw) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf) | Coming soon |
| 11 | Data for Agentic Systems | [Watch](https://youtu.be/HbgZFwWj4vY) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) | Coming soon |
| 12 | Data Selection and Quality | [Watch](https://youtu.be/y2cwbmOy12U) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf) | Coming soon |
| 13 | Evaluation Fundamentals and Benchmark Design | [Watch](https://youtu.be/_iVIugwpiUI) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) | Coming soon |
| 14 | Fireside Chat with Andrew Ng | [Watch](https://youtu.be/aDHf1r6ZZRA) | - | Coming soon |
| 15 | LLM-as-Judge and Evaluation Infrastructure | [Watch](https://youtu.be/J61-q-mk9y0) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) | Coming soon |
| 16 | SWE-bench (Guest Lecture) | [Watch](https://youtu.be/heiGKFgvJvk) | - | Coming soon |
| 17 | Agent Safety and Guardrails | [Watch](https://youtu.be/svGRZtwuUs4) | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) | Coming soon |
| 18 | Coding and Software Agents | Not posted yet | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) | Coming soon |
| 19 | Proactive Agents | Not posted yet | [PDF](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf) | Coming soon |

---

## Suggested plan (2 lectures per week, about 10 weeks)

Rule: don't binge. Watch, write notes, build one small thing, then move on.

| Week | Lectures | Theme |
|---|---|---|
| 1 | What Are Agentic Systems, LLMs for Builders | Foundations |
| 2 | RAG, Tool Use and Function Calling | Core building blocks |
| 3 | Frameworks and Agent Design, Design Patterns and Scaffolds | How agents are put together |
| 4 | Memory Architectures, Multi-Agent Systems | State and coordination |
| 5 | Optimization, Terminal-Bench | Making agents better |
| 6 | Data for Agentic Systems, Data Selection and Quality | The data layer |
| 7 | Evaluation Fundamentals, Fireside Chat with Andrew Ng | Measuring agents |
| 8 | LLM-as-Judge, SWE-bench | Eval infrastructure |
| 9 | Agent Safety and Guardrails, Coding and Software Agents | Shipping safely |
| 10 | Proactive Agents + your own project | Putting it all together |

---

## How I use each lecture

1. **Watch** the lecture with no multitasking
2. **Write 7 to 10 bullets** in your own words
3. **Look at the mind map** and check what you missed
4. **Quiz yourself** with the self-check questions (or ask an LLM to quiz you)
5. **Build one tiny thing** in 30 to 90 minutes
6. **Share something small** (optional): a LinkedIn post, a Kaggle notebook, a mini repo

This is how you go from "I watched it" to "I can build it".

---

## Prerequisites

You don't need to be perfect. You need basic comfort with these.

**1. Python**
Functions, classes, JSON, calling HTTP APIs, working in notebooks, basic debugging.
- [Kaggle Learn: Python](https://www.kaggle.com/learn/python)
- [Official Python tutorial](https://docs.python.org/3/tutorial/)

**2. Math essentials**
Vectors, dot product, cosine similarity, basic probability, cross entropy.
- [3Blue1Brown Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [StatQuest](https://www.youtube.com/@statquest)

**3. NLP and LLM basics**
Tokens, embeddings, attention at a high level, what pretraining and fine-tuning mean. The course expects roughly CS224N level.
- [Stanford CS224N](https://web.stanford.edu/class/cs224n/)
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)

**4. Working with LLM APIs**
Chat completions, system prompts, structured outputs (JSON), and function calling with at least one provider.

Minimum practice before Lecture 1: write a script that sends a question to an LLM API, asks for a JSON answer, and parses it.

---

## Build ideas as you go

| After | Build |
|---|---|
| Lectures 1 to 3 | A ReAct loop from scratch, a sampling playground, a hybrid BM25 + embedding retriever |
| Lectures 4 to 6 | A tool-calling agent with 3 tools, then the same agent in a framework, then compare |
| Lectures 7 and 8 | Add long-term memory to your agent, then split it into a planner + worker pair |
| Lectures 9 to 12 | Collect traces from your agent and turn them into a small eval set |
| Lectures 13 to 16 | Write 20 test tasks, grade with code and an LLM judge, compare two models |
| Lectures 17 to 19 | Red-team your agent with prompt injection and add a guardrail |

---

## Note template (copy for every lecture)

```markdown
## Lecture X: Title
Date:

What I learned (10 bullets):
Key terms (with my own definitions):
Confusions (questions I still have):
```

---

## Repo structure

```
Agentic-AI-Engineering-AI-Agents/
├── README.md
├── What Are Agentic Systems/
│   ├── README.md          # notes, mind map, diagrams
│   └── react_loop.py      # mini build
├── LLMs for Builders/
│   ├── README.md
│   └── sampling_playground.py
├── Retrieval-Augmented Generation (RAG)/
│   ├── README.md
│   └── hybrid_retriever.py
└── ... one folder per lecture
```

Diagrams are written in [Mermaid](https://mermaid.js.org/), so GitHub renders them right inside the README files.

---

## Credits

- **Stanford University** for making CS329Z public
- **Diyi Yang, Michael Ryan and John Yang** for the curriculum and teaching
- All slide content belongs to the course staff. These notes are my own summaries for learning.

If this helps you, give the repo a star and follow along as I add the rest of the lectures.
