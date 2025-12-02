# 📡 Network Protocol

Located in `common/include/network/`.

**To add schema**

## Overview
Communication relies on **UDP** for real-time gameplay updates, encapsulated in our `UdpSocket.hpp` class.

## The Protocol (`Protocol.hpp`)

We use a binary protocol for maximum efficiency.

### Packet Structure
All packets inherit from a common binary header structure defined in `Protocol.hpp`.

| Field | Size | Description |
| :--- | :--- | :--- |
| `MagicNumber` | 2 bytes | Protocol verification. |
| `OpCode` | 1 byte | Command ID (Move, Spawn, Die). |
| `PayloadSize` | 2 bytes | Size of the following data. |
| `Payload` | Variable | The serialized data structure. |

### Network Classes
* **`NetworkServer.hpp` (Server):** Manages the `Registry`, listens on a port, and broadcasts Entity updates to all connected clients.
* **`NetworkClient.hpp` (Client):** Connects to the server, sends Input packets, and receives World Updates to sync local entities.