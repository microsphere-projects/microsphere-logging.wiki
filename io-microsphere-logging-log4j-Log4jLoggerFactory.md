# Log4jLoggerFactory

**Type:** `Class` | **Module:** `microsphere-log4j` | **Package:** `io.microsphere.logging.log4j` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j/src/main/java/io/microsphere/logging/log4j/Log4jLoggerFactory.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j/src/main/java/io/microsphere/logging/log4j/Log4jLoggerFactory.java)

## Overview

`LoggerFactory` for Log4j

### Declaration

```java
public class Log4jLoggerFactory extends LoggerFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.12-SNAPSHOT`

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

#### `createLogger`

```java
Log4jLoggerFactory factory = new Log4jLoggerFactory();
  String className = factory.getDelegateLoggerClassName();
  // returns "org.apache.log4j.Logger"
```

```java
Log4jLoggerFactory factory = new Log4jLoggerFactory();
  Logger logger = factory.createLogger("io.microsphere");
```

#### `getPriority`

```java
Log4jLoggerFactory factory = new Log4jLoggerFactory();
  int priority = factory.getPriority();
  // returns Log4jLogging.PRIORITY
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-log4j</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.log4j.Log4jLoggerFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createLogger` | {@inheritDoc} |
| `getPriority` | {@inheritDoc} |

### Method Details

#### `createLogger`

```java
public Logger createLogger(String name)
```

{@inheritDoc}

### Example Usage
<pre>`Log4jLoggerFactory factory = new Log4jLoggerFactory();
  String className = factory.getDelegateLoggerClassName();
  // returns "org.apache.log4j.Logger"
`</pre>
/

#### `getPriority`

```java
public int getPriority()
```

{@inheritDoc}

### Example Usage
<pre>`Log4jLoggerFactory factory = new Log4jLoggerFactory();
  int priority = factory.getPriority();
  // returns Log4jLogging.PRIORITY
`</pre>

## See Also

- `LoggerFactory`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
