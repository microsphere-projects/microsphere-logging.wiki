# DefaultLoggingLevelsResolver

**Type:** `Class` | **Module:** `microsphere-logging-commons` | **Package:** `io.microsphere.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-logging-commons/src/main/java/io/microsphere/logging/DefaultLoggingLevelsResolver.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logging-commons/src/main/java/io/microsphere/logging/DefaultLoggingLevelsResolver.java)

## Overview

The default implementation class of `LoggingLevelsResolver`

### Declaration

```java
public class DefaultLoggingLevelsResolver implements LoggingLevelsResolver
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-logging-commons</artifactId>
    <version>${microsphere-logging.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-logging-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started) guide.

### Import

```java
import io.microsphere.logging.DefaultLoggingLevelsResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `resolve` | Protected constructor for singleton instance. |

### Method Details

#### `resolve`

```java
public Set<String> resolve(Class<?> levelClass)
```

Protected constructor for singleton instance.
/
protected DefaultLoggingLevelsResolver() {
}

/**
Resolve the supported logging levels from the specified logging level class



For example , the `java.util.logging.Level` class has many fields , but only some of them are static and final ,
such as SEVERE , WARNING , INFO , etc. , these fields represent the supported logging levels.

## See Also

- `LoggingLevelsResolver`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
