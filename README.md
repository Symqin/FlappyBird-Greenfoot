# Flappy Bird — Greenfoot (Java)

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Greenfoot](https://img.shields.io/badge/Framework-Greenfoot-4CAF50?style=flat-square)

A 2D **Flappy Bird** arcade game clone built in **Java** using the **Greenfoot** interactive development environment.

## Features

- **Bird Physics & Controls (`flappybird.java`, `flappybirdswitch.java`):** Gravity-based movement with flap controls and animation switching.
- **Dynamic Obstacles (`Pipe.java`):** Scrolling pipe obstacles that spawn across the `600x400` game world (`MyWorld.java`).
- **Scoring & Game Over (`Score.java`, `Gameover.java`):** Live score tracking and collision-triggered game-over screen.

## Project Structure

```text
FlappyBird-Greenfoot/
├── project.greenfoot       # Greenfoot project configuration
├── MyWorld.java            # Main game world (600x400)
├── flappybird.java         # Player bird actor & physics
├── flappybirdswitch.java   # Bird animation/state helper
├── Pipe.java               # Scrolling pipe obstacle actor
├── Score.java              # Score counter actor
├── Gameover.java           # Game over overlay actor
└── images/                 # Game sprites & background assets
```

## Getting Started

1. Download and install [Greenfoot](https://www.greenfoot.org/download).
2. Clone this repository:
   ```bash
   git clone https://github.com/Symqin/FlappyBird-Greenfoot.git
   ```
3. Open `project.greenfoot` in Greenfoot, click **Compile**, and press **Run** to play.
