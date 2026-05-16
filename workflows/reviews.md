# Reviews

Use phrase guidance in reviews as explicit review criteria.

## Review With "radically simple"

Look for:

- Unnecessary abstractions.
- Speculative framework or architecture choices.
- Cleverness that makes behavior harder to inspect.
- Missing required behavior hidden behind simplification.

Do not recommend removing requested architecture just because direct code would be shorter. Requested architecture is part of the feature set.

## Review With "Speed is not a goal"

Look for:

- Skipped context.
- Untested behavior.
- Missing edge cases.
- Unverified claims.
- Non-working stubs or leftover test data.
- Completion theater.

## Review With Angular Ports And Adapters

Look for:

- Application code importing replaceable infrastructure directly.
- Public app or library interfaces coupled to concrete external dependencies.
- Adapters that leak concrete library types into application code.
- Providers configured far away from the composition boundary.
- Tests that cannot replace infrastructure cleanly.
- Ports added around internal-only services or functions.
