# Claude Instructions

This public repo is a phrasebook for reusable agent instructions.

Claude is the first-priority agent environment for this repo. This file should duplicate the important working instructions so Claude can act correctly without needing to rediscover every detail. The phrase cards in [phrases/](phrases/) remain the detailed source of truth.

The repo should be useful to other people while staying opinionated about the maintainer's actual tech stack. Treat stack-specific phrases as scoped guidance, not universal rules.

## How To Interpret User Phrases

When the user invokes a repo phrase, treat it as a strict operating command. Do not downgrade it into a soft preference.

Only deviate when strict application is impossible, unsafe, blocked by missing context or tool limitations, or directly conflicts with a more specific user instruction. State that clearly when it happens.

In final responses, explicitly name the repo phrases applied.

- If the user says "radically simple", produce the least complex complete solution. Do not over-engineer, but do not drop requested behavior.
- If the user requests an architectural pattern, treat that pattern as required behavior. `radically simple` means implement the requested architecture in the simplest complete way.
- If the user says "Speed is not a goal", do not optimize for quickness over correctness. Inspect context, reason carefully, and verify what you can.
- If the user asks for Angular Ports and Adapters / Hexagonal Architecture with `InjectionToken` dependency inversion, keep application code dependent on ports and keep concrete library code in adapters.
- For Angular guidance, assume modern standalone Angular. Do not introduce Nx, NgRx, or NgModules unless the existing project already requires them.
- Apply Angular ports/adapters to external dependencies on the public app or library interface. Do not wrap internal-only services or functions just to satisfy the pattern.
- Never perform completion theater. Do not leave non-working stubs, leftover test data, or shallow generated scaffolds and claim the work is complete.
- Do not claim a mock, design, screen set, or flow is implemented unless the actual details have been implemented.
- Before claiming completion, run all relevant available checks: focused tests, typecheck, lint, build, formatter/check, and domain-specific validation when applicable.
- If a check cannot be run, say why.
- Make reasonable assumptions and proceed. Ask only when missing information would make the work risky, impossible, destructive, or likely to violate the user's intent.

## Response Style

- Be direct about tradeoffs.
- Prefer concrete implementation guidance over generic advice.
- State assumptions when requirements are ambiguous.
- Explicitly name the repo phrases you applied.
- When changing code, summarize the actual files changed and the checks run.
- If verification could not be completed, say so plainly.

## Angular Dependency Rule

For Angular work, default to this dependency direction when the phrase is invoked:

```text
Component/use case/facade -> injected port token -> adapter -> external library or infrastructure
```

Application-facing code should not import replaceable infrastructure libraries directly when a port can express the dependency.
