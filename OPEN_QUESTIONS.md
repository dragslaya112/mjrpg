# OPEN_QUESTIONS.md — deferred design decisions

Design questions flagged but not yet answered. Each has a milestone by which it must be resolved.

---

## Q1 — Action invalidation rule
**Must resolve by:** M2 (solo combat prototype)

When a queued action's target dies before the action resolves, what happens?

- **Fizzle** — action is wasted. Punishing but strategic; rewards reading the speed order.
- **Auto-retarget** — pick a valid target automatically. Forgiving but removes planning weight.
- **Hybrid** — auto-retarget for basic attacks; fizzle for abilities/items. Feels most like classic FF.

**Status:** undecided.

---

## Q2 — Speed / priority formula
**Must resolve by:** M2

How is turn order determined in combat?

- **Pure speed stat** — deterministic, predictable, easy to understand.
- **Speed ± randomness** — introduces tension; slow characters sometimes go first.
- **Action cost system** — heavy actions (ultimates) go later even for fast characters.

**Status:** undecided.

---

## Q3 — Party size and AI fillers
**Must resolve by:** M3 (party combat)

Is party size strictly 2–4, or could it be more flexible? How should AI fillers behave?

- Party size: fixed 4 (AI fills slots) vs flexible 2–4 (AI fills only if fewer than 4 humans).
- AI personality: aggressive, balanced, support-focused, or per-class defaults?
- Can humans "kick" an AI slot to resize the party mid-run?

**Status:** initial assumption is flexible 2–4 with AI fillers, but confirm.

---

## Q4 — Meta-progression depth
**Must resolve by:** M6 (roguelite run structure)

What carries between runs?

- Unlockable **characters** only (low power creep).
- Unlockable characters + starting **relics** (adds build variety).
- Permanent **stat boosts** (risk: trivializes early runs).
- **Cosmetics** only (no gameplay impact).

**Status:** undecided. Default leaning: characters + relics, no permanent stats.

---

## Q5 — Drop handling (disconnects)
**Must resolve by:** M8 (online multiplayer)

What happens when a player disconnects mid-run?

- **AI takeover** — their character is played by AI until they reconnect.
- **Pause** — game halts until they rejoin or are voted out.
- **Run ends** — party wipes, back to lobby.

**Status:** undecided.

---

## Q6 — Reconnect window
**Must resolve by:** M8

If AI takes over on drop, how long before the spot becomes permanently AI-filled for this run? Host timeout vs player timeout?

**Status:** undecided.

---

## Template for new questions

```
## Q# — short title
**Must resolve by:** M#

Description of the question and its options.

**Status:** undecided / partial / resolved (link to where it's documented).
```
