# Coverage Matrix

Use this file when deciding what the bot should monitor and push.

## Signal Families

### 1. Official supply changes

Purpose: detect changes that move the long-term supply curve.

Cover:
- new cases
- new collections
- sticker, charm, capsule, and souvenir supply changes
- Armory or drop-pool changes
- weekly care package changes
- limited-time or event-bound drops

Minimum fields:
- event type
- affected item set
- release time
- official source link
- expected impact direction

Push mode:
- real-time

### 2. Price and liquidity

Purpose: show whether an item is merely repriced or actually trading.

Cover:
- latest traded price
- floor listing price
- bid price
- spread
- 24h price change
- 24h volume
- listing depth
- sale velocity

Minimum fields:
- item name
- exterior
- StatTrak or Souvenir flag if relevant
- current floor
- current bid
- 1h and 24h change
- 24h sales count or volume
- spread percentage

Push mode:
- scheduled digest
- anomaly-triggered real-time alert

### 3. Abnormal moves

Purpose: turn a feed into a decision tool.

Cover:
- short-window price spikes or drops
- volume surges
- spread compression or widening
- rapid listing depletion
- collection-wide linkage moves

Minimum fields:
- trigger type
- baseline window
- current value
- change magnitude
- confidence or anomaly score
- likely driver if known

Push mode:
- real-time

### 4. Item attribute intelligence

Purpose: price items correctly when name-level pricing is insufficient.

Cover:
- float
- pattern or seed
- phase
- fade percentage or equivalent pattern metric
- sticker combination
- sticker wear
- rare inspect traits

Minimum fields:
- item name
- exact trait set
- comparable listings or sales
- premium estimate versus vanilla floor
- reason for premium

Push mode:
- only when a tracked or rare item appears

### 5. Rare listing and snipe opportunities

Purpose: surface listings that may be underpriced or unusually attractive.

Cover:
- low-float new listings
- rare seed listings
- high-value sticker craft under floor
- cross-market price dislocation
- fresh listings that deviate sharply from comps

Minimum fields:
- listing source
- ask price
- estimated fair range
- expected edge
- rarity reason
- time since listed

Push mode:
- real-time, with strict cooldown and confidence filtering

### 6. Policy and market risk

Purpose: prevent bad trades and explain behavior changes.

Cover:
- trade holds
- sale restrictions
- platform incidents
- fee or rule changes
- API outages
- scam or impersonation warnings

Minimum fields:
- risk type
- affected flow
- start time
- scope
- user impact
- mitigation note

Push mode:
- real-time

### 7. Personalized watchlists

Purpose: reduce noise and improve retention.

Cover by user preference:
- specific items
- specific collections
- budget ranges
- only knives or gloves
- only sticker crafts
- only arbitrage or only stable items

Minimum fields:
- target rule
- matched event
- why it matched
- urgency level

Push mode:
- per user subscription rule

## MVP Recommendation

Start with these four:

1. official supply and rule changes
2. price and liquidity snapshots
3. abnormal move alerts
4. personalized watchlists

Defer these unless the user explicitly wants a more advanced bot:

- full rare-pattern pricing engine
- broad cross-market arbitrage engine
- sticker-craft valuation model

## Suggested Push Cadence

- real-time: official updates, abnormal moves, rare listings, risk signals
- hourly or every 4 hours: hot items, gainers, losers, liquidity shifts, category summaries
- daily: recap with strongest movers, false alarms, and watchlist highlights

## Alert Quality Rules

- require a minimum liquidity threshold before calling a move meaningful
- separate thin-market spikes from liquid-market repricing
- deduplicate repeated alerts for the same item and trigger
- include source timestamps
- include a short reason line, not just numbers

## Recommended Core Entities

If the user wants an implementation plan, model at least:

- item_definition
- market_snapshot
- listing_snapshot
- sale_event
- alert_event
- source_health
- watch_rule
- user_subscription
