# Progress

## Completed

- Established root reactor `pom.xml` with `${revision}` lockstep versioning via `.mvn/maven.config` and `flatten-maven-plugin`.
- Created decoupled `bom/pom.xml` (no `<parent>` inheritance) and aligned `.gitignore`, `.sdkmanrc`, `README.md`, and `AGENTS.md`.
- Configured Spotless `3.12.0` (`open-java-format` `21.2.0` and POM `<sortPom>`) with a `format` profile in both root `pom.xml` and `bom/pom.xml` so `./mvnw -Pformat validate` formats both.
- Pinned `maven-compiler-plugin` to `3.16.0` with `<release>27</release>` to avoid Maven 3.10.x warnings on `4.0.0-beta-*` metadata.
- Linked SDKMAN `27-local` to `27.0.1.1+4-tem` to avoid duplicate JDK 27 installs.

## In Progress / Pending

- Run `./mvnw -Pformat validate && ./mvnw verify` under `27-local` to confirm the compiler pin and Spotless checks pass cleanly.
- Update `memory-bank/techContext.md` and `memory-bank/activeContext.md` to match the current baseline.

## Remaining

- Scaffold `shared/` module (`pom.xml` inheriting the root reactor and importing `spring-boot-starters-bom`).
- Scaffold the first starter feature under `starters/<feature>/` (`<feature>-spring-boot-starter` and `<feature>-spring-boot-autoconfigure`).
- Add `*Test.java` (JUnit 6, `ApplicationContextRunner`, and real codec/mapper round-trips—no Mockito mocks) and `*IT.java` (Testcontainers) coverage.