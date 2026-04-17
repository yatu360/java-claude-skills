# Architecture Review

> Macro-level analysis of Java project structure, packages, and dependency direction.

## Purpose

Analyzes project architecture at a high level: package organization strategy, dependency direction between layers, module boundaries and coupling, and architectural anti-patterns. Helps identify structural issues before they become deeply embedded.

## When to Use

- Evaluating whether a project follows clean, hexagonal, or layered architecture
- Reviewing package organization (by-layer vs by-feature)
- Checking dependency direction between layers
- Identifying architectural violations or anti-patterns
- Before major refactoring efforts

## What It Covers

| Topic | Description |
|-------|-------------|
| Package strategies | By-layer, by-feature, hexagonal/clean architecture |
| Dependency direction | Inward-only rule, framework isolation |
| Layer boundaries | Controller/service/repository separation |
| Module boundaries | Public APIs, encapsulation, cross-module communication |
| Anti-patterns | Big ball of mud, util dumping ground, anemic domain model |
| Scalability | Microservice-readiness, boundary enforcement |

## Related Skills

- `solid-principles` — Class-level design principles (this skill operates at package/module level)
- `design-patterns` — Implementation patterns (this skill is structural)
- `clean-code` — Code quality (this skill is architectural quality)

## References

- [Clean Architecture — Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Package by Feature — Philipp Hauer](https://phauer.com/2020/package-by-feature/)
