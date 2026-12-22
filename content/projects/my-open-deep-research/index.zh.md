
---
title: "My Deep Research Agent"
date: 2026-12-22
draft: false
description: "基于 LangGraph 的自主深度研究系统，集成多智能体编排、Hybrid RAG、自适应路由、研究记忆与 MCP。"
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

# My Deep Research Agent

**基于 LangGraph 的自主深度研究系统**

一个面向复杂研究问题的多智能体系统。用户输入研究问题后，系统可以完成任务拆解、并行检索、本地知识库与 Web 信息整合、上下文压缩、报告生成及质量自评，最终输出带来源引用的结构化研究报告。

[GitHub Repository](https://github.com/hddsj/my_open_deep_research)

## 1. Project Overview

本项目旨在探索如何利用多智能体协作与检索增强技术，构建具备复杂任务处理能力的自主研究系统。

与简单的单轮 RAG 问答不同，系统将研究过程拆分为多个阶段，并通过 LangGraph 管理不同 Agent 之间的状态与执行流程。

核心能力包括：

- **Multi-Agent Orchestration:** 基于 Supervisor–Researcher 模式组织多智能体研究任务。
- **Hybrid Retrieval:** 结合向量检索与 BM25，实现本地知识库的混合召回。
- **Adaptive RAG:** 根据查询复杂度动态分配研究迭代预算。
- **Corrective RAG:** 评估检索结果质量，并在必要时进行查询改写与重新检索。
- **Research Memory:** 存储历史研究结果，支持后续任务中的记忆检索与整合。
- **MCP Integration:** 将本地知识库检索能力封装为 MCP 服务。

## 2. System Architecture

系统采用三层 LangGraph 图编排结构：

1. Main Workflow：负责研究任务的整体生命周期。
2. Supervisor：负责研究任务拆解、研究单元分配与结果汇总。
3. Researcher：负责具体研究任务的检索、信息处理与结果整理。

### Main Workflow

用户提交研究问题后，主流程依次执行：

- 问题澄清（Clarification）
- 研究大纲生成（Outline Generation）
- 研究纲要构建（Research Brief）
- 多智能体研究（Supervisor Subgraph）
- 最终报告生成（Final Report Generation）
- 报告质量评估（LLM-as-Judge）

其中，研究大纲确认通过 LangGraph `interrupt()` 实现 Human-in-the-Loop，允许用户在正式研究前确认或修改研究大纲。

### Supervisor–Researcher Collaboration

Supervisor 根据研究纲要调用 `ConductResearch` 工具，将任务分配给多个 Researcher。

多个研究任务通过 `asyncio.gather` 并发执行。

Researcher 完成检索与信息整理后，将研究结果返回 Supervisor，由其决定是否继续分配任务或结束研究。

### Researcher Workflow

Researcher 在执行过程中：

- 根据查询复杂度决定搜索迭代预算；
- 根据查询特征选择本地知识库、Web 或双路检索；
- 对搜索结果进行上下文压缩；
- 评估检索结果相关性；
- 在检索质量不满足要求时改写查询并重试；
- 整合研究结果并更新研究记忆。

## 3. Hybrid Retrieval

本地知识库采用向量检索与 BM25 的双路混合召回架构。

### Retrieval Pipeline

1. PDF Parsing：使用 PyMuPDF 解析 PDF 文档。
2. Semantic Chunking：基于 SemanticChunker 进行语义分块，并提供长度兜底。
3. Parent-Child Indexing：将约 2000 字的 Parent 切分为约 512 字的 Child。
4. Dual Retrieval：使用 ChromaDB 向量检索和 BM25 分别召回候选。
5. RRF Fusion：通过 Reciprocal Rank Fusion 融合两路结果。
6. Parent Retrieval：根据 Child 的 parent_id 取回完整上下文。
7. Cross-Encoder Reranking：使用 BAAI/bge-reranker-base 对候选结果重排序。

### Design Considerations

采用 RRF 而非直接加权分数融合，主要是因为向量距离与 BM25 分数具有不同的数值尺度。

RRF 根据候选排名进行融合，避免直接归一化不同检索分数所带来的额外假设。

Parent-Child 结构则用于解耦检索匹配粒度与上下文提供粒度：Child 用于提高召回精度，Parent 用于补充完整语义上下文。

## 4. Adaptive and Corrective RAG

### Adaptive RAG

根据查询复杂度动态决定研究迭代预算：

- Simple：2 轮
- Medium：3 轮
- Complex：4 轮

系统在首轮分类时同时生成复杂度和数据源建议，并将结果缓存到 State 中。

### Corrective RAG

系统会对检索结果进行相关性评估。

当不相关结果占比超过 50% 时，触发一次查询改写和重新检索，以改善检索结果质量。

目前该模块的质量判定仍依赖对 LLM 输出文本进行关键词计数，后续计划改为结构化输出。

## 5. Adaptive Source Routing

项目实现了基于 LinUCB 的 Contextual Bandit，用于在三种数据源动作之间进行选择：

- Local：本地知识库
- Web：网络搜索
- Both：同时使用两种数据源

模型使用查询复杂度、本地关键词命中情况和查询长度等特征构建上下文向量。

前期通过 LLM 路由进行冷启动，随后使用 LinUCB 探索自适应路由策略。

当前奖励回填链路仍存在子图 State 信息未正确传递的问题，尚不能宣称自适应路由已经完成有效学习。

## 6. Research Memory and MCP

### Research Memory

实现跨研究记忆机制，包括：

- 历史研究结果存储
- LLM 驱动的记忆合并
- 分层摘要
- 基于时间衰减的记忆排序

### MCP Integration

通过 FastMCP 将本地知识库检索能力封装为独立 MCP 服务。

支持两种调用模式：

- Direct：进程内直接调用
- MCP：通过 Streamable HTTP 调用独立 MCP 服务

两种模式保持一致的工具名称、描述与参数 Schema。

当 MCP 服务不可用时，系统显式报错，而不是静默降级到 Direct 模式。

## 7. Engineering Practices

项目开发过程中重点关注复杂 Agent 系统中的静默失效问题。

针对多个实际问题进行了定位、修复和测试：

- Corrective RAG 查询改写后仍使用原始参数的问题。
- BM25 缓存与 ChromaDB 索引不同步的问题。
- ChromaDB Collection 缓存导致的悬挂引用问题。
- LangGraph Command 路由与静态边声明不一致的问题。
- BM25 候选中 Parent 文档挤占 Child 召回名额的问题。

项目使用 pytest 编写针对性测试，通过断言验证修复结果，尽量避免系统出现“流程正常运行，但功能实际上没有生效”的情况。

## 8. Technology Stack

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

## 9. Current Limitations and Future Work

目前项目仍有一些需要继续完善的地方：

- 完成 LinUCB 奖励回填链路，验证自适应路由是否真正学习有效策略。
- 建立人工审阅的检索评测集，对比纯向量、纯 BM25、RRF 和混合检索加重排。
- 将 Corrective RAG 的质量判定改为结构化输出。
- 完善研究记忆的去重、更新与检索策略。
- 优化本地检索的并发执行与性能。
- 补充自动化测试与 CI 流程。

目前检索方案尚缺少完整的标注评测对比数据，因此不对混合检索的性能提升作定量结论。

## 10. Project Links

- [GitHub Repository](https://github.com/hddsj/my_open_deep_research)
- [README](https://github.com/hddsj/my_open_deep_research#readme)
- [Development Roadmap](https://github.com/hddsj/my_open_deep_research/blob/main/ROADMAP.md)
