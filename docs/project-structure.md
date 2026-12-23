# Project structure

[Back to README](../README.md)

The simulation is divided into three parts. `main.cpp` runs the application, `Particle` stores and updates the state of each circle, and `Solver` handles collisions.

## Source files

```text
header/
  particle.h    Particle state and method declarations
  solver.h      Collision method declarations
src/
  main.cpp      Window, initialization, and simulation loop
  particle.cpp  Default values, random initialization, and motion
  solver.cpp    Window and circle collision handling
```

The Visual Studio solution and project files are located in the repository root. Header files declare the types and their methods, while the `.cpp` files contain their implementation.

## Particle state

| Field | Purpose |
| --- | --- |
| `position` | Center of the circle in screen coordinates. |
| `velocity` | Horizontal and vertical speed. |
| `radius` | Circle size in pixels. |
| `mass` | Mass used in motion and collision calculations. |
| `color` | Circle color. |
| `active` | Whether the particle participates in the simulation. |

`Particle::RandomInitialization()` assigns randomly chosen positions and velocities to the allocated particles and marks them active. The first four particles receive larger radii and different colors.

## Application lifecycle

`main()` opens the window, allocates an array of 500 particles, and initializes their state. It then enters a loop that continues until raylib reports that the window should close.

```mermaid
flowchart TD
    A[Open window] --> B[Allocate and initialize particles]
    B --> C{Window should close?}
    C -->|No| D[Read frame time]
    D --> E[Update, draw and resolve collisions]
    E --> F[Draw FPS and finish frame]
    F --> C
    C -->|Yes| G[Delete particles and close window]
```

## Simulation loop

On every frame, `GetFrameTime()` returns the elapsed time in seconds. `Simulate()` then iterates over the particle array. For each active particle, it performs these operations in order.

1. Update the particle's position and velocity using `Move(deltaTime)`.
2. Draw the circle.
3. Resolve collisions with the window boundaries.
4. Visit each subsequent active particle and call the circle collision solver when the outer collision condition passes.

The inner loop starts at `i + 1`, which visits each unordered pair only once per frame. With 500 active particles, this means 124,750 potential pairs each frame. The pair traversal grows quadratically as the particle count increases.

Movement, rendering, and collision resolution are interleaved in the current implementation. A correction made after a particle is drawn becomes visible on a later draw.

## Configuration

| Setting | Default | Location |
| --- | --- | --- |
| Window size | 800 × 800 | [`Window()`](../src/main.cpp) |
| Target frame rate | 60 FPS | [`Window()`](../src/main.cpp) |
| Particle count | 500 | [`main()`](../src/main.cpp) |
| Standard radius | 10 | [`Particle::Particle()`](../src/particle.cpp) |
| Colored radius | 40 | [`RandomInitialization()`](../src/particle.cpp) |
| Mass | 2 | [`Particle::Particle()`](../src/particle.cpp) |
| Random force scale | 15 | [`Move()`](../src/particle.cpp) |
| Gravity | (0, 0) | [`Move()`](../src/particle.cpp) |

See [particle motion](particle-motion.md) and [collisions](collisions.md) for the physics behind the simulation.
