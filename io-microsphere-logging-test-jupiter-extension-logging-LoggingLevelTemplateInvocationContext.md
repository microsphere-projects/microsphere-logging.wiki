# LoggingLevelTemplateInvocationContext

**Type:** `Class` | **Module:** `microsphere-logging-test` | **Package:** `io.microsphere.logging.test.jupiter.extension.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelTemplateInvocationContext.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelTemplateInvocationContext.java)

## Overview

The facade class of `ClassTemplateInvocationContext` and `TestTemplateInvocationContext` to set the
logging level.

### Declaration

```java
class LoggingLevelTemplateInvocationContext implements ClassTemplateInvocationContext, TestTemplateInvocationContext
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.1-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java  25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-logging-test</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.test.jupiter.extension.logging.LoggingLevelTemplateInvocationContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDisplayName` |  |
| `getAdditionalExtensions` |  |
| `prepareInvocation` |  |

## See Also

- `ClassTemplateInvocationContext`
- `TestTemplateInvocationContext`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
