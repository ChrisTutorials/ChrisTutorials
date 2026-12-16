# Chris' Tutorials

Software & game systems engineer building real-time simulations, modular Godot 4 architecture, and developer tooling.  
**Core stack:** Odin · C# · GDScript · Python  
[christutorials.com](https://christutorials.com/) · [API Docs](https://christutorials.com/docs/) · [YouTube](https://www.youtube.com/c/ChrisTutorialsYT) · [itch.io](https://chris-tutorials.itch.io/)

---

## Featured Systems

### Thistletide *(Odin — Private Repository)*
Real-time 3D survival and colony simulation built from scratch in **Odin**.
- Deterministic simulation architecture with emergent autonomous NPC behavior, needs/schedules, and destructible structures.
- Custom native client and headless simulation verification harnesses; development progress documented on [YouTube](https://www.youtube.com/c/ChrisTutorialsYT).

### Shipped Godot 4 Systems *(Public Lite Editions & Commercial Suite)*
Production-tested, modular GDScript plugins engineered for drop-in integration, with public API documentation, playable browser demos, and open Lite repositories highlighting recent work:

| System | Architecture & Scope | Public Source & Docs | Full Edition |
|---|---|---|---|
| **Grid Placement** *(v6.3.4, Godot 4.5–4.8)* | 2D & 3D grid building, ghost previews, edge-socket snapping & terrain brushes | [Lite Repo](https://github.com/ChrisTutorials/grid-placement-lite) · [Docs](https://christutorials.com/docs/grid-placement/) · [Browser Demo](https://chris-tutorials.itch.io/grid-placement-godot#game_drop) | [Overview ($30)](https://christutorials.com/plugins/grid-placement/) |
| **Calendar Time** *(v2.1.3, Godot 4.4–4.8)* | Shared simulation clock, custom calendars, seasons, crop ageing & day/night cycles | [Lite Repo](https://github.com/ChrisTutorials/calendar-time-lite) · [Docs](https://christutorials.com/docs/calendar-time/) · [Browser Demo](https://chris-tutorials.itch.io/calendar-time-godot#game_drop) | [Overview ($20)](https://christutorials.com/plugins/calendar-time/) |
| **Item Vault** *(v1.2.1, Godot 4.5–4.8)* | Drag-and-drop inventory grids, pickups, loot tables, crafting, shops & JSON saves | [Lite Repo](https://github.com/ChrisTutorials/item-vault-lite) · [Docs](https://christutorials.com/docs/item-vault/) · [Browser Demo](https://chris-tutorials.itch.io/item-vault-godot#game_drop) | [Overview ($20)](https://christutorials.com/plugins/item-vault/) |

*Full 3-plugin suite available together via the [Godot 4 Plugin Bundle ($50)](https://itch.io/s/229154/godot-4-systems-bundle-building-inventory-calendar) — $70 separately, save $20 (29% off).*

#### When to Use vs. DIY

- **Grid Placement vs editor-only `TileMapLayer`:** Use [Grid Placement](https://github.com/ChrisTutorials/grid-placement-lite) when players place, rotate, move, or demolish objects on a 2D `TileMapLayer` or 3D `GridMap` grid at runtime, with ghost previews, placement validation, and save/load. Use Godot's built-in `TileMapLayer` and editor-authored tilemaps when levels are painted in the editor and you only need static tilemaps/auto-tiles, not runtime placement rules.
- **Calendar Time vs DIY timers:** Use [Calendar Time](https://github.com/ChrisTutorials/calendar-time-lite) when one shared game clock must drive custom calendars, seasons, event days, day/night cycles, crop/machine ageing across time skips, and save/load. A simple Godot `Timer` or hand-rolled countdown is enough when you only need a single cooldown, spawn delay, or time limit, with no calendar, season, ageing, or save-state requirements.
- **Item Vault vs DIY arrays:** Use [Item Vault](https://github.com/ChrisTutorials/item-vault-lite) when items must share one `ItemDefinition` model across inventories, stacks, pickups, weighted drop tables, versioned JSON saves, and the full edition's crafting and shop systems. A plain `Array` or `Dictionary` is enough when you only need a few fixed item counts in a prototype and do not need stacking rules, loot, shops, or save migration.

### Open-Source Libraries & Components
- **[GameUserSessions](https://github.com/ChrisTutorials/GameUserSessions)** *(C#)* — Engine-agnostic user and session identity library (`Core`, `Godot`, and `Unity` adapters) built around service-oriented abstractions.
- **[PixelPerfectCameraGodot](https://github.com/ChrisTutorials/PixelPerfectCameraGodot)** *(GDScript)* — Pixel-perfect 2D follower camera for Godot with built-in jitter diagnostics.
- **[minimap_dev](https://github.com/ChrisTutorials/minimap_dev)** *(GDScript)* — Presentation-only minimap shell decoupled from game state via a generic `MinimapSnapshot` / `MinimapDataSource` boundary.

---

## Technical Writing & Education
- **Documentation & API References:** [christutorials.com/docs](https://christutorials.com/docs/)
- **Written Guides & Recipes:** [christutorials.com/articles](https://christutorials.com/articles/)
- **Full-Project Crash Courses (YouTube / Udemy / Skillshare):** [christutorials.com/courses](https://christutorials.com/courses/)
- **Supporter Channels:** [Patreon](https://patreon.com/christutorials) · [YouTube Membership](https://www.youtube.com/c/ChrisTutorialsYT/join) ([Community Posts](https://www.youtube.com/@ChrisTutorialsYT/posts)) · [Ko-fi](https://ko-fi.com/christutorials)
