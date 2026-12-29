---
name: java-docs
description: Write and verify Javadoc comments on public Java APIs and Spring Boot @ConfigurationProperties types in this repository. Use when explicitly asked to add/update Javadoc, document public starter APIs, or resolve doclint/Javadoc build issues.
---

# Java Documentation (Javadoc) Best Practices

## Principles

- Document only what the code actually does: read the implementation, callers, and tests first. Never invent behavior, thresholds, thread-safety, nullability, or exceptions you have not verified; if unsure, omit the claim or ask.
- Prefer Markdown Javadoc comments (`///`) for new public APIs and `@ConfigurationProperties` types; match existing `/** ... */` comments in existing files unless asked to convert them.
- Respect formatting and toolchain rules: keep changes within the requested scope and avoid mass-documenting unrelated code.

## Conventions

- **Public API & starter scope:** Prioritize exported types under `io.github.kevals.<feature>.*` and shared support APIs; keep internal auto-configuration helpers minimal.
- **`@ConfigurationProperties` types:** Document the bound prefix, field defaults, validation constraints, and opt-out/override behavior. Keep descriptions aligned with `spring-configuration-metadata.json` and module docs.
- **Tags:** Use `@since` only with the actual release version where the API was introduced; pair `@Deprecated` with `@deprecated` stating the reason and replacement. Include `@author` or `@version` only if the repo already uses them.
- **Code examples:** Prefer `{@snippet}` (or external `snippet-files/` compiled/tested separately) for runnable examples; use fenced code blocks in `///` docs when supported by OpenJavaFormat and your Javadoc build.

## Reference Templates

- `references/configuration-properties.md` — `///` patterns for `@ConfigurationProperties` types and metadata alignment.
- `references/snippets-and-links.md` — links, deprecation tags, and `{@snippet}` examples.

## Verify

- Format and check with OpenJavaFormat via Spotless: `./mvnw -pl <module> spotless:apply` (when editing) and `./mvnw -pl <module> spotless:check`.
- Run targeted Javadoc checks: `./mvnw -pl <module> javadoc:javadoc` (or `./mvnw -q javadoc:javadoc` across the reactor).
- For single-file checks, run `javadoc -Xdoclint:all -d /tmp/javadoc-check <files>` and fix every warning or error introduced (missing `@param`, invalid HTML, unresolved `{@link}`, unknown tags).
- Report the edited files, the commands run, and any unverified details left out.