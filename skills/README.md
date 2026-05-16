# Skills

The folders in this directory are installable skill packages.

Current skills:

- [agent-phrase-discipline](agent-phrase-discipline/) applies strict phrasebook behavior.
- [angular-hexagonal-architecture](angular-hexagonal-architecture/) applies Angular Ports and Adapters / Hexagonal Architecture with `InjectionToken` dependency inversion.

## Skill Package Rules

- Each skill package must contain `SKILL.md`.
- `SKILL.md` frontmatter should include only `name` and `description`.
- Keep package bodies concise and operational.
- Do not add extra README, install, changelog, or quick-reference files inside individual skill packages.
- Add `agents/openai.yaml` for UI metadata when useful.
- Put reusable examples or longer explanatory docs outside the package unless the skill needs to load them directly.

## Installing

Install by copying a skill package directory into the target agent's skills directory, such as `$CODEX_HOME/skills` or `~/.codex/skills` for Codex-style skill discovery.

Example:

```powershell
Copy-Item -Recurse .\skills\agent-phrase-discipline $env:CODEX_HOME\skills\
```
