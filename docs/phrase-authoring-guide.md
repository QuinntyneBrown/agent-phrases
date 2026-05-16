# Phrase Authoring Guide

Use this guide when adding new phrase cards.

## A Phrase Should Do Work

A phrase belongs in this repo when it reliably changes agent behavior as a strict command.

This is a public, reusable repo, but it is allowed to be opinionated around the maintainer's tech stack. When a phrase is stack-specific, name the stack directly and keep the portable lesson clear.

Good phrases usually prevent a known failure mode:

- Over-engineering.
- Rushing.
- Skipping tests.
- Ignoring existing patterns.
- Coupling application code to replaceable infrastructure.
- Producing vague review feedback.
- Completion theater: claiming work is done while leaving stubs, test data, or shallow generated scaffolds.

Many phrases can work badly or ambiguously with agents. Do not add them to the catalog just because they sound useful. First make the behavior concrete enough that a reader can tell whether the phrase was followed.

## Ambiguous Phrase Intake

Before promoting a phrase that has produced inconsistent agent behavior, rewrite it until these questions have clear answers:

- What should the agent do differently?
- What should the agent stop doing?
- What common overcorrection should be blocked?
- What would count as visible proof that the phrase was followed?
- What would count as a failure?

If those answers are not clear, keep the phrase out of standing instructions.

## Phrase Card Structure

Use [phrases/_template.md](../phrases/_template.md).

Phrase cards should stay human-readable Markdown. Do not add YAML, JSON, or other machine-readable metadata unless there is a concrete tool consuming it.

Required sections:

- Short Definition.
- Use When.
- Agent Meaning.
- Not This.
- Prompt Snippets.
- Bad Prompt / Better Prompt.
- Acceptance Checks.
- Pair With.

Prompt snippets are required because the phrase cards are documentation, not the prompt interface itself.

Bad prompt / better prompt examples are required because they show the practical difference between a vague preference and a strict command.

## Strict Command Semantics

Phrase cards should be written as commands, not preferences.

Avoid wording like:

```text
Consider trying to keep this simple.
```

Prefer:

```text
Use "radically simple": choose the least complex complete solution and do not add speculative abstractions.
```

Each card should also name the narrow conditions where strict application may fail, such as impossibility, missing context, tool limitations, safety constraints, or direct conflict with a more specific user instruction.

## Disclosure

Phrase cards should assume agents will explicitly name applied phrases in final responses. If a phrase affects review criteria, verification, or architecture, include enough language for the agent to summarize that effect briefly.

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

## Public Reuse

Write phrase cards so another person can understand the intent without knowing the original conversation that created the phrase.

For general phrases:

- Avoid private shorthand.
- Include enough context for reuse across agents.
- Keep examples tool-agnostic when possible.

For stack-specific phrases:

- Name the framework, language, library, or architecture directly.
- State when the phrase should not be used.
- Keep examples realistic for that ecosystem.
- Avoid presenting a stack-specific preference as a universal best practice.

## Folder Placement

Use topic folders only when there is real content.

- Put general phrase definitions in `phrases/`.
- Put general guidance in `docs/`.
- Put stack-specific guidance in `stacks/<stack>/`.
- Put task-specific guidance in `workflows/`.
- Do not create empty folders for possible future stacks like React or backend until there are phrase cards or examples for them.

## When To Make A Phrase A Standing Instruction

Add a phrase to `CLAUDE.md`, canonical `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, or a skill when:

- You use it often.
- Misinterpreting it causes real problems.
- It affects workflow, architecture, or verification.
- You want to invoke it later by name only.

Keep one-off preferences in prompt snippets instead of making them global.

When agent-specific guidance differs, preserve this priority order: Claude, Codex, Gemini, then GitHub Copilot.

## Skills

Skills in this repo are installable packages, not loose examples.

When adding or updating a skill:

- Put the package under `skills/<skill-name>/`.
- Keep `SKILL.md` concise and operational.
- Use only `name` and `description` in `SKILL.md` frontmatter.
- Include `agents/openai.yaml` when UI metadata is useful.
- Do not add README, changelog, install guide, or quick-reference files inside the package.
- Keep detailed public documentation in `docs/`, `stacks/`, or `workflows/` unless the skill needs to load it directly.

## Quality Checklist

- The phrase has one clear job.
- The phrase changes observable behavior.
- The "Not This" section blocks the obvious overcorrection.
- The acceptance checks are specific enough to review against.
- The phrase can be pasted into a prompt without a lot of cleanup.
- The phrase does not permit completion theater.
- The phrase states any verification expectations clearly enough that an agent cannot claim completion without checks.
- The phrase includes bad prompt / better prompt examples.

## Catalog Maturity

At 20 phrases, the repo should still be easy to scan and apply.

A mature catalog has:

- Clear top phrases that work without private context.
- No ambiguous phrases promoted into standing instructions.
- Stack-specific guidance scoped to the stack it names.
- Observable agent behavior improvements, especially around verification, simplicity, and completion honesty.
- Phrase cards that remain concise enough to copy into prompts.
