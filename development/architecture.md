# METROVALE
## Technical Architecture

**Studio:** Rajo Interactive

**Project:** Metrovale

**Document Version:** 0.1

**Status:** Draft

---

## 1. System Overview

### 1.1 Architecture Overview

Metrovale will use Roblox's native client-server architecture.

The game will run on Roblox infrastructure, with the server responsible for managing important gameplay logic and player data.

The client will handle player input, user interface, and visual interactions.

### 1.2 Architecture Principles

- Use Roblox native services as the primary infrastructure.
- Separate client-side and server-side responsibilities.
- Keep gameplay systems modular.
- Validate important actions on the server.
- Protect player data.
- Avoid unnecessary external dependencies.

### 1.3 Initial Technology Stack

| Technology | Responsibility |
|---|---|
| Roblox Studio | Game development environment |
| Luau | Gameplay scripting |
| Roblox Native Services | Multiplayer and data management |
| Git & GitHub | Version control |
| VSCodium | External code editor |

---

## 2. Client-Server Architecture

### 2.1 Client Responsibilities

The client handles player-facing interactions.

Initial responsibilities:

- Player input and controls.
- User interface rendering.
- Visual effects and feedback.
- Displaying player information.
- Sending gameplay requests to the server.

### 2.2 Server Responsibilities

The server manages authoritative gameplay logic.

Initial responsibilities:

- Managing job activities.
- Validating job completion.
- Calculating and awarding virtual currency.
- Managing player progression.
- Handling important gameplay interactions.
- Loading and saving player data.

### 2.3 Client-Server Communication

Client and server communication will use Roblox RemoteEvents and RemoteFunctions when required.

Communication principles:

- Clients may request gameplay actions.
- Servers must validate incoming requests.
- Important game state changes must be controlled by the server.
- Clients must not be trusted to determine rewards or modify player data.

### 2.4 Authority Model

The server is the authoritative source for important gameplay state.

Examples:

| Gameplay Action | Authority |
|---|---|
| Player movement input | Client |
| Job completion validation | Server |
| Currency rewards | Server |
| Player data saving | Server |
| UI display | Client |
| Purchase validation | Server |

---

## 3. Core Game Systems

Metrovale will use modular gameplay systems to separate responsibilities and simplify development.

### 3.1 Player System

Responsibilities:
- Handle player joining and leaving.
- Manage player spawning.
- Initialize player session data.
- Track essential player progression.

### 3.2 Job System

Responsibilities:
- Provide available job activities.
- Manage job task progression.
- Validate job completion on the server.
- Request rewards from the Economy System.

Initial jobs:
- Delivery Driver.
- Store Assistant.

### 3.3 Economy System

Responsibilities:
- Manage player currency balance.
- Process valid currency rewards.
- Validate spending requests.
- Maintain economy consistency.

Working currency: Metro Cash (MC).

### 3.4 Vehicle System

Responsibilities:
- Handle vehicle spawning.
- Manage vehicle interactions.
- Support entering and exiting vehicles.
- Provide basic transportation.

### 3.5 Interaction System

Responsibilities:
- Handle interactions with objects.
- Support NPC interactions.
- Connect players with available activities.

### 3.6 Data Persistence System

Responsibilities:
- Load player data.
- Save essential player progress.
- Handle data-saving failures.
- Maintain data consistency.

### 3.7 User Interface System

Responsibilities:
- Display player information.
- Show job instructions and progress.
- Display currency balance.
- Provide interaction feedback.

### 3.8 System Relationships

Core gameplay systems will communicate through controlled interfaces.

Examples:
- Player System initializes player data.
- Job System requests rewards from Economy System.
- Economy System updates player currency.
- Data Persistence System stores essential player progress.
- User Interface displays information provided by gameplay systems.

---

## 4. Data Persistence

### 4.1 Data Storage

Metrovale will use Roblox DataStoreService to store essential player progress.

Initial player data may include:

- Player currency balance.
- Basic progression information.
- Job-related progress.
- Essential player settings.

### 4.2 Data Loading

When a player joins:

1. The server requests the player's saved data.
2. The server validates the retrieved data.
3. Default data is initialized when no saved data exists.
4. Player session data becomes available to gameplay systems.

### 4.3 Data Saving

When a player leaves:

1. The server prepares the player's current data.
2. The server saves the data using DataStoreService.
3. The server handles saving failures safely.

Additional saving mechanisms may be used to reduce the risk of progress loss.

### 4.4 Data Integrity

- Only the server can modify authoritative player data.
- Validate data before saving.
- Handle failed data requests.
- Avoid unnecessary data updates.
- Protect player progress from unauthorized client changes.

### 4.5 Initial Data Structure

The initial player data structure is planned to contain:

| Field | Purpose |
|---|---|
| Currency | Player's virtual currency balance |
| Progression | Basic player progression |
| JobData | Essential job-related progress |
| Settings | Essential player preferences |

The exact data schema will be defined during implementation.

---

## 5. Security & Validation

### 5.1 Server Authority

The server is responsible for validating important gameplay actions.

Clients must not directly control authoritative game data.

### 5.2 Remote Communication Security

All client requests received through RemoteEvents and RemoteFunctions must be validated.

Validation should include:

- Request data types.
- Required parameters.
- Player permissions.
- Current gameplay state.
- Request frequency.

### 5.3 Economy Security

The Economy System must validate all currency transactions.

- Currency rewards are calculated by the server.
- Clients cannot directly modify currency balances.
- Spending requests must be checked by the server.
- Invalid transactions must be rejected.

### 5.4 Job Security

The Job System must validate job progression and completion.

- Verify that the player has an active job.
- Validate task completion conditions.
- Prevent duplicate reward claims.
- Reject invalid or unauthorized requests.

### 5.5 Security Principles

- Never trust client-provided rewards.
- Validate all important remote requests.
- Keep sensitive gameplay logic on the server.
- Apply appropriate request rate limits.
- Record and investigate suspicious gameplay behavior.

---

## 6. Project Structure

The initial Roblox project will use a modular structure to separate client-side scripts, server-side scripts, shared modules, and game assets.

### 6.1 Planned Roblox Structure

```text
Metrovale/
├── ReplicatedStorage/
│   ├── Remotes/
│   └── Shared/
│
├── ServerScriptService/
│   ├── Systems/
│   └── Services/
│
├── ServerStorage/
│   └── Assets/
│
├── StarterPlayer/
│   └── StarterPlayerScripts/
│       └── Client/
│
├── StarterGui/
│   └── UI/
└── Workspace/
    ├── Map/
    ├── Vehicles/
    └── Interactables/

### 6.2 Structure Responsibilities

| Location | Responsibility |
|---|---|
| ReplicatedStorage | Shared modules and remote communication |
| ServerScriptService | Server-side gameplay systems |
| ServerStorage | Server-only assets |
| StarterPlayer | Client-side scripts |
| StarterGui | Player interface |
| Workspace | Active game environment |

### 6.3 Organization Principles

- Keep server and client scripts separated.
- Store shared modules in an appropriate shared location.
- Keep server-only assets inaccessible to clients.
- Organize gameplay systems by responsibility.
- Expand the structure when new systems are introduced.

This structure is an initial design and may be adjusted during implementation.