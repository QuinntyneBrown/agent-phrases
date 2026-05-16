# radically simple

## Short Definition

Build the simplest coherent solution that fully satisfies the requested behavior.

The phrase pushes against over-engineering, speculative abstractions, unnecessary frameworks, cleverness, and architecture that only helps hypothetical future work.

## Use When

- An agent may overbuild a feature.
- A refactor needs to reduce conceptual weight.
- A UI or workflow needs to stay direct and usable.
- A design needs enough structure to be maintainable without becoming ceremonial.

## Agent Meaning

When this phrase is invoked, the agent should:

- Identify the real requirements and satisfy all of them.
- Treat requested architectural patterns as requirements.
- Choose the smallest design that remains readable, maintainable, and testable.
- Prefer local, direct code over new abstractions unless the abstraction removes real complexity.
- Remove accidental complexity where it does not protect correctness or clarity.
- Explain necessary complexity when the requirements genuinely demand it.

## Not This

This phrase does not mean:

- Leave out features to make the implementation smaller.
- Skip a requested architectural pattern because it seems simpler without it.
- Leave non-working stubs, test data, or placeholder scaffolding and call the work complete.
- Skip tests, error handling, accessibility, or integration details.
- Hard-code behavior that should clearly remain configurable.
- Ignore existing architecture or conventions.
- Choose a brittle shortcut that will be harder to change tomorrow.

## Prompt Snippets

```text
Use "radically simple" for this task. I want the least complex implementation that satisfies every requirement, with no speculative abstraction.
```

```text
Refactor this to be radically simple: fewer moving parts, clearer names, and no loss of behavior.
```

```text
Design this feature radically simply. If a piece of complexity is necessary, call out which requirement forces it.
```

```text
Use "radically simple" while still implementing the requested architecture. The pattern is part of the requirement; choose the smallest complete version of it.
```

## Bad Prompt / Better Prompt

Bad:

```text
Make this simple.
```

Better:

```text
Use "radically simple": implement the full requested behavior with the least complex maintainable design. Do not drop features, checks, or required architecture to make the code shorter.
```

Bad:

```text
Don't over-engineer this Angular architecture.
```

Better:

```text
Use "radically simple" while still implementing the requested Angular ports and adapters pattern. The architecture is part of the requirement; choose the smallest complete version of it.
```

## Acceptance Checks

- The implementation satisfies the full requested behavior.
- Requested architectural patterns are implemented, not skipped.
- There are no non-working stubs, leftover test data, or placeholders presented as finished work.
- There are no new abstractions without an immediate purpose.
- The code is easier to read than the alternative, not merely shorter.
- Edge cases and verification were not dropped in the name of simplicity.
- Any remaining complexity is explained by a concrete requirement.

## Pair With

- [Speed is not a goal](speed-is-not-a-goal.md) when quality matters more than a fast answer.
- [Angular InjectionToken ports and adapters](angular-ports-and-adapters.md) when Angular decoupling is requested and should be implemented with the smallest complete structure.
