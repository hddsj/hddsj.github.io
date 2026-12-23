
---
title: "My Deep Research Agent"
date: 2026-12-22
draft: false
description: "A LangGraph-based autonomous research system integrating multi-agent orchestration, hybrid retrieval, adaptive routing, research memory, and MCP."
tags:
  - LangGraph
  - Multi-Agent
  - RAG
  - MCP
  - Python
  - LLM
showToc: true
TocOpen: true
---

**A LangGraph-based Autonomous Deep Research System**

An extensible multi-agent research system that decomposes complex research questions, conducts parallel retrieval across local knowledge bases and the web, compresses context, generates structured reports, and evaluates report quality.

[GitHub Repository](https://github.com/hddsj/my_open_deep_research)

<!--more-->

## Situation

A simple single-turn RAG setup quickly runs out of steam on complex research questions: one retrieval pass rarely surfaces everything needed, and there's no mechanism to judge whether the results are actually good enough or whether the query should be reformulated and retried. The question I wanted to explore: can multi-agent collaboration combined with retrieval-augmented techniques produce a system that genuinely handles complex research tasks, rather than a single "query once, answer once" loop?

## Target

The goal was an autonomous research system that, given a research question, could handle:

- **Multi-Agent Orchestration:** Supervisor–Researcher collaboration for task decomposition and parallel research.
- **Hybrid Retrieval:** Dense vector retrieval and BM25-based keyword retrieval.
- **Adaptive RAG:** Dynamic research iteration budgets based on query complexity.
- **Corrective RAG:** Retrieval quality assessment, query rewriting, and retry.
- **Research Memory:** Storage and retrieval of historical research context.
- **MCP Integration:** Exposing local knowledge retrieval as an MCP service.

The end output is a structured research report with source citations — not a paragraph of unsupported text.

## Action

### 1. System Architecture

The system adopts a three-layer LangGraph orchestration structure:

1. Main Workflow: Manages the overall research lifecycle.
2. Supervisor: Decomposes research tasks, dispatches research units, and aggregates results.
3. Researcher: Performs retrieval, evidence processing, and research synthesis.

**Main Workflow**

The main workflow includes:

- Query clarification
- Research outline generation
- Research brief construction
- Multi-agent research
- Final report generation
- Report quality evaluation using LLM-as-Judge

LangGraph `interrupt()` enables Human-in-the-Loop review, allowing users to confirm or modify the research outline before execution.

**Supervisor–Researcher Collaboration**

The Supervisor dispatches research tasks through the `ConductResearch` tool.

Multiple Researcher tasks are executed concurrently using `asyncio.gather`.

Each Researcher performs retrieval and information processing, then returns its findings to the Supervisor for further orchestration.

### 2. Hybrid Retrieval

The local knowledge base adopts a dual-retrieval architecture combining dense vector search and BM25.

**Retrieval Pipeline**

1. PDF parsing with PyMuPDF.
2. Semantic chunking with length-based fallback.
3. Parent-Child indexing, using approximately 2,000-character parent chunks and 512-character child chunks.
4. Dual retrieval with ChromaDB and BM25.
5. Reciprocal Rank Fusion (RRF).
6. Parent document retrieval using `parent_id`.
7. Cross-Encoder reranking with `BAAI/bge-reranker-base`.

RRF is used instead of direct score weighting because vector distances and BM25 scores have different numerical scales.

The Parent-Child design separates retrieval granularity from context granularity: child chunks improve matching precision, while parent chunks provide broader context.

### 3. Adaptive and Corrective RAG

**Adaptive RAG**

Research iteration budgets are determined by query complexity:

- Simple: 2 iterations
- Medium: 3 iterations
- Complex: 4 iterations

The initial classification also recommends a data source, and the result is cached in the graph state.

**Corrective RAG**

The system evaluates the relevance of retrieved observations.

When the proportion of irrelevant results exceeds 50%, it rewrites the query and retries retrieval once.

The current relevance assessment still relies on keyword counting in free-form LLM outputs. Structured output is planned as a more reliable alternative.

### 4. Adaptive Source Routing

The project implements a LinUCB-based Contextual Bandit to select among three retrieval actions:

- Local knowledge base
- Web search
- Both sources

The context vector uses features including query complexity, local keyword matching, and normalized query length.

LLM-based routing is used during the initial cold-start stage, followed by LinUCB-based action selection.

The reward feedback path currently has a state-propagation issue across LangGraph subgraphs. Effective policy learning has therefore not yet been verified.

### 5. Research Memory and MCP

**Research Memory**

The system implements cross-research memory mechanisms, including:

- Historical research storage
- LLM-based memory merging
- Hierarchical summarization
- Time-decayed memory ranking

**MCP Integration**

FastMCP exposes local knowledge retrieval as an independent MCP service over Streamable HTTP.

The system supports two modes:

- Direct: In-process tool invocation
- MCP: Invocation through an independent MCP service

Both modes maintain consistent tool names, descriptions, and parameter schemas.

The system raises an explicit error when the MCP service is unavailable rather than silently falling back to Direct mode.

### 6. Engineering Practices

A major engineering focus of this project is identifying silent failures in complex agent workflows.

Several issues have been investigated, fixed, and covered by targeted tests:

- Corrective RAG retries using the original query instead of the rewritten query.
- Inconsistency between BM25 cache and ChromaDB index state.
- Stale ChromaDB collection references after index rebuilding.
- Inconsistent LangGraph Command routing and static edge declarations.
- Parent documents occupying BM25 candidate slots intended for child chunks.

Pytest-based tests are used to verify the expected behavior and prevent regressions.

## Result

### Technology Stack

| Category | Technologies |
|---|---|
| Agent Framework | LangGraph |
| LLM | DeepSeek / OpenAI / Anthropic / Google |
| Vector Database | ChromaDB |
| Embedding | BAAI/bge-small-zh-v1.5 |
| Keyword Retrieval | BM25, jieba |
| Reranking | BAAI/bge-reranker-base |
| Contextual Bandit | LinUCB, NumPy |
| Tool Protocol | MCP, FastMCP |
| Backend | FastAPI, SSE |
| Deployment | Docker, Docker Compose |
| Testing | pytest |

### Current Limitations and Future Work

Several areas remain under development:

- Completing the LinUCB reward feedback path and validating adaptive routing.
- Building a manually reviewed retrieval benchmark to compare dense retrieval, BM25, RRF, and reranking.
- Replacing free-form Corrective RAG evaluation with structured outputs.
- Improving research memory deduplication, updating, and retrieval.
- Optimizing concurrent local retrieval and performance.
- Adding automated testing and CI workflows.

A complete labeled retrieval benchmark is not yet available, so no quantitative retrieval improvement is claimed at this stage.

### Lessons Learned

The biggest lesson from this project: the most dangerous failures in a complex agent system aren't the ones that throw an error — they're the ones where the pipeline completes successfully but some step quietly didn't do what it was supposed to, like a rewritten query that never actually gets used, or a cache that silently drifts out of sync with the index. These silent failures are more dangerous than explicit errors precisely because everything looks fine on the surface. The fix was to turn every suspicion into an assertable pytest case rather than eyeballing logs — which shifted how I think about testing, from "does the feature work" to "is the feature actually taking effect."

### Project Links

- [GitHub Repository](https://github.com/hddsj/my_open_deep_research)
- [README](https://github.com/hddsj/my_open_deep_research#readme)
- [Development Roadmap](https://github.com/hddsj/my_open_deep_research/blob/main/ROADMAP.md)
