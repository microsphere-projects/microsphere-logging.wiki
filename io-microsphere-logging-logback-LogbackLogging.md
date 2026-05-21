# LogbackLogging

**Type:** `Class` | **Module:** `microsphere-logback` | **Package:** `io.microsphere.logging.logback` | **Since:** `1.0.0`

> **Source:** [`microsphere-logback/src/main/java/io/microsphere/logging/logback/LogbackLogging.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logback/src/main/java/io/microsphere/logging/logback/LogbackLogging.java)

## Overview

`Logging` class based on the logback framework.

### Declaration

```java
public class LogbackLogging implements Logging
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.10-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-logback</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.logback.LogbackLogging;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRootLoggerName` |  |
| `getLoggerNames` |  |
| `getSupportedLoggingLevels` |  |
| `getLoggerLevel` |  |
| `setLoggerLevel` |  |
| `getName` |  |
| `getPriority` |  |

## See Also

- `Logging`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
