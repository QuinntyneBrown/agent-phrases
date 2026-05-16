# Phrase Authoring Guide

Use this guide when adding new phrase cards.

## A Phrase Should Do Work

A phrase belongs in this repo when it reliably changes agent behavior.

Good phrases usually prevent a known failure mode:

- Over-engineering.
- Rushing.
- Skipping tests.
- Ignoring existing patterns.
- Coupling application code to replaceable infrastructure.
- Producing vague review feedback.

## Phrase Card Structure

Use [phrases/_template.md](../phrases/_template.md).

Required sections:

- Short Definition.
- Use When.
- Agent Meaning.
- Not This.
- Prompt Snippets.
- Acceptance Checks.
- Pair With.

## Naming

Prefer names that are short, memorable, and easy to say in a prompt.

Good:

```text
radically simple
Speed is not a goal
```

Less useful:

```text
Please carefully consider maintainability and avoid complexity where possible
```

The long version may belong in the definition, not the phrase name.

## When To Make A Phrase A Standing Instruction

Add a phrase to `AGENTS.md`, `CLAUDE.md`, or a skill when:

- You use it often.
- Misinterpreting it causes real problems.
- It affects workflow, architecture, or verification.
- You want to invoke it later by name only.

Keep one-off preferences in prompt snippets instead of making them global.

## Quality Checklist

- The phrase has one clear job.
- The phrase changes observable behavior.
- The "Not This" section blocks the obvious overcorrection.
- The acceptance checks are specific enough to review against.
- The phrase can be pasted into a prompt without a lot of cleanup.

