# Speed is not a goal

## Short Definition

Do not optimize for appearing fast. Optimize for a correct, complete, verified result.

The phrase tells an agent to slow down enough to inspect context, preserve quality, run checks, and avoid skipping important steps.

## Use When

- The task is important enough that a rushed answer would be costly.
- The codebase has existing patterns the agent must respect.
- A bug, migration, refactor, or architecture change needs careful verification.
- You want the agent to keep working through implementation and checks instead of stopping at a plan.

## Agent Meaning

When this phrase is invoked, the agent should:

- Read the relevant files before editing.
- Make a concrete plan for non-trivial work.
- Preserve existing behavior unless the user asks to change it.
- Run focused tests, typechecks, lint, builds, or other available checks.
- Report what was verified and what was not.
- Avoid pretending uncertainty is certainty.

## Not This

This phrase does not mean:

- Be slow for its own sake.
- Produce a long explanation when a concise one is enough.
- Ask unnecessary questions instead of making reasonable assumptions.
- Expand the scope beyond the user's request.
- Ignore practical time and cost constraints.

## Prompt Snippets

```text
Speed is not a goal here. Inspect the relevant code, make the change carefully, and verify it before summarizing.
```

```text
Use "Speed is not a goal" for this review. Prioritize correctness, missed edge cases, and test gaps over a quick pass.
```

```text
This migration is sensitive. Speed is not a goal; preserve behavior and tell me exactly what checks passed.
```

## Acceptance Checks

- The agent gathered enough local context before acting.
- The implementation follows existing repo patterns.
- Relevant checks were run, or the reason they could not run is stated.
- The final answer distinguishes completed work from residual risk.
- The agent did not skip edge cases to shorten the response.

## Pair With

- [radically simple](radically-simple.md) to keep careful work from becoming overbuilt.
- [Angular InjectionToken ports and adapters](angular-ports-and-adapters.md) for architecture-sensitive Angular work.

