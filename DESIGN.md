# DESIGN.md — mjrpg game design

The living source of truth for game design. Updated whenever a design decision is made.

## Elevator pitch

A multiplayer turn-based JRPG roguelite. Each friend controls one party member in combat. Host also plays a character and steers the overworld. Combat resolves actions simultaneously, ordered by character speed.

## Core loop

1. Party enters a procedurally generated run.
2. Host walks the party through the overworld / room sequence.
3. Encounter triggers combat → all players select actions in parallel → actions resolve in speed order → repeat until win or party wipe.
4. Between rooms: rewards (loot, level-ups, choose-one-of-three upgrade cards).
5. Run ends on party wipe or final boss defeat. Meta-progression unlocks new content for next run.

## Party

- **Size:** flexible 2–4 players. Empty slots filled by AI characters. *(Confirm / refine at M3.)*
- **Host:** one player is the networking host. Host **also plays a character** — not a pure GM role.
- **Classes:** TBD — target 3–4 distinct classes by M4.

## Combat

- **Action selection:** parallel. All players simultaneously choose an action (attack, ability, item, wait, etc.) from their character's menu.
- **Resolution:** actions resolve in order of character **speed / priority**. Exact formula is an open question (see `OPEN_QUESTIONS.md`).
- **Action invalidation** (when a queued target dies before the action resolves): OPEN QUESTION.
- **Statuses:** poison, stun, buffs, debuffs — all defined as data, centrally resolved.
- **Victory:** all enemies dead → rewards screen.
- **Defeat:** all party members dead → run ends.

## Roguelite structure

- Procedurally generated sequence of rooms, culminating in a boss room.
- Between rooms: pick one of three (upgrade card / loot / healing fountain / event).
- Death ends the run.
- Meta-progression persists across runs: unlockable characters, abilities, starting relics, cosmetics. Depth TBD (see `OPEN_QUESTIONS.md`).

## Networking

- **Model:** host-authoritative. Host machine runs the canonical simulation; clients send inputs and receive state.
- **Transport:** ENet for initial direct-IP testing (M8). GodotSteam for Steam lobbies and internet relay (M9+).
- **Drop handling:** OPEN QUESTION — AI takeover vs pause vs run-end.

## Progression

- **Per-run:** characters level up, gain stats and abilities within a single run. Resets on death.
- **Meta:** unlocks carry across runs.

## Art / audio direction

- Pixel-art style via free asset packs: Kenney.nl, OpenGameArt, itch.io.
- Audio via freesound.org + free music packs.
- Early milestones use placeholder boxes and labels. Real art is a polish-pass concern (M10).

## Distribution

- **Beta:** share .zip builds with friends via Discord; possibly itch.io as a stepping stone.
- **Release target:** Steam (eventual). Requires $100 dev account and GodotSteam plugin — planned for M9+.

## Decisions pending

See `OPEN_QUESTIONS.md`.
