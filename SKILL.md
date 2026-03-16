---
name: cs2-market-bot
description: Use when the user wants to plan, scope, or implement a Counter-Strike 2 / CS:GO skin bot that monitors the market and pushes updates to groups 24/7. This skill helps define information coverage, source tiers, alert rules, push cadence, data models, and MVP scope for prices, liquidity, listings, rare item traits, official supply changes, and risk signals.
---

# CS2 Market Bot

## Overview

Use this skill when the user wants a bot for Counter-Strike skins, especially group bots that push updates around the clock. Treat "CSGO skins" as the current CS2 item economy unless the user explicitly needs legacy wording.

## Workflow

1. Normalize the request.
   Confirm the bot is for the CS2 skin economy, then identify the target channel, audience, and latency requirement.

2. Define coverage before discussing implementation.
   Read [references/coverage.md](references/coverage.md) to choose which signal families the bot should cover and which ones belong in MVP.

3. Map each signal to a source tier.
   Read [references/sources.md](references/sources.md) to separate official supply and policy signals from market depth, float, sticker, and cross-market signals.

4. Decide whether the user needs only skill design or a fuller implementation plan.
   - For skill-only work, stay focused on coverage, sources, alert logic, output structure, and implementation blueprint.
   - Only read [references/channels.md](references/channels.md) if the user explicitly asks about delivery-platform constraints.

5. Design push behavior, not just data collection.
   The bot should produce:
   - real-time alerts for official updates, sharp price or liquidity moves, rare listings, and risk changes
   - scheduled digests for hourly or multi-hour summaries
   - personalized watchlists for users who care about specific items, collections, budgets, or strategies

6. Keep output decision-oriented.
   Each recommendation or alert design should explain why the signal matters, what fields to include, and what action the group can take.

7. Use templates instead of improvising structure.
   Read [references/output-templates.md](references/output-templates.md) when the user wants a scope doc, MVP breakdown, alert examples, or a reusable prompt shape.

8. If the user wants something buildable, produce a blueprint rather than vague architecture.
   Read [references/implementation-blueprint.md](references/implementation-blueprint.md) for entities, jobs, polling strategy, anti-spam rules, and phased delivery.

9. If the user wants the skill itself improved, use the prompt pack and roadmap.
   - Read [references/prompt-pack.md](references/prompt-pack.md) for reusable system/default prompt patterns.
   - Read [references/roadmap.md](references/roadmap.md) for phased capability packaging.

## Default MVP

If the user wants a practical first version, start with:

- official supply and rule updates
- price, spread, and liquidity snapshots
- anomaly alerts for price and volume
- user-defined watchlists

Do not start with full rare-pattern intelligence unless the user explicitly wants a higher-complexity bot.

## Design Rules

- Separate commodity items from attribute-driven items. AWP | Asiimov and a Doppler knife should not share the same valuation logic.
- Prefer official sources for supply, policy, and market-rule changes.
- Use third-party sources for listing richness, float, sticker, seed, and broader market visibility.
- Add cooldowns, score thresholds, and deduplication so a 24/7 bot does not become spam.
- Always specify cadence per signal family: real-time, hourly, every 4 hours, or daily.
- If the user asks for an implementation plan, include storage entities, polling frequency, backfill needs, and anti-spam rules.
- Default to skill artifacts, not deployment instructions. If the user asks only for a skill, do not spend time on server setup, bot hosting, or adapter installation.
- Prefer reusable tables and templates over one-off prose so the result can be reused inside OpenClaw.

## Output Format

When using this skill, prefer producing these sections:

1. Bot goal and audience
2. Coverage matrix
3. Source map
4. Alert rules and cadence
5. Data model and storage notes
6. MVP and phase-two scope

If the user asks for a skill deliverable, also include one or more of:

- system prompt or default prompt text
- implementation blueprint
- alert message templates
- source integration checklist
- future expansion notes
- roadmap by phase

## References

- Use [references/coverage.md](references/coverage.md) for signal families, required fields, and MVP guidance.
- Use [references/sources.md](references/sources.md) for source selection, reliability tradeoffs, and a source-to-signal mapping.
- Use [references/integration-matrix.md](references/integration-matrix.md) when deciding which sources can be used immediately and which ones require API keys, cookies, or paid access.
- Use [references/channels.md](references/channels.md) when deciding how alerts are delivered to QQ, Telegram, or Discord.
- Use [references/output-templates.md](references/output-templates.md) for reusable response shapes and alert templates.
- Use [references/implementation-blueprint.md](references/implementation-blueprint.md) for concrete system decomposition.
- Use [references/prompt-pack.md](references/prompt-pack.md) for reusable prompt text and instruction patterns.
- Use [references/roadmap.md](references/roadmap.md) for capability phasing and expansion planning.
