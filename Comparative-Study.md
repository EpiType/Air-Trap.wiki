# Technical & Comparative Study

This document details the architectural and technological decisions made for the **Air-Trap** project.
As mandated by the project requirements, we conducted an analysis of available technologies to select the stack that best fits the constraints of a **real-time networked game engine**.

---

## 1. Network Protocol: UDP vs. TCP

The choice of transport protocol is the most critical decision for a multiplayer game.

### The Analysis

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Reliability** | **Guaranteed.** Retransmits lost packets. | **None.** Fire and forget. |
| **Ordering** | **Guaranteed.** Packets arrive in order. | **None.** Packets can arrive out of order. |
| **Speed** | Slower. Subject to "Head-of-Line Blocking". | **Fastest.** No handshake or ACK overhead. |
| **Usage** | Web browsing, File transfer, Chat. | Streaming, VoIP, FPS Games. |

### 🏆 Our Decision: A Hybrid Approach

We chose **UDP** for the core gameplay loop and **TCP** for management.

1.  **Why UDP for Gameplay?**
    In a fast-paced shooter like R-Type, if a packet containing player coordinates is lost, retransmitting it is useless because the player has already moved. We need the *freshest* data, not the *complete* history. TCP's "Head-of-Line blocking" (waiting for a lost packet before processing new ones) would cause unacceptable input lag.

2.  **Why TCP (or Reliable UDP)?**
    Some events *must* arrive (e.g., "Player Connected", "Game Start", "ChatMessage"). For these specific non-real-time events, we ensure reliability (either via a separate TCP socket or a reliability layer over UDP).

---

## 2. Network Library: Asio vs. Raw Sockets

To implement the networking layer in C++, we compared low-level system calls against modern libraries.

### The Analysis

* **Raw Sockets (BSD/WinSock):**
    * *Pros:* No external dependencies; maximum control.
    * *Cons:* **Platform dependency hell**. Linux uses `<sys/socket.h>`, Windows uses `<winsock2.h>`. Requires manual handling of blocking/non-blocking modes.
* **Asio (Standalone):**
    * *Pros:* **Cross-platform** abstraction. Uses the **Proactor Pattern** for efficient asynchronous I/O. Standard in modern C++.
    * *Cons:* Learning curve for async callbacks.

### 🏆 Our Decision: Asio (Standalone)

We selected **Asio** (non-Boost version) because:
1.  **Portability:** It abstracts OS differences, allowing us to compile on Linux and Windows without `#ifdef` spaghetti code.
2.  **Performance:** Its asynchronous model (`io_context`) allows the server to handle multiple clients on a single thread without blocking the main game loop.

---

## 3. Architecture: ECS vs. OOP

How to structure the game entities (Players, Enemies, Bullets)?

### The Analysis

* **Object-Oriented Programming (OOP):**
    * *Approach:* `class Enemy : public Entity`, `class Boss : public Enemy`.
    * *Issue:* The **Diamond Problem**. What if we want a "Missile" that is both a "PhysicsObject" and a "RenderableObject"? Inheritance becomes rigid and deep.
    * *Memory:* Objects are scattered in the heap, causing **Cache Misses**.

* **Entity Component System (ECS):**
    * *Approach:* Composition over Inheritance. An entity is just an ID. Data is stored in arrays (`Component<Position>`).
    * *Benefit:* **Data Locality**. CPU prefetcher loves contiguous arrays. Adding behavior (e.g., making an object "Networked") is as simple as adding a component at runtime.



[Image of Entity Component System Diagram]


### 🏆 Our Decision: Custom ECS

We implemented a **Data-Oriented ECS** because R-Type involves many entities (hundreds of bullets) that share similar data but different behaviors. The performance gain from cache locality and the flexibility of composition made ECS the clear winner.

---

## 4. Graphics Library: SFML vs. SDL2 vs. Raylib

### The Analysis

| Library | Paradigm | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **SDL2** | C (Procedural) | Industry standard, robust. | Manual memory management (C-style). |
| **Raylib** | C (Immediate) | Very easy, great for prototyping. | Immediate mode can be tricky to decouple from ECS state. |
| **SFML** | C++ (OOP) | RAII compliant, object-oriented. | Development has slowed down recently. |

### 🏆 Our Decision: SFML

We chose **SFML** because it integrates naturally with **Modern C++**.
* It uses classes and references rather than pointers.
* It simplifies resource management (RAII) compared to SDL2.
* It provides a "Retained Mode" (Sprites exist as objects), which maps 1:1 with our `SpriteComponent` in the ECS.

---

## 5. Serialization: Binary vs. JSON

How to transmit data over the network?

### The Analysis

* **JSON (Text):** Human-readable, strictly structured. Great for config files. **Slow** to parse and **Heavy** in bandwidth (e.g., `{"x": 10}` is 9 bytes).
* **Binary (Raw):** Direct memory copy. **Fastest** to parse. Extremely **Light** (e.g., `uint16_t x = 10` is 2 bytes).

### 🏆 Our Decision: Hybrid

* **Configuration:** We use **JSON** for `server.json` and `client.json` because ease of editing is priority.
* **Network Packets:** We use **Custom Binary Serialization**. On a 60-tick server, saving 20 bytes per packet per client significantly reduces bandwidth usage and prevents fragmentation.

---

## 6. Build System: CMake & Conan

To ensure the project is compliant with the "Software Engineering" requirements:

* **CMake:** Chosen for its ability to generate Makefiles (Linux) and Visual Studio Solutions (Windows) from a single script.
* **Conan:** Chosen to manage dependencies (Asio, SFML, NlohmannJson). It avoids the "it works on my machine" problem by ensuring every developer compiles against the exact same library versions.