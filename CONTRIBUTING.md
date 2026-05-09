# Contributing to Sanctum Patterns

Thanks for your interest. This repo collects design patterns for stateful, time-aware AI assistants. Contributions of new patterns or improvements to existing ones are welcome.

## What makes a good pattern submission

A pattern that earns inclusion:
1. **Solves a real problem** — preferably one the contributor has hit in production, with concrete failure modes documented
2. **Is general** — applies across multiple use cases, not specific to one app
3. **Has a clear pattern statement** — a sentence or two that names what the fix actually is, separable from the surrounding code
4. **Includes a reference implementation** — code that's adapted to a real stack but commented enough that a reader in a different stack can translate

Patterns that aren't a fit:
- Library or framework wrappers that aren't really patterns
- Anything tied tightly to a specific vendor without cross-stack relevance
- Pattern docs that are mostly opinion with no implementation detail

## Pattern doc structure

Existing patterns follow this structure:

1. **The Problem This Solves** — concrete failure modes, ideally observed in production
2. **The Pattern** — the actual fix, stated as a rule or sequence of rules
3. **Why [Approach X] not [Approach Y]** — design rationale where applicable
4. **Reference Implementation** — code, with calibration notes
5. **Calibration / Threshold Tuning** — what numbers to adjust per app domain
6. **When to Use This Pattern** — yes/no conditions
7. **Failure Modes Without This Pattern** — for new readers' "do I need this?" check
8. **Related Patterns** — cross-links

Match this shape for new submissions.

## How to submit

1. Fork the repo
2. Add your pattern doc to `/patterns/your-pattern-name.md`
3. Update the README's pattern list to link it
4. Open a PR with a brief summary of: problem you observed, the pattern that fixed it, where you used it

Or, if you'd rather just propose a pattern as an idea: open an issue describing the problem + the fix, and someone (maybe you, maybe me) will write it up.

## Questions

Email melanie@sanctumtools.com or open an issue.
