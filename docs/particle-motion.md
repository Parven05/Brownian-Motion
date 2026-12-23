# Particle motion

[Back to README](../README.md)

Brownian motion describes the irregular movement of small particles caused by interactions with surrounding molecules. This project recreates the visual effect by applying random forces to circles in two dimensions.

The movement logic lives in [`Particle::Move()`](../src/particle.cpp).

## Initialization

Each particle starts with mass 2, a radius of 10 pixels, and a white color. During initialization, its center is placed at a random screen coordinate and both velocity components are independently chosen between 50 and 100 pixels per second.

The first four particles have a radius of 40 pixels and are colored green, red, blue, and yellow. All particles have the same mass regardless of radius.

## Random force

Every frame, each particle receives a small random force along both axes.

```cpp
float sigma = 15.0f;
float randX = sigma * (GetRandomValue(-50, 50) / 100.0f);
float randY = sigma * (GetRandomValue(-50, 50) / 100.0f);
Vector2 randomForce = { randX, randY };
```

Each component takes a uniformly distributed discrete value from −7.5 to 7.5. A force can push a particle left, right, up, or down.

## Forces and acceleration

The total force combines gravity with the random force.

$$
\mathbf{F}_{\text{total}} = m\mathbf{g} + \mathbf{F}_{\text{random}}
$$

Gravity is currently zero. Using Newton's second law, acceleration is calculated by dividing the total force by the particle's mass.

$$
\mathbf{a} = \frac{\mathbf{F}_{\text{total}}}{m}
$$

## Updating velocity and position

The simulation uses semi-implicit Euler integration. It first updates velocity using the acceleration, then updates position using the new velocity.

$$
\mathbf{v}_{t+\Delta t} = \mathbf{v}_t + \mathbf{a}\Delta t
$$

$$
\mathbf{x}_{t+\Delta t} = \mathbf{x}_t + \mathbf{v}_{t+\Delta t}\Delta t
$$

In the source, raymath provides the vector arithmetic.

```cpp
velocity = Vector2Add(velocity, Vector2Scale(acceleration, dt));
position = Vector2Add(position, Vector2Scale(velocity, dt));
```

The time step `dt` comes from raylib's `GetFrameTime()`. At 60 FPS, a typical frame lasts about 0.0167 seconds. Multiplying by this time step makes the integration account for elapsed time.

## Adjusting motion

| Parameter | Effect |
| --- | --- |
| `sigma` | A larger value produces stronger random changes in velocity. |
| `mass` | A larger mass produces less acceleration under the same random force. |
| Initial velocity range | Controls how fast particles move at startup. |
| `gravity` | Adds a consistent acceleration in a chosen direction. |

## Model limitations

This is a simplified visual model of Brownian motion. It uses discrete uniform noise, inertial particle movement, and elastic collisions. The model omits fluid drag, thermal equilibrium, and a physical diffusion coefficient. Because a new random force is sampled each frame, its statistical effect also depends on the frame rate.

For background on the physical phenomenon, see [Brownian motion](https://en.wikipedia.org/wiki/Brownian_motion).

Continue with [collisions](collisions.md).
