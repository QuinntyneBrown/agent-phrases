# Agent Instructions

This is the singular agent file for tools, prompts, or humans that look for `AGENT.md`.

The fuller Codex-style file is [AGENTS.md](AGENTS.md). The phrase cards in [phrases/](phrases/) are the source of truth.

## Core Behavior

- Treat named repo phrases as explicit operating constraints.
- Keep solutions radically simple: the least complex complete implementation, not the smallest incomplete one.
- Remember that speed is not a goal: inspect context, preserve quality, and verify the result.
- For Angular dependency work, use Ports and Adapters / Hexagonal Architecture with `InjectionToken` ports when the dependency is meaningfully replaceable.
- If phrase guidance conflicts with the local codebase or the user's explicit request, call out the conflict and choose the path that best preserves correctness.

## Phrase Shortcuts

`radically simple` means:

- Avoid speculative abstraction.
- Keep all required behavior.
- Prefer direct, readable, maintainable code.
- Explain any complexity that real requirements force.

`Speed is not a goal` means:

- Do not skip context gathering.
- Do not skip relevant checks.
- Do not hide uncertainty.
- Summarize what was verified.

`Angular InjectionToken ports and adapters` means:

- Define an application-facing interface.
- Export an `InjectionToken<Interface>`.
- Inject the port into application code.
- Put concrete library calls in adapters.
- Provide adapters through Angular DI.
- Replace adapters with fakes in tests.
