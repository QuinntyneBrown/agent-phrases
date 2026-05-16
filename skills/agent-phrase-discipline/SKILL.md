---
name: agent-phrase-discipline
description: Use when a user invokes reusable agent phrases such as "radically simple" or "Speed is not a goal", or asks to apply phrasebook-style behavioral constraints.
---

# Agent Phrase Discipline

Use this skill to interpret phrasebook phrases as strict operating commands.

## Core Rule

When a user invokes a known phrase, apply the phrase definition even if the user does not restate the full definition. Do not downgrade invoked phrases into soft preferences.

Never perform completion theater. Do not leave non-working stubs, leftover test data, or shallow generated scaffolds and claim the task is complete.

Known phrase cards live in `../../phrases/`.

## Phrase: radically simple

Apply this as:

- Choose the least complex coherent solution that satisfies the full request.
- Avoid speculative abstractions, cleverness, and unnecessary frameworks.
- Preserve required behavior, tests, edge cases, and integration details.
- Explain any complexity that is necessary because of real requirements.

Do not interpret simplicity as permission to omit features.

## Phrase: Speed is not a goal

Apply this as:

- Inspect enough context before acting.
- Make careful changes that follow existing patterns.
- Run all relevant available checks before claiming completion.
- Report verification honestly.
- Avoid optimizing for the shortest possible response.
- Make reasonable assumptions and proceed instead of asking unnecessary up-front questions.

Do not interpret this as permission to expand scope or be verbose without value.

## Named Anti-Patterns

- Completion theater: presenting partial or placeholder work as finished.
- Stubbed completion: using non-working stubs to imply required behavior exists.
- Batch-generated mock compliance: generating many files or screens while skipping the actual mock details.

## Conflict Handling

Do not treat `radically simple` as conflicting with requested architecture. If the user asks for an architectural pattern, that pattern is part of the requested work and must be implemented in the simplest complete way.

If instructions are genuinely incompatible, make the issue explicit and choose the path that best preserves:

1. The user's explicit requirements.
2. Correctness.
3. Maintainability.
4. Local project conventions.

Only deviate from an invoked phrase when strict application is impossible, unsafe, blocked by missing context or tool limitations, or directly conflicts with a more specific user instruction.

## Final Response

Explicitly mention which repo phrases shaped the work. Keep the final answer focused on outcome, verification, and remaining risks.
