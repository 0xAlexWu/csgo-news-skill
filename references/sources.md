# Source Map

Use this file when choosing where each signal should come from.

## Source Tiers

### Tier 1: official sources

Use for:
- Counter-Strike update announcements
- item supply changes
- Steam market rules and account restrictions
- Steam platform incidents or market behavior changes

Typical examples:
- Counter-Strike news posts
- Steam Community Market pages and price history
- Steam Support and Steam market policy pages

Strengths:
- authoritative for supply and platform rules
- best source for explaining structural market moves

Limits:
- weaker item-level metadata
- weaker visibility into listing richness and cross-market opportunities

### Tier 2: primary market data providers

Use for:
- floor price and bid monitoring
- listing richness
- float, seed, sticker, and inspect-linked metadata
- sales comps for premium items

Typical examples:
- CSFloat
- other established CS skin marketplaces with accessible APIs

Strengths:
- richer listing metadata
- better support for rare-item alerting
- often easier to query at scale than Steam pages alone

Limits:
- coverage, freshness, and rate limits vary
- not authoritative for Valve policy changes

### Tier 3: derived analytics

Use for:
- anomaly scoring
- category heat maps
- pricing heuristics
- watchlist ranking

Typical examples:
- your own time-series storage
- moving averages
- z-score or percentile alerts
- fair-value estimators from recent sales and listing depth

Strengths:
- turns raw feeds into usable signals

Limits:
- entirely dependent on data quality upstream

## Source-to-Signal Mapping

- official supply changes -> Tier 1 first, Tier 2 optional for market reaction
- price and liquidity -> Tier 2 plus your own historical storage
- abnormal moves -> Tier 2 plus Tier 3
- item attribute intelligence -> Tier 2
- rare listing alerts -> Tier 2 plus Tier 3
- policy and market risk -> Tier 1 first
- personalized watchlists -> combine whatever source backs the watched signal

## Practical Guidance

- Do not mix official and third-party facts in one sentence without labeling them.
- If a signal is policy-related, cite the official source first.
- If a signal is price-related, include the marketplace name because prices differ by venue.
- Maintain per-source health checks so failed APIs do not create fake alerts.
- Normalize item identity carefully across sources: weapon, finish, exterior, StatTrak, Souvenir, and trait fields must be explicit.

## Implementation Notes

For a production bot, each source adapter should declare:

- polling interval
- rate-limit budget
- retry policy
- freshness SLA
- field mapping
- confidence level

Use source-specific parsers for attribute-heavy listings. Rare-item logic should never rely on name-only price data.
