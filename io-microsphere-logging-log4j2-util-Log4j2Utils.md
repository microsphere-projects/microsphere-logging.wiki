# Log4j2Utils

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/util/Log4j2Utils.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/util/Log4j2Utils.java)

## Overview

The utilities class for Log4j2

### Declaration

```java
public abstract class Log4j2Utils implements Utils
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
import io.microsphere.logging.log4j2.util.Log4j2Utils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getConfiguration` | Get the `Configuration` |
| `getLogger` | Get the Logger by specified name |
| `getLogger` | Get the Logger by the request class |
| `getLevel` | Get the Level of Logger by the specified logger name |
| `getLevel` | Get the Level of Logger |
| `setLoggerLevel` | Set the Level of Logger by the specified logger name |
| `setLoggerLevel` | Set the Level of Logger |
| `setLoggerLevel` | Set the Level of Logger |
| `getLevelString` | Get the Level String of Logger by the specified logger name |
| `getLevelString` | Get the Level String of Logger |
| `findAppender` | Find the `Appender` by its name |
| `getLoggerContext` | Get the `LoggerContext` |
| `getLoggers` | Get all `Logger loggers` |
| `doInLogger` |  |
| `addAppender` |  |
| `addAppenderForAllLoggers` |  |
| `removeAppender` |  |
| `removeAppenderForAllLoggers` |  |

### Method Details

#### `getLevel`

```java
public static Level getLevel(@Nonnull String loggerName)
```

Get the Level of Logger by the specified logger name

#### `setLoggerLevel`

```java
public static void setLoggerLevel(String loggerName, String levelName)
```

Set the Level of Logger by the specified logger name

#### `getLevelString`

```java
public static String getLevelString(@Nonnull String loggerName)
```

Get the Level String of Logger by the specified logger name

## See Also

- `LoggerContext`
- `Configuration`
- `Logger`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
