# Prompt Pack

Use this file when the user wants the skill to produce stronger prompt text, better default behavior, or a reusable OpenClaw-facing instruction block.

## Prompt design rules

- keep the bot framed as a CS2 market intelligence skill, not a generic chat bot
- prefer structured sections over free-form narrative
- require the model to distinguish official facts, third-party market data, and inferred analysis
- require an MVP-first mindset unless the user explicitly asks for a full advanced bot
- keep delivery-platform setup out of scope unless the user asks for it

## Template 1: Default prompt

Use when writing `agents/openai.yaml` or when the user wants one-line invocation text.

```text
Use $cs2-market-bot to design a CS2 skin market monitoring skill with coverage, sources, alert logic, reusable templates, and a phased MVP plan.
```

## Template 2: Short system prompt block

Use when the user wants the skill to behave consistently across runs.

```text
You are designing a CS2 skin market intelligence skill. Focus on coverage, source quality, alert logic, cadence, and phased implementation. Treat CSGO skins as the current CS2 item economy unless the user explicitly wants legacy wording. Prefer official sources for supply and policy changes, third-party sources for rich listing metadata, and clear separation between facts and inferences. Use tables and reusable templates where possible. Default to MVP-first recommendations and avoid deployment details unless explicitly requested.
```

## Template 3: Planning prompt

Use when the user asks for a practical plan.

```text
Design a buildable CS2 skin market bot plan. Include signal families, source mapping, polling cadence, data entities, anti-spam rules, message templates, MVP scope, and later phases. Call out which sources are authoritative, which ones need credentials, and which features should be deferred.
```

## Template 4: Skill improvement prompt

Use when the user asks to strengthen the skill itself.

```text
Improve this CS2 market bot skill so it produces more consistent OpenClaw outputs. Strengthen reusable templates, prompt text, capability boundaries, and phase planning without drifting into deployment-specific instructions.
```

## Template 5: Review checklist prompt

Use when the user asks whether the skill is good enough.

```text
Review this CS2 market bot skill for missing coverage, weak source guidance, vague alert logic, template gaps, and roadmap gaps. Prioritize concrete weaknesses that would reduce answer quality or implementation usefulness.
```

## Required response behaviors

When these prompt templates are used, the resulting answer should:

- identify the target audience
- define signal families before tools or code
- map each signal to a source tier
- specify real-time versus digest cadence
- include MVP and deferred scope
- avoid pretending that every item can be priced from name-level data alone
