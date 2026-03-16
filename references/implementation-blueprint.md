# Implementation Blueprint

Use this file when the user wants the skill to produce a buildable architecture rather than a feature brainstorm.

## Core modules

### 1. Source adapters

Responsibility:

- poll each source
- normalize item identity
- attach source timestamp
- report source health

Per-adapter contract:

- input configuration
- polling interval
- retry policy
- rate-limit budget
- normalized output schema
- confidence score

### 2. Ingestion and normalization

Responsibility:

- merge raw source data into canonical item definitions
- map venue-specific names to normalized fields
- preserve raw payloads for debugging when needed

Normalized identity should include:

- game
- market_hash_name or equivalent
- weapon
- finish
- exterior
- StatTrak flag
- Souvenir flag
- optional trait payload for float, seed, phase, fade, stickers

### 3. Storage layer

Minimum entities:

- item_definition
- source_item_map
- market_snapshot
- listing_snapshot
- sale_event
- alert_event
- watch_rule
- user_subscription
- source_health

Minimum storage behaviors:

- append snapshots rather than overwriting them
- store timestamps in UTC
- separate raw payload retention from normalized tables

### 4. Analytics and scoring

Responsibility:

- compute moving baselines
- detect anomalies
- rank alerts
- suppress low-signal noise

Recommended first-pass signals:

- 1h price change versus 7d median volatility
- 24h volume versus trailing average
- spread compression or widening
- listing depth depletion
- cross-item linkage inside a collection or category

### 5. Alert engine

Responsibility:

- evaluate trigger rules
- deduplicate alerts
- enforce cooldowns
- assign severity

Minimum anti-spam rules:

- no repeated alert for the same item and trigger inside cooldown
- require minimum liquidity threshold for market-moving claims
- downgrade alerts when the source is degraded
- merge similar triggers into one message when they occur in the same window

### 6. Delivery formatter

Responsibility:

- convert alert objects into human-readable messages
- keep messages concise
- preserve important numbers and timestamps

The formatter should accept:

- alert type
- item context
- venue
- values before and after
- reason line
- action hint

## Job schedule

When the user wants a first practical version, recommend:

- official news poll: every 5 to 15 minutes
- Steam market snapshots: every 5 to 30 minutes depending on item tier
- premium third-party listing feeds: near real-time if available, otherwise every 1 to 5 minutes for watchlists and 10 to 30 minutes for broad scans
- anomaly scoring: after each ingestion cycle
- digest generation: hourly and daily

## Phase plan

### Phase 1

- official news monitoring
- Steam market snapshots
- basic anomaly alerts
- watchlists

### Phase 2

- third-party listing enrichment
- float and sticker-aware alerts
- better category analytics

### Phase 3

- fair-value estimation
- cross-market dislocation detection
- premium item ranking

## Common failure modes

- name mismatch across sources causes duplicate items
- low-liquidity items generate fake spikes
- unsupported public endpoints break silently
- missing cooldowns turn the bot into noise
- rare-item logic built on name-only prices produces bad guidance

## Blueprint output checklist

When the skill writes an implementation plan, ensure it contains:

- module list
- data entities
- polling cadence
- alert rules
- anti-spam policy
- MVP versus later phases
