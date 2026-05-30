# SmartFileAppenderLayout

**Type:** `Class` | **Module:** `microsphere-log4j2` | **Package:** `io.microsphere.logging.log4j2.layout` | **Since:** `1.0.0`

> **Source:** [`microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/layout/SmartFileAppenderLayout.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-log4j2/src/main/java/io/microsphere/logging/log4j2/layout/SmartFileAppenderLayout.java)

## Overview

Smart `Layout` to select `Layout` from `FileAppender` or `RollingFileAppender`

### Declaration

```java
public class SmartFileAppenderLayout<T extends Serializable> implements Layout<T>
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

#### `getFooter`

```java
LoggerContext context = (LoggerContext) LogManager.getContext(false);
  SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
```

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  byte[] footer = layout.getFooter();
```

#### `getHeader`

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  byte[] header = layout.getHeader();
```

#### `toByteArray`

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  byte[] bytes = layout.toByteArray(logEvent);
```

#### `toSerializable`

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  Object serialized = layout.toSerializable(logEvent);
```

#### `getContentType`

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  String contentType = layout.getContentType();
```

#### `encode`

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  Map<String, String> format = layout.getContentFormat();
```

```java
SmartFileAppenderLayout<?> layout = new SmartFileAppenderLayout<>(context);
  layout.encode(logEvent, destination);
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
import io.microsphere.logging.log4j2.layout.SmartFileAppenderLayout;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getFooter` | Creates a new `SmartFileAppenderLayout` that inspects the given `LoggerContext` |
| `getHeader` | {@inheritDoc} |
| `toByteArray` | {@inheritDoc} |
| `toSerializable` | {@inheritDoc} |
| `getContentType` | {@inheritDoc} |
| `encode` | {@inheritDoc} |

### Method Details

#### `getFooter`

```java
public byte[] getFooter()
```

Creates a new `SmartFileAppenderLayout` that inspects the given `LoggerContext`
to select the appropriate delegating `Layout` per logger name.

### Example Usage
<pre>`LoggerContext context = (LoggerContext) LogManager.getContext(false);
  SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
`</pre>

#### `getHeader`

```java
public byte[] getHeader()
```

{@inheritDoc}

### Example Usage
<pre>`SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
  byte[] header = layout.getHeader();
`</pre>

#### `toByteArray`

```java
public byte[] toByteArray(LogEvent event)
```

{@inheritDoc}

### Example Usage
<pre>`SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
  byte[] bytes = layout.toByteArray(logEvent);
`</pre>

#### `toSerializable`

```java
public T toSerializable(LogEvent event)
```

{@inheritDoc}

### Example Usage
<pre>`SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
  Object serialized = layout.toSerializable(logEvent);
`</pre>

#### `getContentType`

```java
public String getContentType()
```

{@inheritDoc}

### Example Usage
<pre>`SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
  String contentType = layout.getContentType();
`</pre>

#### `encode`

```java
public void encode(LogEvent source, ByteBufferDestination destination)
```

{@inheritDoc}

### Example Usage
<pre>`SmartFileAppenderLayout layout = new SmartFileAppenderLayout<>(context);
  Map format = layout.getContentFormat();
`</pre>
/

## See Also

- `Layout`
- `FileAppender`
- `RollingFileAppender`
- `InMemoryAppender#NAME`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
