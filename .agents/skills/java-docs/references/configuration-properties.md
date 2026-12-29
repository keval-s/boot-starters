# `@ConfigurationProperties` Documentation Patterns

Use Markdown Javadoc (`///`) for new property types in `starters/<feature>/<feature>-spring-boot-autoconfigure`, matching the repository's existing style in modified files.

## What to Document

- **Type level:** Bound prefix, opt-out/enablement property, and whether the type is part of the public starter API.
- **Record components / fields:** Default value, validation constraints (bounds, formats, non-blank), and override behavior.
- **Metadata parity:** Keep descriptions consistent with `spring-configuration-metadata.json` and starter README/docs without duplicating long prose.

## Record Template

```java
package io.github.kevals.<feature>.autoconfigure;

import java.time.Duration;
import org.springframework.boot.context.properties.ConfigurationProperties;

/// Configuration properties for the `<feature>` starter, bound under `feature`.
///
/// @param enabled whether the feature is enabled (defaults to `true`)
/// @param timeout client request timeout; must be positive when set (defaults to `PT5S`)
@ConfigurationProperties("feature")
public record FeatureProperties(
    Boolean enabled,
    Duration timeout
) {
    /// @throws IllegalArgumentException if the timeout is zero or negative
    public FeatureProperties {
        enabled = enabled == null ? true : enabled;
        timeout = timeout == null ? Duration.ofSeconds(5) : timeout;
        if (timeout.isZero() || timeout.isNegative()) {
            throw new IllegalArgumentException("timeout must be positive");
        }
    }
}
```

## Checklist Before Committing

- Every documented `@param` or field matches the actual type and nullability/validation behavior.
- No invented defaults or unverified environment-variable fallbacks.
- Formatted with OpenJavaFormat and checked with `./mvnw verify`.