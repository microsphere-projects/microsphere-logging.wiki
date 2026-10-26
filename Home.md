# Microsphere Logging Framework - API Documentation

Welcome to the **Microsphere Logging Framework** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.4-SNAPSHOT`
- **Java Compatibility:** Java 8, Java 11, Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-logging](https://github.com/microsphere-projects/microsphere-logging)

## Modules

### microsphere-java-logging

**`io.microsphere.logging.jdk`**

- 📦 [JavaLogging](io-microsphere-logging-jdk-JavaLogging) - Class - Since 1.0.0

### microsphere-log4j

**`io.microsphere.logging.log4j`**

- 📦 [Log4jLogger](io-microsphere-logging-log4j-Log4jLogger) - Class - Since 1.0.0
- 📦 [Log4jLoggerFactory](io-microsphere-logging-log4j-Log4jLoggerFactory) - Class - Since 1.0.0
- 📦 [Log4jLogging](io-microsphere-logging-log4j-Log4jLogging) - Class - Since 1.0.0

**`io.microsphere.logging.log4j.util`**

- 📦 [Log4jUtils](io-microsphere-logging-log4j-util-Log4jUtils) - Class - Since 1.0.0

### microsphere-log4j2

**`io.microsphere.logging.log4j2`**

- 📦 [Log4j2Logger](io-microsphere-logging-log4j2-Log4j2Logger) - Class - Since 1.0.0
- 📦 [Log4j2LoggerFactory](io-microsphere-logging-log4j2-Log4j2LoggerFactory) - Class - Since 1.0.0
- 📦 [Log4j2Logging](io-microsphere-logging-log4j2-Log4j2Logging) - Class - Since 1.0.0
- 📦 [LogEventComparator](io-microsphere-logging-log4j2-LogEventComparator) - Class - Since 1.0.0

**`io.microsphere.logging.log4j2.appender`**

- 📦 [InMemoryAppender](io-microsphere-logging-log4j2-appender-InMemoryAppender) - Class - Since 1.0.0

**`io.microsphere.logging.log4j2.constants`**

- 🔌 [PropertyConstants](io-microsphere-logging-log4j2-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.logging.log4j2.layout`**

- 📦 [DelegatingLayout](io-microsphere-logging-log4j2-layout-DelegatingLayout) - Class - Since 1.0.0
- 📦 [SmartFileAppenderLayout](io-microsphere-logging-log4j2-layout-SmartFileAppenderLayout) - Class - Since 1.0.0

**`io.microsphere.logging.log4j2.util`**

- 📦 [Log4j2Utils](io-microsphere-logging-log4j2-util-Log4j2Utils) - Class - Since 1.0.0

### microsphere-logback

**`io.microsphere.logging.logback`**

- 📦 [LogbackLogging](io-microsphere-logging-logback-LogbackLogging) - Class - Since 1.0.0

**`io.microsphere.logging.logback.util`**

- 📦 [LogbackUtils](io-microsphere-logging-logback-util-LogbackUtils) - Class - Since 1.0.0

### microsphere-logging-commons

**`io.microsphere.logging`**

- 📦 [DefaultLoggingLevelsResolver](io-microsphere-logging-DefaultLoggingLevelsResolver) - Class - Since 1.0.0
- 🔌 [Logging](io-microsphere-logging-Logging) - Interface - Since 1.0.0
- 🔌 [LoggingLevelsResolver](io-microsphere-logging-LoggingLevelsResolver) - Interface - Since 1.0.0
- 📦 [LoggingUtils](io-microsphere-logging-LoggingUtils) - Class - Since 1.0.0

**`io.microsphere.logging.constants`**

- 🔌 [PropertyConstants](io-microsphere-logging-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.logging.jmx`**

- 📦 [LoggingMXBeanAdapter](io-microsphere-logging-jmx-LoggingMXBeanAdapter) - Class - Since 1.0.0
- 📦 [LoggingMXBeanRegistrar](io-microsphere-logging-jmx-LoggingMXBeanRegistrar) - Class - Since 1.0.0

### microsphere-logging-examples

**`io.microsphere.logging.examples`**

- 📦 [LoggingExample](io-microsphere-logging-examples-LoggingExample) - Class - Since 1.0.0

### microsphere-logging-test

**`io.microsphere.logging.test.junit4`**

- 📦 [LoggingLevelsRule](io-microsphere-logging-test-junit4-LoggingLevelsRule) - Class - Since 1.0.0
- 📦 [LoggingLevelsStatement](io-microsphere-logging-test-junit4-LoggingLevelsStatement) - Class - Since 1.0.0

**`io.microsphere.logging.test.jupiter`**

- 🏷️ [LoggingLevelsClass](io-microsphere-logging-test-jupiter-LoggingLevelsClass) - Annotation - Since 1.0.0
- 🏷️ [LoggingLevelsTest](io-microsphere-logging-test-jupiter-LoggingLevelsTest) - Annotation - Since 1.0.0

**`io.microsphere.logging.test.jupiter.extension.logging`**

- 📦 [LoggingLevelCallback](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelCallback) - Class - Since 1.0.0
- 📦 [LoggingLevelParameterResolver](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelParameterResolver) - Class - Since 1.0.0
- 📦 [LoggingLevelTemplateInvocationContext](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelTemplateInvocationContext) - Class - Since 1.0.0
- 📦 [LoggingLevelsAttributes](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelsAttributes) - Class - Since 1.0.0
- 📦 [LoggingLevelsClassExtension](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelsClassExtension) - Class - Since 1.0.0
- 📦 [LoggingLevelsExtension](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelsExtension) - Class - Since 1.0.0
- 📦 [LoggingLevelsTestExtension](io-microsphere-logging-test-jupiter-extension-logging-LoggingLevelsTestExtension) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-logging#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-logging#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-logging#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-logging](https://github.com/microsphere-projects/microsphere-logging). To update, trigger the `wiki-publish` workflow.*
