<img src="../assets/warehouse.svg" alt="Warehouse robot" width="480">

# Warehouse robot

**A simulated robot that looks at warehouse shelves, remembers what is on them, and brings you the item you ask for.**

[Read the full report](https://github.com/jainsaksham2006/saksham/blob/main/public/papers/vlm-warehouse-pick-and-place.pdf)

| Type | When | Where | Built with |
|---|---|---|---|
| Robotics research | June to September 2026 | CruvixAI, AI Engineer Intern | Python, PyBullet, PyTorch, Hugging Face |

## The problem

Picking one item off a crowded shelf is easy for a person and hard for a robot. Most warehouse robots depend on barcodes, markers or detectors tuned by hand, and those break when the stock changes.

Vision language models can look at a picture and answer questions about it in plain English. I wanted to know if one could replace all that setup and guide a robot from start to finish.

## How it works

```mermaid
flowchart LR
  A[Drive the aisles] --> B[Photograph each cupboard]
  B --> C[Ask the model what is there]
  C --> D[Save a map of the stock]
  E[You name a colour] --> F[Look it up on the map]
  D --> F
  F --> G[Drive, grasp and deliver]
```

1. **Scan.** The robot drives all three aisles, photographs each cupboard and asks the model which coloured objects it can see. The answers become a map of the stock.
2. **Fetch.** You name a colour. The robot finds it on the map, drives straight there, picks it up and takes it to the drop off station.

Scanning is slow, so it happens only once. Every request after that comes from memory.

## What I built

- **The robot:** a base on wheels with two arms, each with six joints and a two finger gripper. I wrote the robot model from scratch.
- **The warehouse:** 18 cupboards in 3 aisles, holding 72 objects. They sit on the shelves under simulated gravity.
- **The eyes:** a virtual camera that sends each photo to a large hosted model, or to small models that run offline on a laptop.
- **The grasp:** the arm moves in one direction at a time: in, close, lift, out. This keeps it narrow so it doesn't knock the neighbours.

## What was hard

- **Similar colours.** Yellow and gold, or pink and magenta, are easy for the model to mix up.
- **Small models say yes too often.** They can report an item on a shelf where it isn't.
- **The robot blocked its own view.** I moved the camera from the arm to the aisle, so its body stays out of the photo.
- **Reach.** I had to tune the aisle width, shelf depth and object positions together so the arm could reach everything.

## The trade off

A large hosted model is more reliable but needs an internet connection. Small local models work anywhere but make more mistakes, so they suit picking with a person watching.

## What I'd do next

Accept full descriptions instead of colours, add depth sensing for hidden objects, and try it on a real robot.

---

Next project: [Strategy picker](strategy-picker.md) · [Back to my profile](https://github.com/jainsaksham2006)
