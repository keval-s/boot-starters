# boot-starters

Open-source Spring Boot starters, auto-configurations, shared support modules, and BOM management under the Apache 2.0 license.

## Layout

- `bom/` — `spring-boot-starters-bom` dependency and internal module version management.
- `shared/` — Reusable cross-starter support code.
- `starters/<feature>/` — Feature modules (`<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure`).

## Build & Verification

Requires Java 27 and Maven Wrapper (`./mvnw`). Versions are managed in lockstep via `${revision}` in `.mvn/maven.config`.

### JDK 27 Setup (SDKMAN)

The repository includes `.sdkmanrc` (`java=27-local`). Activate it with:

```bash
sdk env
```

If `27-local` is not registered yet, install a JDK 27 candidate via SDKMAN or register a verified local archive:

```bash
# Verify the JDK 27 archive checksum from your vendor first, then register locally:
sdk install java 27-local /path/to/verified/jdk-27
sdk env
```

If you already have a JDK 27 build installed under SDKMAN and want to avoid a duplicate download, symlink it to `27-local`:

```bash
ln -s "${SDKMAN_CANDIDATES_DIR:-$HOME/.sdkman/candidates}/java/<installed-jdk-27>" \
      "${SDKMAN_CANDIDATES_DIR:-$HOME/.sdkman/candidates}/java/27-local"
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