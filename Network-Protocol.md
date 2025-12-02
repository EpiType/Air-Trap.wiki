# Network Protocol & Architecture

This document details the communication layer located in `common/include/network/`.

## 1. Network Architecture



[Image of Client Server Game Architecture Diagram]


The game uses a **Client-Server** model with an authoritative server.
* **Protocol:** UDP (via `UdpSocket.hpp`) is used for all gameplay data to ensure low latency.
* **Serialization:** We use a custom binary serialization to minimize bandwidth usage.

### 1.1 Classes
* **`NetworkServer.hpp`**: Manages the server lifecycle, accepts new clients, and runs the main broadcast loop.
* **`NetworkClient.hpp`**: Handles connection to the server and processes incoming world updates.

---

## 2. Binary Protocol (`Protocol.hpp`)

All data sent over the network follows a strict binary structure defined in `Protocol.hpp`.

### 2.1 Packet Header
Every packet starts with a fixed-size header:

| Field | Type | Size | Description |
| :--- | :--- | :--- | :--- |
| **Magic** | `uint16_t` | 2 bytes | Safety check (e.g., `0xBEEF`). |
| **OpCode** | `uint8_t` | 1 byte | Identifies the command type. |
| **SeqId** | `uint32_t` | 4 bytes | Sequence number for ordering/reliability. |
| **Size** | `uint16_t` | 2 bytes | Size of the payload following the header. |

### 2.2 OpCodes Table

| OpCode | Name | Payload Data | Direction |
| :--- | :--- | :--- | :--- |
| `0x01` | `CONNECT` | `None` | Client -> Server |
| `0x02` | `DISCONNECT` | `None` | Any |
| `0x10` | `INPUT` | `struct { bool up, down, left, right, shoot; }` | Client -> Server |
| `0x20` | `ENTITY_UPDATE` | `struct { uint32 net_id; float x; float y; }` | Server -> Client |
| `0x21` | `ENTITY_SPAWN` | `struct { uint32 net_id; uint8 sprite_id; }` | Server -> Client |

---

## 3. Lag Compensation

*(To be implemented in Track 2)*
Currently, the client interpolates the positions received in `ENTITY_UPDATE` packets to provide smooth rendering between server ticks.