
---
title: "RAG-enhanced Financial Decision System"
date: 2026-12-23
draft: false
description: "Feeding a financial LLM's sentiment judgments into a reinforcement-learning investment framework: FinGPT sentiment features plus a SAC agent, with systematic ablation and comparison backtests on real stock data."
tags:
  - Python
  - FinGPT
  - Reinforcement Learning
  - SAC
  - Quantitative Trading
showToc: true
TocOpen: true
---

**A reinforcement-learning investment decision system augmented with LLM-based sentiment analysis**

Also grounded in my master's thesis research at Shenzhen University, and a direct extension of the [Financial LLM Evaluation]({{< relref "/projects/financial-llm-evaluation" >}}) project: this system feeds a financial LLM's sentiment judgments into a reinforcement-learning investment framework, with systematic ablation experiments and multi-method comparison backtests on real stock data.

<!--more-->

## Situation

Traditional reinforcement-learning investment approaches mostly rely on price-based time-series features (open/close prices, volume, technical indicators) as the state input, and rarely account for textual signals like news sentiment — which can often reflect shifts in market expectations before they're fully priced in.

## Target

The core question this project set out to answer: **does feeding an LLM's sentiment judgment on daily news into the RL decision process, as an additional state feature, actually improve investment decisions** — and further, **how does this sentiment-aware strategy compare against traditional technical-indicator strategies**.

## Action

### 1. Method

The overall framework has two parts:

1. **Sentiment feature extraction**: FinGPT judges the sentiment of relevant daily news, producing a structured sentiment score.
2. **Reinforcement-learning decision-making**: FinGPT's sentiment feature is concatenated with traditional price time-series features (SMA, RSI, MACD, Bollinger Bands, volatility, and other technical indicators) into an "augmented state," which is fed to a SAC (Soft Actor-Critic) agent to train a trading policy.

A few key design choices:

- **The action space is continuous** (-1 to 1, mapping to a continuous position adjustment from fully short to fully long), rather than a simple buy/sell/hold discrete action, allowing the policy to express finer-grained position sizing.
- **The reward function isn't pure profit maximization** — it combines asset return, a volatility penalty, and a transaction-cost penalty. The intent is to avoid the agent learning an unrealistic, high-frequency, high-risk strategy chasing short-term profit, and instead balance return against risk and trading frequency.

### 2. Experiments

**Ablation design**: On historical Microsoft (MSFT) data from 2013.10 to 2017.01, comparing a SAC agent with and without the sentiment feature.

**Hyperparameter sensitivity design**: Running comparison experiments across several values of learning rate, and of the sliding window size (how many days of history go into the state).

**Final comparison design**: On historical Alcoa stock data from 2016.03 to 2024.01, six methods were backtested side by side:

| Method | Description |
|---|---|
| LLM (FinGPT) sentiment SAC | This project's full method |
| FinBERT sentiment SAC | FinBERT in place of FinGPT for sentiment |
| No-sentiment SAC | Price time-series features only |
| Random-sentiment SAC (control) | Sentiment feature replaced with random noise, to confirm the sentiment signal isn't "accidentally" useful |
| Dual moving-average crossover | Traditional technical analysis strategy |
| RSI overbought/oversold | Traditional technical analysis strategy |

## Result

### Ablation results

- With sentiment: 51.65% annualized return, 1.446 Sharpe ratio;
- Without sentiment: 46.90% annualized return, 1.414 Sharpe ratio.

The sentiment-aware strategy beats the baseline on both return and risk-adjusted return, but also trades more frequently and takes on slightly more risk — an honest finding: the sentiment feature genuinely improves decision quality, but return and risk trade off against each other; there's no free lunch.

### Hyperparameter conclusions

- **Learning rate**: 0.0001 was chosen as the final value, giving the most balanced performance across both short- and long-horizon returns — a higher rate destabilizes training, while a lower one converges too slowly.
- **Sliding window size**: 20 days was chosen as the final value, giving the best overall balance of Sharpe ratio and drawdown control — a shorter window loses trend information, while a longer one introduces more noise.

### Final comparison results

The LLM sentiment SAC achieved a 35.04% annualized return, a 2.0 Sharpe ratio, and a -33.51% max drawdown, clearly outperforming all five other methods — the no-sentiment SAC returned -2.38% annualized, and both traditional technical-indicator strategies were net negative over this backtest window. This comparison makes a fairly clear case that, on this stock and over this time window, feeding LLM sentiment judgment into reinforcement learning genuinely outperforms both price-only and traditional technical-indicator approaches.

### Technology Stack

| Category | Technologies |
|---|---|
| RL algorithm | SAC (Soft Actor-Critic) |
| Sentiment source | FinGPT |
| Trading environment | Custom Gym-style trading environment |
| Price features | SMA, RSI, MACD, Bollinger Bands, volatility, and other technical indicators |
| Language | Python |

### Limitations and Future Work

- Training and backtesting were each done on a single stock at a time; generalization across multiple stocks and sectors hasn't been validated, so the conclusions' broader applicability is limited.
- Sentiment analysis could draw on more information sources beyond news text — such as financial reports — to further improve sentiment accuracy and, in turn, downstream decision quality.
- The backtest period and stock coverage are still fairly limited; real-world robustness would need longer-horizon, more diverse validation. The current results demonstrate feasibility of the approach rather than a production-ready trading strategy.

### Lessons Learned

This project gave me a much more concrete feel for the phrase "return and risk don't come for free." Adding the sentiment feature genuinely improved both return and Sharpe ratio, but at the cost of higher turnover and risk exposure — not an unambiguous win, but a trade-off, and presenting that trade-off honestly matters more than showcasing only the flattering numbers. The random-sentiment control group was also a good reminder: any claim that "a feature is useful" needs a control that can rule out coincidence, or it's too easy to mistake noise for signal.
