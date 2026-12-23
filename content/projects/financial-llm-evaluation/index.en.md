
---
title: "Financial LLM Evaluation"
date: 2026-12-23
draft: false
description: "RAG-FinGPT, a retrieval-augmented financial sentiment analysis method, benchmarked against leading financial language models and general-purpose LLMs on six public datasets."
tags:
  - Python
  - FinGPT
  - RAG
  - LoRA
  - NLP
showToc: true
TocOpen: true
---

**Retrieval-augmented financial text sentiment analysis**

Grounded in my master's thesis research at Shenzhen University. For financial text sentiment analysis, I built a retrieval-augmented module on top of the financial LLM FinGPT, then systematically benchmarked it against financial pretrained models and general-purpose large language models on six public financial sentiment datasets.

<!--more-->

## 1. Project Overview

Financial sentiment analysis — judging whether a piece of news, a wire headline, or a social media post is bullish, bearish, or neutral for a given stock or sector — is a foundational task in quantitative investing and market-sentiment monitoring. Applying LLMs directly to this task runs into a few recurring problems:

- General-purpose LLMs (ChatGPT, LLaMA2, etc.) haven't specifically learned financial terminology and domain conventions, so they tend to misjudge cases that require industry background to interpret correctly — e.g., "earnings missed expectations but the stock rallied after hours."
- Financial news text is often short (a headline, a one-line wire update) and lacks surrounding context, so the model can only go by the literal wording, without being able to factor in industry trends or recent company developments.
- Even a model specifically fine-tuned for finance (like FinGPT) has its knowledge frozen at training time — it can't keep up with real-time market information, and further fine-tuning is costly and slow, which doesn't scale well to frequently emerging knowledge gaps.

All three point in the same direction: instead of making the model memorize financial knowledge, it's better to let it "look things up" on demand at inference time. That's the core reason this project uses retrieval-augmented generation (RAG) rather than continuing to stack fine-tuning.

## 2. Method — RAG-FinGPT

RAG-FinGPT builds on a financially fine-tuned FinGPT (LLaMA base with LoRA fine-tuning), adding a retrieval-augmentation module in front of its inference pipeline, in three stages:

1. **Knowledge base construction**: Financial background material (domain terminology, company background information) is split into semantically coherent chunks, embedded into vectors, and indexed for retrieval.
2. **Retrieval**: For each piece of text to be analyzed, a coarse Top-K cosine-similarity search pulls the most relevant background chunks from the knowledge base, which are then re-ranked with a Cross-Encoder to make sure the top results are genuinely relevant rather than merely topically adjacent.
3. **Augmented generation**: The re-ranked background knowledge is concatenated with the original text into an augmented prompt, which is fed into FinGPT for the final sentiment classification (positive / negative / neutral).

The core design trade-off here: **knowledge freshness is handled by maintaining the retrieval index, not by retraining the model.** The knowledge base can be updated at any time without retraining; continuing to rely on fine-tuning for new knowledge would require a new training run every time, which loses on both cost and latency compared to the retrieval approach.

## 3. Experiments

Evaluated systematically on six public financial sentiment datasets, covering both sentence-level and entity-level tasks:

- **Sentence-level (overall sentiment)**: FPB (Financial PhraseBank), TFNS (Twitter Financial News Sentiment), FiQA, NWGI.
- **Entity-level (sentiment toward a specific company/entity)**: FiQA (entity-level subset), SEntFiN, SAFT.

Baselines covered three categories:

- Financial pretrained models: FinBERT, FinancialBERT;
- General-purpose LLMs: ChatGPT, ChatGLM2, LLaMA2;
- The original FinGPT, without retrieval augmentation.

## 4. Results

RAG-FinGPT outperformed the non-retrieval-augmented FinGPT on nearly every dataset and task type, and generally outperformed the general-purpose LLM baselines as well. Some representative numbers:

- **FPB (sentence-level)**: RAG-FinGPT scored 0.954 accuracy, versus 0.948 for the original FinGPT.
- **FiQA (sentence-level)**: 0.958, versus 0.949 for the original FinGPT.
- **FiQA (entity-level)**: a larger jump — from 0.907 (original FinGPT) to 0.949. The bigger gain on the entity-level task makes sense, since entity-level judgments depend more heavily on contextual background information, which is exactly what retrieval supplies.

An **ablation study** (with vs. without the retrieval module) showed precision, recall, and F1 all improving across the board over the original FinGPT, confirming the gain comes from the retrieved background knowledge rather than other factors.

**Case study**: for a financial text concerning Grasim, the model without retrieval augmentation classified it as neutral; with retrieval augmentation, the model pulled in background context about the company's recent quarterly financial decline and correctly reclassified the text as negative — a concrete illustration of how the retrieved background knowledge changes the outcome.

## 5. Technology Stack

| Category | Technologies |
|---|---|
| Base model | FinGPT (LLaMA + LoRA fine-tuning) |
| Retrieval | Embedding-based vector search, Top-K cosine similarity, Cross-Encoder re-ranking |
| Evaluation datasets | FPB, TFNS, FiQA, NWGI, SAFT, SEntFiN |
| Baselines | FinBERT, FinancialBERT, ChatGPT, ChatGLM2, LLaMA2 |
| Language | Python |

## 6. Limitations and Future Work

- The current knowledge base's background material has limited coverage; sentiment judgments on cases that require deeper industry background still have room to improve.
- A promising next step is incorporating more structured, information-dense sources — such as financial reports — into the retrieval knowledge base, beyond plain-text background material, to further improve accuracy on complex cases.
