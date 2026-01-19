# R-Type Project Diagrams

This document contains Mermaid diagrams representing the architecture, class hierarchy, and class relationships of the R-Type project.

## 1. Architecture Diagram

```mermaid
graph TB
    subgraph "Client Application"
        CA[Application]
        CS[Client Systems]
        CR[Client Registry]
        CN[ClientNetwork]
        
        subgraph "Client Scenes"
            MenuScene[Menu Scene]
            LoginScene[Login Scene]
            LobbyScene[Lobby Scene]
            CreateRoomScene[Create Room Scene]
            RoomWaitingScene[Room Waiting Scene]
            PlayingScene[Playing Scene]
            PauseScene[Pause Scene]
            GameOverScene[Game Over Scene]
            SettingsScene[Settings Scene]
            KeyBindingScene[Key Binding Scene]
            GamepadSettingsScene[Gamepad Settings Scene]
            ModMenuScene[Mod Menu Scene]
        end
        
        subgraph "Client Systems"
            InputSystem[Input System]
            RenderSystem[Render System]
            AnimationSystem[Animation System]
            AudioSystem[Audio System]
            UISystem[UI System]
            UIRenderSystem[UI Render System]
            ParallaxSystem[Parallax System]
            ShieldSystem[Shield System]
            ScoreSystem[Score System]
            NetworkSyncSystemC[Network Sync System]
        end
        
        CA --> CS
        CA --> CR
        CA --> CN
        CS --> CR
        MenuScene --> LobbyScene
        LobbyScene --> CreateRoomScene
        LobbyScene --> RoomWaitingScene
        RoomWaitingScene --> PlayingScene
        PlayingScene --> PauseScene
        PlayingScene --> GameOverScene
    end
    
    subgraph "Server Application"
        GM[GameManager]
        SR[Server Registry]
        SN[ServerNetwork]
        RS[Room System]
        
        subgraph "Server Systems"
            AuthSystem[Auth System]
            PlayerSystem[Player System]
            EntitySystem[Entity System]
            RoomSystem[Room System]
            NetworkSyncSystemS[Network Sync System]
            MovementSystem[Movement System]
            PlayerMovementSystem[Player Movement System]
            PlayerShootSystem[Player Shoot System]
            EnemyAISystem[Enemy AI System]
            EnemyShootSystem[Enemy Shoot System]
            CollisionSystem[Collision System]
            BulletCleanupSystem[Bullet Cleanup System]
            LevelSystem[Level System]
            HomingSystem[Homing System]
            BoomerangSystem[Boomerang System]
        end
        
        subgraph "Server Game Logic"
            Room[Room]
            Player[Player]
            LevelData[Level Data]
        end
        
        GM --> SR
        GM --> SN
        GM --> RS
        GM --> Room
        Room --> Player
    end
    
    subgraph "Common/Shared"
        subgraph "ECS Core"
            Registry[Registry]
            Entity[Entity]
            ISystem[ISystem Interface]
            SystemManager[System Manager]
            SparseArray[Sparse Array]
            ZipView[Zip View]
            Signature[Signature]
        end
        
        subgraph "Network Layer"
            INetwork[INetwork]
            IEventPublisher[IEvent Publisher]
            Session[Session]
            Packet[Packet Structures]
        end
        
        subgraph "Components"
            Transform[Transform]
            Velocity[Velocity]
            NetworkId[Network ID]
            EntityType[Entity Type]
            Health[Health]
            Damage[Damage]
            Sprite[Sprite]
            Animation[Animation]
            InputComponent[Input Component]
            BoundingBox[Bounding Box]
            Controllable[Controllable]
            SimpleWeapon[Simple Weapon]
            Ammo[Ammo]
            MovementPattern[Movement Pattern]
            Shield[Shield]
            DoubleFire[Double Fire]
            Homing[Homing]
            Boomerang[Boomerang]
            Powerup[Powerup]
        end
        
        subgraph "Utilities"
            Logger[Logger]
            Error[Error]
            Math[Math Utilities]
            Config[Config]
        end
    end
    
    CN <-->|TCP/UDP| SN
    CS -.->|uses| Registry
    GM -.->|uses| Registry
    ISystem -.->|operates on| Registry
    Registry -->|manages| Entity
    Registry -->|stores| SparseArray
    SN -.->|implements| INetwork
    CN -.->|implements| INetwork
    SN -.->|implements| IEventPublisher
    CN -.->|implements| IEventPublisher
    
    style CA fill:#e1f5ff
    style GM fill:#ffe1e1
    style Registry fill:#fff4e1
    style INetwork fill:#e8f5e9
```

## 2. ECS Class Hierarchy

```mermaid
classDiagram
    class ISystem {
        <<interface>>
        +update(Registry& registry, float deltaTime) void
        +init(Registry& registry) void
        +shutdown(Registry& registry) void
    }
    
    class Registry {
        -std::unordered_map components
        -std::deque~Entity~ entities
        -std::vector~Entity~ freeList
        +spawn() Entity
        +kill(Entity entity) void
        +subscribe~T~() SparseArray~T~&
        +add~T~(Entity entity, Args... args) T&
        +get~T~() SparseArray~T~&
        +has~T~(Entity entity) bool
        +remove~T~(Entity entity) void
        +isAlive(Entity entity) bool
    }
    
    class Entity {
        -uint32_t index
        -uint32_t generation
        +operator==(Entity) bool
        +getId() uint32_t
    }
    
    class SparseArray~T~ {
        -std::vector~std::optional~T~~ data
        +insert(Entity entity, T value) void
        +erase(Entity entity) void
        +get(Entity entity) std::optional~T~&
        +has(Entity entity) bool
        +begin() iterator
        +end() iterator
    }
    
    class ISparseArray {
        <<interface>>
        +erase(Entity entity) void
        +has(Entity entity) bool
    }
    
    class SystemManager {
        -std::vector~std::unique_ptr~ISystem~~ systems
        +registerSystem~T~(Args... args) void
        +updateAll(Registry& registry, float dt) void
        +initAll(Registry& registry) void
        +shutdownAll(Registry& registry) void
    }
    
    class ZipView~Components...~ {
        +begin() iterator
        +end() iterator
        +each(Func func) void
    }
    
    class Signature {
        -std::bitset bits
        +set(size_t pos) void
        +test(size_t pos) bool
    }
    
    %% Server Systems
    class AuthSystem {
        +update(Registry&, float) void
        +init(Registry&) void
    }
    
    class PlayerSystem {
        +update(Registry&, float) void
    }
    
    class MovementSystem {
        +update(Registry&, float) void
    }
    
    class PlayerMovementSystem {
        +update(Registry&, float) void
    }
    
    class PlayerShootSystem {
        +update(Registry&, float) void
    }
    
    class EnemyAISystem {
        +update(Registry&, float) void
    }
    
    class EnemyShootSystem {
        +update(Registry&, float) void
    }
    
    class CollisionSystem {
        +update(Registry&, float) void
    }
    
    class BulletCleanupSystem {
        +update(Registry&, float) void
    }
    
    class LevelSystem {
        +update(Registry&, float) void
    }
    
    class HomingSystem {
        +update(Registry&, float) void
    }
    
    class BoomerangSystem {
        +update(Registry&, float) void
    }
    
    class RoomSystem {
        +update(Registry&, float) void
    }
    
    class EntitySystem {
        +update(Registry&, float) void
    }
    
    class NetworkSyncSystemServer {
        +update(Registry&, float) void
    }
    
    %% Client Systems
    class InputSystem {
        +update(Registry&, float) void
    }
    
    class RenderSystem {
        +update(Registry&, float) void
    }
    
    class AnimationSystem {
        +update(Registry&, float) void
    }
    
    class AudioSystem {
        +update(Registry&, float) void
    }
    
    class UISystem {
        +update(Registry&, float) void
    }
    
    class UIRenderSystem {
        +update(Registry&, float) void
    }
    
    class ParallaxSystem {
        +update(Registry&, float) void
    }
    
    class ShieldSystem {
        +update(Registry&, float) void
    }
    
    class ScoreSystem {
        +update(Registry&, float) void
    }
    
    class NetworkSyncSystemClient {
        +update(Registry&, float) void
    }
    
    %% Inheritance relationships
    ISystem <|.. AuthSystem
    ISystem <|.. PlayerSystem
    ISystem <|.. MovementSystem
    ISystem <|.. PlayerMovementSystem
    ISystem <|.. PlayerShootSystem
    ISystem <|.. EnemyAISystem
    ISystem <|.. EnemyShootSystem
    ISystem <|.. CollisionSystem
    ISystem <|.. BulletCleanupSystem
    ISystem <|.. LevelSystem
    ISystem <|.. HomingSystem
    ISystem <|.. BoomerangSystem
    ISystem <|.. RoomSystem
    ISystem <|.. EntitySystem
    ISystem <|.. NetworkSyncSystemServer
    
    ISystem <|.. InputSystem
    ISystem <|.. RenderSystem
    ISystem <|.. AnimationSystem
    ISystem <|.. AudioSystem
    ISystem <|.. UISystem
    ISystem <|.. UIRenderSystem
    ISystem <|.. ParallaxSystem
    ISystem <|.. ShieldSystem
    ISystem <|.. ScoreSystem
    ISystem <|.. NetworkSyncSystemClient
    
    ISparseArray <|.. SparseArray
    
    Registry *-- Entity
    Registry *-- SparseArray
    SystemManager o-- ISystem
    Registry ..> ZipView
    Registry ..> Signature
```

## 3. Class Diagrams - Main Components

### 3.1 Network Layer

```mermaid
classDiagram
    class INetwork {
        <<interface>>
        +start() void
        +stop() void
        +send(sessionId, packet) void
        +receive() void
        +isRunning() bool
    }
    
    class IEventPublisher {
        <<interface>>
        +subscribe(EventType, callback) void
        +publish(Event) void
    }
    
    class ServerNetwork {
        -asio::io_context ioContext
        -asio::ip::tcp::acceptor tcpAcceptor
        -asio::ip::udp::socket udpSocket
        -std::thread ioThread
        -std::unordered_map~uint32_t, Session~ sessions
        +ServerNetwork(port)
        +start() void
        +stop() void
        +send(sessionId, packet) void
        +broadcast(packet) void
        -acceptConnections() void
        -handleTCPReceive() void
        -handleUDPReceive() void
    }
    
    class ClientNetwork {
        -asio::io_context ioContext
        -asio::ip::tcp::socket tcpSocket
        -asio::ip::udp::socket udpSocket
        -std::thread ioThread
        -uint32_t sessionId
        +ClientNetwork()
        +connect(host, port) bool
        +disconnect() void
        +send(packet) void
        -handleReceive() void
    }
    
    class Session {
        -uint32_t sessionId
        -asio::ip::tcp::socket tcpSocket
        -asio::ip::udp::endpoint udpEndpoint
        -bool authenticated
        +Session(sessionId, socket)
        +getId() uint32_t
        +isAuthenticated() bool
        +setAuthenticated(bool) void
        +getTCPSocket() tcp::socket&
        +getUDPEndpoint() udp::endpoint&
    }
    
    class Packet {
        <<struct>>
        +PacketType type
        +uint32_t sessionId
        +uint32_t sequenceNumber
        +uint32_t payloadSize
        +std::vector~uint8_t~ payload
    }
    
    INetwork <|.. ServerNetwork
    INetwork <|.. ClientNetwork
    IEventPublisher <|.. ServerNetwork
    IEventPublisher <|.. ClientNetwork
    ServerNetwork o-- Session
    ServerNetwork ..> Packet
    ClientNetwork ..> Packet
    Session ..> Packet
```

### 3.2 Scene Management (Client)

```mermaid
classDiagram
    class IScene {
        <<interface>>
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class MenuScene {
        -Registry& uiRegistry
        -ClientNetwork& network
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
        -createUI() void
    }
    
    class LoginScene {
        -Registry& uiRegistry
        -ClientNetwork& network
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class LobbyScene {
        -Registry& uiRegistry
        -ClientNetwork& network
        -GameState& state
        -std::vector~RoomInfo~ rooms
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
        +refreshRoomList() void
    }
    
    class CreateRoomScene {
        -Registry& uiRegistry
        -ClientNetwork& network
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
        +createRoom() void
    }
    
    class RoomWaitingScene {
        -Registry& uiRegistry
        -ClientNetwork& network
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class PlayingScene {
        -Registry& gameRegistry
        -ClientNetwork& network
        -GameState& state
        -SystemManager& systems
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class PauseScene {
        -Registry& uiRegistry
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class GameOverScene {
        -Registry& uiRegistry
        -GameState& state
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class SettingsScene {
        -Registry& uiRegistry
        -Settings& settings
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class KeyBindingScene {
        -Registry& uiRegistry
        -Settings& settings
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class GamepadSettingsScene {
        -Registry& uiRegistry
        -Settings& settings
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    class ModMenuScene {
        -Registry& uiRegistry
        -std::vector~ModInfo~ mods
        +onEnter() void
        +onExit() void
        +handleEvent(sf::Event) void
        +update(float dt) void
    }
    
    IScene <|.. MenuScene
    IScene <|.. LoginScene
    IScene <|.. LobbyScene
    IScene <|.. CreateRoomScene
    IScene <|.. RoomWaitingScene
    IScene <|.. PlayingScene
    IScene <|.. PauseScene
    IScene <|.. GameOverScene
    IScene <|.. SettingsScene
    IScene <|.. KeyBindingScene
    IScene <|.. GamepadSettingsScene
    IScene <|.. ModMenuScene
```

### 3.3 Game Management (Server)

```mermaid
classDiagram
    class GameManager {
        -ServerNetwork& network
        -std::map~uint32_t, Room~ rooms
        -std::map~uint32_t, Player~ players
        -SystemManager systemManager
        -Registry registry
        -bool running
        +GameManager(ServerNetwork&)
        +gameLoop() void
        +startGame(Room&) void
        -processNetworkEvents() void
        -updateRooms(float dt) void
        -handlePlayerInput(sessionId, input) void
        -handleCreateRoom(sessionId, roomData) void
        -handleJoinRoom(sessionId, roomId) void
        -handleLeaveRoom(sessionId) void
    }
    
    class Room {
        <<enum State>>
        Waiting
        InGame
        Finished
        <<enum RoomType>>
        Lobby
        Public
        Private
        <<enum PlayerType>>
        None
        Player
        Spectator
        -Registry& registry
        -NetworkSyncSystem& network
        -uint32_t id
        -std::string name
        -uint32_t maxPlayers
        -float difficulty
        -float speed
        -RoomType type
        -State state
        -std::vector~Player~ players
        -uint32_t levelId
        -uint32_t seed
        +Room(registry, network, id, name, maxPlayers, ...)
        +addPlayer(Player&) bool
        +removePlayer(uint32_t sessionId) void
        +start() void
        +update(float dt) void
        +getState() State
        +getPlayers() vector~Player~&
        +isFull() bool
    }
    
    class Player {
        -uint32_t sessionId
        -std::string username
        -Entity entity
        -uint32_t score
        -bool ready
        -bool alive
        +Player(sessionId, username)
        +getSessionId() uint32_t
        +getUsername() string
        +getEntity() Entity
        +setEntity(Entity) void
        +isReady() bool
        +setReady(bool) void
        +isAlive() bool
        +setAlive(bool) void
    }
    
    class LevelData {
        -uint32_t levelId
        -std::string name
        -std::vector~EnemyWave~ waves
        -float difficulty
        +LevelData(levelId)
        +load(path) bool
        +getWaves() vector~EnemyWave~&
    }
    
    GameManager *-- Room
    GameManager *-- Player
    Room o-- Player
    Room ..> LevelData
    GameManager --> Registry
    Room --> Registry
```

### 3.4 Client Application

```mermaid
classDiagram
    class Application {
        -sf::RenderWindow window
        -Registry gameRegistry
        -Registry uiRegistry
        -SystemManager systemManager
        -ClientNetwork network
        -Settings settings
        -GameState state
        -std::unique_ptr~IScene~ currentScene
        -AssetManager assetManager
        -TranslationManager translationManager
        +Application()
        +run() void
        +changeScene(SceneType) void
        -handleEvents() void
        -update(float dt) void
        -render() void
        -initSystems() void
    }
    
    class Settings {
        -uint32_t windowWidth
        -uint32_t windowHeight
        -bool fullscreen
        -uint32_t fps
        -float musicVolume
        -float sfxVolume
        -KeyBindings keyBindings
        +load(path) bool
        +save(path) bool
        +getWindowWidth() uint32_t
        +setWindowWidth(uint32_t) void
    }
    
    class GameState {
        <<enum State>>
        Menu
        Login
        Lobby
        CreateRoom
        RoomWaiting
        Playing
        Paused
        GameOver
        Settings
        -State currentState
        -uint32_t currentRoomId
        -std::string username
        +getCurrentState() State
        +setState(State) void
    }
    
    class AssetManager {
        -std::unordered_map~string, sf::Texture~ textures
        -std::unordered_map~string, sf::Font~ fonts
        -std::unordered_map~string, sf::SoundBuffer~ sounds
        -std::unordered_map~string, sf::Music~ musics
        +loadTexture(path, key) bool
        +getTexture(key) sf::Texture&
        +loadFont(path, key) bool
        +getFont(key) sf::Font&
    }
    
    class TranslationManager {
        -std::unordered_map~string, string~ translations
        -std::string currentLanguage
        +load(language) bool
        +translate(key) string
        +setLanguage(language) void
    }
    
    class EntityBuilder {
        -Registry& registry
        -AssetManager& assets
        +EntityBuilder(registry, assets)
        +createPlayer(networkId) Entity
        +createEnemy(type, position) Entity
        +createBullet(owner, position, velocity) Entity
        +createPowerup(type, position) Entity
    }
    
    Application *-- Settings
    Application *-- GameState
    Application *-- AssetManager
    Application *-- TranslationManager
    Application o-- IScene
    Application --> Registry
    Application --> SystemManager
    Application --> ClientNetwork
    EntityBuilder --> Registry
    EntityBuilder --> AssetManager
```

### 3.5 Components (Shared)

```mermaid
classDiagram
    class Transform {
        +Vec2 position
        +float rotation
        +Vec2 scale
    }
    
    class Velocity {
        +Vec2 velocity
        +Vec2 acceleration
    }
    
    class NetworkId {
        +uint32_t networkId
        +uint32_t ownerId
    }
    
    class EntityType {
        <<enum Type>>
        Player
        Enemy
        Bullet
        Powerup
        Obstacle
        +Type type
    }
    
    class Health {
        +int32_t current
        +int32_t max
        +bool invulnerable
    }
    
    class Damage {
        +int32_t damage
        +uint32_t ownerId
    }
    
    class Sprite {
        +std::string textureName
        +sf::IntRect textureRect
        +sf::Color color
        +int32_t zIndex
    }
    
    class Animation {
        +std::vector~sf::IntRect~ frames
        +uint32_t currentFrame
        +float frameTime
        +float elapsed
        +bool loop
    }
    
    class InputComponent {
        +bool moveUp
        +bool moveDown
        +bool moveLeft
        +bool moveRight
        +bool shoot
        +bool special
    }
    
    class BoundingBox {
        +Vec2 offset
        +Vec2 size
        +bool isTrigger
    }
    
    class Controllable {
        +uint32_t playerId
    }
    
    class SimpleWeapon {
        +float fireRate
        +float lastShotTime
        +int32_t damage
    }
    
    class Ammo {
        +int32_t current
        +int32_t max
        +float reloadTime
    }
    
    class MovementPattern {
        <<enum Pattern>>
        Linear
        Sinusoidal
        Circular
        Follow
        +Pattern pattern
        +float speed
        +Vec2 target
    }
    
    class Shield {
        +int32_t health
        +int32_t maxHealth
        +float rechargeRate
        +float rechargeDelay
    }
    
    class DoubleFire {
        +bool active
        +float duration
        +float remaining
    }
    
    class Homing {
        +Entity target
        +float turnSpeed
        +float maxSpeed
    }
    
    class Boomerang {
        +Vec2 origin
        +float returnSpeed
        +bool returning
    }
    
    class Powerup {
        <<enum Type>>
        Shield
        DoubleFire
        SpeedBoost
        Health
        +Type type
        +float value
    }
    
    class RoomId {
        +uint32_t roomId
    }
    
    class MovementSpeed {
        +float speed
        +float maxSpeed
    }
    
    class ParallaxLayer {
        +float scrollSpeed
        +int32_t layer
    }
```

## 4. Sequence Diagrams

### 4.1 Player Connection and Room Join

```mermaid
sequenceDiagram
    participant C as Client
    participant CN as ClientNetwork
    participant SN as ServerNetwork
    participant GM as GameManager
    participant R as Room
    
    C->>CN: connect(host, port)
    CN->>SN: TCP Connect
    SN-->>CN: Connection Accepted
    CN-->>C: Connected
    
    C->>CN: send(LoginPacket)
    CN->>SN: LoginPacket
    SN->>GM: handleLogin()
    GM->>GM: authenticate()
    GM-->>SN: AuthResponse
    SN-->>CN: AuthResponse
    CN-->>C: Authenticated
    
    C->>CN: send(RequestRoomList)
    CN->>SN: RequestRoomList
    SN->>GM: getRoomList()
    GM-->>SN: RoomListPacket
    SN-->>CN: RoomListPacket
    CN-->>C: updateRoomList()
    
    C->>CN: send(JoinRoom)
    CN->>SN: JoinRoomPacket
    SN->>GM: handleJoinRoom()
    GM->>R: addPlayer()
    R-->>GM: Success
    GM-->>SN: JoinRoomResponse
    SN-->>CN: JoinRoomResponse
    CN-->>C: Joined Room
```

### 4.2 Game Update Loop

```mermaid
sequenceDiagram
    participant C as Client
    participant CS as Client Systems
    participant CN as ClientNetwork
    participant SN as ServerNetwork
    participant GM as GameManager
    participant SS as Server Systems
    
    loop Every Frame
        C->>CS: update(dt)
        CS->>CS: InputSystem
        CS->>CN: send(InputPacket)
        
        CN->>SN: InputPacket (UDP)
        SN->>GM: processInput()
        GM->>SS: update(dt)
        SS->>SS: PlayerMovementSystem
        SS->>SS: EnemyAISystem
        SS->>SS: CollisionSystem
        SS->>SS: ...
        
        GM->>SN: sendGameState()
        SN-->>CN: GameStatePacket (UDP)
        CN->>CS: updateEntities()
        
        CS->>CS: RenderSystem
        CS->>C: display()
    end
```

## Notes

- All diagrams follow the Entity-Component-System (ECS) architecture pattern
- The server has authoritative control over game state
- Network communication uses both TCP (reliable) and UDP (fast) protocols
- Systems operate on entities with specific component combinations
- Scenes manage different states of the client application
- Components are pure data structures with no logic
