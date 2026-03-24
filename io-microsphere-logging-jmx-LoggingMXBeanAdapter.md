# LoggingMXBeanAdapter

**Type:** `Class` | **Module:** `microsphere-logging-commons` | **Package:** `io.microsphere.logging.jmx` | **Since:** `1.0.0`

> **Source:** [`microsphere-logging-commons/src/main/java/io/microsphere/logging/jmx/LoggingMXBeanAdapter.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logging-commons/src/main/java/io/microsphere/logging/jmx/LoggingMXBeanAdapter.java)

## Overview

`LoggingMXBean` Adapter based on the `Logging` delegate.

### Declaration

```java
public class LoggingMXBeanAdapter implements LoggingMXBean, DelegatingWrapper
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
    <artifactId>microsphere-logging-commons</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.jmx.LoggingMXBeanAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getLoggerNames` |  |
| `getLoggerLevel` |  |
| `setLoggerLevel` |  |
| `getParentLoggerName` |  |
| `getDelegate` |  |

## See Also

- `LoggingMXBean`
- `Logging`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
