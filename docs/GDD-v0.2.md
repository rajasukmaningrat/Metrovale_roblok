# METROVALE
## Game Design Document (GDD)

**Studio:** Rajo Interactive  
**Version:** 0.2 — World Design & Core Gameplay  
**Status:** Pre-production  
**Genre:** Open World Roleplay  
**Platform:** Roblox

---

## 1. Game Overview

Metrovale is an open-world casual roleplay game set in a modern suburban city.

Players can explore different districts, take jobs, earn virtual currency, purchase items, drive vehicles, and interact with other players.

The game focuses on an accessible roleplay experience where players can create their own activities and social experiences within a shared virtual city.

### Game Vision

To create an engaging multiplayer city where players can explore, work, socialize, and build their own experiences.

### Core Gameplay Loop

Explore → Work → Earn → Spend → Progress → Socialize

### Game Direction

| Category | Decision |
|---|---|
| World Setting | Modern Suburban City |
| Roleplay Style | Casual Roleplay |
| Target Audience | Broad Roblox Audience |
| Platform | Roblox |
| Development Studio | Rajo Interactive |

---

## 2. World Design

### 2.1 World Concept

Metrovale is designed as a modern suburban city with connected districts.

Each district has its own purpose, environment, and activities. The city is designed to encourage exploration, roleplay, and interaction between players.

### 2.2 City Districts

The initial world consists of five main districts:

| District | Description |
|---|---|
| Downtown | The central area of the city, featuring public spaces and important city locations. |
| Residential Area | A neighborhood designed for everyday life and residential roleplay. |
| Commercial District | An area featuring shops, businesses, and commercial activities. |
| Central Park | A public recreational area for relaxation and social interaction. |
| Industrial & Logistics Area | An industrial zone featuring warehouses, delivery facilities, and logistics activities. |

### 2.3 World Development Priority

The city will be developed gradually to keep the initial scope manageable.

Development priority:

1. Downtown
2. Commercial District
3. Industrial & Logistics Area
4. Residential Area
5. Central Park

### 2.4 Environment Design Principles

- Keep the initial map compact and connected.
- Prioritize locations that support gameplay.
- Build functional interiors only where needed.
- Make important locations easy to discover.
- Expand the world gradually based on development needs.

---

## 3. Core Gameplay Systems

### 3.1 Job System

The initial version will include two basic jobs.

#### Delivery Driver

Players work as delivery drivers by completing package delivery tasks.

Basic gameplay flow:
1. Accept a delivery task.
2. Pick up a package from the depot.
3. Travel to the assigned destination.
4. Deliver the package.
5. Receive a virtual currency reward.

#### Store Assistant

Players work as store assistants by completing simple store-related activities.

Basic gameplay flow:
1. Accept a task from an NPC.
2. Follow the given instructions.
3. Complete the store activity.
4. Receive a virtual currency reward.

### 3.2 Economy System

Metrovale will use a virtual currency system.

**Working Currency Name:** Metro Cash (MC)

Players can earn currency by completing jobs and other available activities.

Planned spending categories:

- Cosmetic items.
- Character customization.
- Vehicle customization.
- Lifestyle items.

Currency rewards and item prices will be determined during gameplay balancing.

### 3.3 Vehicle System

Vehicles provide transportation around the city.

Initial vehicle functionality:

- Enter and exit vehicles.
- Drive vehicles around the city.
- Use vehicles for exploration and job activities.

Vehicle ownership and advanced customization are planned for future development.

### 3.4 Player Progression

The initial progression system will focus on:

- Player currency balance.
- Job participation.
- Simple achievements.

Advanced levels and additional customization may be introduced in future updates.

### 3.5 Social System

Metrovale is designed as a shared multiplayer environment.

Initial social features:

- Shared city environment.
- Roblox chat.
- Public gathering areas.
- Group activities.

Emotes and community events may be considered for future updates.

---

## 4. Player Experience

### 4.1 Player Onboarding

New players should be able to understand the basic gameplay through a simple introduction.

Initial player journey:

1. Join the game.
2. Spawn in the city.
3. Receive a brief introduction.
4. Discover available activities.
5. Try the first available job.
6. Earn the first reward.
7. Explore the city freely.

### 4.2 Player Experience Goals

- Make the first session easy to understand.
- Encourage players to explore the city.
- Introduce jobs as an initial progression activity.
- Allow players to interact with the environment.
- Encourage social interaction with other players.

### 4.3 Gameplay Accessibility

The initial experience should avoid complicated systems and unnecessary instructions.

Important activities and locations should be easy to discover through the environment and basic user interface.

---

## 5. MVP Scope & Development Limitations

### 5.1 MVP Objectives

The first playable version of Metrovale should provide a compact but functional roleplay experience.

The MVP will focus on:

- One compact and connected city environment.
- Basic player spawning.
- Two initial jobs: Delivery Driver and Store Assistant.
- A functional virtual economy.
- At least one functional vehicle.
- Basic player and environment interactions.
- Multiplayer functionality.
- Essential player data persistence.

### 5.2 Features Outside MVP Scope

The following features are not planned for the initial release:

- Massive open-world environments.
- Advanced property ownership systems.
- Complex police and criminal systems.
- Advanced vehicle customization.
- Large-scale economy simulation.
- Dozens of available jobs.
- Complex player trading systems.
- External backend services.
- Advanced NPC artificial intelligence.

These features may be evaluated for future development based on player feedback and actual project needs.

### 5.3 Scope Management

Development should prioritize essential gameplay systems before expanding the world or adding advanced features.

New features should only be introduced when they support the core gameplay experience and fit the project's available resources.

---

## 6. Technical Direction

### 6.1 Technology Stack

The initial development stack consists of:

| Technology | Purpose |
|---|---|
| Roblox Studio | Main game development environment |
| Luau | Game scripting language |
| Roblox Native Services | Multiplayer, player data, and game functionality |
| Git & GitHub | Version control and project collaboration |
| VSCodium | External code editor |

### 6.2 Development Principles

- Use Roblox native capabilities whenever possible.
- Keep scripts modular and maintainable.
- Validate important gameplay actions on the server.
- Protect player data and prevent unauthorized changes.
- Introduce additional tools only when needed.

## 7. Development Roadmap

### Phase 0 — Pre-production
- Finalize the initial game design.
- Define the world layout.
- Document core gameplay systems.
- Prepare the development repository.

### Phase 1 — Prototype
- Build the initial Downtown environment.
- Implement basic player spawning.
- Test player movement and interactions.
- Prototype the first vehicle.

### Phase 2 — Core Gameplay
- Implement the Delivery Driver job.
- Implement the Store Assistant job.
- Develop the virtual economy.
- Implement essential player data persistence.
- Create the basic user interface.

### Phase 3 — Multiplayer Testing
- Test multiplayer functionality.
- Validate server-side gameplay logic.
- Test player data persistence.
- Identify and fix gameplay issues.

### Phase 4 — Release Preparation
- Improve the player experience.
- Prepare onboarding.
- Optimize performance.
- Conduct final gameplay testing.

### Phase 5 — Initial Release
- Release the initial version of Metrovale.
- Monitor player activity.
- Collect player feedback.
- Plan future improvements.

## 8. Future Development

Features outside the initial MVP scope may be considered for future updates.

Future development priorities should be based on:

- Player feedback.
- Gameplay data.
- Technical requirements.
- Available development resources.

---

**Document Owner:** Rajo Interactive  
**Project:** Metrovale  
**Document Version:** GDD v0.2