# Integration Tests (`*IT.java` with Testcontainers & `@ServiceConnection`)

Use `*IT.java` for protocols, brokers, or databases that `ApplicationContextRunner` cannot verify. Keep Testcontainers and `@ServiceConnection` in `<scope>test</scope>` (or dedicated test modules), never in starter runtime dependencies.

## Rules

- Pin explicit, immutable image tags (never `:latest` or floating tags).
- Let `@ServiceConnection` supply host, port, and credentials instead of hand-crafted property overrides.
- Avoid shared mutable fixtures across tests; prefer fresh databases/topics or per-test cleanup.

## Template

```java
package io.github.kevals.<feature>.autoconfigure;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
import org.springframework.boot.autoconfigure.jdbc.JdbcTemplateAutoConfiguration;
import org.springframework.boot.jdbc.test.autoconfigure.JdbcTest;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

@Testcontainers(disabledWithoutDocker = true)
class FeatureRepositoryIT {

    @Container
    @ServiceConnection
    static final PostgreSQLContainer<?> POSTGRES =
        new PostgreSQLContainer<>("postgres:17.2-alpine");

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(
            DataSourceAutoConfiguration.class,
            JdbcTemplateAutoConfiguration.class,
            FeatureAutoConfiguration.class
        ));

    @Test
    void wiresConnectionAndExecutesQuery() {
        contextRunner.run(context -> {
            assertThat(context).hasNotFailed();
            assertThat(context).hasSingleBean(FeatureRepository.class);
        });
    }
}
```

## Notes

- If using a full `@SpringBootTest` slice instead of `ApplicationContextRunner`, keep the test application minimal and scoped to `src/test/java`.
- Verify coordinates (`org.testcontainers` vs. modular packages) match the repository BOM before adding new container types.
