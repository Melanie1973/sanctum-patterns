# Pattern: AI Time-Awareness Protocol

**Status:** Production-tested across multiple AI assistants
**Origin:** The realization that LLMs hallucinate time. They don't know what day it is. They don't know how long it's been. And they confidently say "in 17 minutes" when it's been 1 hour 17 minutes.

---

## The Problem This Solves

LLMs have **no internal clock**. The model can be invoked at 2 AM or 2 PM and has no way to distinguish without an explicit signal. It also can't reliably do time math — "how long ago was 11:30 PM if it's now 7:00 AM?" is a question the model will answer confidently and wrong.

This causes real failures in production for *any* AI assistant, regardless of domain:

- AI greets with "good morning" at 9 PM
- AI says "yesterday" when referring to events three days ago
- AI gives its training-cutoff year as "the current year"
- AI calculates "17 minutes" for an event that was 1 hour 17 minutes ago
- AI references "we talked an hour ago" when the last turn was last week
- AI handles "schedule this for tomorrow" by picking an arbitrary date

Whether you're building a customer-service bot, a scheduling assistant, a creative-writing companion, or a habit tracker — if the model needs to handle time at all, it will get it wrong without an explicit fix.

---

## The Core Pattern (Universal)

**Treat the LLM's time perception as broken by default. Inject wall-clock time into the system prompt at every request build.**

That's the whole pattern. Three lines of code, ~5 lines of system-prompt text. Solves 80% of time-related failures across every AI assistant domain.

```typescript
// In your buildSystemPrompt() or equivalent, before model invocation:

const now = new Date().toLocaleString('en-US', {
  timeZone: 'America/New_York',          // your app's primary timezone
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
**Right now: ${now} Eastern Time**

This is wall-clock truth. Use this for:
- Greeting selection (morning/afternoon/evening)
- Resolving "yesterday" / "tomorrow" / "last week" references
- Any duration math
- Any timestamped logging

Do NOT calculate time from your training data or from prior turns.
`;

const systemPrompt = `${baseInstructions}\n${timeBlock}`;
```

**That's the pattern.** Everything below this section is optional extension — only add complexity if you have a specific problem the core pattern doesn't solve.

---

## Why Behavioral, Not Just Tool

You can give the AI a `get_current_time` tool. That helps but isn't sufficient. The model has to *use* the tool at the right moments, which means the **behavioral protocol** is the actual fix:

- **When to use the tool** — at session start, before duration math, before any timestamped log
- **What to skip** — internal time math; always defer to the source of truth
- **How to recover** — if the model already made a time claim and only realizes mid-response, correct it explicitly rather than commit to the wrong number

Without the behavioral instruction, the tool gets called 30% of the time it should be called and the model fabricates the rest. **System-prompt injection (above) wins over tool calls** because it can't be skipped — it's always present, zero AI cost, no opportunity for the model to forget.

If your platform doesn't allow system-prompt injection (rare), here's the tool-based fallback:

```python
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

Pair it with a strong prompt directive instructing the model when to call it.

---

## Adapting the Pattern for Your App

The core pattern is the same everywhere. The system-prompt language around it changes based on what your app does. Some examples:

### Customer service / support bot

```
# CURRENT DATE & TIME
**Right now: ${now}**

Use this when:
- Customer references "the order I placed yesterday" — anchor against current time
- Logging support tickets (timestamps must be real, not inferred from message wording)
- Determining business-hours availability
- Quoting SLAs ("we'll respond within 24 hours" — calculate from real now)
```

### Scheduling assistant

```
# CURRENT DATE & TIME
**Right now: ${now}**

Use this for:
- Resolving "next Tuesday" / "in two weeks" / "tomorrow afternoon"
- Computing meeting duration ("1-hour block at 3 PM today")
- Validating that proposed times are in the future, not the past
- Detecting weekend / holiday / business-day status
```

### Creative writing companion

```
# CURRENT DATE & TIME
**Right now: ${now}**

Use this for:
- Handling references to current events ("write something about today's weather")
- Continuity when the user says "we wrote a draft yesterday" (verify against last-session timestamp)
- Seasonal/holiday awareness in creative suggestions
```

### Personal productivity / journaling

```
# CURRENT DATE & TIME
**Right now: ${now}**

Use this for:
- Resolving relative dates in journal entries ("I felt this way Monday")
- Computing how long since the user last opened the app
- Greeting selection based on time of day
```

### Mental health / habit tracking (the original SanctumTools use case)

See the **Time-Window Behavioral Routing** extension below — this is the use case where you really do want different protocols per time window.

---

## Optional Extension A — Time-Window Behavioral Routing

**Add this only if your AI needs to behave *differently* based on time of day** — e.g., morning greeting vs. evening wind-down, business-hours formal vs. after-hours casual, daily-routine apps where each window has its own protocol.

For most apps, the universal core pattern (above) is sufficient. Adding time-window routing for an app that doesn't actually care about time of day adds complexity for no gain.

**When you DO need it:** compute the window server-side and inject *only* the relevant rule set, rather than dumping all rules and letting the model pick.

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
  timeWindowGuidance = '...your morning-window protocol...';
} else if (easternHour >= 12 && easternHour < 17) {
  timeWindow = 'midday';
  timeWindowGuidance = '...your midday-window protocol...';
} else if (easternHour >= 17 && easternHour < 21) {
  timeWindow = 'evening';
  timeWindowGuidance = '...your evening-window protocol...';
} else {
  timeWindow = 'night';
  timeWindowGuidance = '...your night-window protocol...';
}
```

Then inject the selected guidance into the system prompt with an explicit override note:

> *"This guard overrides any conflicting time-of-day instruction below. You are CURRENTLY in the ${timeWindow} window — follow only that protocol."*

This prevents the model from defaulting to the wrong window's protocol when the actual time is in a different window — a real failure mode in production.

**Generic examples of what windows might do:**

| Window | Example use |
|--------|-------------|
| Morning | Casual greeting, optional check-in question, agenda preview |
| Midday | Workday tone, focus on tasks, no morning rituals |
| Evening | Wind-down tone, recap framing, no morning/midday rituals |
| Night | Brief, low-energy, end-of-day wrap |

The actual content per window is **your app's choice** — the pattern is just *route to the right one based on the clock.*

---

## Optional Extension B — Keyword Override

**Add this only if your app has user signals that should override clock time** — e.g., a journaling app where the user says "good night" at 8 PM should switch to night protocol regardless of what the clock says.

The clock is approximate. The user knows when their day is ending; you should honor that.

```typescript
function isBedtimeSignal(msg: string): boolean {
  if (!msg) return false;
  const m = msg.toLowerCase();
  const patterns = [
    /\bgood ?night\b/,
    /\bgoing to bed\b/,
    /\bheaded to (bed|sleep)\b/,
    /\bsigning off\b/,
    /\btalk to you tomorrow\b/,
    /🌙/,
  ];
  return patterns.some((p) => p.test(m));
}

if (isBedtimeSignal(userMessage) && timeWindow !== 'night') {
  timeWindow = 'night';
  // load night-window protocol
}
```

The keyword set is **your app's choice** — adapt to the signals your users actually send. Symmetric patterns exist for "good morning," "starting work," "back from lunch," etc., depending on what your windows are.

**Use this extension when:** your app has clear daily-rhythm semantics and users will signal transitions verbally.
**Skip this extension when:** your app is event-driven (customer service, search) and "what time is it for the user" doesn't have meaningful conversational signals.

---

## Failure Modes Without This Pattern

Real examples observed in production AI assistants before the time-awareness protocol was in place:

- AI calculated "17 minutes" for an event that was 1 hour 17 minutes ago, because it dropped the hour
- AI greeted with "good morning" at 9 PM because the model pattern-matched on the user's casual "hi" without checking current time
- AI gave its training-cutoff year as "the current year" when asked, with no awareness it was now 18 months later
- AI logged a timestamped event using the wording the user used ("a couple hours ago") rather than computing from real time
- AI claimed "we talked yesterday" referencing events from three weeks ago because session-state didn't include time
- AI confidently scheduled an event for "next Tuesday" while picking an arbitrary date the model invented

All of these are fixed by the **core pattern alone** — wall-clock injection at the system-prompt level. No extensions required.

---

## When to Use This Pattern

✅ **Universal — any AI assistant where time enters the conversation in any form.** That's most assistants.

✅ Daily-use apps with time-of-day rituals (add Extension A)
✅ Apps with verbal transition signals from users (add Extension B)
✅ Logging / journaling / scheduling where timestamps must be real
✅ Conversational continuity ("we discussed this yesterday")

❌ One-shot AI tools where time is genuinely irrelevant (rare — usually time matters somewhere)
❌ Pure information retrieval where the AI never references "now"

---

## Related Patterns

- **[Activity Awareness](./activity-awareness.md)** — sister pattern for tracker freshness across sessions. **Independent of this pattern.** You can use Time Awareness without Activity Awareness (and most apps will). Activity Awareness adds value if your app maintains user data with freshness semantics (mood logs, habit trackers, journal entries).

---

## Summary

| Layer | Use it when |
|-------|-------------|
| **Core: wall-clock injection** | Always. Every AI assistant. |
| **Extension A: time-window routing** | App behavior changes by time of day |
| **Extension B: keyword override** | Users signal transitions verbally |

Start with the core. Add extensions only when you have the specific problem they solve.
