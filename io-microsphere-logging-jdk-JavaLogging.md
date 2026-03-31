# JavaLogging

**Type:** `Class` | **Module:** `microsphere-java-logging` | **Package:** `io.microsphere.logging.jdk` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-logging/src/main/java/io/microsphere/logging/jdk/JavaLogging.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-java-logging/src/main/java/io/microsphere/logging/jdk/JavaLogging.java)

## Overview

The Java `Logging`

### Declaration

```java
public class JavaLogging implements Logging
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.3-SNAPSHOT`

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
    <artifactId>microsphere-java-logging</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.jdk.JavaLogging;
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
| `getParentLoggerName` |  |
| `getName` |  |
| `getPriority` |  |

## See Also

- `Logging`
- `LoggingMXBean`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
