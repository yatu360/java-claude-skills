# Maven Dependency Audit

> Audit Maven dependencies for outdated versions, security vulnerabilities, and conflicts.

## Purpose

Provides a structured workflow for auditing Maven project dependencies. Uses standard Maven plugins — no additional tooling required. Covers version freshness, dependency tree analysis, conflict resolution, unused dependency detection, and security vulnerability scanning.

## When to Use

- Regular maintenance (monthly recommended)
- Before a release
- After a security advisory
- Investigating unexpected transitive dependencies
- Cleaning up unused or conflicting dependencies

## What It Covers

| Step | Tool | Purpose |
|------|------|---------|
| Outdated deps | `mvn versions:display-dependency-updates` | Find newer versions |
| Plugin updates | `mvn versions:display-plugin-updates` | Find outdated plugins |
| Dependency tree | `mvn dependency:tree` | Analyze transitive dependencies |
| Unused deps | `mvn dependency:analyze` | Find unused declared dependencies |
| Security scan | `mvn dependency-check:check` | OWASP vulnerability scan |

## Update Strategy

| Category | Criteria | Action |
|----------|----------|--------|
| Security | CVE fix in newer version | Update immediately |
| Major | x.0.0 change | Review changelog, test thoroughly |
| Minor | x.y.0 change | Usually safe, basic testing |
| Patch | x.y.z change | Safe, minimal testing |

## Related Skills

- `security-audit` — Broader security review (includes dependency checks)

## References

- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [Maven Versions Plugin](https://www.mojohaus.org/versions/versions-maven-plugin/)
- [Maven Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
