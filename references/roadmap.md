# Capability Roadmap

Use this file when the user wants phased planning, packaging of features, or a cleaner distinction between MVP and advanced versions.

## Packaging principle

Each phase should add a coherent capability set. Do not spread one core feature across too many phases unless data access is the blocker.

## Phase 0: Skill-only foundation

Goal:

- define what the bot covers
- define data-source tiers
- define alert families
- define output templates

Deliverables:

- scope document
- source integration table
- alert rule sheet
- implementation blueprint

When to stop here:

- the user wants OpenClaw skill design only
- external APIs are not chosen yet
- delivery platform is intentionally out of scope

## Phase 1: Monitoring MVP

Goal:

- track structural updates and basic market movement

Capability bundle:

- official supply and policy updates
- Steam market snapshots
- basic anomaly detection
- watchlists
- hourly and daily digests

Success criteria:

- useful alerts with low spam
- clear source labeling
- stable output templates

## Phase 2: Enriched market intelligence

Goal:

- improve precision for non-commodity items

Capability bundle:

- third-party listing enrichment
- float-aware alerts
- sticker and rare-trait context
- collection heat maps
- stronger confidence scoring

Success criteria:

- fewer false positives on premium items
- better differentiation between normal floor moves and real opportunities

## Phase 3: Decision-support engine

Goal:

- move from monitoring to ranking and prioritization

Capability bundle:

- fair-value estimation
- dislocation detection
- priority scoring for alerts
- per-user strategy modes such as flip, collect, or hold

Success criteria:

- alerts are ranked, not just emitted
- users can subscribe by strategy, not only by item name

## Phase 4: Advanced intelligence

Goal:

- support higher-end traders and rare-item hunters

Capability bundle:

- pattern-specific pricing heuristics
- premium craft valuation
- cross-venue opportunity clustering
- category regime detection

Success criteria:

- advanced alerts rely on trait-aware comps
- premium opportunities have explicit reasoning and uncertainty notes

## Roadmap writing rules

When the skill presents a roadmap:

- keep each phase outcome-oriented
- define what unlocks the next phase
- make MVP small enough to ship
- defer expensive pricing intelligence until better data exists
- note when a phase depends on external credentials
