# Concurrency Review

> Review Java concurrent code for thread safety, race conditions, deadlocks, and modern patterns.

## Purpose

Reviews multi-threaded Java code for correctness, safety, and modern best practices. Concurrency bugs are notoriously hard to reproduce, test, and debug — catching them in code review is far more effective than finding them in production.

## When to Use

- Reviewing code with `synchronized`, `volatile`, or `Lock`
- Checking `@Async`, `CompletableFuture`, or `ExecutorService` usage
- Validating thread safety of shared mutable state
- Reviewing Virtual Threads or Structured Concurrency code (Java 21/25)
- Any code accessed by multiple threads

## What It Covers

| Topic | Description |
|-------|-------------|
| Virtual Threads | When to use, pinning (fixed in Java 25), ScopedValue |
| Structured Concurrency | Task scopes, automatic cancellation (Java 25 preview) |
| Spring @Async | Proxy pitfalls, executor config, SecurityContext propagation |
| CompletableFuture | Error handling, timeouts, combining, executor choice |
| Race conditions | Check-then-act, visibility, non-atomic operations |
| Deadlocks | Lock ordering, consistent acquisition |
| Thread-safe collections | ConcurrentHashMap, BlockingQueue, CopyOnWriteArrayList |

## Severity Levels

| Level | Meaning |
|-------|---------|
| High | Likely bug — race condition, deadlock risk |
| Medium | Potential issue — measure and verify |
| Modern | Opportunity for Java 21/25 patterns |

## Related Skills

- `performance-smell-detection` — Performance issues (not thread safety)
- `java-code-review` — General code review (includes basic concurrency)
- `spring-boot-patterns` — Spring patterns (includes @Async basics)

## References

- [Java Concurrency Code Review Checklist](https://github.com/code-review-checklists/java-concurrency)
- [Baeldung — Common Concurrency Pitfalls](https://www.baeldung.com/java-common-concurrency-pitfalls)
- [Oracle — Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Spring @Async Problems and Solutions](https://serdaralkancode.medium.com/problems-and-solutions-when-using-async-in-spring-boot-e383f9d3b45d)
- *Java Concurrency in Practice* — Brian Goetz
