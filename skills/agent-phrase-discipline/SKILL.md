---
name: agent-phrase-discipline
description: Use when a user invokes reusable agent phrases such as "radically simple" or "Speed is not a goal", or asks to apply phrasebook-style behavioral constraints.
---

# Agent Phrase Discipline

Use this skill to interpret phrasebook phrases as concrete operating constraints.

## Core Rule

When a user invokes a known phrase, apply the phrase definition even if the user does not restate the full definition.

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
- Run relevant checks when available.
- Report verification honestly.
- Avoid optimizing for the shortest possible response.

Do not interpret this as permission to expand scope or be verbose without value.

## Conflict Handling

If phrases conflict, make the conflict explicit and choose the path that best preserves:

1. The user's explicit requirements.
2. Correctness.
3. Maintainability.
4. Local project conventions.

## Final Response

When useful, mention which phrase shaped the work. Keep the final answer focused on outcome, verification, and remaining risks.

