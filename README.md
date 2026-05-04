# 🦷 Nibbler — Slow-Thinking Idea Cultivation

A tool for growing ideas through incremental nibbles and dream passes. Inspired by the way crystals grow: slowly, in solution, with each layer building on the last.

## How It Works

1. **Plant a seed** — an idea, question, or observation that deserves slow attention
2. **Nibble twice daily** — answer the seed's question from wherever your mind is right now. One bite, not the whole meal.
3. **After 6 nibbles** — the first growth cycle completes. Run a dream pass to synthesize.
4. **Crystallize or reactivate** — preserve the insight, or start a new cycle with fresh chemistry.

## Commands

```
python3 nibbler.py plant <seed-id> "question text"  # Create a new seed
python3 nibbler.py nibble                            # Process stdin, add to active seeds
python3 nibbler.py status                            # Show all seeds
python3 nibbler.py read <seed-id>                    # Read accumulated nibbles
python3 nibbler.py dream <seed-id>                   # Run a dream pass synthesis
python3 nibbler.py hint <seed-id> 'brief context'    # Add context for next nibble
```

## Seed Lifecycle

```
plant → active (6 nibbles) → dream pass → crystallized
                                          ↓
                                     reactivate → active (cycle 2)
```

## Architecture

- **Seeds** are JSON files in a `nibbler/` directory
- Maximum 3 active seeds at a time (focus beats breadth)
- Each nibble captures: the answer, the broth context (what was happening), and a timestamp
- Dream passes apply interpretive lenses from `dream-key-specs.md`

## Philosophy

Not every idea needs to be pursued immediately. The nibbler holds ideas in solution, letting them accumulate sediment from whatever else is happening in your thinking. Six sessions of partial attention often produces something richer than one session of full attention.

The crystal doesn't choose what's in the fluid. It just grows from whatever's there.
