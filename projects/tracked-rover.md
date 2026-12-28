<img src="../assets/rover.svg" alt="Tracked rover" width="420">

# Tracked rover

A tracked robot that finds its own way around obstacles. I led the build from chassis to code, September to November 2025.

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

## What it does

- Drives on its own and avoids obstacles in real time.
- Combines three kinds of sensor.
- Can also be driven remotely.

I also mentored teammates in computer vision and autonomy.

**Built with:** Raspberry Pi, Python, computer vision, sensor fusion

[Back to my profile](https://github.com/jainsaksham2006)
