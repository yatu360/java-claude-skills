# Test Quality

> Write high-quality JUnit 5 tests with AssertJ assertions.

## Purpose

Guides writing maintainable, expressive tests for Java projects using JUnit 5 and AssertJ. Covers test structure, naming conventions, assertion patterns, parameterized tests, mocking with Mockito, and coverage strategy.

## When to Use

- Writing new test classes or adding test coverage
- Reviewing or improving existing tests
- Setting up testing patterns for a project
- Deciding what to test and what to skip

## What It Covers

| Topic | Description |
|-------|-------------|
| Test structure | Arrange-Act-Assert (AAA) pattern |
| Naming | Method naming conventions, @DisplayName |
| AssertJ | Collection, exception, object, string, soft assertions |
| Organization | @Nested classes for grouping, @BeforeEach setup |
| Parameterized | @ValueSource, @CsvSource, @MethodSource |
| Mocking | @Mock, @InjectMocks, verify, when/thenReturn |
| Async testing | CompletableFuture assertions with timeouts |
| Coverage | JaCoCo configuration, what to cover vs skip |
| Anti-patterns | Generic names, testing internals, brittle assertions |

## Key Conventions

- **AssertJ over JUnit assertions** — more readable, better failure messages
- **One concept per test** — don't mix unrelated assertions
- **Test behavior, not implementation** — avoid coupling to internals
- **80%+ coverage on core logic** — skip trivial getters/setters and generated code

## Related Skills

- `java-code-review` — General code review (suggests tests for edge cases)
- `spring-boot-patterns` — Includes Spring-specific testing (MockMvc, Testcontainers)

## References

- [AssertJ Documentation](https://assertj.github.io/doc/)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html)
