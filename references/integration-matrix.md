# Integration Matrix

Use this file when the user asks which sources are already usable, which need credentials, and what to build first.

Date verified: 2026-03-16

## Recommended first-wave sources

### 1. Steam Counter-Strike news

- Status: usable immediately
- Auth needed: no
- User must provide anything: no
- Best for: official supply changes, operation or Armory updates, drop-pool changes, event announcements
- Notes: treat this as the authority for structural market changes

### 2. Steam Community Market public pages

- Status: usable immediately, but as web endpoints rather than a documented public API
- Auth needed: usually no for public item pages and public price views
- User must provide anything: no for a first version
- Best for: floor listing price, listing count, basic price history, public item discovery
- Notes: expect fragile scraping and rate limits; do not treat this as a supported developer API

### 3. Steam account-specific market or trade views

- Status: optional for later
- Auth needed: yes, via an authenticated Steam session
- User must provide anything: yes, only if the bot needs private account-state features
- Best for: private account inventory, own listings, own trade state
- Notes: do not ask for this in MVP unless the bot must act on behalf of a specific Steam account

### 4. CSFloat API

- Status: recommended
- Auth needed: yes, API key
- User must provide anything: yes
- Best for: rich listings, float, inspect metadata, rare-item alerts, better market coverage than Steam alone
- Notes: use this as the first serious third-party source for attribute-heavy items

### 5. cs2.sh API

- Status: optional but strong for aggregated pricing
- Auth needed: yes, API key on paid plans
- User must provide anything: yes
- Best for: cross-market prices, historical OHLC, liquidity, unified pricing across Steam and major marketplaces
- Notes: useful when the bot moves beyond Steam-only monitoring

## Build order

If the user has no third-party credentials yet, build in this order:

1. Steam Counter-Strike news
2. Steam Community Market public pages
3. local storage and anomaly scoring
4. push bot integration

If the user already has market API access, add:

5. CSFloat API
6. cs2.sh or another aggregation source

## Credential policy

- Do not ask the user for API keys until the adapter is actually being implemented.
- For official Steam news and public market pages, start without credentials.
- For CSFloat, expect the user to provide an API key.
- For cs2.sh, expect the user to provide a paid API key if historical or aggregated pricing is required.

## Practical recommendation

For MVP, you do not need the user to give anything.

You can start with:
- official CS2 news monitoring
- Steam market snapshots
- alert scoring
- Telegram or Discord pushes

Ask the user for credentials only when they want:
- float and sticker-aware listing alerts
- richer rare-item intelligence
- cross-market comparisons
- better historical analytics
