# Brownian Motion

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)

A 2D particle simulation written in C++17 using raylib. It explores Brownian motion through randomized forces and elastic collisions.

![Brownian Motion simulation](https://github.com/user-attachments/assets/e1ea43fd-0d4c-464c-8200-1a6b86bf6f10)

## Features

- Randomized particle forces and motion
- Elastic circle and window boundary collisions
- Four larger colored particles for easy tracking
- Real-time simulation and FPS display

## Getting started

Requires Visual Studio 2022 with C++ support and vcpkg.

1. Set up vcpkg and restore raylib.
2. Open [Brownian-Motion.sln](Brownian-Motion.sln) and select **x64**.
3. Enable vcpkg manifest mode, then build and run with **F5**.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Setup, build and simulation controls |
| [Architecture](docs/project-structure.md) | Components and simulation loop |
| [Particle motion](docs/particle-motion.md) | Random forces, velocity and position |
| [Collisions](docs/collisions.md) | Boundary and particle-to-particle collisions |

## Limitations

- **Physical accuracy.** Uniform random forces, equal particle masses and elastic collisions approximate visual Brownian motion. Fluid drag and a physical diffusion coefficient are omitted. See [Particle motion](docs/particle-motion.md).
- **Collision correctness.** The outer circle test compares a particle with itself, and zero-distance separation can divide by zero. See [Collisions](docs/collisions.md).
- **Scalability.** With 500 particles, there are 124,750 potential collision pairs each frame. Work grows quadratically.
- **Stability.** Random forcing depends on frame rate, and motion, drawing and collision resolution are interleaved within a frame.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).
