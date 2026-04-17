# Performance Smell Detection

> Identify potential code-level performance issues — with nuance, not absolutes.

## Purpose

Helps notice potential performance smells in Java code while respecting modern JVM optimizations. Follows the philosophy of "measure first, optimize second" — flags patterns worth investigating rather than prescribing blanket fixes.

## When to Use

- Reviewing performance-critical code paths
- Investigating measured performance issues
- Learning about Java performance patterns and their evolution
- Code review with performance awareness

## What It Covers

| Topic | Key Concern |
|-------|-------------|
| String operations | Concatenation in loops (still valid), String.format overhead |
| Stream API | Overhead in tight loops, parallel stream misuse |
| Boxing/unboxing | Primitive wrappers in hot paths, GC pressure |
| Regex | Pattern.compile in loops (always worth fixing) |
| Collections | Wrong type (List vs Set), unbounded queries, initial capacity |
| Modern patterns | Virtual Threads for I/O, Structured Concurrency |

## Severity Levels

| Level | Meaning | Action |
|-------|---------|--------|
| High | Usually worth fixing regardless | Fix proactively |
| Medium | Depends on context and volume | Profile before changing |
| Low | Nice to have on critical paths | Only if measured bottleneck |

## Java Version Awareness

This skill accounts for modern JVM optimizations:
- **Java 9+**: String `+` uses invokedynamic (well-optimized outside loops)
- **Java 21+**: Virtual Threads for I/O-bound concurrency
- **Java 25**: String hashCode constant folding, synchronized pinning fix

## Scope Boundaries

This skill covers code-level performance only. For database/JPA performance (N+1, lazy loading, pagination), use `spring-boot-patterns`. For architectural performance, use `architecture-review`.

## Related Skills

- `java-code-review` — General code quality (includes basic performance)
- `concurrency-review` — Thread safety and async patterns
- `spring-boot-patterns` — Includes JPA/database patterns

## References

- [Inside.java — JDK Performance Improvements](https://inside.java/)
- [Baeldung — Streams vs Loops](https://www.baeldung.com/java-streams-vs-loops)
- [Baeldung — String Concatenation Methods](https://www.baeldung.com/java-string-concatenation-methods)
