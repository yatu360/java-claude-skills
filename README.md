# AI Skills for Java

A curated collection of AI-assistant skills for Java development — code review, architecture analysis, security auditing, testing, and more.

Skills are organized by AI model/provider, with each provider directory containing the same set of skills adapted to that provider's format. The Java knowledge, patterns, and examples are shared across all providers.

## Repository Structure

```
├── <provider>/
│   └── skills/
│       └── <skill-name>/
│           ├── SKILL.md       # The skill itself (instructions, examples, checklists)
│           └── README.md      # Documentation (purpose, usage, references)
├── README.md                  # This file
└── LICENSE
```

### Current Providers

| Directory | Provider | Notes |
|-----------|----------|-------|
| `claude/` | [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Uses YAML frontmatter in SKILL.md for skill metadata |
| `codex/`  | [Codex CLI](https://github.com/openai/codex) | Plain markdown, no frontmatter |
| `gemini/` | [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Plain markdown, no frontmatter |

## Skills

| Skill | Description |
|-------|-------------|
| `architecture-review` | Macro-level analysis of package structure, dependency direction, and layering |
| `clean-code` | DRY, KISS, YAGNI, naming conventions, function design, refactoring |
| `concurrency-review` | Thread safety, race conditions, deadlocks, Virtual Threads, @Async |
| `design-patterns` | Builder, Factory, Strategy, Observer, Decorator, Adapter, Template Method |
| `java-code-review` | Systematic review checklist: null safety, exceptions, collections, performance |
| `maven-dependency-audit` | Outdated versions, security vulnerabilities, dependency conflicts |
| `performance-smell-detection` | Streams, boxing, regex, collections — with nuance, not absolutes |
| `security-audit` | OWASP Top 10, input validation, injection prevention, secure coding |
| `solid-principles` | SRP, OCP, LSP, ISP, DIP with violation examples and refactoring guidance |
| `spring-boot-patterns` | Controllers, services, repositories, DTOs, exception handling, testing |
| `test-quality` | JUnit 5 + AssertJ patterns, parameterized tests, coverage strategy |

## Skill File Conventions

### SKILL.md

The main skill file. Contains:
- **When to Use** — trigger scenarios
- **Reference material** — tables, checklists, code examples (violation → fix)
- **Analysis commands** — shell commands for automated checks (where applicable)
- **Review checklist** — structured checklist grouped by severity
- **Related skills** — cross-references to complementary skills

Provider-specific differences:
- **Claude**: Includes a YAML frontmatter block (`---` delimiters) with `name` and `description` fields used by Claude Code for skill discovery.
- **Codex**: Plain markdown, no frontmatter. Same content otherwise.

### README.md

Documentation for each skill. Consistent format across all providers:
- **Purpose** — what the skill does and why
- **When to Use** — scenarios and trigger phrases
- **What It Covers** — key topics as a summary table
- **Related Skills** — cross-references
- **References** — external resources and documentation links

## Adding a New Skill

1. Create a directory under each provider: `<provider>/skills/<skill-name>/`
2. Add `SKILL.md` with the skill content, following the conventions above
3. Add `README.md` with the documentation, following the standard format
4. Add any provider-specific metadata (e.g., frontmatter for Claude)
5. Update the skills table in this README

### Naming Conventions

- Skill directories use `kebab-case`
- Names should be descriptive and action-oriented (e.g., `security-audit`, not `security`)
- Prefer specific names over generic ones (e.g., `concurrency-review` over `threading`)

## Adding a New Provider

1. Create a top-level directory named after the provider (e.g., `gemini/`, `copilot/`)
2. Mirror the `skills/` structure from an existing provider
3. Adapt each `SKILL.md` to the provider's format requirements (metadata, frontmatter, etc.)
4. Copy or adapt the `README.md` files (these are provider-agnostic)
5. Add the provider to the "Current Providers" table in this README

The goal is that every provider directory contains the same set of skills. The Java knowledge stays consistent; only the wrapper format changes.

## Design Principles

- **Java-focused**: All skills target Java development (Java 17–25, Spring Boot, Maven, JUnit 5)
- **Model-agnostic content**: The patterns, examples, and checklists are not tied to any specific AI model
- **Provider-specific format**: Only the file structure and metadata vary between providers
- **Practical over theoretical**: Every principle includes before/after code examples
- **Severity-aware**: Findings are categorized by impact, not treated as equal
- **Modern Java**: Skills account for current JVM optimizations and language features

## License

See [LICENSE](LICENSE) for details.
