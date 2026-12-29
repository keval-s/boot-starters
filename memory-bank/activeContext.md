# Active Context

## Current Focus

Establishing the baseline multi-module Maven layout and formatting/verification pipeline before scaffolding `shared/` and `starters/<feature>/` modules.

## Current Setup

- **Reactor & BOM:** Root `pom.xml` uses `${revision}` lockstep versioning via `.mvn/maven.config`. `bom/pom.xml` is decoupled from `<parent>` and maintains its own Spotless/profile configuration.
- **Formatting (`-Pformat`):** Spotless `3.12.0` formats Java (`open-java-format` `21.2.0` via `<groupArtifact>dev.openjavaformat:open-java-format</groupArtifact>`) and POMs (`<includes>`/`<excludes>` + `<sortPom>`). Both root `pom.xml` and `bom/pom.xml` expose the `format` profile so `./mvnw -Pformat validate` applies formatting across the reactor and BOM.
- **Local JDK 27 (SDKMAN):** `.sdkmanrc` pins `java=27-local`, symlinked to `27.0.1.1+4-tem` under `~/.sdkman/candidates/java/` to avoid duplicate installs.
- **Docs & Rules:** `README.md` and `AGENTS.md` are aligned on `./mvnw -Pformat validate`, `./mvnw verify`, real mapper/codec serialization tests (no Mockito mocks), JUnit 6 + `ApplicationContextRunner` (`*Test.java`), and Testcontainers (`*IT.java`).

## Open Decisions & Caveats

- Bare `./mvnw spotless:apply` still requires `com.diffplug.spotless` in `~/.m2/settings.xml` `<pluginGroups>` (or full coordinates); prefer `./mvnw -Pformat validate` in docs and workflows.
- Watch `<sortPom>` diffs on hand-edited POMs (especially `bom/pom.xml` and `.flattened-pom.xml` exclusions).

## Immediate Next Steps

1. Create `shared/` with its `pom.xml` inheriting the root reactor and importing `spring-boot-starters-bom`.
2. Add the first feature under `starters/<feature>/` (`<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure`).
3. Add `*Test.java` (auto-config + real codec round-trip) and verify with `./mvnw -Pformat validate && ./mvnw verify`.