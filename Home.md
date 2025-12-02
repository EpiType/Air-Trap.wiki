
# R-TYPE: A Networked Game Engine Project

![](https://www.nintendo.com/eu/media/images/10_share_images/games_15/virtual_console_wii_u_7/H2x1_WiiUVC_RType.jpg)

> "A Game Engine That ROARS!"

---

<p align="center">
  <a href="#">
    <img alt="Build Status" src="https://img.shields.io/badge/build-passing-brightgreen?style=flat-square&logo=github-actions">
  </a>
  <a href="#">
    <img alt="Language" src="https://img.shields.io/badge/language-C%2B%2B23-blue?style=flat-square&logo=cplusplus">
  </a>
  <a href="#">
    <img alt="Platform" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20MacOS-lightgrey?style=flat-square">
  </a>
  <a href="#">
    <img alt="Network" src="https://img.shields.io/badge/network-UDP-orange?style=flat-square">
  </a>
    <a href="#">
    <img alt="Engine Architecture" src="https://img.shields.io/badge/architecture-ECS-purple?style=flat-square">
  </a>
</p>

---

## Project Overview

Welcome to the official documentation for our **R-Type** project.

This project is a technical demonstration of advanced C++ software engineering. The core goal was to build a robust, **custom-made Game Engine** capable of handling a real-time networked multiplayer experience.

We adopted a strict separation between the Engine Core and the Game Logic, ensuring modularity, performance, and maintainability across Linux and Windows platforms.

### The Game in Action

![Gameplay Showcase](https://i.redd.it/2mqa9gyydilz.gif)

*Pre-alpha footage of multiplayer gameplay running on our custom ECS engine.*

---

## Key Features

### The Engine Core
* **Custom ECS (Entity-Component-System):** A Data-Oriented design pattern for high-performance entity management and decoupled systems.
* **Cross-Platform Build:** Fully automated CMake build system supporting both GCC/Clang (Linux) and MSVC (Windows).
* **Dependency Management:** Clean 3rd-party library handling using a Package Manager.

### Networking & Architecture
* **Authoritative Server:** The server is the single source of truth, running the game logic frame by frame.
* **Multithreaded Server:** Non-blocking I/O handling multiple clients concurrently without stalling the main game loop.
* **Binary Protocol:** A custom, highly optimized UDP binary protocol designed for real-time state synchronization.

### The R-Type Game
* **Classic Gameplay:** Horizontal scrolling, waves of Bydos, and challenging environment.
* **Multiplayer Co-op:** Up to 4 players fighting together over the network.

---

## Documentation Navigator

### For Players & Graders (Quick Start)

| Section | Description |
| :--- | :--- |
| [**📥 Installation Guide**](./Installation-Guide) | How to build and run the Client and Server on Linux & Windows. |
| [**🎮 User Manual & Accessibility**](./User-Manual) | Game controls, rules, and accessibility features. |

### For Developers (Engine Deep Dive)

| Section | Description |
| :--- | :--- |
| [**🏛️ High-Level Architecture**](./Architecture-Overview) | Global diagrams illustrating the Client-Server-Engine split. |
| [**🧠 The ECS Core**](./Engine-ECS) | Deep dive into our Registry, Systems, and Component design. |
| [**📡 Network Protocol (RFC)**](./Network-Protocol-RFC) | Technical specification of our binary packets and reliability layer. |
| [**📈 Comparative Study**](./Technical-Choices) | Justification of our technical stack choices (Libraries, Patterns). |

---

## The Team

We are a team of passionate developers, with clear technical and managerial responsibilities.

| Member | Role & Key Responsibilities | Focus Areas |
| :--- | :--- | :--- |
| **Angel S.** | **Tech Lead / Fullstack**<br>Project Management, QA & Code Review | **Global Supervision ("All")**<br>CI/CD, Workflow standards |
| **Robin T.** | **Lead Architect**<br>Network Engineer | **Core Architecture (Focus)**<br>Network Implementation |
| **Elias JHL** | **Tech Lead / Lead Network**<br>Project Management & QA (PR Checks) | **Network Engine (Focus)**<br>Reliability & Protocols<br>General Support |
| **Enzo L. C.** | **Lead Gameplay**<br>Team Management (assigned to Brahim) | **Game Logic (Focus)**<br>Network Integration<br>Game Systems |
| **Brahim B.** | **Game & Network Developer** | **Gameplay Implementation**<br>Network Features |

---
*Epitech - Advanced C++ Knowledge Unit - R-Type Project*