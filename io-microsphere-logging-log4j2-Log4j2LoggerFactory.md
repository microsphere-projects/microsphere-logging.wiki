# Log4j2LoggerFactory

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2LoggerFactory.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2LoggerFactory.java)

## Overview

`LoggerFactory` for Log4j2

### Declaration

```java
public class Log4j2LoggerFactory extends LoggerFactory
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

#### `createLogger`

```java
Log4j2LoggerFactory factory = new Log4j2LoggerFactory();
  String className = factory.getDelegateLoggerClassName();
  // returns "org.apache.logging.log4j.Logger"
```

```java
Log4j2LoggerFactory factory = new Log4j2LoggerFactory();
  Logger logger = factory.createLogger("io.microsphere");
```

#### `getPriority`

```java
Log4j2LoggerFactory factory = new Log4j2LoggerFactory();
  int priority = factory.getPriority();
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
import io.microsphere.logging.log4j2.Log4j2LoggerFactory;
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
<pre>`Log4j2LoggerFactory factory = new Log4j2LoggerFactory();
  String className = factory.getDelegateLoggerClassName();
  // returns "org.apache.logging.log4j.Logger"
`</pre>
/

#### `getPriority`

```java
public int getPriority()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2LoggerFactory factory = new Log4j2LoggerFactory();
  int priority = factory.getPriority();
  // returns Log4j2Logging.PRIORITY
`</pre>

## See Also

- `LoggerFactory`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
