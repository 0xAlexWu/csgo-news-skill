# Delivery Channels

Use this file when the user asks where the bot should send alerts and whether OpenClaw configuration is enough on its own.

Date verified: 2026-03-16

## Core rule

OpenClaw skill configuration is not the same thing as a chat transport.

- A skill defines how the agent should think and structure work.
- A plugin or adapter delivers messages into a real platform.
- A market bot therefore needs both:
  - data collectors and alert logic
  - a channel adapter for the destination platform

## QQ

Recommended path:

- OpenClaw or your own worker process for market logic
- OneBot-compatible adapter for QQ transport
- NapCat as the practical bridge when targeting QQ groups

Why:

- OneBot gives a standard event and message interface
- NapCat is an actively maintained QQ protocol-side framework
- There are already OpenClaw ecosystem integrations that route QQ through NapCat

What the user needs:

- a QQ account for the bot
- a QQ-side bridge such as NapCat with WebSocket or HTTP enabled
- group IDs to send into
- optional access token for the bridge

## Telegram

Usually simpler than QQ for outbound bot pushes.

What the user needs:

- Telegram bot token
- target chat or group ID

## Discord

Also straightforward for outbound pushes.

What the user needs:

- bot token
- guild and channel IDs

## Recommendation for this skill

If the user explicitly wants QQ, treat QQ as the primary target and do not default to Telegram or Discord.

For QQ implementation planning, include:

- adapter choice
- message send path
- retry and dedupe logic
- group ID configuration
- rate limits and anti-spam handling
