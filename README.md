# Agent Phrases

This repo is a phrasebook for instructions that reliably communicate intent to AI agents.

A phrase is not a slogan. It is a compact operating constraint with a clear meaning, known failure modes, and examples of how to apply it in prompts, skills, `AGENTS.md`, and `CLAUDE.md`.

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

## Repo Map

| Path | Purpose |
| --- | --- |
| [phrases/](phrases/) | Canonical phrase cards. Each card defines meaning, usage, anti-patterns, and acceptance checks. |
| [docs/](docs/) | Practical guidance for using and authoring phrases. |
| [skills/](skills/) | Copyable skill definitions for agents that support skill-style instructions. |
| [AGENTS.md](AGENTS.md) | Standing instructions for Codex-style coding agents. |
| [AGENT.md](AGENT.md) | Compatibility pointer for tools or people looking for a singular agent file. |
| [CLAUDE.md](CLAUDE.md) | Standing instructions for Claude-style coding agents. |
| [QUESTIONS.md](QUESTIONS.md) | Questions to sharpen the next version of this repo. |

## Phrase Catalog

| Phrase | Best For | Core Intent |
| --- | --- | --- |
| [radically simple](phrases/radically-simple.md) | Architecture, implementation, refactoring, UX scope | Build the simplest coherent solution that still includes the required behavior. |
| [Speed is not a goal](phrases/speed-is-not-a-goal.md) | Important implementation work, reviews, migrations, debugging | Do not skip context gathering, tests, verification, or edge cases to appear fast. |
| [Angular InjectionToken ports and adapters](phrases/angular-ports-and-adapters.md) | Angular apps with replaceable external dependencies | Decouple application code from libraries and infrastructure through explicit DI ports. |

## How To Use These Phrases

### In A Prompt

Place the phrase near the start of the request and include the phrase meaning when stakes are high.

```text
Use "radically simple" for this change. I want the smallest maintainable implementation that satisfies the full feature request, with no speculative framework or abstraction.
```

### In `AGENTS.md` Or `CLAUDE.md`

Use the root files in this repo as standing instructions. They tell agents how to interpret the phrases without forcing you to repeat definitions in every prompt.

### In Skills

Use [skills/agent-phrase-discipline/SKILL.md](skills/agent-phrase-discipline/SKILL.md) for general phrase behavior and [skills/angular-hexagonal-architecture/SKILL.md](skills/angular-hexagonal-architecture/SKILL.md) for Angular dependency inversion.

### In Reviews

Phrase checks are useful review criteria:

- Did the implementation stay radically simple without omitting required behavior?
- Did the agent avoid optimizing for speed at the expense of verification?
- In Angular code, does application logic depend on ports instead of concrete libraries?

## Best Practices

- Define phrases as contracts, not vibes.
- Include the failure mode each phrase is meant to prevent.
- Keep phrase count low per task. Too many constraints create mushy behavior.
- Pair broad phrases with concrete acceptance criteria.
- Treat phrases as defaults, not laws. If a phrase conflicts with existing architecture, the agent should call that out.
- Keep each phrase card short enough to paste into a prompt when needed.

## Maintenance Flow

1. Add a phrase card under [phrases/](phrases/) using [phrases/_template.md](phrases/_template.md).
2. Add the phrase to the catalog table in this README.
3. Add examples to [docs/how-to-use-phrases.md](docs/how-to-use-phrases.md) if the phrase changes agent behavior in a non-obvious way.
4. Update [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md), or [skills/](skills/) only if the phrase should become a standing instruction.

