# SOLID Principles

> SOLID principles checklist with detailed Java examples, violation detection, and refactoring guidance.

## Purpose

Reviews and applies SOLID principles in Java code. Each principle includes violation examples, refactored solutions, detection heuristics, and common refactoring patterns. Useful for class-level design review and teaching.

## When to Use

- Reviewing class design for responsibility issues
- Refactoring large or tightly-coupled classes
- Evaluating interface design (too broad? too narrow?)
- Checking whether high-level code depends on concrete implementations
- Code review focusing on design quality

## What It Covers

| Principle | Key Question |
|-----------|--------------|
| **S**ingle Responsibility | Does this class have more than one reason to change? |
| **O**pen/Closed | Can I extend without modifying? |
| **L**iskov Substitution | Can subtypes replace base types safely? |
| **I**nterface Segregation | Are clients forced to implement unused methods? |
| **D**ependency Inversion | Does high-level code depend on abstractions? |

Each principle includes: violation example, refactored solution, detection patterns, and a mapping to common refactoring techniques.

## Related Skills

- `design-patterns` — Implementation patterns (Factory, Strategy, etc.)
- `clean-code` — Code-level principles (DRY, KISS, naming)
- `java-code-review` — Comprehensive review checklist

## References

- [SOLID Principles — Wikipedia](https://en.wikipedia.org/wiki/SOLID)
- [SOLID Principles in Java — Baeldung](https://www.baeldung.com/solid-principles)
- [Clean Code — Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
