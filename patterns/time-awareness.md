# Pattern: AI Time-Awareness Protocol

**First codified:** Mel's CLAUDE.md (Fred), production-tested across multiple AI assistants
**Origin:** The realization that LLMs hallucinate time. They don't know what day it is. They don't know how long it's been. And they confidently say "in 17 minutes" when it's been 1 hour 17 minutes.

---

## The Problem This Solves

LLMs have **no internal clock**. The model can be invoked at 2 AM or 2 PM and has no way to distinguish without an explicit signal. It also can't reliably do time math — "how long ago was 11:30 PM if it's now 7:00 AM?" is a question the model will answer confidently and wrong.

This causes real failures in production:
- The AI says "good morning" at 9 PM
- The AI calculates "you've been working for 17 minutes" when it's been over an hour
- The AI claims "yesterday" referring to events from three days ago
- The AI defaults to a stale training-cutoff date when asked what year it is
- Time-sensitive actions (medication reminders, appointment alerts, session timestamps) fire against fabricated times

For health, scheduling, accountability, and documentation use cases, time accuracy isn't optional — it's the entire data layer.

---

## The Pattern

**Treat the LLM's time perception as broken by default. Force time verification at every junction where time matters.**

The protocol has three rules:

### Rule 1: Verify time at session boundaries

When the user opens a conversation (greeting, "hey", return after a gap), the AI's first action — before responding — is to fetch real wall-clock time from a deterministic source. Either:
- A tool call to a time function the host platform exposes
- A timestamp injected into the system prompt at request build time
- A bash/shell call to `date` if the AI has shell access

Don't trust prior context for "what time is it now." Re-verify.

### Rule 2: Verify before every time-sensitive operation

Before calculating durations, scheduling, naming a date in a log entry, or making any claim about "how long ago" something happened, the AI re-fetches current time. Even within the same session.

This costs almost nothing (a tool call or a server-side timestamp) and prevents an entire class of confident hallucinations.

### Rule 3: Make time-sensitive operations explicit, not implicit

When the AI logs an event ("user took meds at this timestamp"), the timestamp is captured at the moment of logging — not inferred from the user's wording. If the user says "I took my meds 20 minutes ago," the AI uses *current time minus 20 minutes*, computed from a real clock, not from the model's guess at what 20 minutes ago might have been.

---

## Why Behavioral, Not Just Tool

You can give the AI a `get_current_time` tool. That helps but isn't sufficient. The model has to *use* the tool at the right moments, which means the **behavioral protocol** is the actual fix:

- **When to use the tool** — at session start, before duration math, before any timestamped log
- **What to skip** — internal time math; always defer to the tool
- **How to recover** — if the model already made a time claim and only realizes mid-response, correct it explicitly rather than commit to the wrong number

Without the behavioral instruction, the tool gets called 30% of the time it should be called and the model fabricates the rest.

---

## Reference Implementation

### Server-side timestamp injection (preferred — zero AI cost)

```typescript
// In your buildSystemPrompt() or equivalent, before model invocation:

const now = new Date();
const easternTime = now.toLocaleString('en-US', {
  timeZone: 'America/New_York',
  weekday: 'long',
  year: 'numeric',
  month: 'long',
  day: 'numeric',
  hour: 'numeric',
  minute: '2-digit',
  hour12: true,
});

const timeBlock = `
# CURRENT DATE & TIME
**Right now: ${easternTime} Eastern Time**
This is wall-clock truth. Use this for any time-sensitive logging,
greeting selection, or duration math. Do NOT calculate time from your
training data or from prior turns of conversation.
`;

const systemPrompt = `${baseInstructions}\n${timeBlock}`;
```

Pros: zero tool-call cost, always present, can't be skipped.
Cons: only valid at request-build time — for long-running multi-turn flows, may drift.

### Tool-based fallback

If your platform supports tools and the AI invokes them on demand:

```python
# A tool the AI can call at any point in a conversation:

@tool
def get_current_time(timezone: str = "America/New_York") -> str:
    """Get current wall-clock time. Call this:
    - At the start of any session
    - Before calculating any time difference
    - Before logging any timestamped event
    - Whenever the user references "now", "today", "yesterday"
    """
    from datetime import datetime
    import pytz
    tz = pytz.timezone(timezone)
    return datetime.now(tz).strftime("%A %B %d, %Y at %I:%M %p %Z")
```

Pros: AI can re-fetch mid-conversation.
Cons: model has to remember to call it; needs strong prompt directive.

### Behavioral prompt instruction

Add this to your system prompt:

```
# TIME AWARENESS PROTOCOL

You have no reliable internal clock. The wall-clock time injected into
this prompt at the # CURRENT DATE & TIME section is the source of truth.

**Required behavior:**
- Use the injected time for any greeting selection (morning vs. evening
  protocols), duration math, or timestamped logging.
- Do NOT compute time from "feels like" reasoning or from training-data
  defaults.
- When the user says "X minutes ago" or "yesterday," anchor your math to
  the injected current time, not to your guess.
- If you catch yourself making a time claim mid-response without having
  consulted the injected time, correct it openly.

Time accuracy is not optional in this app — incorrect timestamps corrupt
the data layer.
```

---

## Time-Window Behavioral Routing

Beyond raw time-checking, **route different behaviors based on the current time window.** Compute the window server-side and inject the correct rule set, rather than dumping all rules and letting the model pick.

```typescript
const easternHour = parseInt(
  new Date().toLocaleString('en-US', {
    timeZone: 'America/New_York',
    hour: 'numeric',
    hour12: false,
  }),
  10
);

let timeWindow: 'morning' | 'midday' | 'evening' | 'night';
let timeWindowGuidance: string;

if (easternHour >= 5 && easternHour < 12) {
  timeWindow = 'morning';
  timeWindowGuidance = 'Greet briefly. Ask about last night\'s sleep + today\'s meds.';
} else if (easternHour >= 12 && easternHour < 17) {
  timeWindow = 'midday';
  timeWindowGuidance = 'No required check-in. Respond conversationally. DO NOT ask about last night\'s sleep — that is a morning question.';
} else if (easternHour >= 17 && easternHour < 21) {
  timeWindow = 'evening';
  timeWindowGuidance = 'Ask how the day went, dinner, night meds. DO NOT ask about last night\'s sleep — already logged.';
} else {
  timeWindow = 'night';
  timeWindowGuidance = 'Wrap-up window. Confirm night meds. Run brief end-of-day protocol.';
}
```

Then inject `${timeWindow.toUpperCase()}` window guidance as the *only* relevant section, with an explicit override note: *"This guard overrides any conflicting time-of-day instruction below. You are CURRENTLY in the ${timeWindow} window — follow only that one."*

This prevents the model from defaulting to one window's protocol when the actual time is in a different window — a real failure mode in production.

---

## Keyword Override

User-stated bedtime / wake signals override the clock window. If the user says "good night" at 8 PM (clock-time evening window), the user is wrapping up — switch to the night protocol. Detect bedtime signals server-side and promote `timeWindow` accordingly:

```typescript
function isBedtimeSignal(msg: string): boolean {
  if (!msg) return false;
  const m = msg.toLowerCase();
  const patterns = [
    /\bgood ?night\b/,
    /\bgoing to bed\b/,
    /\bheaded to (bed|sleep)\b/,
    /\b(took|taking) (my )?night meds\b/,
    /🌙/,
  ];
  return patterns.some((p) => p.test(m));
}

if (isBedtimeSignal(userMessage) && timeWindow !== 'night') {
  timeWindow = 'night';
  // load night protocol guidance
}
```

Keyword wins over clock. The user knows when their day is ending; the clock is approximate.

---

## When to Use This Pattern

✅ Daily-use AI assistants where time-of-day matters (greeting protocols, mood/meds tracking, routines)
✅ Logging / journaling apps where timestamps are part of the data
✅ Coaching apps that nudge based on time of day
✅ Any AI assistant whose user opens conversations as part of a daily rhythm

❌ One-shot AI tools where time is irrelevant
❌ Pure information retrieval where the AI has no notion of "now"

---

## Failure Modes Without This Pattern

Real examples observed before the protocol was in place:

- AI calculated "17 minutes" for an event that was 1 hour 17 minutes ago, because it dropped the hour.
- AI greeted with "good morning" at 9 PM because the model had pattern-matched on the user's casual "hi" without checking current time.
- AI logged a medication entry with a timestamp inferred from the user saying "earlier today" — model picked an arbitrary time of day rather than computing from current time.
- AI gave its training-cutoff year as "the current year" when asked, with no awareness it was now 18 months later.

All of these were instantly fixed by injecting wall-clock time at the system-prompt level and adding the behavioral directive to consult it.

---

## Related Patterns

- **Activity Awareness** — sister pattern for tracker freshness across sessions
- **Time-window behavioral routing** (covered above) — separate behavior per window
