# Collisions

[Back to README](../README.md)

The `Solver` handles collisions with the window boundaries and between circular particles. Both methods are implemented in [`src/solver.cpp`](../src/solver.cpp).

## Window collisions

`Solver::WindowCollision()` compares the edges of a particle with the window boundaries. A circle with center `(x, y)` and radius `r` extends from `x - r` to `x + r` horizontally and from `y - r` to `y + r` vertically.

When an edge crosses a boundary, the solver moves the circle back inside the window and reverses the corresponding velocity component.

For example, a collision with the left wall results in the following update.

```cpp
particle.position.x = particle.radius;
particle.velocity.x = -particle.velocity.x;
```

The same principle applies to the right wall and to the vertical axis. Since the velocity component is reversed without scaling, the wall response is perfectly elastic.

## Circle collisions

`Solver::CircleCollision()` considers two particles, `a` and `b`.

First, the solver calculates the displacement between their centers and its length.

$$
d = \lVert \mathbf{x}_b - \mathbf{x}_a \rVert
$$

The circles overlap when the distance between their centers is smaller than the sum of their radii.

$$
d < r_a + r_b
$$

For overlapping circles, the solver performs three operations.

1. Rotate both velocity vectors into a coordinate system in which the horizontal axis aligns with the line connecting the centers of the particles.
2. Apply a one-dimensional elastic collision equation along that axis, leaving the perpendicular components unchanged.
3. Rotate the updated velocities back into the original screen coordinate system.

The collision-axis velocity components after the collision are calculated as follows.

$$
v'_{ax} = \frac{v_{ax}(m_a-m_b)+2m_bv_{bx}}{m_a+m_b}
$$

$$
v'_{bx} = \frac{v_{bx}(m_b-m_a)+2m_av_{ax}}{m_a+m_b}
$$

Here, $m_a$ and $m_b$ denote the particle masses. The implementation sets restitution to 1, representing an elastic collision. For equal masses, the velocity components along the collision axis are exchanged.

## Separating overlapping circles

After calculating velocities, the solver moves the particle centers apart to prevent them from remaining embedded in each other.

It calculates half the overlap distance plus half a pixel of extra separation.

$$
s = \frac{r_a+r_b-d+1}{2}
$$

The displacement vector, scaled to length $s$, is applied in opposite directions to the two particles. Each particle receives an equal positional correction.

## Current implementation details

- The outer collision check in [`Simulate()`](../src/main.cpp) currently compares the second particle with itself. As a result, the solver receives virtually every active pair and performs its own distance check internally.
- Two particles with identical center positions have a distance of zero, which can cause division by zero during overlap separation.
- The collision response runs whenever circles overlap, including when they are already moving apart.
- The pair traversal is quadratic in terms of the number of particles. Increasing the number of particles can significantly increase the time spent on collision checks.

These details are useful when debugging or extending the simulation.
