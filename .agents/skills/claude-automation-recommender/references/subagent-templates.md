# Subagent Recommendations (React + MUI / Java / Oracle + PostgreSQL)

Subagents are specialized Claude instances with their own context and tool access. They go in `.claude/agents/<name>.md`.

## security-reviewer
**Recommend when**: Spring Security config, login/session/JWT code, native queries, `JdbcTemplate`, file uploads.
**Focus**: SQL injection (string-built SQL in JDBC, JPQL or native queries), missing `@PreAuthorize`/endpoint authorization, CORS/CSRF config, secrets in `application*.properties`, XSS through `dangerouslySetInnerHTML` in React.
**Tools**: Read, Grep, Glob (read-only) | **Model**: sonnet

## db-reviewer
**Recommend when**: Oracle and/or PostgreSQL with JPA/Hibernate, native queries or Flyway/Liquibase migrations.
**Focus**:
- Dialect portability when both DBs are supported: `ROWNUM` vs `LIMIT`/`FETCH FIRST`, `NVL` vs `COALESCE`, `SYSDATE` vs `CURRENT_TIMESTAMP`, `DUAL`, empty string = NULL in Oracle, identifier case
- JPA N+1 queries, missing `JOIN FETCH`/entity graphs, `FetchType.EAGER` misuse
- Missing indexes on foreign keys and filter columns
- Edits to already-applied migrations
**Tools**: Read, Grep, Glob, Bash | **Model**: sonnet

## ui-reviewer
**Recommend when**: React with `@mui/material` and a meaningful number of components.
**Focus**: Accessibility (labels on `TextField`/`IconButton`, `aria-*`, keyboard focus in `Dialog`/`Menu`), theme use instead of hard-coded colors/spacing, responsive layout with `Grid`/breakpoints, unnecessary re-renders.
**Tools**: Read, Grep, Glob | **Model**: sonnet

## test-writer
**Recommend when**: Few test files relative to source files.
**Focus**: JUnit 5 + Mockito for services, `@WebMvcTest` for controllers, `@DataJpaTest`/Testcontainers for repositories, Jest/Vitest + Testing Library for components. Match existing test style.
**Tools**: Read, Write, Grep, Glob, Bash | **Model**: sonnet

## code-reviewer
**Recommend when**: Large codebase (>500 files) or many contributors.
**Focus**: General correctness and the project's layering conventions across frontend and backend.
**Tools**: Read, Grep, Glob, Bash | **Model**: sonnet

## migration-helper
**Recommend when**: Old major versions, e.g. MUI v4 (`@material-ui/core`), Spring Boot 2 (`javax.*`), Java 8/11, React class components.
**Focus**: Plan and apply upgrades incrementally (MUI v4 → v5+ codemods, `javax` → `jakarta`).
**Tools**: Read, Write, Grep, Glob, Bash | **Model**: opus

## Quick Reference

| If you see | Recommend |
|------------|-----------|
| Auth code, native SQL | security-reviewer |
| Oracle + Postgres, JPA, migrations | db-reviewer |
| MUI-heavy UI | ui-reviewer |
| Few tests | test-writer |
| Large codebase | code-reviewer |
| `@material-ui/core`, `javax.persistence`, Spring Boot 2 | migration-helper |

## Model and tool guidance

| Model | Use for |
|-------|---------|
| haiku | Simple, repetitive checks |
| sonnet | Most reviews (default) |
| opus | Upgrades and cross-cutting refactors |

Review agents should be read-only (Read, Grep, Glob). Only add Write/Bash to agents that generate code or run builds.
