# Output Templates

Use this file when the user wants the skill to produce structured, reusable outputs instead of general advice.

## Template 1: Skill scope document

Use when the user asks what the bot should cover.

Sections:

1. Goal
2. Primary audience
3. Signal families
4. MVP scope
5. Deferred scope
6. Risks and assumptions

Recommended shape:

```md
## Goal
[one paragraph]

## Audience
- [group type]
- [decision style]

## Signal Families
| Family | Why it matters | Priority | Real-time or digest |
| --- | --- | --- | --- |

## MVP Scope
- [item]

## Deferred Scope
- [item]

## Risks and Assumptions
- [item]
```

## Template 2: Source integration table

Use when the user asks where data should come from.

```md
| Signal | Primary source | Backup source | Auth needed | Polling | Notes |
| --- | --- | --- | --- | --- | --- |
```

Rules:

- list venue names explicitly
- mark whether the source is authoritative or convenience-only
- include whether the user must provide credentials

## Template 3: Alert rule sheet

Use when the user asks how to detect events.

```md
| Alert | Trigger | Baseline window | Cooldown | Severity | Required fields |
| --- | --- | --- | --- | --- | --- |
```

Minimum alert families:

- official supply update
- price spike or drop
- volume surge
- spread change
- rare listing
- policy or market risk
- watchlist hit

## Template 4: Data model note

Use when the user asks how to store data.

```md
| Entity | Purpose | Core keys | Retention | Source |
| --- | --- | --- | --- | --- |
```

Always include at least:

- item_definition
- market_snapshot
- listing_snapshot
- sale_event
- alert_event
- watch_rule
- source_health

## Template 5: Push message examples

Use when the user wants example messages the bot would emit.

### Real-time anomaly alert

```text
[ALERT] AK-47 | Redline (FT)
Venue: Steam
Move: +8.4% in 1h
Floor: 12.84 USD -> 13.92 USD
24h volume: 186
Reason: floor listings thinned while bid remained firm
Action hint: watch for continuation only if 2h volume stays above baseline
```

### Official update alert

```text
[OFFICIAL] New case added
Source: Counter-Strike update post
Affected set: [case or collection]
Expected impact: downward pressure on older substitute supply
Why it matters: new supply changes long-term price expectations
```

### Watchlist hit

```text
[WATCHLIST] Butterfly Knife | Doppler
Matched rule: phase 2 under user fair-value threshold
Venue: [marketplace]
Ask: [price]
Reason: listing entered target budget band with rare attribute match
```

## Template 6: OpenClaw skill response shape

Use when writing the skill's actual answer to the user.

Preferred order:

1. one-sentence framing
2. coverage matrix
3. source map
4. alert rules
5. MVP
6. next-step options

Avoid:

- long narrative without tables
- deployment detail when the user asked only for skill design
- claiming a source is official when it is only convenient
