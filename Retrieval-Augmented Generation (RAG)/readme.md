# Retrieval-Augmented Generation (RAG)

**Lecture 3 · Building Blocks: how the RAG pipeline is built, what to index, how to search it, and where it breaks**

| | |
|---|---|
| Video | [Watch on YouTube](https://youtu.be/psLc-46GqY0) |
| Slides | [lecture03.pdf](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) |
| Readings | [RAG (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401) · [Dense Passage Retrieval (Karpukhin et al., 2020)](https://arxiv.org/abs/2004.04906) · [ColBERT (Khattab & Zaharia, 2020)](https://arxiv.org/abs/2004.12832) |

---

## Contents

- [Mind map](#mind-map)
- [Why retrieval](#why-retrieval)
- [Retriever-reader and the origins of RAG](#retriever-reader-and-the-origins-of-rag)
- [The RAG pipeline end to end](#the-rag-pipeline-end-to-end)
- [Embeddings and chunking](#embeddings-and-chunking)
- [Smarter indexing](#smarter-indexing)
- [Vector search](#vector-search)
- [Retriever families](#retriever-families)
- [Evaluating retrieval](#evaluating-retrieval)
- [Hybrid search and reranking](#hybrid-search-and-reranking)
- [Agentic RAG](#agentic-rag)
- [Failure modes](#failure-modes)
- [Course project overview](#course-project-overview)
- [Key terms](#key-terms)
- [Self-check](#self-check)
- [Mini build](#mini-build)

---

## Mind map

```mermaid
mindmap
  root((RAG))
    Why retrieval
      Grounded answers
      Easy to update
      Citations
    Origins
      DrQA retriever reader
      REALM and DPR
      RAG Sequence and RAG Token
    Indexing
      Embeddings
      Chunking
      Contextual retrieval
      Late chunking
      RAPTOR
      GraphRAG
    Search
      Exact search
      IVF
      PQ
      HNSW
    Retrievers
      BM25 sparse
      DPR dense
      ColBERT late interaction
      Cross-encoder rerank
      Hybrid with RRF
    Metrics
      Hit at k
      Recall at k
      MRR
      nDCG
    Agentic RAG
      Self-RAG
      CRAG
      Search-R1
    Failure modes
      Retrieval side
      Reader side
      Loop side
```

---

## Why retrieval

Running example from the lecture: **"Which office hour is least crowded?"**

- An LLM alone has to guess.
- An LLM that first retrieves the office-hours queue log can give a grounded answer.

```mermaid
flowchart LR
    subgraph Without retrieval
        Q1[Question] --> L1[LLM] --> A1[Guess]
    end
    subgraph With retrieval
        Q2[Question] --> R[Retriever] --> D[Queue log]
        D --> L2[LLM]
        Q2 --> L2
        L2 --> A2[Grounded answer + citation]
    end
```

**Why it helps**
- Brings in relevant content **just in time**
- **Easy to update**: change the documents, not the model
- **Citations** let humans check the answer

---

## Retriever-reader and the origins of RAG

**DrQA** (Chen et al., 2017) set up the classic pattern for open-domain QA over Wikipedia: a TF-IDF retriever feeds a neural reader.

```mermaid
flowchart LR
    Q[Question Q] --> F["Retriever f(D, Q)"]
    D[(Document collection D)] --> F
    F -->|top-K passages, e.g. K=100| G["Reader g(Q, passages)"]
    Q --> G
    G --> A[Answer]
```

The reader can be a model trained on SQuAD-style data or, today, a zero-shot LLM.

### The RAG model (Lewis et al., 2020)

RAG combines a learned retriever with a generator and trains them together.

- **Retriever** `p(z | x)`: returns top-K passages z for input x. Uses **DPR**: BERT encodes query and passages, score = dot product, top-k found with Maximum Inner Product Search (MIPS).
- **Generator** `p(y | x, z)`: BART writes the answer from the query concatenated with a passage.
- **Marginalize** over the retrieved passages:

```
p(y | x) ≈ Σ over top-K z of  p(z | x) · p(y | x, z)
```

Training minimizes the negative log of that marginal likelihood.

| Variant | How passages are used |
|---|---|
| **RAG-Sequence** | One passage supports the whole answer |
| **RAG-Token** | Can switch passages for each generated token |

---

## The RAG pipeline end to end

```mermaid
flowchart LR
    subgraph Offline indexing
        DOC[Documents] --> CH[Chunk]
        CH --> EMB[Embed]
        EMB --> IDX[(Vector index<br/>+ BM25 index)]
    end
    subgraph Online query
        Q[User query] --> QE[Embed query]
        QE --> RET[Retrieve top-k]
        IDX --> RET
        RET --> RR[Rerank]
        RR --> AUG[Augment prompt]
        AUG --> GEN[LLM generates answer]
    end
```

---

## Embeddings and chunking

### Types of embeddings

| Type | Examples |
|---|---|
| Static word | word2vec, GloVe |
| Contextual | BERT, RoBERTa |
| Passage / sentence | Sentence-BERT, DPR, E5 |
| Multimodal | CLIP |
| Graph | node2vec, GNNs |

Retrieval needs **one fixed-size vector per chunk** and a similarity metric (cosine or inner product).

### Chunking strategies

| Strategy | How | Watch out for |
|---|---|---|
| **Fixed-size** | ~100 to 500 tokens, 10 to 20% overlap | Too small loses context, too large blends topics |
| **Semantic** | Split on sentences or sections | Uneven chunk sizes |
| **Context-enriched** | Add metadata or summaries to each chunk | Extra preprocessing |
| **AI-driven** | Let a model decide boundaries | Cost |

The lecture's grading-policy example: a 50-token fixed split cuts a key sentence in half, overlap duplicates text, and a **heading-based split keeps the related rules together**.

---

## Smarter indexing

### Contextual retrieval (Anthropic)

Problem: a chunk like *"Revenue grew 3% over the previous quarter"* means nothing alone. Which company? Which quarter?

Fix: an LLM reads the whole document and writes a short context line for each chunk before embedding.

```mermaid
flowchart LR
    DOC[Full document] --> LLM[LLM writes situating context]
    C[Chunk] --> LLM
    LLM --> CC["Context + chunk<br/>'From ACME's Q2 filing; Q1 revenue was X. Revenue grew 3%...'"]
    CC --> E[Embeddings index]
    CC --> B[BM25 index]
    E --> M[Merge results]
    B --> M
```

### Late chunking (Günther et al., 2024)

Embed the **whole document** with a long-context encoder first, then average the token vectors inside each chunk's span. Every chunk vector "knows" about the rest of the document. No LLM calls, no extra tokens.

```mermaid
flowchart LR
    D[Whole document] --> ENC[Long-context encoder]
    ENC --> TV[Token vectors]
    TV --> P1[Mean-pool span 1 → chunk 1 vector]
    TV --> P2[Mean-pool span 2 → chunk 2 vector]
    TV --> P3[Mean-pool span 3 → chunk 3 vector]
```

### RAPTOR: a tree of summaries

Build bottom-up: embed chunks, cluster them, summarize each cluster, repeat.

```mermaid
flowchart BT
    c1[Chunk] --> s1[Cluster summary]
    c2[Chunk] --> s1
    c3[Chunk] --> s2[Cluster summary]
    c4[Chunk] --> s2
    s1 --> root[Top-level summary]
    s2 --> root
```

- **Detail questions** match the leaves
- **Big-picture questions** match higher nodes

### GraphRAG (Edge et al., 2024)

An LLM builds a knowledge graph from the corpus, detects communities, and summarizes them. Good for **query-focused summarization** across a whole collection ("What are the main themes?").

---

## Vector search

Exact search compares the query to every vector: **O(N · d)** per query. Fine for thousands, too slow for millions.

**Approximate nearest neighbor (ANN)** trades a little recall for a lot of speed:

| Method | Idea |
|---|---|
| **IVF** | Cluster the vectors, only search clusters near the query |
| **PQ** | Compress vectors into short codes |
| **HNSW** | Multi-layer proximity graph, greedy descent, about log N hops, high recall |

```mermaid
flowchart TB
    subgraph L2[Layer 2: few nodes, long jumps]
        a2((A)) --- d2((D))
    end
    subgraph L1[Layer 1: more nodes]
        a1((A)) --- b1((B)) --- d1((D))
    end
    subgraph L0[Layer 0: all nodes, short links]
        a0((A)) --- b0((B)) --- c0((C)) --- d0((D)) --- e0((E))
    end
    a2 -.-> a1 -.-> a0
    d2 -.-> d1 -.-> d0
```

Search starts at the top layer, jumps toward the query greedily, then drops down a layer and repeats.

---

## Retriever families

```mermaid
flowchart LR
    R[Retrievers] --> S[Word overlap<br/>BM25]
    R --> D[Dense vectors<br/>DPR, sentence embeddings]
    R --> L[Late interaction<br/>ColBERT]
```

### BM25 (sparse)

Score a document by summing over query terms: **IDF weight × saturated term frequency**, normalized by document length.

```
score(D, Q) = Σ IDF(q) · f(q,D)·(k1+1) / ( f(q,D) + k1·(1 - b + b·|D|/avgdl) )

IDF(q) = ln( (N - n + 0.5) / (n + 0.5) )
```

- `k1` controls how fast term frequency saturates (the 10th mention adds less than the 2nd)
- `b` controls length normalization
- `N` = number of documents, `n` = documents containing the term

Still widely used, and still a strong baseline.

### DPR (dense)

Two BERT encoders, one for questions and one for passages. Trained with **contrastive loss, in-batch negatives and BM25 hard negatives**.

- Beat BM25 on 4 of 5 datasets for top-20 and top-100 accuracy
- About **1,000 QA pairs** were enough to beat BM25
- Also beat ORQA and REALM end to end

### ColBERT (late interaction)

Keep **one vector per token**. Encode query and document separately, then score with **MaxSim**: for each query token, take the best-matching document token, and sum.

```mermaid
flowchart LR
    Q[Query tokens q1 q2 q3] --> EQ[Encoder]
    D[Doc tokens d1 ... dn] --> ED[Encoder]
    EQ --> MS{"MaxSim:<br/>for each q, max dot with any d"}
    ED --> MS
    MS --> SUM[Sum → score]
```

---

## Evaluating retrieval

| Metric | Question it answers |
|---|---|
| **Hit@k** | Did at least one relevant passage show up in the top k? (Failed@k = 1 − Hit@k) |
| **Recall@k** | What fraction of all relevant passages are in the top k? |
| **MRR@k** | How high is the first relevant passage? (mean of 1/rank, 0 if not in top k) |
| **nDCG@k** | Are the most relevant passages ranked highest? (gains discounted by log2(rank + 1)) |

---

## Hybrid search and reranking

### Why hybrid

- **BM25 misses paraphrases** ("car" vs "automobile")
- **Dense retrieval misses rare literals** (error codes, product IDs)

So run both and fuse the ranked lists with **Reciprocal Rank Fusion**:

```
RRF(d) = Σ over retrievers of 1 / (k + rank(d)),   k = 60
```

RRF only uses ranks, so it needs no score calibration or per-corpus tuning.

### Bi-encoders vs cross-encoders

```mermaid
flowchart TB
    subgraph BI[Bi-encoder: fast, for retrieval]
        q1[Query] --> e1[Encoder] --> v1[vector]
        p1[Passage] --> e2[Encoder] --> v2[vector]
        v1 --> dot[dot product]
        v2 --> dot
    end
    subgraph CR[Cross-encoder: accurate, for reranking]
        qp[Query + Passage together] --> e3[Encoder with full attention] --> s[relevance score]
    end
```

The usual recipe: **retrieve a wide shortlist cheaply, then rerank it with a cross-encoder.**

### Speed vs accuracy

| Method | Rough latency | Good at | Breaks on |
|---|---|---|---|
| BM25 | ~62 ms | Exact terms | Paraphrases |
| DPR | Tens of ms | Semantic match at scale | Rare literals, needs labeled pairs |
| ColBERT | ~458 ms end to end | Token-level evidence at scale | Big index (stores tokens, not docs) |
| Cross-encoder (BERT-base) | ~10.7 s per 1,000 passages | Accuracy on a shortlist | Can't scan a whole corpus |

*Latencies from Khattab & Zaharia on MS MARCO; DPR measured on different hardware.*

---

## Agentic RAG

Standard RAG answers one question in one shot. It doesn't decide **whether** to retrieve, **what** to search for, or **when** to stop. An agent does.

```mermaid
flowchart TB
    Q[Question] --> D1{Need to retrieve?}
    D1 -->|No| ANS[Answer directly]
    D1 -->|Yes| D2[Write a search query]
    D2 --> RET[Retrieve]
    RET --> D3{Results good enough?}
    D3 -->|No| D2
    D3 -->|Yes| GEN[Generate answer with citations]
```

| System | Idea |
|---|---|
| **Self-RAG** (Asai et al., 2024) | The model learns to decide when to retrieve, critique what it got, and generate |
| **CRAG** (Yan et al., 2024) | A critic grades retrieved docs and triggers different actions based on confidence |
| **Search-R1** (Jin et al., 2025) | Reinforcement learning trains the model to reason with multi-turn search |

---

## Failure modes

```mermaid
mindmap
  root((Where RAG breaks))
    Retrieval side
      Recall ceiling
      Stale index
      Permission leaks
    Reader side
      Lost in the middle
      Position bias
      Distracting look-alikes
      Conflicting sources
    Loop side
      Compounding errors
      No stopping rule
      Prompt injection in retrieved text
```

| Where | Failure | What it means |
|---|---|---|
| Retrieval | **Recall ceiling** | If the evidence isn't retrieved, nothing downstream can fix it |
| Retrieval | **Stale index** | Embeddings weren't updated after docs changed |
| Retrieval | **Permission leaks** | Retrieving content the user shouldn't see |
| Reader | **Lost in the middle** | Models pay less attention to the middle of long context |
| Reader | **Distraction** | Similar but irrelevant passages pull the answer off |
| Reader | **Source conflicts** | Two passages disagree |
| Loop | **Compounding errors** | An early bad query derails the rest |
| Loop | **No stopping rule** | The agent keeps searching forever |
| Loop | **Prompt injection** | Retrieved text contains instructions that steer the agent |

---

## Course project overview

The lecture also kicked off the course project: **design, build and evaluate your own agentic system**.

**Pick a topic by defining:** the agent's task, the research question, data or APIs, frameworks, and an evaluation plan.

**Focus areas:** retrieval, tool use, memory, multi-agent systems, optimization, agent data, safety.

**Evaluate rigorously:** define tasks, data and success criteria early. Use code graders, LLM-as-judge, human ratings, or a mix. Report many tasks, baselines and failure analysis.

**Example project ideas:** syllabus-to-calendar agent, course schedule optimizer, paper discovery agent, campus event recommender, codebase-specific coding agent, failure analysis of an existing agent.

**Tips:** start early, get your data first, ask a well-defined question, make the results teach something, and visualize well. Teams of 1 to 3.

---

## Key terms

| Term | My definition |
|---|---|
| RAG | Retrieve relevant text, add it to the prompt, generate a grounded answer |
| Chunking | Splitting documents into pieces small enough to embed and retrieve |
| Contextual retrieval | Adding an LLM-written context line to each chunk before indexing |
| Late chunking | Embed the whole doc first, then pool token vectors per chunk |
| RAPTOR | Tree of recursive cluster summaries for multi-level retrieval |
| ANN | Approximate nearest neighbor search, fast with slightly lower recall |
| HNSW | Layered graph index for ANN search |
| BM25 | Classic keyword ranking with IDF and term-frequency saturation |
| DPR | Dense retriever with separate query and passage encoders |
| ColBERT | Token-level embeddings scored with MaxSim |
| Cross-encoder | Scores query and passage together, accurate but slow |
| RRF | Rank fusion that sums 1/(k + rank) across retrievers |
| Agentic RAG | An agent decides when and what to retrieve, and when to stop |

---

## Self-check

<details>
<summary>1. When would BM25 beat a dense retriever?</summary>

When the query depends on exact rare strings like error codes, product IDs or names. Dense embeddings blur those; BM25 matches them exactly.
</details>

<details>
<summary>2. Why use a cross-encoder only for reranking?</summary>

It has to run the model on every query-passage pair, so it's far too slow to scan a whole corpus. On a shortlist of 50 to 100 passages it's affordable and much more accurate.
</details>

<details>
<summary>3. What problem does contextual retrieval solve?</summary>

Chunks lose meaning when cut from their document ("revenue grew 3%" for which company?). Adding a short situating context makes them retrievable for the right queries.
</details>

<details>
<summary>4. Why does RRF need no tuning?</summary>

It only uses rank positions, not raw scores, so you don't have to calibrate BM25 scores against cosine similarities.
</details>

<details>
<summary>5. What is the "recall ceiling"?</summary>

If the retriever never returns the needed evidence, the generator can't produce a correct grounded answer no matter how good it is. Retrieval recall caps the whole system.
</details>

---

[← Previous: LLMs for Builders](../LLMs%20for%20Builders) · [Back to course home](../README.md)
