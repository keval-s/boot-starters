# Links, Deprecations, and Code Snippets

Follow these patterns when writing public API docs in `shared/` and starter modules.

## Links and Tags

- **Member and type links:** Prefer `[FeatureClient]` or `[FeatureClient#execute(String)]` in `///` blocks when supported by your JDK 27 Javadoc and OpenJavaFormat setup.
- **Introductions:** Add `@since` only with the actual release version where the type or member was introduced.
- **Removals / replacements:** Pair `@Deprecated` with `@deprecated` explaining why it is deprecated and naming the replacement.

```java
/// Executes a request against the configured endpoint.
///
/// @param requestId correlation identifier for tracing
/// @return response payload for the request
/// @since 0.1.0
/// @deprecated use [executeRequest(RequestContext)] instead
@Deprecated(since = "0.2.0")
String execute(String requestId);
```

## Code Examples

- **Inline fenced examples:** Use short YAML or property snippets inside `///` when illustrating configuration.
- **Runnable / compilable examples:** Prefer `{@snippet}` or external `snippet-files/` sources compiled and tested by a separate test/build step so examples cannot drift from the API.


```java
/// Example configuration:
///
/// ```yaml
/// feature:
///   enabled: true
///   timeout: 5s
/// ```
///
/// {@snippet :
/// FeatureClient client = ...;
/// }
```

## Verification

- Run `./mvnw -pl <module> javadoc:javadoc` to confirm links and tags resolve.
- Run `javadoc -Xdoclint:all -d /tmp/javadoc-check <files>` for targeted checks on edited files.