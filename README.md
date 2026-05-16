# Agent Phrases

This repo is a public, reusable phrasebook for instructions that reliably communicate intent to AI agents.

A phrase is not a slogan. It is a strict operating command with a clear meaning, known failure modes, and examples of how to apply it in prompts, skills, `AGENTS.md`, and `CLAUDE.md`.

The repo is meant to be useful to other people, while still being opinionated around the maintainer's real agent workflow and tech stack. General phrases should be portable; stack-specific phrases should say exactly which tools, frameworks, or architectural assumptions they depend on.

## Quick Start

Use one to three phrases at a time.

```text
Use the repo phrase "radically simple": choose the least complex design that fully satisfies the requested behavior. Do not remove required functionality to make the solution smaller.

Use the repo phrase "Speed is not a goal": take the time to inspect context, implement carefully, and verify the result instead of optimizing for the shortest possible answer.
```

For Angular projects:

```text
Implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion.
```

That means application code depends on Angular `InjectionToken` ports and TypeScript interfaces, while concrete adapters wrap external libraries, persistence, browser APIs, SDKs, HTTP clients, analytics, storage, and other replaceable infrastructure.

Angular guidance in this repo targets modern standalone Angular. It does not assume Nx, NgRx, or NgModules.

Scope rule: apply ports and adapters to external dependencies that sit on the public interface of the app or library. Do not add ports around internal-only services or functions inside the library.

## First-Class Agent Environments

This repo is tuned for these environments, in priority order:

1. Claude.
2. Codex.
3. Gemini.
4. GitHub Copilot.

The root instruction files and installable skills should preserve that order when tradeoffs are specific to one agent environment.

## Repo Map

| Path | Purpose |
| --- | --- |
| [phrases/](phrases/) | Canonical phrase cards. Each card defines meaning, usage, anti-patterns, and acceptance checks. |
| [docs/](docs/) | Practical guidance for using and authoring phrases. |
| [docs/anti-patterns.md](docs/anti-patterns.md) | Named agent behaviors this repo explicitly rejects. |
| [stacks/](stacks/) | Stack-specific guidance. Add folders only when there is real content for that stack. |
| [stacks/angular/](stacks/angular/) | Angular-specific phrase guidance and architecture examples. |
| [workflows/](workflows/) | Task-specific guidance for reviews, testing, implementation, and similar agent workflows. |
| [skills/](skills/) | Installable skill packages for agents that support skill-style instructions. |
| [CLAUDE.md](CLAUDE.md) | Standing instructions for Claude-style coding agents. |
| [AGENTS.md](AGENTS.md) | Canonical standing instructions for Codex-style coding agents. |
| [AGENT.md](AGENT.md) | Singular compatibility pointer to `AGENTS.md`. |
| [GEMINI.md](GEMINI.md) | Standing instructions for Gemini-style coding agents. |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Standing instructions for GitHub Copilot. |

## Phrase Catalog

| Phrase | Best For | Core Intent |
| --- | --- | --- |
| [radically simple](phrases/radically-simple.md) | Architecture, implementation, refactoring, UX scope | Build the simplest coherent solution that still includes the required behavior. |
| [Speed is not a goal](phrases/speed-is-not-a-goal.md) | Important implementation work, reviews, migrations, debugging | Do not skip context gathering, tests, verification, or edge cases to appear fast. |
| [Angular InjectionToken ports and adapters](phrases/angular-ports-and-adapters.md) | Angular apps with replaceable external dependencies | Decouple application code from libraries and infrastructure through explicit DI ports. |

## How To Use These Phrases

When you invoke a phrase, the agent should treat it as a strict command for that task. It should not downgrade the phrase into a soft preference or ignore it because another approach is more convenient.

The only valid reasons to deviate are impossibility, missing required context, tool limitations, safety constraints, or a direct conflict with a more specific user instruction. In those cases, the agent should say what blocked strict application.

Agents should explicitly name the repo phrases they applied in their final response. This can be brief, but it should be visible.

`radically simple` does not conflict with requested architecture. If the user asks for an architectural pattern, that pattern is part of the requested feature set and must be implemented in the most radically simple complete way.

### In A Prompt

Place the phrase near the start of the request and include the phrase meaning when stakes are high.

```text
Use "radically simple" for this change. I want the smallest maintainable implementation that satisfies the full feature request, with no speculative framework or abstraction.
```

### In Agent Instruction Files

Use the root files and Copilot instructions in this repo as standing instructions. They tell agents how to interpret the phrases without forcing you to repeat definitions in every prompt.

Agent priority for this repo is Claude, then Codex, then Gemini, then Copilot.

### In Skills

Use [skills/agent-phrase-discipline/SKILL.md](skills/agent-phrase-discipline/SKILL.md) for general phrase behavior and [skills/angular-hexagonal-architecture/SKILL.md](skills/angular-hexagonal-architecture/SKILL.md) for Angular dependency inversion.

The folders under [skills/](skills/) are intended to be installable skill packages, not loose examples. Each package should contain a `SKILL.md` file and agent metadata under `agents/` when useful.

### In Reviews

Phrase checks are useful review criteria:

- Did the implementation stay radically simple without omitting required behavior?
- Did the agent avoid optimizing for speed at the expense of verification?
- In Angular code, does application logic depend on ports instead of concrete libraries?

## Best Practices

- Define phrases as strict commands, not vibes.
- Make general phrases reusable by people outside this repo.
- Make stack-specific phrases explicit about their intended ecosystem.
- Use stack or workflow folders only when there is real content; do not create empty taxonomy folders.
- Keep phrase cards human-readable Markdown by default.
- Include copy-paste prompt snippets in every phrase card.
- Include bad prompt / better prompt examples in every phrase card.
- Include the failure mode each phrase is meant to prevent.
- Require agents to say which invoked phrases they applied.
- Treat requested architectural patterns as requirements; implement them radically simply instead of treating simplicity as permission to skip them.
- Reject completion theater: non-working stubs, leftover test data, or shallow generated code presented as finished work.
- Do not promote ambiguous phrases until their meaning, anti-patterns, and acceptance checks are explicit.
- Before claiming completion, run all relevant available checks or state exactly why they could not be run.
- Keep phrase count low per task. Too many constraints create mushy behavior.
- Pair broad phrases with concrete acceptance criteria.
- If a phrase conflicts with existing architecture or a more specific instruction, the agent should call that out instead of silently ignoring the phrase.
- Keep each phrase card short enough to paste into a prompt when needed.

## Maintenance Flow

1. Add a phrase card under [phrases/](phrases/) using [phrases/_template.md](phrases/_template.md).
2. Add the phrase to the catalog table in this README.
3. Add copy-paste prompt snippets to the card.
4. Add bad prompt / better prompt examples to the card.
5. Add stack-specific guidance under [stacks/](stacks/) only when the phrase depends on a specific ecosystem.
6. Add workflow guidance under [workflows/](workflows/) only when the phrase changes how agents should review, test, implement, or verify work.
7. Add examples to [docs/how-to-use-phrases.md](docs/how-to-use-phrases.md) if the phrase changes agent behavior in a non-obvious way.
8. Update [CLAUDE.md](CLAUDE.md), canonical [AGENTS.md](AGENTS.md), [GEMINI.md](GEMINI.md), [.github/copilot-instructions.md](.github/copilot-instructions.md), or [skills/](skills/) only if the phrase should become a standing instruction.

## Named Anti-Patterns

See [docs/anti-patterns.md](docs/anti-patterns.md).

The strongest rejected behavior is claiming a mock, design, screen set, or feature has been implemented when the agent only generated a shallow scaffold, skipped details, left test data behind, or included stubs that do not work.

## Completion Checks

Agents should run all relevant available checks before claiming work is done.

Default order:

1. Focused tests for changed behavior.
2. Typecheck.
3. Lint.
4. Build.
5. Formatter or format check.
6. Domain-specific validation, such as Markdown link checks for docs-only changes.

If a check is unavailable, too expensive for the task, or blocked by environment/tooling, the agent should say that plainly.

## Assumptions

`Speed is not a goal` does not mean asking unnecessary up-front questions. Agents should make reasonable assumptions and proceed.

Ask only when the missing answer would make the work risky, impossible, destructive, or likely to violate the user's intent. State important assumptions in the final response.

## Success At 20 Phrases

When this repo has 20 phrases, success means it is still operationally useful, not just larger.

Success looks like:

- Each phrase has a clear behavior change, anti-pattern, prompt snippet, bad/better prompt example, and acceptance checks.
- A new reader can use the top 5 phrases without knowing the original context.
- Agent outputs visibly improve: fewer skipped checks, fewer unnecessary abstractions, fewer incomplete mock implementations, and clearer completion reporting.
- Stack-specific guidance stays scoped to the stack it names.
- The phrase catalog remains small enough to scan and strict enough to apply.
- No phrase is promoted just because it sounds good; ambiguous phrases are rewritten or left out.
