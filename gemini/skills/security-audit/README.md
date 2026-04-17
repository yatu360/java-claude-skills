# Security Audit

> Java security checklist based on OWASP Top 10 and secure coding practices.

## Purpose

Provides a comprehensive security review checklist for Java applications. Framework-agnostic at its core (Bean Validation, JDBC, standard Java), with specific sections for Spring Boot, Quarkus, and Jakarta EE where relevant.

## When to Use

- Security-focused code review
- Before production releases
- Reviewing authentication or authorization code
- Checking for injection vulnerabilities
- OWASP compliance assessment

## What It Covers

| Topic | Applies To |
|-------|------------|
| Input validation | All Java (Bean Validation / JSR 380) |
| SQL injection | JPA, Hibernate, JDBC |
| XSS prevention | Web applications (output encoding, CSP) |
| CSRF protection | Spring Security, Quarkus |
| Authentication | Password storage, session management |
| Authorization | Role-based checks, service-layer enforcement |
| Secrets management | Environment variables, external configuration |
| Secure deserialization | Jackson configuration, avoiding ObjectInputStream |
| Dependency security | OWASP Dependency-Check, version scanning |
| Security headers | CSP, HSTS, X-Frame-Options |
| Logging | Security event logging without sensitive data |

## OWASP Top 10 Coverage

All ten categories (A01–A10) are addressed with Java-specific mitigations and code examples.

## Related Skills

- `java-code-review` — General code review (includes basic security checks)
- `maven-dependency-audit` — Dependency vulnerability scanning

## References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Java Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Java_Security_Cheat_Sheet.html)
- [Spring Boot Security Best Practices — Snyk](https://snyk.io/blog/spring-boot-security-best-practices/)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
