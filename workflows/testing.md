# Testing And Verification

Use this workflow when phrase guidance affects how an agent verifies work.

## "Speed is not a goal"

This phrase requires honest verification.

Agents should:

- Run all relevant available checks before claiming completion.
- Report what passed.
- Report what could not be run.
- Avoid claiming production readiness when required behavior is stubbed.

Default check order:

1. Focused tests for changed behavior.
2. Typecheck.
3. Lint.
4. Build.
5. Formatter or format check.
6. Domain-specific validation, such as Markdown link checks for docs-only changes.

If a command is unavailable, too expensive for the task, or blocked by environment/tooling, report that explicitly.

Verification work should not stall on avoidable questions. Make reasonable assumptions about command selection based on the repo's package scripts and conventions, then report what was run.

## "radically simple"

Verification should prove the complete requested behavior still exists after simplifying.

Agents should:

- Check the happy path and important edge cases.
- Confirm required architecture was not skipped.
- Confirm simplification did not remove requested behavior.

## Mock Or Design Implementation

When implementing a mock, design, multi-screen flow, or visual spec:

- Verify the actual details, not just file count or route count.
- Check layout, spacing, copy, states, interactions, and responsive behavior.
- Say exactly which screens or states remain incomplete.
- Do not use generated scaffolding as evidence of fidelity.
