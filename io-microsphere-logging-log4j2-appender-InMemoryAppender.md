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
- **Current Project Version:** `0.2.4-SNAPSHOT`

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

#### `setMaxCapacity`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.setMaxCapacity(1000);
```

#### `getMaxCapacity`

```java
InMemoryAppender appender = new InMemoryAppender();
  int capacity = appender.getMaxCapacity();
```

#### `append`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  LogEvent event = Log4jLogEvent.newBuilder()
      .setLoggerName("test.logger")
      .setLevel(Level.INFO)
      .setMessage(new SimpleMessage("hello"))
      .build();
  appender.append(event);
```

#### `getName`

```java
InMemoryAppender appender = new InMemoryAppender();
  String name = appender.getName(); // "InMemory"
```

#### `ignoreExceptions`

```java
InMemoryAppender appender = new InMemoryAppender();
  Layout<?> layout = appender.getLayout(); // null
```

```java
InMemoryAppender appender = new InMemoryAppender();
  boolean ignore = appender.ignoreExceptions(); // false
```

#### `getHandler`

```java
InMemoryAppender appender = new InMemoryAppender();
  ErrorHandler handler = appender.getHandler(); // null
```

#### `setHandler`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.setHandler(null); // no-op
```

#### `initialize`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.initialize();
```

#### `start`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  // appender is now ready to record events
```

#### `stop`

```java
InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  appender.append(event);
  appender.stop(); // clears buffered events
```

#### `transfer`

```java
InMemoryAppender source = new InMemoryAppender();
  source.start();
  source.append(event);
  FileAppender target = ...;
  source.transfer(target);
```

#### `findInMemoryAppender`

```java
InMemoryAppender appender = InMemoryAppender.findInMemoryAppender();
  if (appender != null) {
    appender.transfer(anotherAppender);
  }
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
import io.microsphere.logging.log4j2.appender.InMemoryAppender;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setMaxCapacity` | The name of `InMemoryAppender` |
| `getMaxCapacity` | Returns the maximum capacity of log events to be recorded in memory. |
| `append` | Appends the given `LogEvent` to the in-memory collection. |
| `getName` | Returns the name of this appender, which is `#NAME`. |
| `ignoreExceptions` | Returns `null` because this appender does not use a `Layout`. |
| `getHandler` | Returns `null` because this appender does not use an `ErrorHandler`. |
| `setHandler` | No-op: this appender does not support setting an `ErrorHandler`. |
| `initialize` | Initializes the appender lifecycle. |
| `start` | Starts the appender lifecycle. |
| `stop` | Stops the appender lifecycle and clears all recorded `LogEvent` instances. |
| `transfer` | Transfer all log events to another `Appender` |
| `findInMemoryAppender` | Finds and returns the `InMemoryAppender` registered in the current Log4j2 configuration, |

### Method Details

#### `setMaxCapacity`

```java
public void setMaxCapacity(int maxCapacity)
```

The name of `InMemoryAppender`
/
public static final String NAME = "InMemory";

/**
The property name prefix of `InMemoryAppender`: "microsphere.logging.log4j2.appender.in-memory."
/
public static final String PROPERTY_NAME_PREFIX = MICROSPHERE_LOG4J2_APPENDER_PROPERTY_NAME_PREFIX + "in-memory.";

/**
The property name of the maximum capacity of log events: "microsphere.logging.log4j2.appender.in-memory.max-capacity"
/
public static final String LOG_EVENTS_MAX_CAPACITY_PROPERTY_NAME = PROPERTY_NAME_PREFIX + "max-capacity";

/**
The default value of the maximum capacity of log events: "99999"
/
public static final String DEFAULT_LOG_EVENTS_MAX_CAPACITY = "99999";

private final ConcurrentSkipListSet logEvents = new ConcurrentSkipListSet<>(INSTANCE);

/**
The maximum capacity of log events to be recorded in memory. When the capacity is exceeded, the oldest log event will be evicted.
/

#### `getMaxCapacity`

```java
public int getMaxCapacity()
```

Returns the maximum capacity of log events to be recorded in memory.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  int capacity = appender.getMaxCapacity();
`</pre>

#### `append`

```java
public void append(LogEvent event)
```

Appends the given `LogEvent` to the in-memory collection.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  LogEvent event = Log4jLogEvent.newBuilder()
      .setLoggerName("test.logger")
      .setLevel(Level.INFO)
      .setMessage(new SimpleMessage("hello"))
      .build();
  appender.append(event);
`</pre>

#### `getName`

```java
public String getName()
```

Returns the name of this appender, which is `#NAME`.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  String name = appender.getName(); // "InMemory"
`</pre>

#### `ignoreExceptions`

```java
public boolean ignoreExceptions()
```

Returns `null` because this appender does not use a `Layout`.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  Layout layout = appender.getLayout(); // null
`</pre>

#### `getHandler`

```java
public ErrorHandler getHandler()
```

Returns `null` because this appender does not use an `ErrorHandler`.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  ErrorHandler handler = appender.getHandler(); // null
`</pre>

#### `setHandler`

```java
public void setHandler(ErrorHandler handler)
```

No-op: this appender does not support setting an `ErrorHandler`.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  appender.setHandler(null); // no-op
`</pre>

#### `initialize`

```java
public void initialize()
```

Initializes the appender lifecycle.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  appender.initialize();
`</pre>

#### `start`

```java
public void start()
```

Starts the appender lifecycle.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  // appender is now ready to record events
`</pre>

#### `stop`

```java
public void stop()
```

Stops the appender lifecycle and clears all recorded `LogEvent` instances.

### Example Usage
<pre>`InMemoryAppender appender = new InMemoryAppender();
  appender.start();
  appender.append(event);
  appender.stop(); // clears buffered events
`</pre>

#### `transfer`

```java
public void transfer(Appender appender)
```

Transfer all log events to another `Appender`

### Example Usage
<pre>`InMemoryAppender source = new InMemoryAppender();
  source.start();
  source.append(event);
  FileAppender target = ...;
  source.transfer(target);
`</pre>

#### `findInMemoryAppender`

```java
public static InMemoryAppender findInMemoryAppender()
```

Finds and returns the `InMemoryAppender` registered in the current Log4j2 configuration,
or `null` if none is registered.

### Example Usage
<pre>`InMemoryAppender appender = InMemoryAppender.findInMemoryAppender();
  if (appender != null) {
    appender.transfer(anotherAppender);
  `
}</pre>

## See Also

- `Appender`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
