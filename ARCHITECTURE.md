# ARCHITECTURE.md — mjrpg system boundaries

Updated when a core system is added, changed, or removed.

## Philosophy

- **Modular and overengineered for core.** Deliberate override of YAGNI. See `CLAUDE.md`.
- **Content lives as data, not code.** Abilities, enemies, items, classes, status effects, rooms — all Godot Resources (`.tres`) in `data/`.
- **Systems don't know about each other.** They communicate via the event bus.
- **No special-casing "host" in gameplay code.** Networking abstraction handles that.
- **No branching on "local vs remote vs AI" in combat code.** Input abstraction handles that.

## Core systems (M1 skeletons; filled in through M2+)

### 1. Event bus (autoload)
Global `EventBus` autoload singleton. Systems emit signals on it; other systems listen.
- Future location: `scripts/core/event_bus.gd`
- Example signals (to be defined): `combat_started`, `action_queued`, `action_resolved`, `entity_died`, `room_completed`

### 2. Data registry
On game load, scans `data/` recursively for `.tres` resources and registers them by type and ID. Systems query the registry; never import specific resource files directly.
- Future location: `scripts/core/data_registry.gd`
- Data subdirectories: `data/abilities/`, `data/enemies/`, `data/items/`, `data/classes/`, `data/statuses/`, `data/rooms/`

### 3. Action pipeline (combat core)
Parallel action selection → validation → ordering by speed → resolution → cleanup.
- Action types are pluggable (attack, ability, item, wait, flee, etc.)
- Resolution effects are pluggable (damage, heal, status apply, move)
- Future location: `scripts/combat/`

### 4. Entity / stat system
Entities (characters, enemies) have data-driven stats: hp, mp, speed, attack, defense, resistances, and arbitrary custom stats. Stats support stackable modifiers (flat, percent, multiplicative) with source tracking.
- Future location: `scripts/entities/`

### 5. Status effect framework
Centralized apply / tick / remove. Each status is a Resource with its own behavior (damage-per-turn, stat mod, action-block, etc.). Any system can apply a status without touching combat internals.
- Future location: `scripts/combat/status.gd`

### 6. Procedural generation framework
Generators for rooms, encounters, loot tables, and events — all behind a common interface (`IGenerator` or equivalent). Any system can request "give me N procedural X."
- Future location: `scripts/procgen/`

### 7. Scene transition manager
Handles overworld ↔ combat ↔ menus, preserving state across transitions.
- Future location: `scripts/core/scene_manager.gd`

### 8. Save / run-state manager
Separates **per-run state** (current HP, inventory, party position) from **persistent meta state** (unlocks, settings, cosmetics). Both save/load independently.
- Future location: `scripts/core/save_manager.gd`

### 9. Networking abstraction
Host-authoritative. Combat code is unaware whether a player action came from local input or a network RPC. Swappable transports (ENet → GodotSteam).
- Future location: `scripts/net/`

### 10. Input abstraction
Every character has an `Input Provider`. Providers return an `Action` when asked. Types: `LocalInputProvider`, `RemoteInputProvider`, `AIInputProvider`. Combat code only calls `provider.get_action()`.
- Future location: `scripts/input/`

## Directory layout

```
assets/        — art, audio, fonts (external assets)
data/          — resource files (.tres) for all content
scenes/        — Godot scene files (.tscn)
scripts/
  core/        — event bus, registry, save, scene manager
  combat/      — action pipeline, status framework
  entities/    — character, enemy, stat system
  procgen/     — generators
  net/         — networking
  input/       — input providers
```

## Hard rules

- ✋ Don't import combat scripts from overworld (or vice versa). Use the event bus.
- ✋ Don't hardcode abilities / enemies / items / classes. Define them as Resources in `data/`.
- ✋ Don't special-case the host in combat logic. Networking abstraction handles it.
- ✋ Don't branch on "local vs remote vs AI" in gameplay code. Input abstraction handles it.
- ✋ Don't put gameplay logic in UI scripts, or vice versa.

## When an abstraction feels wrong

Periodically Claude will ask: *"is this abstraction earning its complexity, or should we collapse it?"* — surface this question when:
- An abstraction has only one implementation after 2+ milestones
- Adding new content requires editing core code (that means the abstraction failed its purpose)
- Kayden reports the project is hard to reason about

Kayden always makes the final call.
