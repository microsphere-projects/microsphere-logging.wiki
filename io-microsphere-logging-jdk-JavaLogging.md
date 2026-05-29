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
JavaLogging logging = new JavaLogging();
  String rootName = logging.getRootLoggerName();
  // returns "" (empty string for the JDK root logger)
```

#### `getLoggerNames`

```java
JavaLogging logging = new JavaLogging();
  List<String> names = logging.getLoggerNames();
```

#### `getSupportedLoggingLevels`

```java
JavaLogging logging = new JavaLogging();
  Set<String> levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "SEVERE", "WARNING", "INFO", "CONFIG", "FINE", "FINER", "FINEST", "ALL"]
```

#### `getLoggerLevel`

```java
JavaLogging logging = new JavaLogging();
  String level = logging.getLoggerLevel("io.microsphere"); // e.g. "INFO"
```

#### `setLoggerLevel`

```java
JavaLogging logging = new JavaLogging();
  logging.setLoggerLevel("io.microsphere", "FINE");
```

#### `getParentLoggerName`

```java
JavaLogging logging = new JavaLogging();
  String parentName = logging.getParentLoggerName("io.microsphere.logging");
  // returns "io.microsphere"
```

#### `getName`

```java
JavaLogging logging = new JavaLogging();
  String name = logging.getName(); // "Java Logging"
```

#### `getPriority`

```java
JavaLogging logging = new JavaLogging();
  int priority = logging.getPriority();
  // returns JavaLogging.PRIORITY
```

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
| `getRootLoggerName` | The root logger name : "" |
| `getLoggerNames` | {@inheritDoc} |
| `getSupportedLoggingLevels` | {@inheritDoc} |
| `getLoggerLevel` | {@inheritDoc} |
| `setLoggerLevel` | {@inheritDoc} |
| `getParentLoggerName` | {@inheritDoc} |
| `getName` | {@inheritDoc} |
| `getPriority` | {@inheritDoc} |

### Method Details

#### `getRootLoggerName`

```java
public String getRootLoggerName()
```

The root logger name : ""
/
public static final String ROOT_LOGGER_NAME = "";

/**
The priority of `JavaLogging`
/
public static final int PRIORITY = NORMAL_PRIORITY + 10;

/**
All Logging Levels : "OFF", "SEVERE", "WARNING", "INFO", "CONFIG", "FINE", "FINER", "FINEST", "ALL"

#### `getLoggerNames`

```java
public List<String> getLoggerNames()
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  List names = logging.getLoggerNames();
`</pre>

#### `getSupportedLoggingLevels`

```java
public Set<String> getSupportedLoggingLevels()
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  Set levels = logging.getSupportedLoggingLevels();
  // e.g. ["OFF", "SEVERE", "WARNING", "INFO", "CONFIG", "FINE", "FINER", "FINEST", "ALL"]
`</pre>

#### `getLoggerLevel`

```java
public String getLoggerLevel(String loggerName)
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  String level = logging.getLoggerLevel("io.microsphere"); // e.g. "INFO"
`</pre>

#### `setLoggerLevel`

```java
public void setLoggerLevel(String loggerName, String levelName)
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  logging.setLoggerLevel("io.microsphere", "FINE");
`</pre>

#### `getParentLoggerName`

```java
public String getParentLoggerName(String loggerName)
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  String parentName = logging.getParentLoggerName("io.microsphere.logging");
  // returns "io.microsphere"
`</pre>

#### `getName`

```java
public String getName()
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  String name = logging.getName(); // "Java Logging"
`</pre>

#### `getPriority`

```java
public int getPriority()
```

{@inheritDoc}

### Example Usage
<pre>`JavaLogging logging = new JavaLogging();
  int priority = logging.getPriority();
  // returns JavaLogging.PRIORITY
`</pre>

## See Also

- `Logging`
- `LoggingMXBean`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
