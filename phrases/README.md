# Phrase Cards

Phrase cards are the canonical definitions for this repo. Invoked phrases are strict commands, not soft preferences.

Each phrase should answer:

- What does the phrase mean?
- When should it be used?
- What behavior should the agent change?
- What failure mode does the phrase prevent?
- How can the result be checked?
- What narrow condition could prevent strict application?
- How should an agent briefly name the phrase when reporting completion?

Each phrase card should also include copy-paste prompt snippets and bad prompt / better prompt examples. The card itself is documentation; snippets are the parts meant to be dropped directly into a live prompt.

Ambiguous phrases should not be added as standing guidance until their behavior, anti-patterns, and acceptance checks are clear.

Use [phrases/_template.md](_template.md) for new cards.

## Current Cards

- [radically simple](radically-simple.md)
- [Speed is not a goal](speed-is-not-a-goal.md)
- [Angular InjectionToken ports and adapters](angular-ports-and-adapters.md)
