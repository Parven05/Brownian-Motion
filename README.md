# Brownian Motion

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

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
| [Particle motion](docs/particle-motion.md) | Random forces, velocity, position and model limitations |
| [Collisions](docs/collisions.md) | Boundary and particle collisions, including solver limitations |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).
