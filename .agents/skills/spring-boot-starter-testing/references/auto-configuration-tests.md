# Auto-Configuration Tests (`ApplicationContextRunner`)

Place tests in `starters/<feature>/<feature>-spring-boot-autoconfigure/src/test/java/` mirroring the auto-configuration package. Keep every test offline, deterministic, and Docker-free.

## Layout & Structure

- `<Feature>AutoConfigurationTest.java` — primary wiring, opt-out, defaults, and override matrix.
- `<Feature>PropertiesBindingTest.java` — kebab-case binding, records/defaults, and validation failures (only when needed).
- **Comments & grouping:** Name tests after behavior instead of adding `// given / when / then` comments on short cases. Use at most one level of `@Nested` classes when a matrix has 6+ cases across distinct scenarios; keep `*IT.java` classes flat.

## Template

```java
package io.github.kevals.<feature>.autoconfigure;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.test.context.FilteredClassLoader;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;

class FeatureAutoConfigurationTest {

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(FeatureAutoConfiguration.class));

    @Nested
    class WhenEnabled {

        @Test
        void registersDefaultBeansWithSafeDefaults() {
            contextRunner
                .withPropertyValues("feature.enabled=true")
                .run(context -> {
                    assertThat(context).hasSingleBean(FeatureClient.class);
                    assertThat(context).hasSingleBean(FeatureProperties.class);
                });
        }

        @Test
        void respectsUserDefinedBeanOverride() {
            FeatureClient customClient = new StubFeatureClient();
            contextRunner
                .withBean(FeatureClient.class, () -> customClient)
                .run(context -> assertThat(context).getBean(FeatureClient.class).isSameAs(customClient));
        }
    }

    @Nested
    class WhenDisabledOrMissingDeps {

        @Test
        void backsOffWhenPropertyDisabled() {
            contextRunner
                .withPropertyValues("feature.enabled=false")
                .run(context -> assertThat(context).doesNotHaveBean(FeatureClient.class));
        }

        @Test
        void backsOffWhenRequiredClassIsMissing() {
            contextRunner
                .withClassLoader(new FilteredClassLoader(RequiredExternalClient.class))
                .run(context -> assertThat(context).doesNotHaveBean(FeatureClient.class));
        }
    }

    @Nested
    class PropertyBinding {

        @Test
        void bindsKebabCaseProperties() {
            contextRunner
                .withPropertyValues("feature.timeout=PT5S")
                .run(context -> assertThat(context.getBean(FeatureProperties.class).timeout())
                    .hasSeconds(5));
        }

        @Test
        void failsStartupOnInvalidProperties() {
            contextRunner
                .withPropertyValues("feature.timeout=PT0S")
                .run(context -> assertThat(context).hasFailed());
        }
    }
}
```