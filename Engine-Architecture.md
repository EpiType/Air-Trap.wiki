# 🏛️ Engine Architecture

The Air-Trap Engine is built around a **Shared Library** architecture (`common/`) linked to both the Server and the Client. This ensures that game logic is identical on both sides, facilitating prediction and state synchronization.

## 1. Directory Structure

The engine core is located in `common/include/`.

| Module | Path | Description |
| :--- | :--- | :--- |
| **ECS** | `common/include/ecs/` | The core Entity Component System (Registry, Entities). |
| **Components** | `.../ecs/components/` | Pure data structs (Position, Velocity, etc.). |
| **Systems** | `.../ecs/systems/` | Logic processors (Physics, Rendering). |
| **Events** | `common/include/events/` | Event Bus for decoupled communication. |
| **Network** | `common/include/network/` | Socket abstractions and Protocol definitions. |

---

## 2. The ECS (Entity Component System)

We utilize a Data-Oriented design to manage game entities.

[Image of Entity Component System Diagram]

### The Registry (`Registry.hpp`)
The `Registry` class is the heart of the engine. It acts as a container for all entities and their components.
* **Sparse Arrays:** Internally, components are stored in sparse arrays to allow O(1) access and cache coherence.
* **Entity Management:** Handles creation (`spawn_entity`) and destruction (`kill_entity`) of IDs.

### Components
Found in `common/include/ecs/components/`. These are raw data containers with **no logic**.

* **`PositionComponent.hpp`**: Stores `x, y` coordinates.
* **`VelocityComponent.hpp`**: Stores `dx, dy` movement vectors.
* **`SpriteComponent.hpp`**: Stores the asset ID (linked to `assets/sprites/`) and animation state.
* **`NetworkIdComponent.hpp`**: A unique ID shared between Server and Client to synchronize specific entities over the network.

### Systems
Found in `common/include/ecs/systems/`. They inherit from `ISystem.hpp`.

1.  **`PhysicsSystem`**:
    * Iterates over entities with `Position` + `Velocity`.
    * Applies movement: `pos += vel * delta_time`.
    * Handles basic boundary checks.
2.  **`RenderingSystem`** (Client only):
    * Iterates over `Position` + `Sprite`.
    * Draws the corresponding GIF/Sprite to the SFML window.

---

## 3. The Event Bus

Located in `common/include/events/EventBus.hpp`.

To avoid tight coupling between systems (e.g., Physics needing to know about Audio), we use an **Event Bus**.
* **Publish:** Systems publish events (e.g., `CollisionEvent`).
* **Subscribe:** Other systems listen for specific events.

*Example:* When a projectile hits a player, the `PhysicsSystem` publishes a `CollisionEvent`. The `GameLogicSystem` listens to it to reduce HP, and the `AudioSystem` listens to play a sound.