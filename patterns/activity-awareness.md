# Pattern: AI Activity Awareness

**First built:** May 7, 2026 (SanctumTools — `src/app/api/chat/route.ts`)
**Origin:** Mel's insight: "time doesn't pass for AI — we need to make this time aware that it knows i havent logged in 24 hours or more"

---

## The Problem This Solves

LLM-based assistants are **stateless across sessions**. Between two API calls — one made now, one made five days ago — the model has no internal sense of how much time elapsed. To the model, "good morning" today is indistinguishable from "good morning" five minutes ago, unless the elapsed time is explicitly injected into the prompt.

This means:
- AI can't open with "haven't seen you in a few days, what's going on?"
- Tracker patterns (meals, meds, hygiene, sleep) appear current to the AI even when they're days stale
- Gaps between sessions are invisible — the AI may not realize the user has been absent

For mental health / habit tracking apps especially, this matters: the gap IS the data. A user who hasn't logged a meal in 36 hours may be in a depressive episode. The AI needs to know.

---

## The Pattern

**At system-prompt build time, inject a "freshness snapshot" of all relevant tracker data.**

For each tracker the AI cares about:
1. Query the most recent timestamp
2. Compute time-since-now
3. Compare against a per-tracker stale threshold
4. Mark stale entries with a flag character (⚠️ works well)
5. Format into a context block injected into the system prompt
6. Instruct the AI on how to use the flags (weave naturally, not as a checklist; pick ONE if relevant; don't mention any if user is in distress)

---

## Why a Block, Not a Tool

The temptation is to give the AI a `query_last_activity` tool. Don't. Reasons:
- Tools add a round trip and cost more tokens
- The AI can forget to call it
- Activity context is **always relevant** for the first turn of a session — pre-injection is correct
- Tools are for things the AI DECIDES it needs; context is for things the AI ALWAYS needs

---

## Reference Implementation Sketch (Firestore + Anthropic SDK)

```typescript
// In your buildSystemPrompt() or equivalent:

const formatTimeSince = (ts: Date | null): string => {
  if (!ts) return 'never';
  const ms = Date.now() - ts.getTime();
  const hours = Math.floor(ms / (1000 * 60 * 60));
  const days = Math.floor(hours / 24);
  if (days >= 1) return `${days}d ${hours % 24}h ago`;
  if (hours >= 1) return `${hours}h ago`;
  return `${Math.floor(ms / (1000 * 60))}m ago`;
};

const getLatestTimestamp = async (path, fieldName = 'timestamp') => {
  const docs = await queryDocuments(idToken, path, []);
  if (docs.length === 0) return null;
  let latest = null;
  docs.forEach(d => {
    const raw = d.data[fieldName];
    if (!raw) return;
    const ts = raw.toDate ? raw.toDate() : new Date(raw);
    if (!latest || ts > latest) latest = ts;
  });
  return latest;
};

// Run all tracker queries in parallel
const [moodTs, mealTs, sleepTs, painTs, hygieneTs] = await Promise.all([
  getLatestTimestamp(`users/${userId}/moodEntries`, 'timestamp'),
  getLatestTimestamp(`users/${userId}/mealEntries`, 'timestamp'),
  getLatestTimestamp(`users/${userId}/sleepLogs`, 'date'),
  getLatestTimestamp(`users/${userId}/painLogs`, 'timestamp'),
  getLatestTimestamp(`users/${userId}/hygieneActivities`, 'timestamp'),
]);

// Per-tracker stale thresholds (hours) — calibrate per app
const STALE = { mood: 24, meal: 18, meds: 14, sleep: 36, pain: 24, hygiene: 96 };

const flag = (ts, threshold) => {
  if (!ts) return ' ⚠️ never logged';
  const hoursSince = (Date.now() - ts.getTime()) / 3.6e6;
  return hoursSince > threshold ? ' ⚠️ stale' : '';
};

const block = `
# Activity Awareness (data freshness, not your conversation memory)
- Last mood log: ${formatTimeSince(moodTs)}${flag(moodTs, STALE.mood)}
- Last meal log: ${formatTimeSince(mealTs)}${flag(mealTs, STALE.meal)}
- Last sleep log: ${formatTimeSince(sleepTs)}${flag(sleepTs, STALE.sleep)}
- Last pain log:  ${formatTimeSince(painTs)}${flag(painTs, STALE.pain)}
- Last hygiene:   ${formatTimeSince(hygieneTs)}${flag(hygieneTs, STALE.hygiene)}

**On stale flags:** If any ⚠️ markers appear, weave acknowledgment into your first turn naturally (not a checklist). Pick ONE if relevant. Don't mention any if user is in distress or asking for something specific.
`;

// Concat into system prompt
const systemPrompt = `${baseInstructions}\n${block}`;
```

---

## Cost & Latency

- **Reads:** N+1 parallel Firestore reads per request (where N is the number of trackers). Typically 5-7. With Firebase free tier of 50K reads/day, supports ~7K chat requests/day per user. Negligible at startup volume.
- **Latency:** ~200-400ms added per chat request. Acceptable for conversational UX.
- **Tokens:** ~150-300 tokens added to system prompt. With prompt caching enabled, this is cached after the first call within the cache window.

---

## Stale Threshold Calibration

The thresholds in the reference implementation are guesses based on Mel's specific patterns. Calibrate per user-base:

| Tracker | Default | Logic |
|---------|---------|-------|
| Mood | 24h | Daily log expected; over a day = inactive |
| Meal | 18h | 2-3 meals/day expected; >18h means at least one meal slot missed |
| Meds | 14h | Most meds dosed at least once per 12h |
| Sleep | 36h | One sleep log per day expected; 36h tolerates a missed log day |
| Pain | 24h | Daily check-in expected for chronic pain users |
| Hygiene | 96h (4 days) | Mel's stated baseline is shower every 3 days |

For apps with different cadences (e.g., weekly mood logs), thresholds should be much higher.

---

## How the AI Should USE the Flags

The instruction matters. Without guidance, AI either:
- **Ignores the flags entirely** (defaults to default behavior because the data is just "context")
- **Goes full checklist mode** ("I see you haven't logged X, Y, Z, A, B...")

Both are bad. The instruction should explicitly say:
- Weave naturally into normal conversation
- Pick ONE flag if any are relevant; don't list multiple
- Skip if user is in distress or asking something specific
- Don't say "your tracker is stale" verbatim — phrase it as a check-in: "Hey, hygiene's been a few days — quick check, where's that at?"

---

## Variations / Extensions

- **Per-time-of-day staleness:** If it's 9 AM and morning meds haven't been logged, that's MORE significant than if it's 9 AM and night meds haven't been logged. Add time-of-day-aware flagging.
- **Weighted urgency:** Multi-tracker stale (e.g., no mood log AND no meal log) is more concerning than single-tracker stale. Could compute a composite "concern score."
- **Trend, not just snapshot:** "Last meal log was 18h ago AND average gap last week was 6h" gives the AI more signal than current snapshot alone. Adds complexity.
- **First-time user / new account:** All trackers return null. Suppress the block entirely for new users to avoid weird "everything is stale" first impressions.

---

## When to Use This Pattern

✅ Habit / health / wellness tracking apps
✅ Productivity / journaling apps where the AI checks in
✅ Coaching apps where the AI nudges based on activity
✅ Any AI assistant where session-to-session continuity matters

❌ Single-session AI tools (no return-user pattern)
❌ Apps where data freshness is irrelevant (e.g., a one-shot generation tool)
❌ AI tools where the data isn't owned by the user (no per-user trackers to query)

---

## Related Patterns (Future)

- **Long-Term Conversation Memory:** Activity Awareness handles tracker-data freshness. Conversation recall is separate — needs rolling summarization stored on user doc, then injected as `# Long-Term Context` block.
- **Mood-State-Aware Behavior Modulation:** When the user's recent mood is logged as crisis-level, the AI should suppress check-in prompts entirely and shift to support mode. Pattern: read most recent mood entry, inject `# User State: in distress, no nudges` directive.
- **Time-of-Day Greeting Differentiation:** Morning vs evening vs night greetings each trigger different protocols. Already implemented in SanctumTools (May 7, 2026).
