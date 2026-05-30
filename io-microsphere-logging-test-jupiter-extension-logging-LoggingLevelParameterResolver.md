# LoggingLevelParameterResolver

**Type:** `Class` | **Module:** `microsphere-logging-test` | **Package:** `io.microsphere.logging.test.jupiter.extension.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelParameterResolver.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelParameterResolver.java)

## Overview

The `ParameterResolver` class to resolve the parameter
for level(String) or index(int).

### Declaration

```java
class LoggingLevelParameterResolver implements ParameterResolver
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

#### `supportsParameter`

```java
LoggingLevelParameterResolver resolver = new LoggingLevelParameterResolver("DEBUG", 0);
```

```java
// Returns true if the parameter type is String (for level) or int (for index)
  boolean supported = resolver.supportsParameter(parameterContext, extensionContext);
```

#### `resolveParameter`

```java
// Returns the level string for String parameters, or the index for int parameters
  Object value = resolver.resolveParameter(parameterContext, extensionContext);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-logging-test</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.test.jupiter.extension.logging.LoggingLevelParameterResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `supportsParameter` | Creates a new `LoggingLevelParameterResolver` with the given level and index. |
| `resolveParameter` | {@inheritDoc} |

### Method Details

#### `supportsParameter`

```java
public boolean supportsParameter(ParameterContext parameterContext, ExtensionContext extensionContext)
```

Creates a new `LoggingLevelParameterResolver` with the given level and index.

### Example Usage
<pre>`LoggingLevelParameterResolver resolver = new LoggingLevelParameterResolver("DEBUG", 0);
`</pre>

#### `resolveParameter`

```java
public Object resolveParameter(ParameterContext parameterContext, ExtensionContext extensionContext)
```

{@inheritDoc}

### Example Usage
<pre>`// Returns the level string for String parameters, or the index for int parameters
  Object value = resolver.resolveParameter(parameterContext, extensionContext);
`</pre>

## See Also

- `ParameterResolver`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
