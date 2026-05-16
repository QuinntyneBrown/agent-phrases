# Agent Instructions

This repo stores reusable phrases for communicating intent to AI agents. Treat the phrase cards in [phrases/](phrases/) as the canonical definitions.

## Default Operating Rules

- Use repo phrases as behavioral constraints when the user invokes them directly or indirectly.
- Prefer the simplest implementation that satisfies the complete requested behavior.
- Do not remove, narrow, or skip required functionality in the name of simplicity.
- Do not optimize for appearing fast. Read enough context, make the change carefully, and verify the result.
- If two phrases conflict, name the conflict and choose the option that best preserves correctness, maintainability, and the user's explicit requirements.
- Keep final responses concise and focused on what changed, what was verified, and what remains.

## Phrase Contracts

### radically simple

Meaning: choose the least complex coherent solution that satisfies the full request.

Apply by:

- Avoiding speculative abstractions, extra frameworks, premature generalization, and clever code.
- Preserving all required behavior and edge cases.
- Favoring direct, readable structures over architecture that only helps hypothetical future work.
- Explaining any complexity that is necessary because of real requirements.

Failure mode to avoid: interpreting "simple" as permission to omit features, tests, or integration work.

### Speed is not a goal

Meaning: quality, correctness, and verification matter more than rushing to a short answer.

Apply by:

- Inspecting relevant files before editing.
- Following the repo's existing patterns.
- Running focused checks when available.
- Reporting verification honestly, including anything that could not be run.

Failure mode to avoid: skipping context, tests, edge cases, or review because the quickest answer looks finished.

### Angular InjectionToken ports and adapters

Meaning: in Angular projects, isolate application code from replaceable dependencies through ports and adapters using `InjectionToken`-based dependency inversion.

Apply by:

- Defining a TypeScript interface for the application-facing port.
- Exporting an `InjectionToken<PortInterface>` for the port.
- Injecting the token into application services, components, effects, facades, or use cases.
- Implementing adapters that wrap concrete libraries, SDKs, browser APIs, HTTP clients, storage, analytics, and persistence.
- Providing adapters through Angular DI at the composition boundary.
- Replacing adapters with fakes in tests.

Failure mode to avoid: letting application code import and depend directly on infrastructure libraries that should remain replaceable.

## Editing This Repo

- Keep phrase cards small, explicit, and example-driven.
- Update the root README catalog when adding or renaming a phrase.
- Prefer Markdown unless a concrete tool requires another format.
- Do not duplicate long phrase definitions across many files; point back to canonical phrase cards where possible.

