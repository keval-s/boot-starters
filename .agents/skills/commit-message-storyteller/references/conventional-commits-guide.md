# Conventional Commits Guide

Use `<type>(<scope>): <summary>` with lowercase, hyphenated scopes matching the primary boundary of the commit.

## Scope Reference

| Scope | Path / Concern | Example |
|---|---|---|
| `bom` | `bom/` | `chore(bom): align testcontainers versions` |
| `shared` | `shared/` | `feat(shared): add clock provider abstraction` |
| `<feature>-starter` | `starters/<feature>/<feature>-spring-boot-starter` | `feat(audit-starter): expose starter module` |
| `<feature>-autoconfigure` | `starters/<feature>/<feature>-spring-boot-autoconfigure` | `fix(audit-autoconfigure): back off when disabled` |
| `docs` | Docs & guides | `docs(audit-autoconfigure): document timeout property` |
| `ci` | CI workflows & build gates | `ci: gate failsafe ITs behind profile` |
| `deps` | Plugins & wrapper | `build(deps): bump maven-failsafe-plugin` |
| `repo` | `AGENTS.md`, `memory-bank/`, skills | `chore(repo): add commit-message-storyteller skill` |

## Split & Breaking Rules

- Separate `bom` bumps, `starters/<feature>/` code, and `repo` memory-bank edits when practical.
- Prefer `<feature>-autoconfigure` over generic `starters` when only one feature module changes.
- Omit scope only for truly reactor-wide edits.
- Use `!` after type or scope for breaking changes (`feat(audit-autoconfigure)!: change default timeout`) and document the migration in the body.