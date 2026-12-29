---
name: commit-message-storyteller
description: Draft Conventional Commits messages and split-commit plans for this multi-module Spring Boot starter repository. Use when writing commit messages, reviewing staged diffs before committing, or splitting cross-module changes.
---

# Commit Message Storyteller

## Workflow

1. Inspect staged changes (`git diff --cached`) and untracked files before drafting; never run `git add` or `git commit` automatically.
2. Group unrelated changes into separate commits when a diff mixes BOM bumps, starter wiring, tests, or repo docs.
3. Format each message as `<type>(<scope>): <summary>` using lowercase imperative mood and no trailing period.
4. Add a concise body explaining why the change is needed, trade-offs, and migration notes for breaking APIs (`!`).

## Scopes

- `bom` — `bom/` dependency management and version alignment.
- `shared` — `shared/` cross-starter utilities and support code.
- `<feature>-starter` — `starters/<feature>/<feature>-spring-boot-starter` POM and wiring.
- `<feature>-autoconfigure` — `starters/<feature>/<feature>-spring-boot-autoconfigure` code and tests.
- `docs` — READMEs, Javadoc/Markdown docs, and guides.
- `ci` — Workflows, Maven profiles, and Spotless/Failsafe gates.
- `deps` — Root/parent build plugins or Maven wrapper updates.
- `repo` — `AGENTS.md`, `memory-bank/`, skills, and repo-wide rules.

## Reference

- `references/conventional-commits-guide.md` — full scope table, split-commit rules, and examples.