# Phrase Name

## Short Definition

One or two sentences that define the phrase as a strict operating command.

## Use When

- The situation where this phrase helps.
- The decision or behavior it should influence.

## Agent Meaning

When this phrase is invoked, the agent should:

- Do this.
- Avoid that.
- Preserve this important boundary.

## Not This

This phrase does not mean:

- Common misinterpretation.
- Overcorrection.
- Behavior that would violate the user's intent.

## Cannot Apply When

- Strict application is impossible.
- Required context or tooling is unavailable.
- A safety constraint blocks it.
- A more specific user instruction directly conflicts with it.

## Prompt Snippets

Copy-paste snippets are required. Keep them short enough to use directly in a prompt.

```text
Use "Phrase Name" for this task: ...
```

## Bad Prompt / Better Prompt

Bad:

```text
Vague prompt that sounds useful but does not define behavior.
```

Better:

```text
Concrete prompt that invokes the phrase and states the expected behavior.
```

## Acceptance Checks

- Observable check that the phrase was followed.
- Another check tied to the failure mode.

## Completion Disclosure

```text
Applied phrase: "Phrase Name".
```

## Pair With

- Related phrase or guide.
