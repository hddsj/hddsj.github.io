
---
title: "Financial LLM Evaluation"
date: 2026-12-23
draft: false
description: "How large language models perform on financial sentiment analysis: a systematic benchmark against leading financial pretrained models and general-purpose LLMs on six public datasets."
tags:
  - Financial LLMs
  - General-Purpose LLMs
  - Financial Models
  - Sentiment Analysis
  - NLP
showToc: true
TocOpen: true
---

**A systematic benchmark of large language models for financial sentiment analysis**

A research paper I wrote during my master's studies. For financial text sentiment analysis, I grouped the available pretrained models into three categories — financial sentiment classification models, general-purpose LLMs, and financial LLMs — and ran a systematic comparison across six public datasets, covering both sentence-level and entity-level tasks.

<!--more-->

## Situation

Financial sentiment analysis — judging whether a piece of news, an announcement, or a tweet is bullish, bearish, or neutral for a given stock or sector — is key to understanding market trends and investor sentiment. Early approaches relied on hand-built sentiment lexicons, and later machine-learning models still needed heavy manual feature engineering and struggled to capture textual context.

The arrival of large language models opened up new possibilities, but the pretrained models available for the financial domain had already split into three distinct tracks: BERT-based models fine-tuned specifically for financial sentiment classification (e.g., FinBERT), general-purpose LLMs with no financial-specific optimization (e.g., ChatGPT), and financial LLMs fine-tuned on top of general-purpose LLMs using financial data (e.g., FinGPT). These three categories differ in parameter count, training approach, and intended use case, but there was no systematic benchmark answering the practical question of which type to use, and under what text conditions.

## Target

The goal was to run a systematic benchmark across all three categories — covering both sentence-level (overall sentiment) and entity-level (sentiment toward a specific company/sector) tasks — on six public datasets spanning the full spectrum from clean, formal news text to informal, noisy tweets full of abbreviations and links. The aim was to inform the practical question of "which type of model to use," rather than looking at one or two models on one or two datasets in isolation.

## Action

### 1. Model Selection and Categorization

Models evaluated, in three categories:

- **Financial sentiment classification models**: FinBERT, FinancialBERT. Both are built on a general-domain pretrained BERT, further pretrained on financial news corpora, and fine-tuned on the Financial PhraseBank dataset — each capable of only a single task.
- **General-purpose LLMs**: ChatGPT, ChatGLM2, LLaMA2. All trained on general corpora with no financial-domain optimization.
- **Financial LLMs**: FinGPTv31 (ChatGLM2 + LoRA fine-tuning), FinGPTv32 (LLaMA2 + LoRA fine-tuning), FinMA (LLaMA fine-tuned on financial instruction data). Built on general-purpose LLMs, further trained on financial data using parameter-efficient fine-tuning (LoRA).

### 2. Data Preparation

Six public financial sentiment datasets, roughly ordered from "formal and clean" to "informal and noisy":

- **FPB**: Financial news sentences — formal, domain-specific language.
- **TFNS**: Finance-related tweets, containing noise such as `$TICKER` identifiers and hyperlinks.
- **FiQA**: Financial news and microblog headlines, supporting both sentence-level and entity-level labels.
- **NWGI**: Labeled by ChatGPT.
- **SAFT**: Highly informal tweets with heavy abbreviation use (e.g., "bec" for because, "spx" for the S&P 500).
- **SEntFiN**: Human-annotated news headlines specifically labeled at the entity level; roughly half the sentences involve multiple entities, sometimes with conflicting sentiments.

All labels were unified into three categories (positive/neutral/negative), and evaluation was done only on each dataset's test split, with no additional training or tuning.

### 3. Prompt Design

Models were assumed to have already completed pretraining and fine-tuning, so no parameters were updated during the experiments — this better reflects each model's stability across datasets as-is. Because different models expect different instruction formats, separate prompt templates were designed for ChatGPT, ChatGLM2/FinGPT, and LLaMA2/FinMA, with separate templates for the sentence-level and entity-level tasks as well.

### 4. Metrics and Analysis Dimensions

Five metrics were used — Accuracy, Precision, Recall, F1, and MAE — with analysis from four angles: metric comparison tables, box plots for distribution and stability, confusion matrices for specific misclassification patterns, and qualitative example analysis to see concretely why a model got something right or wrong — each repeated for both the sentence-level and entity-level tasks.

## Result

### Sentence-Level Sentiment Analysis

No single model wins across every dataset; performance tracks closely with how "clean" the text is:

- On the clean, formal FPB dataset, the financial sentiment classification model (FinancialBERT, 0.954 accuracy) performed best — even beating much larger LLMs — because it was trained specifically on similar text, and FPB sentences don't require much contextual reasoning.
- As text shifts from formal news to informal, noisy tweets (TFNS → FiQA → NWGI → SAFT), both the classification models and general-purpose LLMs degrade noticeably, while financial LLMs (the FinGPT family) consistently hold up better, showing some resilience to noise.
- General-purpose LLMs performed moderately overall but had the smallest spread across datasets (the tightest box plots) — despite not being tuned for financial tasks, they showed the most stable generalization.

### Confusion Matrices and the Effect of Fine-Tuning

Both the classification models and general-purpose LLMs tend to misclassify positive and negative sentiment as neutral; LLaMA2 in particular showed a clear "optimism bias," frequently classifying neutral or even negative content as positive.

A notable finding: comparing the same base model before and after fine-tuning (ChatGLM2 vs. FinGPTv31, LLaMA2 vs. FinGPTv32/FinMA) showed a dramatic accuracy improvement from financial fine-tuning. Moreover, FinGPTv31 (based on ChatGLM2) and FinGPTv32 (based on LLaMA2) — two models with completely different base architectures — ended up with remarkably similar performance after fine-tuning. This suggests that **whether a model has been fine-tuned on financial data matters more than what base architecture it started from.**

### Example Analysis

For a sentence like "a company obtained an environmental permit and will build a new power plant," general-purpose LLMs tend to read it as neutral (treating it as routine administrative activity), while financially-aware models recognize that "obtaining a permit, building a new plant" usually signals a positive outlook in a financial context, and correctly classify it as positive. Conversely, for a tweet with a link and a rhetorical tone about Tesla recalling Model X cars over a seat issue, financial LLMs correctly read it as negative, while general models get thrown off by the complex sentence structure. These examples show that financial domain knowledge and robustness to complex/noisy text are two distinct capabilities, and classification models, general LLMs, and financial LLMs each lean on a different one.

### Entity-Level Sentiment Analysis

Financial sentiment classification models can't handle entity-level analysis since they're single-task only. General-purpose and financial LLMs can do it by adjusting the prompt, and perform close to their sentence-level numbers on FiQA (one entity per sentence). But on SEntFiN, where a single sentence often involves multiple entities with potentially conflicting sentiment — e.g., "ICRA holds a negative outlook for the metal and power sectors," where "metal" and "power sectors" should be negative but ICRA itself (as the entity expressing the view) should be neutral — all models tend to blur the sentiments of different entities together and label everything negative. This shows a clear remaining limitation in current models' ability to disentangle per-entity sentiment within a single sentence.

### Technology Stack

| Category | Technologies |
|---|---|
| Financial sentiment classification models | FinBERT, FinancialBERT (BERT architecture) |
| General-purpose LLMs | ChatGPT, ChatGLM2, LLaMA2 |
| Financial LLMs | FinGPTv31 (ChatGLM2+LoRA), FinGPTv32 (LLaMA2+LoRA), FinMA (fine-tuned LLaMA) |
| Evaluation datasets | FPB, TFNS, FiQA, NWGI, SAFT, SEntFiN |
| Metrics | Accuracy, Precision, Recall, F1, MAE |

### Limitations and Future Work

- The benchmark covers a limited set of models and datasets; results may carry some bias and don't cover every type of financial text.
- Prompt wording, few-shot examples, and similar factors affect model performance, but weren't deeply explored in this study.
- There are currently almost no financial LLMs specifically fine-tuned for entity-level sentiment analysis — a gap worth addressing.

### Lessons Learned

This benchmark confirmed a few things for me: **there's no single best model** — the right choice depends on how "clean" the text is and how much the task depends on financial domain knowledge, not on parameter count or category label alone. A more surprising finding was that **fine-tuning data matters more than base architecture** — two architecturally different models converged to similar performance after the same financial fine-tuning, which reshaped how I'd now evaluate a "financial LLM": look at its fine-tuning data and method first, not just its parameter count or base-model lineage. I also learned that a single metrics table hides a lot — confusion matrices and concrete example analysis are usually what actually reveal a model's real failure modes (an "optimism bias," or an inability to separate multiple entities' sentiment), a habit I've kept for model evaluation work since.
