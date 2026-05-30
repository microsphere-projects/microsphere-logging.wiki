# Log4j2Logger

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2Logger.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/Log4j2Logger.java)

## Overview

The Logger adapter class based Log4j2 `Logger`

### Declaration

```java
class Log4j2Logger extends AbstractLogger implements DelegatingWrapper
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

#### `isTraceEnabled`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
```

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isTraceEnabled()) {
    logger.trace("trace message");
  }
```

#### `trace`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.trace("entering method foo");
```

#### `trace`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.trace("trace with exception", new RuntimeException("cause"));
```

#### `isDebugEnabled`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isDebugEnabled()) {
    logger.debug("debug message");
  }
```

#### `debug`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.debug("processing item: {}", item);
```

#### `debug`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.debug("debug with exception", new RuntimeException("cause"));
```

#### `isInfoEnabled`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isInfoEnabled()) {
    logger.info("application started");
  }
```

#### `info`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.info("application started");
```

#### `info`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.info("info with exception", new RuntimeException("cause"));
```

#### `isWarnEnabled`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isWarnEnabled()) {
    logger.warn("low memory");
  }
```

#### `warn`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.warn("unexpected configuration value");
```

#### `warn`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.warn("warn with exception", new RuntimeException("cause"));
```

#### `isErrorEnabled`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isErrorEnabled()) {
    logger.error("operation failed");
  }
```

#### `error`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.error("operation failed");
```

#### `error`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.error("error with exception", new RuntimeException("cause"));
```

#### `getDelegate`

```java
Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  org.apache.logging.log4j.Logger delegate = (org.apache.logging.log4j.Logger) logger.getDelegate();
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
import io.microsphere.logging.log4j2.Log4j2Logger;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isTraceEnabled` | Creates a new `Log4j2Logger` for the given logger name. |
| `trace` | {@inheritDoc} |
| `trace` | {@inheritDoc} |
| `isDebugEnabled` | {@inheritDoc} |
| `debug` | {@inheritDoc} |
| `debug` | {@inheritDoc} |
| `isInfoEnabled` | {@inheritDoc} |
| `info` | {@inheritDoc} |
| `info` | {@inheritDoc} |
| `isWarnEnabled` | {@inheritDoc} |
| `warn` | {@inheritDoc} |
| `warn` | {@inheritDoc} |
| `isErrorEnabled` | {@inheritDoc} |
| `error` | {@inheritDoc} |
| `error` | {@inheritDoc} |
| `getDelegate` | Returns the underlying Log4j2 `Logger` delegate. |

### Method Details

#### `isTraceEnabled`

```java
public boolean isTraceEnabled()
```

Creates a new `Log4j2Logger` for the given logger name.

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
`</pre>

#### `trace`

```java
public void trace(String message)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.trace("entering method foo");
`</pre>

#### `trace`

```java
public void trace(String message, Throwable t)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.trace("trace with exception", new RuntimeException("cause"));
`</pre>

#### `isDebugEnabled`

```java
public boolean isDebugEnabled()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isDebugEnabled()) {
    logger.debug("debug message");
  `
}</pre>

#### `debug`

```java
public void debug(String message)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.debug("processing item: {`", item);
}</pre>

#### `debug`

```java
public void debug(String message, Throwable t)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.debug("debug with exception", new RuntimeException("cause"));
`</pre>

#### `isInfoEnabled`

```java
public boolean isInfoEnabled()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isInfoEnabled()) {
    logger.info("application started");
  `
}</pre>

#### `info`

```java
public void info(String message)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.info("application started");
`</pre>

#### `info`

```java
public void info(String message, Throwable t)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.info("info with exception", new RuntimeException("cause"));
`</pre>

#### `isWarnEnabled`

```java
public boolean isWarnEnabled()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isWarnEnabled()) {
    logger.warn("low memory");
  `
}</pre>

#### `warn`

```java
public void warn(String message)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.warn("unexpected configuration value");
`</pre>

#### `warn`

```java
public void warn(String message, Throwable t)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.warn("warn with exception", new RuntimeException("cause"));
`</pre>

#### `isErrorEnabled`

```java
public boolean isErrorEnabled()
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  if (logger.isErrorEnabled()) {
    logger.error("operation failed");
  `
}</pre>

#### `error`

```java
public void error(String message)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.error("operation failed");
`</pre>

#### `error`

```java
public void error(String message, Throwable t)
```

{@inheritDoc}

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  logger.error("error with exception", new RuntimeException("cause"));
`</pre>

#### `getDelegate`

```java
public Object getDelegate()
```

Returns the underlying Log4j2 `Logger` delegate.

### Example Usage
<pre>`Log4j2Logger logger = new Log4j2Logger("io.microsphere");
  org.apache.logging.log4j.Logger delegate = (org.apache.logging.log4j.Logger) logger.getDelegate();
`</pre>

## See Also

- `AbstractLogger`
- `Logger`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
