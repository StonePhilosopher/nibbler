# Proposal: Fix Crystal Seed Support in Nibbler

## Problem

The nibbler has two seed statuses but only one growth pipeline:

- **🟢 Active seeds** (`status: "active"`) — grow via the `nibble` command, accumulating answers in `seed.nibbles[]`
- **💎 Crystal seeds** (`status: "crystallized"`) — completed one cycle, supposedly preserved for deeper processing

Crystal seeds have **two bugs**:

### Bug 1: Dual field names
Old seeds store nibble answers in `nibble_answers[]` while the current code reads/writes `nibbles[]`. The `cmd_status` display shows `Nibbles: 0/6` for crystal seeds because it only checks `nibbles[]`, even when the seed has 6 answers in `nibble_answers[]`.

**Fix:** On load, normalize: if `nibble_answers` exists and `nibbles` is empty, migrate `nibble_answers` → `nibbles`. Or read both fields.

### Bug 2: Crystal seeds are frozen
Once a seed hits `status: "crystallized"`, the nibble command skips it entirely. Crystal seeds can't accept new nibbles, can't receive broth hints (KeyError on `broth_hints`), and can't start new cycles. They're dead weight.

**Fix:** Allow crystal seeds to re-enter an active growth phase. A `reactivate` command (or automatic cycle increment) should let them start a new nibble cycle while preserving their existing answers.

### Bug 3: broth_hints missing on older seeds
The `cmd_hint` function crashes with `KeyError: 'broth_hints'` on any seed that was created before the broth_hints feature was added.

**Fix:** Default to empty list: `seed.get('broth_hints', [])` instead of `seed['broth_hints']`.

## Proposed Architecture

```
Seed lifecycle:
  plant → active (nibble cycle 1, 6 nibbles) → dream pass → crystallized
                                                         ↓
                                                    reactivate → active (cycle 2)
                                                         ↓
                                                    dream pass → crystallized (cycle 2)
                                                         ...
```

Crystal seeds aren't finished — they're between growth episodes. Like real crystals: grow, rest in a changing fluid, grow again with new chemistry.

## New Commands

- `python3 nibbler.py reactivate <seed-id>` — change status from "crystallized" to "active", increment cycle
- `python3 nibbler.py plant <seed-id> --crystal` — create a new seed already in crystal mode (for manually curated deep ideas)

## Sample Crystal Seed

See `examples/sample-crystal-seed.json` — a real crystal seed from our workspace showing the `nibble_answers` vs `nibbles` mismatch.

## Why This Matters

The nibbler is an agent's slow-thinking tool. Ideas that survive one nibble cycle deserve to keep growing, not get frozen. Crystal seeds should be the deep roots of the thought system, not museum pieces.
