# RFC 001: Air-Trap Binary Network Protocol

| Meta | Data |
| :--- | :--- |
| **Status** | Draft Standard |
| **Version** | 1.0.0 |
| **Date** | December 2025 |
| **Author** | Air-Trap Team |
| **Transport** | UDP (User Datagram Protocol) |
| **Port** | 4242 (Default) |

---

## 1. Abstract

This document defines the binary communication protocol used by the **Air-Trap Game Engine**.
It is designed for **Real-Time**, **Low-Latency**, and **Bandwidth-Efficient** state synchronization between an Authoritative Server and multiple Clients.

The protocol operates exclusively over **UDP** to avoid Head-of-Line blocking, implementing a custom reliability layer (Virtual Connection) for critical messages.

---

## 2. Architecture & Conventions

[Image of Client Server Game Architecture Diagram]

### 2.1 Data Representation
To ensure cross-platform compatibility (e.g., betwen ARM M1/M2 and x86 Windows):

* **Byte Order:** All multi-byte integers (`uint16`, `uint32`, `float`) MUST be encoded in **Little Endian** (LE).
* **Floating Point:** IEEE 754 Single Precision (32-bit).
* **Alignment:** Packets are packed (`#pragma pack(1)`). No compiler padding bytes are allowed between fields.

### 2.2 Classes Overview
* **`NetworkServer`**: Manages the server lifecycle, accepts new clients, and runs the main broadcast loop.
* **`NetworkClient`**: Handles connection to the server and processes incoming world updates.

---

## 3. Packet Structure

Every UDP Datagram sent MUST start with a fixed-size **8-Byte Common Header**.

### 3.1 Common Header Diagram

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Magic Number (0xA1B2)    |          Sequence ID          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|             Ack ID            |     OpCode    |    Reserved   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                       Payload Body...                         |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C, S: 1. Connection Handshake
    C->>S: [0x01] HELLO
    S-->>C: [0x02] WELCOME (ClientID: 42)
    
    Note over C, S: 2. Gameplay Loop (UDP 60Hz)
    loop Every Tick
        C->>S: [0x10] INPUT_TICK (Keys Bitmask)
        S-->>C: [0x20] ENTITY_SNAPSHOT (Positions)
    end
    
    Note over C, S: 3. Disconnection
    C->>S: [0x03] DISCONNECT
```
### 3.2 Header Fields

Offset | Field | Type | Description
-- | -- | -- | --
0x00 | Magic Number | uint16_t | Constant 0xA1B2. Identifies the protocol and rejects garbage traffic.
0x02 | Sequence ID | uint16_t | Incrementing ID. Used for packet ordering & packet loss detection.
0x04 | Ack ID | uint16_t | The last Sequence ID received from the peer (Piggybacking).
0x06 | OpCode | uint8_t | Command Identifier (see Section 4).
0x07 | Reserved | uint8_t | Padding for 8-byte alignment (Reserved for flags).

## 4. Operation Codes (OpCodes)
The OpCode field determines the structure of the Payload following the header.

### 4.1 Connection Management

OpCode | Mnemonic | Direction | Payload | Description
-- | -- | -- | -- | --
0x01 | HELLO | C -> S | None | Client requests connection.
0x02 | WELCOME | S -> C | uint16_t client_id | Server accepts connection and assigns ID.
0x03 | DISCONNECT | Any | None | Graceful disconnection.


### 4.2 Gameplay (Client -> Server)

OpCode | Mnemonic | Payload | Description
-- | -- | -- | --
0x10 | INPUT_TICK | uint8_t bitmask | The current state of inputs (pressed/released).

Input Optimization (Bitmask): To save bandwidth, inputs are packed into a single byte.

Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
-- | -- | -- | -- | -- | -- | -- | -- | -- 
Action | N/A | N/A | BOMB | SHOOT | RIGHT | LEFT | DOWN | UP

### 4.3 Game State (Server -> Client)

OpCode | Mnemonic | Payload Structure | Description
-- | -- | -- | --
0x20 | ENTITY_SNAPSHOT | Variable | Update position/state of an entity (High Frequency).
0x21 | ENTITY_SPAWN | Fixed | Create a new entity visual representation.
0x22 | ENTITY_DEATH | uint32_t net_id | Destroy an entity.


## 5. Payload Definitions
This section details the binary layout of complex payloads using C++ structs.

### 5.1 `ENTITY_SNAPSHOT` (0x20)

Sent 60 times/second for moving entities.

```cpp
struct EntitySnapshotPayload {
    uint32_t net_id;   // Unique Network ID
    float x;           // X Position (World Coordinates)
    float y;           // Y Position (World Coordinates)
    int16_t angle;     // Rotation (mapped 0-360 -> 0-65535)
    uint8_t hp;        // Current Health (0-255)
}; 
// Size:15 byte
```

## 5.2 `ENTITY_SPAWN` (0x21)

Sent when an entity enters the client's view or is created.

```cpp
struct EntitySpawnPayload {
    uint32_t net_id;   // Unique Network ID
    uint8_t type;      // 0=Player, 1=Enemy_Basic, 2=Missile...
    float x;           
    float y;           
    // Static data (like texture ID) is inferred from 'type' on Client side
};
```

## 6. Reliability & Congestion Control
Since UDP is unreliable, we implement a custom layer on top of the Header.

### 6.1 Packet Loss Detection

The receiver tracks the Sequence ID.

- If `NewSeq > LastSeq + 1`: Packet loss occurred.

- If `NewSeq < LastSeq`: Packet arrived out of order.

  - Snapshots: Discarded (we don't want old positions).

  - Events: Processed if not already handled.

### 6.2 The ACK System (Piggybacking)

Every packet sent contains the `Ack ID` field.

- We do not send empty ACK packets (waste of bandwidth).

- Instead, when the Client sends `INPUT_TICK`, it fills `Ack ID` with the last `SeqID` received from Server.

- If the Server sees that a critical packet (e.g., `ENTITY_DEATH`) was not `ACKed` within RTT * 1.5, it resends it.

## 7. Security Considerations
To prevent simplistic attacks:

- Magic Number Check: Any packet not starting with 0xA1B2 is silently dropped.

- Size Validation: If Payload Size > MTU (~1400 bytes), the packet is dropped to avoid buffer overflows.

- Sanity Check: Coordinates received from clients (if any) are validated server-side (Authoritative Server) to prevent speed-hacking.


