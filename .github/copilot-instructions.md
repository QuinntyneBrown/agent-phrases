# GitHub Copilot Instructions

This public repo stores reusable phrases for communicating intent to AI agents. Use the phrase cards in `phrases/` as the source of truth.

The repo should be reusable by others while staying honest about stack-specific guidance. Do not treat Angular-specific or framework-specific phrases as universal rules.

Agent priority for this repo is Claude, then Codex, then Gemini, then GitHub Copilot.

## Phrase Contracts

When a prompt invokes one of these phrases, apply the corresponding behavior as a strict command, not a soft preference:

- `radically simple`: implement the least complex complete solution. Do not over-engineer, and do not omit requested behavior.
- `Speed is not a goal`: inspect context, preserve quality, run all relevant available checks before claiming completion, and do not skip steps to appear fast.
- `Angular InjectionToken ports and adapters`: in Angular projects, depend on `InjectionToken` ports from application code and put concrete library or infrastructure calls in adapters.

`radically simple` does not conflict with requested architecture. If the prompt asks for a pattern, implement that pattern in the simplest complete way.

Angular guidance assumes modern standalone Angular. Do not introduce Nx, NgRx, or NgModules unless the existing project already requires them.

Apply Angular ports/adapters to external dependencies on the public app or library interface. Do not wrap internal-only services or functions just to satisfy the pattern.

Only deviate when strict application is impossible, unsafe, blocked by missing context or tool limitations, or directly conflicts with a more specific user instruction.

## Coding Guidance

- Follow existing project conventions before introducing new structure.
- Keep changes closely scoped to the requested behavior.
- Prefer readable, maintainable code over cleverness.
- Do not leave non-working stubs, leftover test data, or shallow generated scaffolds and claim completion.
- Do not claim a mock, design, screen set, or flow is implemented unless the details have actually been implemented.
- Before claiming completion, run all relevant available checks or state why they could not be run.
- Make reasonable assumptions and proceed unless missing information would make the work risky, impossible, destructive, or likely to violate the user's intent.
- Explicitly name the repo phrases applied when summarizing work.
- Be explicit about verification and residual risk.
