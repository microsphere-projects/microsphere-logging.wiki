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
- **Current Project Version:** `0.1.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getRootLoggerName`

```java
LogbackLogging logging = new LogbackLogging();
  String rootName = logging.getRootLoggerName();
  // returns org.slf4j.Logger.ROOT_LOGGER_NAME ("ROOT")
```

#### `getLoggerNames`

```java
LogbackLogging logging = new LogbackLogging();
  List<String> names = logging.getLoggerNames();
```

#### `getSupportedLoggingLevels`

```java
LogbackLogging logging = new LogbackLogging();
  Set<String> levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"]
```

#### `getLoggerLevel`

```java
LogbackLogging logging = new LogbackLogging();
  String level = logging.getLoggerLevel("io.microsphere"); // e.g. "INFO"
```

#### `setLoggerLevel`

```java
LogbackLogging logging = new LogbackLogging();
  logging.setLoggerLevel("io.microsphere", "DEBUG");
```

#### `getName`

```java
LogbackLogging logging = new LogbackLogging();
  String name = logging.getName(); // "Logback"
```

#### `getPriority`

```java
LogbackLogging logging = new LogbackLogging();
  int priority = logging.getPriority();
  // returns LogbackLogging.PRIORITY
```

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
| `getRootLoggerName` | The priority of `LogbackLogging` |
| `getLoggerNames` | {@inheritDoc} |
| `getSupportedLoggingLevels` | {@inheritDoc} |
| `getLoggerLevel` | {@inheritDoc} |
| `setLoggerLevel` | {@inheritDoc} |
| `getName` | {@inheritDoc} |
| `getPriority` | {@inheritDoc} |

### Method Details

#### `getRootLoggerName`

```java
public String getRootLoggerName()
```

The priority of `LogbackLogging`
/
public static final int PRIORITY = NORMAL_PRIORITY;

/**
All Logging Levels : "OFF", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"

#### `getLoggerNames`

```java
public List<String> getLoggerNames()
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  List names = logging.getLoggerNames();
`</pre>

#### `getSupportedLoggingLevels`

```java
public Set<String> getSupportedLoggingLevels()
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  Set levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"]
`</pre>

#### `getLoggerLevel`

```java
public String getLoggerLevel(String loggerName)
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  String level = logging.getLoggerLevel("io.microsphere"); // e.g. "INFO"
`</pre>

#### `setLoggerLevel`

```java
public void setLoggerLevel(String loggerName, String levelName)
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  logging.setLoggerLevel("io.microsphere", "DEBUG");
`</pre>

#### `getName`

```java
public String getName()
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  String name = logging.getName(); // "Logback"
`</pre>

#### `getPriority`

```java
public int getPriority()
```

{@inheritDoc}

### Example Usage
<pre>`LogbackLogging logging = new LogbackLogging();
  int priority = logging.getPriority();
  // returns LogbackLogging.PRIORITY
`</pre>

## See Also

- `Logging`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
