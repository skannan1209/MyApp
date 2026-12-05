# Skills Recommendations (React + MUI / Java / Oracle + PostgreSQL)

Claude Code skills live in `.claude/skills/<name>/SKILL.md` and can bundle templates, scripts and examples. Users invoke them with `/skill-name`, and Claude can invoke them when relevant.

## Frontmatter and invocation

```yaml
---
name: skill-name
description: What it does and when to use it
disable-model-invocation: true   # user-only (side effects)
user-invocable: false            # Claude-only (background knowledge)
allowed-tools: Read, Grep, Glob
---
```

| Setting | User | Claude | Use for |
|---------|------|--------|---------|
| (default) | ✓ | ✓ | General skills |
| `disable-model-invocation: true` | ✓ | ✗ | Generators, side effects |
| `user-invocable: false` | ✗ | ✓ | Conventions / background knowledge |

`$ARGUMENTS` holds whatever the user typed after the skill name.

## Skills from official plugins

| Signal | Skill | Plugin |
|--------|-------|--------|
| React + MUI UI work | frontend-design | frontend-design |
| Git commits / PRs | commit, commit-push-pr | commit-commands |
| Feature work across frontend and backend | feature-dev | feature-dev |

## Custom skill examples

### new-component (MUI)

```
.claude/skills/new-component/
├── SKILL.md
└── templates/
    ├── Component.jsx.template        # or .tsx
    └── Component.test.jsx.template   # React Testing Library
```

```yaml
---
name: new-component
description: Scaffold a React component using MUI and the project theme, with a Testing Library test
disable-model-invocation: true
---

Create component: $ARGUMENTS

1. Use the templates in templates/. Replace {{ComponentName}}.
2. Use MUI components and the `sx` prop or `styled()`. No inline style objects or plain CSS for themed values.
3. Take colors, spacing and typography from the theme (`theme.palette`, `theme.spacing`), never hard-coded values.
4. Place it next to similar components and match the folder's export style.
```

### create-migration (Flyway/Liquibase, Oracle + Postgres)

```yaml
---
name: create-migration
description: Create a new database migration that works on the project's databases
disable-model-invocation: true
---

Create a migration for: $ARGUMENTS

1. Find the latest version in db/migration (Flyway) or the changelog (Liquibase). Create the next version. Never edit an existing migration.
2. If the project runs on both Oracle and PostgreSQL, write portable SQL or separate vendor-specific files (Flyway `{vendor}` locations / Liquibase `dbms`):
   - Types: VARCHAR2 vs VARCHAR, NUMBER vs NUMERIC/INTEGER, CLOB vs TEXT, BOOLEAN (Postgres) vs NUMBER(1) (Oracle before 23ai)
   - Identity: sequences / IDENTITY in both, but syntax differs
   - Oracle folds unquoted identifiers to UPPER, Postgres to lower. Don't quote identifiers.
   - Empty string is NULL in Oracle, not in Postgres
3. Add indexes for new foreign keys.
4. Run the build's migration validation (e.g. `./gradlew flywayValidate`) if available.
```

### api-doc (Spring + springdoc)

```yaml
---
name: api-doc
description: Document a Spring REST endpoint with OpenAPI annotations. Use when documenting controllers.
---

Document the endpoint(s) in: $ARGUMENTS

1. Read the @RestController and its request/response DTOs.
2. Add springdoc annotations (@Operation, @ApiResponse, @Schema) matching existing style.
3. Cover error responses from @ControllerAdvice handlers.
```

### gen-test

```
.claude/skills/gen-test/
├── SKILL.md
└── examples/
    ├── ServiceTest.java          # JUnit 5 + Mockito
    ├── RepositoryIT.java         # @DataJpaTest / Testcontainers
    └── Component.test.jsx        # Jest/Vitest + Testing Library
```

```yaml
---
name: gen-test
description: Generate tests for a file following project conventions
disable-model-invocation: true
---

Generate tests for: $ARGUMENTS

Use the matching example in examples/ as the pattern:
- Java service → JUnit 5 + Mockito
- Repository / native SQL → integration test against the real DB type (Testcontainers Postgres/Oracle if the project uses them)
- React component → Testing Library, query by role/label, not class names
```

### project-conventions (Claude-only)

```yaml
---
name: project-conventions
description: Code conventions for this project. Apply when writing or reviewing code.
user-invocable: false
---

## Frontend
- MUI only for UI primitives. Style with `sx`/`styled()` and theme tokens.
- Function components and hooks. No class components.

## Backend
- Controller → Service → Repository layering. No repository calls from controllers.
- DTOs at the API boundary. Never return JPA entities.
- Parameterized queries only (JPA params / PreparedStatement). No string-built SQL.

## Database
- SQL must run on every supported DB (Oracle and/or PostgreSQL). Vendor-specific SQL goes in vendor-specific files.
```

### pr-check

```yaml
---
name: pr-check
description: Review the current PR against the project checklist
disable-model-invocation: true
---

Review `gh pr diff` against:
- [ ] Tests added (JUnit for backend, Testing Library for UI)
- [ ] No `console.log` or `System.out.println`
- [ ] No hard-coded colors/spacing outside the MUI theme
- [ ] New migrations only. No edits to applied ones. Works on Oracle and Postgres.
- [ ] No entities exposed from controllers
- [ ] API changes are backwards compatible
```
