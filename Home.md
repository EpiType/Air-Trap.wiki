# R-TYPE: A Networked Game Engine Project

![Project Banner]([LINK_TO_YOUR_BANNER_IMAGE.png])

> "A Game Engine That ROARS!"

---

<p align="center">
  <a href="#">
    <img alt="Build Status" src="https://img.shields.io/badge/build-passing-brightgreen?style=flat-square&logo=github-actions">
  </a>
  <a href="#">
    <img alt="Language" src="https://img.shields.io/badge/language-C%2B%2B20-blue?style=flat-square&logo=cplusplus">
  </a>
  <a href="#">
    <img alt="Platform" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-lightgrey?style=flat-square">
  </a>
  <a href="#">
    <img alt="Network" src="https://img.shields.io/badge/network-UDP%20%2F%20TCP-orange?style=flat-square">
  </a>
    <a href="#">
    <img alt="Engine Architecture" src="https://img.shields.io/badge/architecture-ECS-purple?style=flat-square">
  </a>
</p>

---

## 🚀 Project Overview

Welcome to the official documentation for our **R-Type** project.

This project is not just a remake of the classic 90s horizontal shooter; it is a technical demonstration of advanced C++ software engineering. The core goal was to build a robust, **custom-made Game Engine** capable of handling a real-time networked multiplayer experience.

We adopted a strict separation between the Engine Core and the Game Logic, ensuring modularity, performance, and maintainability across Linux and Windows platforms.

### 🎮 The Game in Action

![Gameplay Showcase]([LINK_TO_GAMEPLAY_GIF.gif])
*Pre-alpha footage of multiplayer gameplay running on our custom ECS engine.*

---

## ✨ Key Features

### The Engine Core
* **Custom ECS (Entity-Component-System):** A Data-Oriented design pattern for high-performance entity management and decoupled systems.
* **Cross-Platform Build:** Fully automated CMake build system supporting both GCC/Clang (Linux) and MSVC (Windows).
* **Dependency Management:** Clean 3rd-party library handling using a Package Manager (Conan/Vcpkg).

### Networking & Architecture
* **Authoritative Server:** The server is the single source of truth, running the game logic frame by frame.
* **Multithreaded Server:** Non-blocking I/O handling multiple clients concurrently without stalling the main game loop.
* **Binary Protocol:** A custom, highly optimized UDP binary protocol designed for real-time state synchronization (documented in our [RFC](./Network-RFC)).

### The R-Type Game
* **Classic Gameplay:** Horizontal scrolling, waves of Bydos, and challenging environment.
* **Multiplayer Co-op:** Up to 4 players fighting together over the network.

---

## 📚 Documentation Navigator

New to the project? Start here to navigate our technical documentation.

### 🟢 For Players & Graders (Quick Start)

| Section | Description |
| :--- | :--- |
| [**📥 Installation Guide**](./Installation-Guide) | How to build and run the Client and Server on Linux & Windows. |
| [**🎮 User Manual & Accessibility**](./User-Manual) | Game controls, rules, and accessibility features. |

### 🟡 For Developers (Engine Deep Dive)

| Section | Description |
| :--- | :--- |
| [**🏛️ High-Level Architecture**](./Architecture-Overview) | Global diagrams illustrating the Client-Server-Engine split. |
| [**🧠 The ECS Core**](./Engine-ECS) | Deep dive into our Registry, Systems, and Component design. |
| [**📡 Network Protocol (RFC)**](./Network-Protocol-RFC) | Technical specification of our binary packets and reliability layer. |
| [**📈 Comparative Study**](./Technical-Choices) | Justification of our technical stack choices (Libraries, Patterns). |

---

## 👥 The Team

This project was crafted with ❤️ and lots of caffeine by:

* **[Member 1 Name]** - *[Role/Specialty, e.g., Network Lead]*
* **[Member 2 Name]** - *[Role/Specialty, e.g., Engine Core & ECS]*
* **[Member 3 Name]** - *[Role/Specialty, e.g., Gameplay & Physics]*
* **[Member 4 Name]** - *[Role/Specialty, e.g., Graphics & Client integration]*

---
*Epitech - Advanced C++ Knowledge Unit - R-Type Project*