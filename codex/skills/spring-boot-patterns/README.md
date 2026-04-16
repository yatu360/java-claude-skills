# Spring Boot Patterns

> Best practices and patterns for Spring Boot applications.

## Purpose

Provides reference patterns for building Spring Boot applications: project structure, layered architecture, REST controllers, service/repository patterns, DTOs, exception handling, configuration, and testing. Follows current Spring Boot conventions.

## When to Use

- Creating or reviewing REST controllers, services, or repositories
- Setting up Spring Boot project structure
- Implementing global exception handling
- Configuring profiles, properties, or security
- Writing Spring Boot tests (MockMvc, Mockito, Testcontainers)

## What It Covers

| Layer | Topics |
|-------|--------|
| Controller | REST conventions, validation, status codes, versioned APIs |
| Service | Interface + Impl, transactions, mappers (MapStruct) |
| Repository | JPA queries, derived methods, @EntityGraph |
| DTO | Request/Response records, Bean Validation |
| Exception | Custom exceptions, @RestControllerAdvice |
| Config | Properties binding, profiles, @ConfigurationProperties |
| Testing | @WebMvcTest, @ExtendWith(MockitoExtension), @SpringBootTest |

## Key Conventions

- Constructor injection via `@RequiredArgsConstructor`
- `@Transactional(readOnly = true)` at class level, `@Transactional` for writes
- Never expose entities directly — use DTOs
- Prefer Java records for DTOs (Java 17+)
- Versioned REST APIs (`/api/v1/...`)

## Related Skills

- `architecture-review` — Higher-level structural assessment
- `java-code-review` — General code review checklist
- `test-quality` — Testing patterns and AssertJ assertions
- `security-audit` — Spring Security configuration

## References

- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Baeldung — Spring Boot Tutorials](https://www.baeldung.com/spring-boot)
- [MapStruct Documentation](https://mapstruct.org/documentation/stable/reference/html/)
