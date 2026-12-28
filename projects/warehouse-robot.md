<img src="../assets/warehouse.svg" alt="Warehouse robot" width="420">

# Warehouse robot

A simulated robot that looks at warehouse shelves, remembers what is on them, and brings you the item you ask for. I built it during my AI engineering internship at CruvixAI, June to September 2026.

**[Read the full report](https://github.com/jainsaksham2006/saksham/blob/main/public/papers/vlm-warehouse-pick-and-place.pdf)**

## How it works

```mermaid
flowchart LR
  A[Drive the aisles] --> B[Photograph each cupboard]
  B --> C[Ask the vision model what is there]
  C --> D[Save a map of the stock]
  E[You name an item] --> F[Look it up on the map]
  D --> F
  F --> G[Drive, grasp and deliver]
```

The slow part, looking at every shelf, happens once. After that each request comes straight from memory.

## What I built

- **The robot:** a mobile base with two arms, six joints each, and grippers. I wrote the robot model from scratch.
- **The warehouse:** 18 cupboards in 3 aisles, holding 72 objects.
- **The grasp:** the arm moves along one axis at a time, so it doesn't knock the items next to the target.
- **The vision:** it works with a large hosted model or with smaller models running offline.

## What was hard

Colours that look nearly the same. When similar items share a shelf, the vision model can mix them up.

**Built with:** Python, PyBullet, PyTorch, Hugging Face

[Back to my profile](https://github.com/jainsaksham2006)
