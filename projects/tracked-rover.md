<img src="../assets/rover.svg" alt="Tracked rover" width="480">

# Tracked rover

**A robot on tracks that senses what is around it and finds its own way past obstacles.**

| Type | When | My role | Built with |
|---|---|---|---|
| Hardware and software | September to November 2025 | Led the build | Raspberry Pi, Python, computer vision |

## The problem

No single sensor sees everything. A camera gives detail but struggles in poor light, and distance sensors can't tell you what an object is. A robot that has to move safely needs to combine them, and decide quickly.

## How it works

```mermaid
flowchart LR
  A[Ultrasonic] --> D[Combine the readings]
  B[Infrared] --> D
  C[Camera] --> D
  D --> E[Raspberry Pi picks a move]
  E --> F[Tracks]
  G[Remote control] --> E
```

| Sensor | What it adds |
|---|---|
| **Ultrasonic** | How far away something is |
| **Infrared** | What is right next to the robot |
| **Camera** | What the scene looks like |

## What it does

- **Drives itself**, with no one steering.
- **Avoids obstacles in real time** as it moves.
- **Can be driven by remote** when a person wants control.

## My part

I led the build end to end: the chassis, the three kinds of sensor, and the Python code that controls it. I also mentored teammates in computer vision and autonomy.

---

Next project: [Mosaic](mosaic.md) · [Back to my profile](https://github.com/jainsaksham2006)
