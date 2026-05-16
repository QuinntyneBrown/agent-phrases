# How To Use Phrases With Agents

Phrases work best when they are specific, reusable commands that change agent behavior.

A good phrase has:

- A plain-language name.
- A concrete meaning.
- A known failure mode.
- A way to check whether it was followed.
- Copy-paste prompt snippets.
- Bad prompt / better prompt examples.

This repo is public and reusable, but not generic at all costs. Some phrases are intentionally stack-specific; those should be used only when their framework or architecture assumptions apply.

## Prompt Placement

Put the phrase near the top of the prompt when it should shape the whole task.

```text
Use "Speed is not a goal" for this task. Inspect the code, make the change, run all relevant available checks, and summarize the verification.
```

Put the phrase near a subtask when only part of the work needs it.

```text
For the architecture choice, use "radically simple". For the migration itself, Speed is not a goal.
```

## Combining Phrases

Use one to three phrases at a time. More than that tends to dilute the instruction.

Useful combinations:

- `radically simple` + `Speed is not a goal`: careful work without overbuilding.
- `Speed is not a goal` + Angular ports/adapters: safer architecture refactors.
- `radically simple` + Angular ports/adapters: dependency inversion with the smallest complete structure that still implements the requested pattern.

`radically simple` does not override requested architecture. If the user asks for a pattern, the pattern is part of the requested work.

## In Standing Instructions

Place stable phrase definitions in `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, or an installable skill. This lets you invoke the short phrase later without redefining it every time.

For this repo, first-class agent priority is Claude, then Codex, then Gemini, then GitHub Copilot.

## Strictness

Invoked phrases are strict commands. Agents should not treat them as optional preferences.

Valid reasons to deviate are narrow:

- Strict application is impossible.
- Required context or tooling is unavailable.
- A safety constraint blocks it.
- A more specific user instruction directly conflicts with it.

When that happens, the agent should say what blocked strict application and how it adjusted.

## Phrase Disclosure

Agents should explicitly say which invoked repo phrases they applied. This makes it easier to tell whether the agent treated the phrase as a command or ignored it.

Good final-response wording:

```text
Applied phrases: "radically simple" and "Speed is not a goal".
```

For small tasks, one short sentence is enough. For architecture-sensitive work, the agent should connect the phrase to the concrete decision it made.

## Completion Checks

Before claiming completion, agents should run all relevant available checks:

1. Focused tests for changed behavior.
2. Typecheck.
3. Lint.
4. Build.
5. Formatter or format check.
6. Domain-specific validation, such as Markdown link checks for docs-only changes.

Agents should not pretend a check passed when it was not run. If a check is unavailable, too expensive for the task, or blocked by the environment, the final response should say so plainly.

## Assumptions

`Speed is not a goal` does not mean asking more questions by default.

Agents should make reasonable assumptions and proceed. They should ask only when the missing answer would make the work risky, impossible, destructive, or likely to violate the user's intent.

Good final-response wording:

```text
Assumption: I treated the existing folder conventions as authoritative because no new convention was specified.
```

Example:

```text
Use radically simple here.
```

That works only if the receiving agent already has access to the phrase definition. If not, include the definition inline.

## Snippet Style

Every phrase card should include snippets that are ready to paste directly into a prompt.

Good snippets:

- Name the phrase.
- Include the practical meaning when the receiving agent may not know the phrase.
- State the expected behavior without requiring the whole phrase card.
- Stay short enough to combine with a real task.

Avoid snippets that are just titles with no behavioral instruction.

## Bad Prompt / Better Prompt Examples

Every phrase card should show at least one weak prompt and a stronger replacement.

Bad examples usually fail because they:

- Use vague quality words.
- Do not name the expected behavior.
- Let the agent choose which parts of the request to skip.
- Do not block the obvious failure mode.

Better examples invoke the phrase and explain the operating rule.

## In Code Reviews

Use phrases as review lenses.

```text
Review this with "radically simple" in mind. Find unnecessary abstractions, but do not suggest removing required behavior.
```

```text
Review this with "Speed is not a goal". Look for skipped verification, weak tests, edge cases, and hidden uncertainty.
```

## In Architecture Work

Architecture phrases should include a boundary rule and a failure mode.

Weak:

```text
Use clean architecture.
```

Stronger:

```text
Implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion. Application code should depend on ports; adapters should wrap concrete libraries.
```

## Anti-Patterns

- Using a phrase as decoration without defining the expected behavior.
- Adding five or more phrases to one prompt.
- Treating phrases as absolute rules when the local codebase clearly has a stronger convention.
- Letting "simple" mean incomplete.
- Letting "thorough" mean bloated.
- Letting architecture language create layers with no practical boundary value.
- Completion theater: leaving non-working stubs, test data, or shallow generated scaffolds and claiming the task is done.
- Batch-generated mock compliance: creating many screens or files mechanically while skipping the details of the mock.

See [anti-patterns.md](anti-patterns.md) for the named anti-patterns this repo rejects.
