---
name: spring-boot-starter-testing
description: Write and run unit, auto-configuration, and Testcontainers integration tests for Spring Boot starter modules. Use when adding tests, verifying auto-configuration, or configuring Failsafe integration tests.
---

# Spring Boot Starter Testing

## Test Layers & Boundaries

- **Unit & auto-configuration tests (`*Test.java`):** Use JUnit 6 and `ApplicationContextRunner` in `<feature>-spring-boot-autoconfigure`. Keep them Docker-free, offline, and deterministic.
- **Integration tests (`*IT.java`):** Use Testcontainers only for real databases, brokers, or external protocols that `ApplicationContextRunner` cannot verify.
- **Dependency scoping:** Keep Testcontainers, `@ServiceConnection`, and test fixtures in `<scope>test</scope>` (or test-only modules); never leak them into starter runtime dependencies or thin `-starter` modules.

## `ApplicationContextRunner` Checklist

Cover these cases for every `@AutoConfiguration` class:

- **Opt-out / disabled:** Property disabled or backing class missing backs off cleanly.
- **Enabled & defaults:** Works with safe defaults and no network/credentials.
- **Conditional beans:** Respects `@ConditionalOnMissingBean` and user overrides.
- **Property binding & validation:** Binds kebab-case `@ConfigurationProperties` and surfaces invalid values early.

## Testcontainers & `@ServiceConnection` (`*IT.java`)

- Pin explicit image tags (never `:latest` or floating tags).
- Use `@Container` + `@ServiceConnection` so Spring Boot wires host, port, and credentials dynamically.
- Reuse containers only when state isolation is proven; prefer per-test or per-class fresh state.

## Commands

- Fast inner loop (no Docker): `./mvnw -pl starters/<feature>/<feature>-spring-boot-autoconfigure -am test`
- Targeted IT run: `./mvnw -pl starters/<feature>/<feature>-spring-boot-autoconfigure -am verify -Pintegration-tests`
- Full repo check: `./mvnw verify`

## Maven Failsafe Wiring

Gate `maven-failsafe-plugin` behind a profile or property (such as `-Pintegration-tests` or `-DskipITs`) so `*IT.java` runs during `verify` without slowing default builds.

## Reference Templates

- `references/auto-configuration-tests.md` — `ApplicationContextRunner` matrix, naming, and single-level `@Nested` grouping.
- `references/service-connection-it.md` — `*IT.java` skeleton with pinned container images and `@ServiceConnection`.
- `references/failsafe-profile.pom.xml` — gated Maven Failsafe profile snippet.