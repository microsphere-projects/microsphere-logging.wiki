# InMemoryAppender

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2.appender` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/appender/InMemoryAppender.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/appender/InMemoryAppender.java)

## Overview

In-Memory `Appender` records any `LogEvent`

### Declaration

```java
public class InMemoryAppender extends AbstractLifeCycle implements Appender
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
    <artifactId>microsphere-log4j2</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.log4j2.appender.InMemoryAppender;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `transfer` | The name of `InMemoryAppender` |
| `findInMemoryAppender` |  |

### Method Details

#### `transfer`

```java
public void transfer(Appender appender)
```

The name of `InMemoryAppender`
/
public static final String NAME = "InMemory";

private final Set logEvents = new ConcurrentSkipListSet<>(INSTANCE);

## See Also

- `Appender`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
