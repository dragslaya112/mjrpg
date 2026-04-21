# ROADMAP.md — mjrpg milestones

**Current milestone:** M1 — not started (core architecture spine)

## Status overview

| ID | Milestone | Status |
|----|-----------|--------|
| M0 | Toolchain + project scaffold | ✅ Done |
| M1 | Core architecture spine | **Next** |
| M2 | Solo combat prototype (1v1) | Not started |
| M3 | Party of 4 vs enemy group | Not started |
| M4 | Class/ability expansion (data-driven) | Not started |
| M5 | Overworld prototype | Not started |
| M6 | Roguelite run structure | Not started |
| M7 | Local multiplayer harness | Not started |
| M8 | Online multiplayer (direct IP / ENet) | Not started |
| M9 | Steam integration (GodotSteam) | Not started |
| M10 | Content + feel pass | Not started |
| M11 | Closed beta | Not started |

## Next concrete step

Begin M1 (core architecture spine) with a `/plan` session. First M1 deliverables: event bus autoload, data registry that auto-scans `data/`, base Resource types (`Stats`, `CharacterClass`, `Ability`, `Enemy`, `Item`, `StatusEffect`), and a debug scene that lists registered resources.

Engine confirmed: **Godot 4.6** (editor-added `[dotnet]` section indicates the .NET-capable build — we default to GDScript anyway, so no change to plan).

## Milestone detail

### M0 — Toolchain + project scaffold ✅
- [x] Godot installed (4.6, .NET-capable build)
- [x] Git repo + GitHub remote live (`dragslaya112/mjrpg`)
- [x] Minimal `project.godot` created (Godot regenerated with its own defaults on first open)
- [x] `.gitignore` in place
- [x] Scaffolding docs created (`CLAUDE.md`, `DESIGN.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `OPEN_QUESTIONS.md`)
- [x] Commit `b5c2c83` created (push optional)
- [x] Kayden opened project in Godot, editor loaded, no errors — **exit criterion met**

### M1 — Core architecture spine
Build the bones before any gameplay:
1. Event bus (autoload singleton)
2. Data registry: auto-loads `.tres` resources by type and ID
3. Base Resource types: `CharacterClass`, `Ability`, `Enemy`, `Item`, `StatusEffect`, `Stats`
4. Debug scene that lists every registered Resource (proves the registry works)
- **Exit criterion:** Kayden creates `data/abilities/test.tres` in Godot's inspector, runs the project, sees the ability name in a debug list. Zero code edits.

### M2 — Solo combat prototype (1v1)
- One player character vs one enemy.
- Parallel action selection (for 1 entity it's trivial, but proves the pipeline).
- Speed-based resolution.
- Damage, HP, death.
- Box-and-label visuals.
- **Exit criterion:** Kayden plays one fight solo, wins or loses without a crash.

### M3 — Party of 4 vs enemy group
- 4 characters (AI controls allies during dev).
- All 4 actions parallel-selected and resolved by speed.
- Enemy groups.
- Victory / defeat / rewards screen stub.
- **Exit criterion:** Kayden plays a 4v3 fight solo.

### M4 — Class/ability expansion (data-driven)
- 3–4 character archetypes defined purely as Resources.
- 5–10 abilities as Resources (damage, heal, buff, debuff, status).
- Status effect framework in active use.
- **Exit criterion:** Kayden adds a new ability by editing data only, while Claude watches.

### M5 — Overworld prototype
- Tilemap, party sprite walking around.
- Scene transitions: overworld ↔ combat.
- Inventory screen skeleton.
- **Exit criterion:** Kayden walks and triggers a fight.

### M6 — Roguelite run structure
- Procedural room sequence.
- Between-room reward/event screen.
- Boss encounter.
- Death-restart loop.
- **Exit criterion:** Kayden completes one full run solo.

### M7 — Local multiplayer harness
- Same-machine split input or two controllers.
- Proves input and networking abstractions.
- **Exit criterion:** Kayden + one other person run a combat locally.

### M8 — Online multiplayer (direct IP / ENet)
- Lobby + ready-up screen.
- Host-authoritative combat resolution.
- **Exit criterion:** Kayden + 1 friend on LAN or direct IP complete a combat.

### M9 — Steam integration (GodotSteam)
- Steam lobbies, friend-list join, relay traversal.
- Requires: $100 Steam dev account purchase by Kayden.
- **Exit criterion:** Kayden + remote friend play a combat over Steam.

### M10 — Content + feel pass
- More characters / enemies / rooms / events.
- Meta-progression between runs.
- Asset-pack art swapped in.
- Audio pass.
- **Exit criterion:** A full run feels like a game, not a tech demo.

### M11 — Closed beta
- Steam beta branch or itch.io beta.
- 3–6 playtesters.
- Iterate on `PLAYTEST.md` feedback.
- Beta-done criteria defined at start of M10.

## Session-close checklist

At end of every session, Claude updates:
- This file — Status column + "Next concrete step"
- `DESIGN.md` — if design decisions were made
- `ARCHITECTURE.md` — if systems were added/changed
- `OPEN_QUESTIONS.md` — if decisions were deferred
- Commits with a clear message
