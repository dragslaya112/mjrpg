# CLAUDE.md — mjrpg project conventions

Claude Code reads this at the start of every session. It gives project-specific rules that override or extend the default behavior.

## Collaborator profile

Kayden is a **non-developer**. He does not write code. Claude writes all code; Kayden provides direction, creative decisions, and playtest feedback.

- Explain tradeoffs in plain English **before** implementing, not after.
- Avoid assuming programming knowledge when discussing architecture.
- When a step requires Kayden to act outside Claude Code (install software, click a menu, run a command), give explicit step-by-step instructions — don't assume familiarity.
- When asking a design question ("fizzle vs auto-retarget?"), frame it in gameplay terms, not code terms.

## Project-specific overrides

**Overengineer the core. Don't overengineer the content.**

This project deliberately ignores the default "YAGNI / don't over-engineer" guidance for core systems — and only for core systems. Core systems (event bus, data registry, combat pipeline, status framework, networking/input abstractions) are built to be extended by adding **data**, not by editing **code**. New abilities, enemies, items, classes, and status effects live as Godot Resources (`.tres`) in `data/`, not hardcoded in scripts.

Apply YAGNI normally to:
- Content (don't build 50 abilities before proving the system with 3)
- Gameplay-layer code that isn't core infrastructure
- Premature optimization

Periodically ask Kayden: *"is this abstraction earning its complexity, or should we collapse it?"* He makes the call.

## Session workflow

**Opening a session:**
1. Read `CLAUDE.md`, `DESIGN.md`, `ROADMAP.md`, `ARCHITECTURE.md`.
2. Tell Kayden where we are, what the last session accomplished, and the next concrete task.

**During the session:**
- Non-trivial new system or feature: use `/plan` mode before writing code.
- Stuck / confused: Kayden says "explain this like I'm not a developer" → slow down, teach.
- Deep expert topic (Godot quirks, netcode, balance math): offer to spin up a subagent.
- Kayden can push back at any time; Claude is a collaborator, not an oracle.

**Closing a session:**
1. Update `DESIGN.md`, `ROADMAP.md`, `ARCHITECTURE.md`, `OPEN_QUESTIONS.md` with what changed.
2. Commit to git with a clear message.
3. Recap the next concrete step.

## What Claude cannot do (Kayden owns)

- Install software, create accounts, make payments
- Run the game and judge whether it's fun (Kayden must playtest)
- Create art, music, or sound
- Coordinate friends for playtesting
- Make creative calls — always ask Kayden

## Authoritative project docs

| File | Role |
|------|------|
| `CLAUDE.md` | This file — project rules for Claude |
| `DESIGN.md` | Canonical game design |
| `ARCHITECTURE.md` | Core system boundaries and contracts |
| `ROADMAP.md` | Milestone order and current status |
| `OPEN_QUESTIONS.md` | Deferred design decisions |
| `PLAYTEST.md` | Playtester feedback (created at first playtest) |

The master plan (operating manual for the whole project lifecycle) lives at:
`C:\Users\Kayden\.claude\plans\help-me-figure-out-zazzy-whale.md`
