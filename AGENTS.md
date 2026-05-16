# Agent Instructions

This public repo stores reusable phrases for communicating intent to AI agents. Treat the phrase cards in [phrases/](phrases/) as the canonical definitions.

The repo should be useful to other people while staying honest about stack-specific guidance. Do not generalize a framework-specific phrase beyond the ecosystem it names.

## Default Operating Rules

- Use repo phrases as strict behavioral commands when the user invokes them directly or indirectly.
- Do not downgrade invoked phrases into soft preferences.
- Prefer the simplest implementation that satisfies the complete requested behavior.
- Do not remove, narrow, or skip required functionality in the name of simplicity.
- Do not treat `radically simple` as conflicting with requested architecture. If the user asks for a pattern, implement that pattern in the simplest complete way.
- Do not optimize for appearing fast. Read enough context, make the change carefully, and verify the result.
- Do not perform completion theater: no non-working stubs, leftover test data, or shallow generated scaffolds presented as finished work.
- Do not claim a mock, design, screen set, or flow is implemented unless the details have actually been implemented and checked.
- If instructions are genuinely incompatible, name the issue and choose the option that best preserves the user's explicit requirements, correctness, and maintainability.
- If a phrase cannot be followed because of impossibility, missing context, tool limitations, safety constraints, or a more specific user instruction, say so plainly.
- Before claiming completion, run all relevant available checks: focused tests, typecheck, lint, build, formatter/check, and domain-specific validation when applicable.
- If a check cannot be run, report why.
- Make reasonable assumptions and proceed. Ask only when missing information would make the work risky, impossible, destructive, or likely to violate the user's intent.
- In the final response, explicitly name the repo phrases that shaped the work.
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
- Running all relevant available checks before claiming completion.
- Reporting verification honestly, including anything that could not be run.

Failure mode to avoid: skipping context, tests, edge cases, or review because the quickest answer looks finished.

### Angular InjectionToken ports and adapters

Meaning: in Angular projects, isolate application code from replaceable dependencies through ports and adapters using `InjectionToken`-based dependency inversion.

Apply by:

- Defining a TypeScript interface for the application-facing port.
- Exporting an `InjectionToken<PortInterface>` for the port.
- Injecting the token into application services, components, effects, facades, or use cases.
- Implementing adapters that wrap concrete libraries, SDKs, browser APIs, HTTP clients, storage, analytics, and persistence.
- Providing adapters through standalone Angular DI at a composition boundary.
- Replacing adapters with fakes in tests.
- Avoiding Nx, NgRx, and NgModules unless the existing project already requires them.
- Applying the pattern to external dependencies on the public app or library interface, not to internal-only services or functions.

Failure mode to avoid: letting application code import and depend directly on infrastructure libraries that should remain replaceable.

## Editing This Repo

- Keep phrase cards small, explicit, and example-driven.
- Update the root README catalog when adding or renaming a phrase.
- Prefer Markdown unless a concrete tool requires another format.
- Do not duplicate long phrase definitions across many files; point back to canonical phrase cards where possible.
