---
title: "Research Interests"
---

Current research interests, all of which I've put into practice in projects or at work:

## AI Agent Systems

Interested in multi-agent collaboration, task planning and tool use, long-horizon memory, and reliability issues in complex agent systems (e.g. inconsistent state management, silent failures). In [My Deep Research Agent]({{< relref "/projects/my-open-deep-research" >}}), I built a Supervisor–Worker multi-agent architecture on LangGraph's StateGraph, supporting concurrent Researcher execution and result aggregation. During an internship at Shenzhen Zhencai Intelligent Technology, I also designed a multi-agent workflow (Tag Agent, Question Generator, Reviewer Agent) for enterprise recruiting scenarios.

## Retrieval-Augmented Generation

Interested in hybrid retrieval (vector + BM25), reranking, adaptive retrieval strategies (Adaptive / Corrective RAG), and context compression. In the deep research agent project, I built a hybrid RAG pipeline: to address unstable recall from pure vector search on precise-term queries, I added BM25 and fused the two rankings via RRF, used a Parent-Child chunking strategy to balance match precision with context completeness, and applied Cross-Encoder reranking at the end. Earlier, in a financial investment decision system, I also designed a RAG pipeline over historical events and news to improve sentiment-analysis accuracy.

## Document AI

Interested in structured information extraction and validation from complex documents (invoices, customs forms, resumes). At work, I'm responsible for automated recognition and form-filling of logistics customs declaration documents: built multi-format PDF parsing with pdfplumber and a cross-document consistency/business-rule engine, reaching 100% recognition accuracy and cutting document prep time from 2 hours/day to 5 minutes/day. During an internship, I also built a GPT-4o-based resume PDF parsing and auto-fill pipeline.

## LLMs for Finance

During my master's, I spent significant time on fintech research, including building a financial sentiment analysis benchmarking framework (evaluating 8 models — FinBERT, ChatGPT, ChatGLM2, FinGPT, FinMA, etc. — on 6 public datasets), and a PPO + RAG-based investment decision system. I'd like to connect my more recent agent/RAG engineering experience back to this earlier research background in financial NLP.

---

If you're working on related topics or recruiting an RA, feel free to reach out via [GitHub](https://github.com/hddsj) or [email](mailto:459770648@qq.com).
