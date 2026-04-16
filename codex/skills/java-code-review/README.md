# Java Code Review

> Systematic code review checklist covering null safety, exceptions, concurrency, and performance.

## Purpose

Provides a structured, category-by-category code review checklist for Java projects. Designed to be used during PR reviews, post-implementation checks, or any code quality assessment. Findings are grouped by severity with actionable suggestions.

## When to Use

- Reviewing a class, module, or pull request
- Post-implementation quality check before merging
- Investigating "what's wrong with this code?" questions
- Teaching or learning Java review best practices

## What It Covers

| Category | Key Checks |
|----------|------------|
| Null safety | Chained calls, Optional misuse, null returns |
| Exception handling | Empty catch, broad catch, lost stack trace |
| Collections & streams | Modification during iteration, stream vs loop |
| Concurrency | Shared mutable state, check-then-act |
| Java idioms | equals/hashCode pair, toString, pattern matching |
| Resource management | try-with-resources, connection leaks |
| API design | Boolean params, null handling, validation |
| Performance | String concat in loops, regex compilation, N+1 queries |

## Output Format

Findings are reported as:
1. **Critical** — Security vulnerability, data loss risk, production crash
2. **High** — Bug likely, significant performance issue
3. **Medium** — Code smell, maintainability issue
4. **Low** — Style, minor optimization

Includes a "Good Practices Observed" section for positive feedback.

## Related Skills

- `security-audit` — Deep security-focused review
- `concurrency-review` — Deep concurrency-focused review
- `performance-smell-detection` — Performance-focused analysis
- `clean-code` — Readability and maintainability principles

## References

- [Effective Java — Joshua Bloch](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
