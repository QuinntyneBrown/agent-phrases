# How To Use Phrases With Agents

Phrases work best when they are specific, reusable constraints that change agent behavior.

A good phrase has:

- A plain-language name.
- A concrete meaning.
- A known failure mode.
- A way to check whether it was followed.

## Prompt Placement

Put the phrase near the top of the prompt when it should shape the whole task.

```text
Use "Speed is not a goal" for this task. Inspect the code, make the change, run focused checks, and summarize the verification.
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
- `radically simple` + Angular ports/adapters: dependency inversion without ceremony.

## In Standing Instructions

Place stable phrase definitions in `AGENTS.md`, `CLAUDE.md`, or a skill. This lets you invoke the short phrase later without redefining it every time.

Example:

```text
Use radically simple here.
```

That works only if the receiving agent already has access to the phrase definition. If not, include the definition inline.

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

