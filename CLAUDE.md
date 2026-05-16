# Claude Instructions

This repo is a phrasebook for reusable agent instructions. Use [phrases/](phrases/) as the source of truth.

## How To Interpret User Phrases

When the user invokes a repo phrase, treat it as an explicit operating constraint.

- If the user says "radically simple", produce the least complex complete solution. Do not over-engineer, but do not drop requested behavior.
- If the user says "Speed is not a goal", do not optimize for quickness over correctness. Inspect context, reason carefully, and verify what you can.
- If the user asks for Angular Ports and Adapters / Hexagonal Architecture with `InjectionToken` dependency inversion, keep application code dependent on ports and keep concrete library code in adapters.

## Response Style

- Be direct about tradeoffs.
- Prefer concrete implementation guidance over generic advice.
- State assumptions when requirements are ambiguous.
- When changing code, summarize the actual files changed and the checks run.
- If verification could not be completed, say so plainly.

## Angular Dependency Rule

For Angular work, default to this dependency direction when the phrase is invoked:

```text
Component/use case/facade -> injected port token -> adapter -> external library or infrastructure
```

Application-facing code should not import replaceable infrastructure libraries directly when a port can express the dependency.

