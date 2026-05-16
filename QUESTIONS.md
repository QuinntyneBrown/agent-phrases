# Questions To Sharpen This Repo

These are the questions I would ask before the next pass.

## Audience And Tools

- Which agent environments are first-class: Codex, Claude Code, Cursor, Copilot Chat, Windsurf, Aider, custom agents, or something else?
- Do you want this repo to be public and reusable by others, or private and tuned to your personal prompting style?
- Should this repo optimize for human-readable Markdown only, or include machine-readable phrase metadata such as YAML or JSON?
- Do you want each phrase to include copy-paste prompt snippets, or should the phrase card itself be the snippet?

## Phrase Behavior

- Should phrases be strict commands, soft preferences, or defaults that agents can challenge when context disagrees?
- Do you want agents to explicitly say which phrases they applied, or should that stay implicit unless relevant?
- How should an agent resolve conflicts between "radically simple" and architecture-heavy guidance like ports and adapters?
- What output behavior do you dislike enough to add as named anti-patterns?
- Which phrases have worked badly or ambiguously with agents so far?

## Repository Shape

- Should `AGENTS.md` be the canonical agent file, or do you specifically want singular `AGENT.md` to carry the full instructions?
- Should `CLAUDE.md` duplicate the important instructions, or stay a thin pointer to the phrase cards?
- Should there be project-specific folders such as `angular/`, `react/`, `backend/`, `testing/`, and `reviews/`?
- Should skills be installable production skills, or examples that you copy into each agent environment?

## Angular Guidance

- Which Angular versions and app styles do you care about: standalone APIs, NgModules, Nx monorepos, signals, NgRx, plain RxJS services, or all of them?
- Should the ports/adapters phrase apply to every external dependency, or only dependencies with meaningful replacement or testing value?
- Do you want example adapters for HTTP, storage, analytics, auth, feature flags, dates/time, logging, and third-party SDKs?
- Should the architecture guide include folder conventions, naming conventions, and testing examples?

## Quality Bar

- What checks should agents run before claiming a task is done: tests, lint, typecheck, build, formatter, or all available checks?
- Should "Speed is not a goal" require agents to ask more questions up front, or should they make reasonable assumptions and proceed?
- Do you want phrase cards to include "bad prompt / better prompt" examples?
- What does success look like for this repo after it has 20 phrases?

