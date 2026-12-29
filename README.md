# boot-starters

Open-source Spring Boot starters, auto-configurations, shared support modules, and BOM management under the Apache 2.0 license.

## Layout

- `bom/` — `spring-boot-starters-bom` dependency and internal module version management.
- `shared/` — Reusable cross-starter support code.
- `starters/<feature>/` — Feature modules (`<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure`).

## Build & Verification

Requires Java 27 and Maven Wrapper (`./mvnw`). Versions are managed in lockstep via `${revision}` in `.mvn/maven.config`.

### JDK 27 Setup (SDKMAN)

The repository includes `.sdkmanrc` (`java=27-local`). If you already have `27.0.1.1+4-tem` installed via SDKMAN, link `27-local` to it instead of downloading a second copy:

```bash
ln -s "${SDKMAN_CANDIDATES_DIR:-$HOME/.sdkman/candidates}/java/27.0.1.1+4-tem" \
      "${SDKMAN_CANDIDATES_DIR:-$HOME/.sdkman/candidates}/java/27-local"
sdk env
```

```bash
# Verify the JDK 27 archive checksum from your vendor first, then register locally:
sdk install java 27-local /path/to/verified/jdk-27
sdk env
```

### Maven Commands

```bash
./mvnw -Pformat validate          # Formats reactor + decoupled bom/pom.xml
./mvnw verify                     # Spotless check, unit tests, packaging (ITs skipped)
./mvnw -Pintegration-tests verify # Includes *IT.java via Failsafe
```

## Conventions

- **Contributor & agent rules:** [AGENTS.md](AGENTS.md)
- **Skills & commit scopes:** `.github/skills/` (`java-docs`, `spring-boot-starter-testing`, `commit-message-storyteller`)