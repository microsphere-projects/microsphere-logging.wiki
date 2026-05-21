# Log4j2Logging

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2Logging.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2Logging.java)

## Overview

`Logging` class based on the log4j2 framework.

### Declaration

```java
public class Log4j2Logging implements Logging
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.11-SNAPSHOT`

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
Log4j2Logging logging = new Log4j2Logging();
  String rootName = logging.getRootLoggerName();
  // returns ""
```

#### `getLoggerNames`

```java
Log4j2Logging logging = new Log4j2Logging();
  List<String> names = logging.getLoggerNames();
```

#### `getSupportedLoggingLevels`

```java
Log4j2Logging logging = new Log4j2Logging();
  Set<String> levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "FATAL", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"]
```

#### `getLoggerLevel`

```java
Log4j2Logging logging = new Log4j2Logging();
  String level = logging.getLoggerLevel("io.microsphere");
  // e.g. "INFO"
```

#### `setLoggerLevel`

```java
Log4j2Logging logging = new Log4j2Logging();
  logging.setLoggerLevel("io.microsphere", "DEBUG");
```

#### `getName`

```java
Log4j2Logging logging = new Log4j2Logging();
  String name = logging.getName();
  // returns "Log4j2"
```

#### `getPriority`

```java
Log4j2Logging logging = new Log4j2Logging();
  int priority = logging.getPriority();
  // returns Log4j2Logging.PRIORITY
```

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
import io.microsphere.logging.log4j2.Log4j2Logging;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRootLoggerName` | The priority of `Log4j2Logging` |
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

The priority of `Log4j2Logging`
/
public static final int PRIORITY = NORMAL_PRIORITY - 5;

/**
All Logging Levels : "OFF", "FATAL", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"

#### `getLoggerNames`

```java
public List<String> getLoggerNames()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  List names = logging.getLoggerNames();
`</pre>

#### `getSupportedLoggingLevels`

```java
public Set<String> getSupportedLoggingLevels()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  Set levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "FATAL", "ERROR", "WARN", "INFO", "DEBUG", "TRACE", "ALL"]
`</pre>

#### `getLoggerLevel`

```java
public String getLoggerLevel(String loggerName)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  String level = logging.getLoggerLevel("io.microsphere");
  // e.g. "INFO"
`</pre>

#### `setLoggerLevel`

```java
public void setLoggerLevel(String loggerName, String levelName)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  logging.setLoggerLevel("io.microsphere", "DEBUG");
`</pre>

#### `getName`

```java
public String getName()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  String name = logging.getName();
  // returns "Log4j2"
`</pre>

#### `getPriority`

```java
public int getPriority()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logging logging = new Log4j2Logging();
  int priority = logging.getPriority();
  // returns Log4j2Logging.PRIORITY
`</pre>

## See Also

- `Logging`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
