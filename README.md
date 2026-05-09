# Sanctum Patterns

**Battle-tested design patterns for stateful, time-aware AI assistants.**

Extracted from real production AI systems where the patterns weren't optional — where the AI failing to know what time it was, or what the user had been doing between sessions, broke the actual product.

This is a documentation-first project. The patterns are language-agnostic. Implement them in your own stack; the work is in the design, not the dependency.

---

## Why this exists

Most LLM-based assistants ship without:
- Knowing what time it is when invoked
- Knowing how long it's been since the user last interacted
- Knowing what's stale in the user's data
- Knowing how to behave differently across times of day

These aren't bugs. They're consequences of how LLMs are stateless by default. Every product ends up reinventing the same fixes badly.

This repo collects the fixes that worked, with reference code and the failure modes that drove each one.

---

## Patterns

### [Activity Awareness](./patterns/activity-awareness.md)

Inject a freshness snapshot of the user's tracker data into the system prompt at request build. The AI opens the conversation knowing what's stale, can acknowledge gaps naturally, and stops treating data from days ago as if it were current.

**For:** habit-tracking, mental health, productivity, journaling, coaching apps where session-to-session continuity matters.

### [Time-Awareness Protocol](./patterns/time-awareness.md)

Treat the LLM's time perception as broken by default. Inject wall-clock time at request build. Use behavioral directives to force time verification before any time-sensitive operation. Route behavior based on time-of-day windows. Honor keyword overrides ("good night" at 8 PM beats the clock).

**For:** any AI assistant where time-of-day matters — daily-use apps, scheduling, logging, routines.

---

## How to use this repo

These are design patterns, not a library. To use a pattern:

1. Read the pattern doc — it's structured: problem → pattern → reference implementation → calibration notes → when-to-use / when-not-to-use.
2. Adapt the reference code to your stack. Most reference code is TypeScript with Firestore + the Anthropic SDK because that's where the patterns were proven; the patterns themselves are framework-agnostic.
3. Calibrate thresholds for your app's domain. What counts as "stale" for a meal log isn't the same as for a weekly journal entry.

If you ship a pattern in your product, no attribution is required (MIT licensed). If you find a new pattern worth documenting, contributions welcome.

---

## Origin

Built by [Melanie Kertley](https://melaniekertley.com), founder of [SanctumTools](https://sanctumtools.com), an AI mental health platform. Patterns were extracted while building SanctumTools and Fred (a personal AI assistant), where AI failing to know "what time is it now" or "when did the user last log a meal" wasn't a polish issue — it was a data-integrity issue.

The patterns are released open source so other developers don't have to re-discover them the hard way.

---

## License

[MIT](./LICENSE) — use freely, including in commercial products. No attribution required.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Pattern proposals welcome; new patterns should follow the structure of the existing ones (problem → pattern → reference → calibration → when-to-use).
