---
title: "研究兴趣"
---

目前关注以下几个方向，均已在项目或工作中做过实践：

## AI Agent Systems

关注多智能体协作、任务规划与工具调用、长程记忆机制，以及复杂 Agent 系统中的可靠性问题（例如状态管理不一致、静默失效等）。在 [My Deep Research Agent]({{< relref "/projects/my-open-deep-research" >}}) 中基于 LangGraph StateGraph 实现了 Supervisor–Worker 多智能体架构，支持多 Researcher 并发执行与结果汇总；在深圳市甄才智能科技的实习中也设计过面向企业招聘场景的 Multi-Agent Workflow（Tag Agent、Question Generator、Reviewer Agent 协同）。

## Retrieval-Augmented Generation

关注混合检索（向量 + BM25）、重排序、自适应检索策略（Adaptive / Corrective RAG）与上下文压缩。在深度研究 Agent 项目中构建了 Hybrid RAG Pipeline：针对纯向量检索在精确术语查询上召回不稳定的问题，引入 BM25 并通过 RRF 融合双路排序结果，设计 Parent-Child 分块策略兼顾匹配精度与上下文完整性，末端经 Cross-Encoder 重排。此前在金融投资决策系统项目中，也设计过基于历史事件与新闻检索的 RAG 流程，用于提升情绪分析准确性。

## Document AI

关注复杂文档（如票据、报关单、简历）的结构化信息抽取与校验。在工作中负责物流报关票据的自动化识别与填写：基于 pdfplumber 实现多版式 PDF 解析，设计跨文档一致性校验与业务规则引擎，最终将识别解析率做到 100%，把报关材料准备时间从 2h/天 缩减到 5min/天；在实习期间也做过基于 GPT-4o 的简历 PDF 结构化解析与自动回填。

## LLM 与金融场景的结合

硕士期间长期在金融科技方向做研究，包括搭建金融领域大模型情感分析评测框架（对 FinBERT、ChatGPT、ChatGLM2、FinGPT、FinMA 等 8 种模型在 6 个公开数据集上做系统评估），以及基于 PPO + RAG 构建的智能投资决策系统。希望未来能把 Agent 与检索增强方面的工程经验，和这段金融 NLP 的研究背景结合起来。

---

如果你在相关方向做研究或招募 RA，欢迎通过 [GitHub](https://github.com/hddsj) 或 [邮箱](mailto:459770648@qq.com) 联系我。
