# LoggingLevelCallback

**Type:** `Class` | **Module:** `microsphere-logging-test` | **Package:** `io.microsphere.logging.test.jupiter.extension.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelCallback.java`](https://github.com/microsphere-projects/microsphere-logging/blob/main/microsphere-logging-test/src/main/java/io/microsphere/logging/test/jupiter/extension/logging/LoggingLevelCallback.java)

## Overview

The Callback to set logging level before test method and recover it after test method.

### Declaration

```java
class LoggingLevelCallback implements BeforeEachCallback, AfterEachCallback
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

#### `beforeEach`

```java
List<Logging> loggings = LoggingUtils.loadAll();
  LoggingLevelCallback callback = new LoggingLevelCallback(loggings, new String[]{"io.microsphere"}, "DEBUG");
```

```java
// Called automatically by JUnit 5 before each test method in a @LoggingLevelsTest template
  callback.beforeEach(extensionContext);
```

#### `afterEach`

```java
// Called automatically by JUnit 5 after each test method in a @LoggingLevelsTest template
  callback.afterEach(extensionContext);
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
import io.microsphere.logging.test.jupiter.extension.logging.LoggingLevelCallback;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeEach` | Creates a new `LoggingLevelCallback`. |
| `afterEach` | Restores the original logging levels for each logger name after each test method completes. |

### Method Details

#### `beforeEach`

```java
public void beforeEach(ExtensionContext context)
```

Creates a new `LoggingLevelCallback`.

### Example Usage
<pre>`List loggings = LoggingUtils.loadAll();
  LoggingLevelCallback callback = new LoggingLevelCallback(loggings, new String[]{"io.microsphere"`, "DEBUG");
}</pre>

#### `afterEach`

```java
public void afterEach(ExtensionContext context)
```

Restores the original logging levels for each logger name after each test method completes.

### Example Usage
<pre>`// Called automatically by JUnit 5 after each test method in a @LoggingLevelsTest template
  callback.afterEach(extensionContext);
`</pre>

## See Also

- `BeforeEachCallback`
- `AfterEachCallback`

---

*This documentation was auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging).*
