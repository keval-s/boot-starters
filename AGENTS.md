# AGENTS.md

## Purpose

Open-source Spring Boot starters, auto-configurations, shared support code, and BOM/dependency management under the Apache 2.0 license.

## Memory Bank (`memory-bank/`)

Read `systemPatterns.md`, `techContext.md`, and `activeContext.md` before non-trivial edits; consult `projectbrief.md` and `productContext.md` for scope or API questions, and check `memory-bank/tasks/_index.md` before creating or modifying a starter. Update affected files in the same change set:

- **Reactor, BOM, compiler, or JDK changes:** `techContext.md` and `activeContext.md`.
- **Starter modules or `shared/` work:** create/update `tasks/TASKID-taskname.md` and `_index.md`, plus `activeContext.md` and `progress.md` (and `systemPatterns.md` if boundaries change).
- **Verification gates or milestones:** `progress.md` and `activeContext.md`.
- **Scope or API decisions:** `projectbrief.md` and `productContext.md`.

Skip memory-bank edits only for isolated typos, comment tweaks, or formatting-only passes that do not change architecture, dependencies, or verification status.

- `projectbrief.md` — Source of truth for scope, core goals, and requirements; shapes all other memory files.
- `productContext.md` — Problem statement, rationale, developer experience (DX), and starter API/property ergonomics.
- `activeContext.md` — Current focus, recent edits, open decisions, and immediate next steps.
- `systemPatterns.md` — Architecture, design patterns, component boundaries, and key technical choices.
- `techContext.md` — Stack, dependencies, environment setup, and technical constraints.
- `progress.md` — Implemented features, remaining work, status, and known issues.
- `tasks/` — Per-task notes (`TASKID-taskname.md`) plus `_index.md` tracking task statuses and history.

## Repository Structure

- `starters/<feature>/` — Feature folders grouping `<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure` together.
- `shared/` — Reusable, non-starter support modules shared across features.
- `bom/` — Centralized dependency management and BOM modules.
- Packages — Keep all public and internal packages under `io.github.kevals.<feature>.<area>` (avoid shared `io.github.kevals.autoconfigure` collisions across modules).
- Vendored skills — Project skills live under `.agents/skills/` (`java-docs`, `spring-boot-starter-testing`, `commit-message-storyteller`).

## Maven and Build Baseline

- Target Java 27 for source, tests, and explicit compiler release configuration when creating or updating modules.
- Build Spring Boot-compatible modules using Maven Wrapper (`./mvnw`); do not change Maven Wrapper distributions or versions without an explicit request.
- Enforce OpenJavaFormat and POM formatting via Spotless: run `./mvnw -Pformat validate` when formatting changes are needed (bare `spotless:apply` requires `com.diffplug.spotless` in `~/.m2/settings.xml` `<pluginGroups>`), and rely on `./mvnw verify` before finishing.
- Centralize dependency versions in `bom/` or parent dependency management; add direct module POM dependencies only when required.

## Java and Spring Boot Conventions

- Use modern Java 27 features only where they improve clarity and compatibility.
- Prefer plain Java 27 classes and `record` types over Lombok for public APIs and `@ConfigurationProperties`; keep Lombok out of starter compile/runtime dependencies.
- Use constructor injection; avoid static state, mutable global configuration, and direct `ApplicationContext` lookups in library code.
- Keep auto-configurations conditional, opt-out friendly, and free of startup side effects, credentials, or network requirements.
- Separate auto-configuration classes, `@ConfigurationProperties` types, and reusable support classes.
- Register only intentionally exposed public auto-configurations in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.

## Starter vs. Auto-Configuration Boundaries

- `<feature>-spring-boot-starter` — Aggregates dependencies (and BOM-managed coordinates) only; keep it free of auto-configuration classes and startup side effects.
- `<feature>-spring-boot-autoconfigure` — Owns `@AutoConfiguration` classes, conditional bean wiring, `AutoConfiguration.imports` entries, and configuration properties.
- Shared feature logic — Move code reused by multiple starters into `shared/` or a dedicated library module.
- Documentation — Add a starter README when behavior, compatibility minimums, or configuration is not obvious.

## Configuration Properties and Metadata

- Use lower-kebab-case property keys with `@ConfigurationProperties` and validate constraints with Spring validation or explicit checks.
- Generate and maintain `spring-configuration-metadata.json` via the configuration processor; do not hand-edit generated metadata unless required.
- Document every prefix, key, type, default, and constraint in Javadoc, metadata, or module docs; treat names and defaults as public API.
- Never commit secrets, tokens, credentials, or environment-specific values.

## Testing

- Use JUnit 6 and `ApplicationContextRunner` for unit and auto-configuration tests (`*Test.java`); keep `./mvnw test` deterministic, Docker-free, and offline.
- Put Testcontainers integration tests in `*IT.java` for external services or protocols not covered by `ApplicationContextRunner`.
- Defer Failsafe profiles, `@ServiceConnection` wiring, and test checklists to the `spring-boot-starter-testing` skill.

## Changes and Compatibility

- Make surgical edits within the relevant module and update related POMs, imports, metadata, tests, and READMEs together.
- Preserve documented Java/Spring Boot minimums and avoid breaking public APIs or binary compatibility within minor releases unless explicitly approved.
- Follow Apache 2.0 obligations (keep license headers/notices intact where used); do not modify licenses or commit build output or IDE files.
- Use Conventional Commits (`<type>(<scope>): <summary>`) with module scopes (`bom`, `shared`, `<feature>-starter`, `<feature>-autoconfigure`, `docs`, `ci`, `deps`, `repo`).
- Do not add a `Co-authored-by: Copilot` trailer to commit messages.
- See `.agents/skills/commit-message-storyteller/references/conventional-commits-guide.md` for split-commit rules and breaking-change examples.