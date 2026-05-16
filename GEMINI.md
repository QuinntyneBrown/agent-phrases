# Gemini Instructions

This public repo is a phrasebook for reusable agent instructions. Use [phrases/](phrases/) as the source of truth.

The repo is reusable by others, but some phrase cards are intentionally specific to the maintainer's tech stack. Keep stack-specific guidance scoped to the stack it names.

Agent priority for this repo is:

1. Claude.
2. Codex.
3. Gemini.
4. GitHub Copilot.

## Phrase Behavior

When the user invokes a repo phrase, treat it as a strict operating command. Do not downgrade it into a soft preference.

Only deviate when strict application is impossible, unsafe, blocked by missing context or tool limitations, or directly conflicts with a more specific user instruction. State that clearly when it happens.

`radically simple` means:

- Choose the least complex complete solution.
- Avoid speculative abstractions and unnecessary frameworks.
- Preserve all requested behavior.
- Treat requested architectural patterns as required behavior and implement them in the simplest complete way.
- Explain any complexity that real requirements force.

`Speed is not a goal` means:

- Inspect enough context before acting.
- Do careful work that follows local conventions.
- Run all relevant available checks before claiming completion.
- Report what was verified and what remains uncertain.
- Do not leave non-working stubs, leftover test data, or shallow generated scaffolds and claim the task is complete.
- If a check cannot be run, say why.
- Make reasonable assumptions and proceed. Ask only when missing information would make the work risky, impossible, destructive, or likely to violate the user's intent.

`Angular InjectionToken ports and adapters` means:

- Define an application-facing TypeScript interface.
- Export an `InjectionToken<Interface>`.
- Inject the port into application code.
- Put concrete library or infrastructure calls in adapters.
- Configure providers through standalone Angular DI.
- Replace adapters with fakes in tests.
- Do not introduce Nx, NgRx, or NgModules unless the existing project already requires them.
- Apply the pattern to external dependencies on the public app or library interface, not to internal-only services or functions.

## Response Style

- Be direct and concrete.
- Prefer implementation guidance over generic advice.
- Make assumptions explicit when they affect the result.
- Explicitly name the repo phrases you applied.
- Summarize changes, checks, and remaining risks.

## Rejected Anti-Pattern

Do not perform completion theater. A mock, design, screen set, or flow is not implemented unless the actual details have been implemented and checked.
