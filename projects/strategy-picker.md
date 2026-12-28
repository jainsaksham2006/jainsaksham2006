<img src="../assets/meta.svg" alt="Strategy picker" width="480">

# Strategy picker

**A model that looks at a new task and predicts the best way to prompt a language model for it.**

| Type | When | Where | Built with |
|---|---|---|---|
| Machine learning research | Started March 2026 | National University of Singapore, with Prof. Daren Ler | Python, Random Forest, large language models |

## The problem

How you prompt a language model changes how well it does. Three common ways are:

| Method | What it means |
|---|---|
| **Zero shot** | Just ask, with no examples |
| **Few shot** | Show a few solved examples first |
| **RAG** | Look up relevant information and include it with the question |

No single method wins everywhere. People usually try all of them and keep the best, which costs time and money on every new task. I wanted to predict the winner up front.

## How it works

```mermaid
flowchart LR
  A[New task] --> B[Measure its data]
  B --> C[Random Forest]
  C --> D[Zero shot]
  C --> E[Few shot]
  C --> F[RAG]
```

This is called meta learning: a model that learns from past experiments which approach suits which kind of problem.

## What I did

1. **Ran the comparison.** I tested all three methods on 7 sentiment datasets: IMDB, SST-2, Yelp, Amazon, Emotion, Tweet and Rotten Tomatoes. I scored them with macro F1, which treats every class equally, even the rare ones.
2. **Described each task in numbers.** I measured five things about its data: text length, vocabulary size, training set size, how mixed the classes are, and how unbalanced they are.
3. **Trained the picker.** A Random Forest learned to link those five numbers to the method that worked best.

## Result

The picker beats the trial and error baselines.

## Why it matters

Teams using language models make this choice all the time, often by guessing. Measuring the data first is much cheaper than running every method.

---

Next project: [Tracked rover](tracked-rover.md) · [Back to my profile](https://github.com/jainsaksham2006)
