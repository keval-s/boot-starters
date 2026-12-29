# Technology context

- **Language & JDK:** Java 27 (`<release>27</release>`). `.sdkmanrc` pins `27-local`, symlinked to `27.0.1.1+4-tem` under `~/.sdkman/candidates/java/` to avoid duplicate installs.
- **Build & Versioning:** Maven Wrapper (`./mvnw`, Maven 3.10.x line) with lockstep `${revision}` versioning via `.mvn/maven.config` and `flatten-maven-plugin`.
- **Reactor & BOM:** Root reactor `pom.xml` with decoupled `bom/pom.xml` (no `<parent>` inheritance); planned modules under `shared/` and `starters/<feature>/`.
- **Compiler:** `maven-compiler-plugin` pinned to `3.16.0` in `<pluginManagement>` with `<release>27</release>` (avoids Maven 3.10.x warnings on `4.0.0-beta-*` metadata).
- **Formatting:** Spotless `3.12.0` with `open-java-format` `21.2.0` (`<groupArtifact>dev.openjavaformat:open-java-format</groupArtifact>`) and POM `<sortPom>`. Both root `pom.xml` and `bom/pom.xml` expose the `format` profile; use `./mvnw -Pformat validate` to apply across both (bare `spotless:apply` needs `com.diffplug.spotless` in `~/.m2/settings.xml` `<pluginGroups>`).
- **Testing:** JUnit 6 and `ApplicationContextRunner` for `*Test.java` (offline, Docker-free); real mappers/codecs for serialization/deserialization (no Mockito mocks); Testcontainers for `*IT.java`.