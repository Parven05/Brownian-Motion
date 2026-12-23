# Brownian Motion

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

A simple 2D particle simulation inspired by Brownian motion, written in C++ using [raylib](https://www.raylib.com/).

Particles move under small random forces, bounce off the window boundaries, and interact through elastic collisions. Four larger, colored particles make individual movement easier to follow.

![Brownian Motion simulation](https://github.com/user-attachments/assets/e1ea43fd-0d4c-464c-8200-1a6b86bf6f10)

## Getting started

1. Install Visual Studio with the Desktop development with C++ workload and obtain an x64 raylib build compatible with MSVC.
2. Open `Brownian-Motion.sln` and configure the raylib include and library paths.
3. Select `Release | x64` and run the project.

See the [setup guide](docs/getting-started.md) for the full configuration.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Set up, build, and run the project. |
| [Project structure](docs/project-structure.md) | Understand the source files and simulation loop. |
| [Particle motion](docs/particle-motion.md) | Learn how forces, velocity, and position are calculated. |
| [Collisions](docs/collisions.md) | Understand boundary and particle-to-particle collisions. |

## AI declaration

The original project code was written without AI assistance. AI was used to write this README and the accompanying documentation. See [AI-DECLARATION.md](AI-DECLARATION.md) for details.

## License

Released under the [MIT License](LICENSE).
