<img src="../assets/meta.svg" alt="Strategy picker" width="420">

# Strategy picker

There are several ways to prompt a language model, and the best one depends on the task. People usually find it by trial and error. This project predicts it instead.

I've worked on it since March 2026 as a research assistant at the National University of Singapore, with Prof. Daren Ler.

## How it works

```mermaid
flowchart LR
  A[New task] --> B[Measure 5 features of its data]
  B --> C[Random Forest]
  C --> D[Zero shot]
  C --> E[Few shot]
  C --> F[RAG]
```

## What I did

- **Tested three methods:** zero shot, few shot and RAG, scored with macro F1.
- **Used 7 sentiment datasets:** IMDB, SST-2, Yelp, Amazon, Emotion, Tweet and Rotten Tomatoes.
- **Measured 5 features per task:** text length, vocabulary size, training set size, class entropy and label imbalance.
- **Trained a Random Forest** on those features to choose the method.

## Result

It beats the trial and error baselines.

**Built with:** Python, Random Forest, large language models

[Back to my profile](https://github.com/jainsaksham2006)
