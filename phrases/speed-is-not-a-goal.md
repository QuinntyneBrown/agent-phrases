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
- Run all relevant available checks before claiming completion.
- Report what was verified and what was not.
- Avoid pretending uncertainty is certainty.
- Remove temporary test data, placeholders, and non-working stubs before claiming completion.
- Implement mock or design details instead of using generated file volume as a substitute for fidelity.
- Make reasonable assumptions and proceed instead of asking unnecessary up-front questions.

## Not This

This phrase does not mean:

- Be slow for its own sake.
- Produce a long explanation when a concise one is enough.
- Ask unnecessary questions instead of making reasonable assumptions.
- Stop at questions when a reasonable assumption would let the work proceed safely.
- Expand the scope beyond the user's request.
- Ignore practical time and cost constraints.
- Leave stubs, fake data, or shallow scaffolding and present the task as finished.
- Claim a visual mock or multi-screen flow is implemented when important details were skipped.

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

```text
Speed is not a goal. Before claiming completion, run all relevant available checks: focused tests, typecheck, lint, build, formatter/check, and any domain-specific validation.
```

```text
Speed is not a goal, but make reasonable assumptions and proceed. Ask only if the missing answer would make the work risky or likely wrong.
```

## Bad Prompt / Better Prompt

Bad:

```text
Take your time.
```

Better:

```text
Use "Speed is not a goal": inspect relevant context, make reasonable assumptions, implement carefully, run all relevant available checks, and report what was verified.
```

Bad:

```text
Be thorough with the mock.
```

Better:

```text
Use "Speed is not a goal" for this mock implementation. Implement the actual screen details, do not leave test data or non-working stubs, and do not claim completion until the relevant checks pass or are explicitly blocked.
```

## Acceptance Checks

- The agent gathered enough local context before acting.
- The implementation follows existing repo patterns.
- All relevant available checks were run, or the reason each skipped check could not run is stated.
- Reasonable assumptions were made and stated when they affected the result.
- The final answer distinguishes completed work from residual risk.
- The agent did not skip edge cases to shorten the response.
- No placeholder, test-only, or stubbed behavior is presented as production-ready.
- Mock or design implementation claims are backed by actual detail implementation, not just generated files.

## Pair With

- [radically simple](radically-simple.md) to keep careful work from becoming overbuilt.
- [Angular InjectionToken ports and adapters](angular-ports-and-adapters.md) for architecture-sensitive Angular work.
