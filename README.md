# Vladyslav Nezavitin — Unity Developer
## Summary
Hi! I'm a Unity Developer with 2+ years of commercial experience in building scalable game architectures, deep performance optimization, and cross-platform development (Mobile, PC, Consoles). Proven track record in memory management, rendering optimization (URP), and profiling for both low-end and high-end target devices.

**Core & Architecture:** Strong mastery of C#, Dependency Injection (VContainer, Zenject), asynchronous programming (UniTask), reactive architecture (R3/UniRx), and modular asset management (Addressables).

**Performance & Optimization:** Comprehensive knowledge of Unity Profiler, Memory Profiler, reducing draw calls, texture budget management, and optimizing CPU/GPU bottlenecks for mobile and cross-platform titles.

**Graphics & Technical Art:** Proficient in creating custom shaders (HLSL, Shader Graph, ShaderLab) and managing 3D asset pipelines (Blender, Substance Painter, Marmoset).

**Platforms:** Mobile (iOS, Android), PC, Consoles (PS4, PS5).  

**Contacts:** vv.nezavitin@outlook.com | [LinkedIn](https://www.linkedin.com/in/vladyslav-nezavitin-954ab0411) | [Telegram](https://t.me/dscnull)

---

## Experience

### Midnight.Works (06.2024 - 05.2026)

#### 🛠️ Responsibilities:
* Developed, maintained, and supported games for PS4 / PS5 (URP)
* Ported and optimized existing mobile (Nintendo Switch) projects for PlayStation hardware
* Implemented core game mechanics, custom editor tools, and core game systems
* Handled memory and rendering optimization to meet platform performance standards
* Resolved platform-specific tasks: input handling, save/load, TRC/TCR compliance etc.
* Coordinated tasks within a cross-functional team

#### 🚀 Achievements:
* Built a [production-ready project template](https://github.com/VladyslavNezavitin/ProjectTemplate/tree/49606189fb19af01efc8260fb53b26afb82538bc) based on DI/Service architecture, improving development speed
* Designed an [MVP-based UI system](https://github.com/VladyslavNezavitin/ProjectTemplate/tree/49606189fb19af01efc8260fb53b26afb82538bc/Assets/_Project/Scripts/Core/Infrastructure/Services/UI) with UniTask async loading, window stacking, and virtual devices support
* Created a framework of reusable core services ([Save/Load, Audio, Settings, Logging](https://github.com/VladyslavNezavitin/ProjectTemplate/tree/49606189fb19af01efc8260fb53b26afb82538bc/Assets/_Project/Scripts/Core/Infrastructure/Services)) used across projects
* Participated in the development and release of 8 mid-core simulator projects

#### 🎮 Projects Overview

<details>
<summary><b>Fishing Simulator 2025</b></summary>
<br>

**Summary:** A semi-realistic fishing simulator. Developed from scratch using a customized rod controller asset.  
**Core features:** Fishing, equipment configuration, offline tournaments, quests/tasks.

**Responsibilities:**
* Developed the Inventory, In-Game Shop, Quest Engine, UI and Audio Systems.
* Coded an offline Tournament System with AI bots and Dynamic Leaderboards.
* Integrated and optimized 5 large environments, keeping memory allocations minimal with UniTask and Addressables.

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/8737468/fishing-simulator-2025)

---
</details>

<details>
<summary><b>Barista Life Simulator 2026</b></summary>
<br>

**Summary:** A mid-core coffee shop management simulator built upon a modified project template.  
**Core features:** Making coffee, serving and checking out customers, building, finance and employee management.  

**Responsibilities:**
* Designed and implemented the Core Order Processing Loop and a flexible Ingredient-Recipe System.
* Integrated Pedestrian and Vehicle Traffic Systems.
* Integrated UI and Audio Systems, configured gamepad Input Handling with Virtual Cursor Support.

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/11812146/barista-life-simulator-2026)  
🚀 **Official Page:** [PlayStation Store](https://store.playstation.com/en-us/product/UB0714-CUSA53882_00-0024407978912972)

---
</details>

<details>
<summary><b>Chef Restaurant Simulator</b></summary>
<br>

**Summary:** A mid-core restaurant chef simulator built by extending and refactoring the previous Barista project architecture.  
**Core features:** Complex multi-stage cooking mechanics, order, building, finance and employee management.  

**Responsibilities:**
* Built a parallel Order and Serving System for multiple visitors.
* Implemented a flexible multi-stage Recipe System with various Ingredient Processing Types Support (chopping, frying, baking, etc.).
* Integrated UI, Audio, and Waiter AI systems.

🚀 **Official Page:** [PlayStation Store](https://store.playstation.com/en-us/concept/10017610)

---
</details>

<details>
<summary><b>Flight Simulator - Jet Fighter</b></summary>
<br>

**Summary:** A high-speed jet fighter combat simulator utilizing an asset-based flight physics and enemy AI foundation.  
**Core features:** Jet controller, multi-mode missile and machine gun systems, module upgrades, mission system across 6 maps.  

**Responsibilities:**
* Implemented an airplane module and upgrade system that dynamically alters jet stats and performance.
* Solved severe physics bugs, preventing collision-clipping and hit detection at super high speeds.
* Built a custom target lead-prediction for enemy ship turrets.
* Fixed heavy PS4 performance bottlenecks and visual artifacts caused by platform-specific incompatibilities between volumetric clouds (Enviro3), water shader (KWS), and custom VFX.

🚀 **Official Page:** [PlayStation Store](https://store.playstation.com/en-us/concept/10017077)

---
</details>

<details>
<summary><b>Firefighters Simulator 2026</b></summary>
<br>

**Summary:** A complete remaster and console port of the Nintendo Switch game to PS4.  
**Core features:** Firefighting mechanics, 8 different vehicles (RCC-based), procedural mission generator.  

**Responsibilities:**
* Ported the entire gameplay feature set to PlayStation architecture while identifying and fixing critical cross-platform bugs.
* Upgraded the legacy project from Unity 2021 to Unity 6, refactoring code to seamlessly transition from Built-in RP to URP.
* Overhauled the UI, VFX, and Audio Systems, integrating new visual assets.

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/12016974/firefighters-simulator-2026)  
🚀 **Official Page:** [PlayStation Store](https://store.playstation.com/en-us/concept/10015705)

---
</details>

<details>
<summary><b>Schoolboy Sim</b></summary>
<br>

**Summary:** A stealth-evasion simulator centered around escaping a house, built on top of the UHFPS framework.  
**Core features:** Stealth mechanics, parent AI, quest/story progression, puzzles, punishment minigames.  

**Responsibilities:**
* Rewrote the Input System, Inventory Management, and Character Controller specifically for PS4/PS5.
* Developed a robust Parent AI from scratch using a Finite State Machine (FSM) with field-of-view checks, noise reactions, and stealth/hide-and-seek mechanics.
* Created the Core Gameplay Loop, covering complete Quest Logic, Storyline Progression, UI, and Audio.
* Implemented contextual player Punishment Mechanics (squats/cleaning).

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/9209370/schoolboy-sim)

---
</details>

<details>
<summary><b>Bus Sim 25 - City Simulator</b></summary>
<br>

**Summary:** A bus driver simulator made from scratch. Bus controller is based on RCC (Realistic Car Controller). Passenger AI utilizes A* Pathfinding Project.  
**Core features:** Large city, campaign (15 missions), and infinite mode.  

**Responsibilities:**
* Implemented Bus Stops, Mission System, and Passenger AI.  
* Implemented the Core Gameplay Loop, FSM-based Bus Controller, Reward and Penalty Systems.
* Integrated RCC, A* Pathfinding Project, Minimap, and Gley Traffic System.

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/8666377/bus-sim-25-city-simulator)

---
</details>

<details>
<summary><b>Truck Simulator 2025: City Work Delivery</b></summary>
<br>

**Summary:** Trucking simulator. The truck controller uses NWH Vehicle Physics 2.  
**Core features:** Cargo loading/unloading, delivery, large city, campaign, and infinite mode.  

**Responsibilities:**
* Developed the core gameplay loop, FSM-based Truck Controller, Cargo Processing, and Mission System.
* Integrated NWH, Minimap, and Gley Traffic System.

🔗 **Store Archive:** [PS Prices](https://psprices.com/region-us/game/9314973/truck-simulator-2025-city-work-delivery)

---
</details>
