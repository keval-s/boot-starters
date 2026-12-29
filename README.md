# boot-starters

Open-source Spring Boot starters, auto-configurations, shared support modules, and BOM management under the Apache 2.0 license.

The Maven reactor and BOM are in place. Shared modules and starter features are planned; no starter is available yet.

## Layout

- `bom/` — `spring-boot-starters-bom` dependency and internal module version management.
- `shared/` — Planned location for reusable cross-starter support code.
- `starters/<feature>/` — Planned feature modules (`<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure`).

## Build & Verification

Requires JDK 27 or newer; the Maven Wrapper (`./mvnw`) supplies Maven. The build targets Java 27. Versions are managed in lockstep via `${revision}` in `.mvn/maven.config`.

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

Integration tests that use Testcontainers require Docker.

## Contributing

1. Set up a JDK as described above and create a branch for your change.
2. Follow [AGENTS.md](AGENTS.md) for module, testing, and compatibility conventions.
3. Add or update tests and documentation relevant to your change. Run `./mvnw -Pformat validate` if formatting is needed, then run `./mvnw verify`.
4. Open a pull request describing the change and verification performed. Use the commit conventions in [AGENTS.md](AGENTS.md).

## Conventions

- **Contributor & agent rules:** [AGENTS.md](AGENTS.md)
- **Skills & commit scopes:** [`.agents/skills/`](.agents/skills/) (`java-docs`, `spring-boot-starter-testing`, `commit-message-storyteller`)