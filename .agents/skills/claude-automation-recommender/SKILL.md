---
name: claude-automation-recommender
description: Analyze a React + Material UI frontend / Java backend (Oracle, PostgreSQL) codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user asks for automation recommendations, wants to optimize their Claude Code setup, asks how to first set up Claude Code for a project, or wants to know what Claude Code features they should use.
argument-hint: "[optional category: mcp | skills | hooks | subagents | plugins]"
allowed-tools: read, grep, glob
---

# Claude Automation Recommender (React + MUI / Java / Oracle + PostgreSQL)

Analyze the codebase and recommend Claude Code automations tailored to this stack:

- **Frontend**: React (JS or TS) with Material UI (`@mui/material`)
- **Backend**: Java (usually Spring Boot), built with Maven or Gradle
- **Databases**: Oracle and/or PostgreSQL (JDBC / JPA / Hibernate, Flyway or Liquibase migrations)

Ignore other stacks. If the project has something outside this stack, mention it in one line and don't make recommendations for it.

> Ported for Devin from Anthropic's `claude-code-setup` plugin
> (anthropics/claude-plugins-official @ 0222014, Apache-2.0, see `LICENSE` in this folder).
> You (Devin) are running this skill. The recommendations it produces are for **Claude Code**.

**This skill is read-only.** It analyzes the codebase and outputs recommendations. It does NOT create or modify files, commit, or open PRs. Run only the read-only commands in Phase 1 (`find`, `grep`, `ls`). Do not install packages, run builds or tests, start MCP servers, connect to databases, or read `.env` files or other secret files' contents.

**Category focus:** If arguments were passed (`$ARGUMENTS`), focus only on that category and give 3-5 recommendations for it. Otherwise give the top 1-2 per category.

**Reference files:** The `references/*.md` files live next to this SKILL.md, at `.agents/skills/claude-automation-recommender/references/` in the repo. Open each one with your file-reading tool when you reach its section.

## Output Guidelines

- **1-2 per category**: Surface only the most valuable automations. Skip categories that don't apply.
- **Ground every recommendation in evidence**: Cite the file or dependency that triggered it (e.g. "`ojdbc11` in `build.gradle`").
- **Web search is optional and limited**: Only if web access is allowed in this environment, search for **public** library and tool names (e.g. "MUI MCP server install"). Never put internal package names, hostnames, repo names, code or config values into a search. If web access isn't allowed, skip it and mark install commands as "verify before use".
- **End by offering more**: Tell the user they can ask for more in any category.

## Phase 1: Codebase Analysis

The frontend and backend are often in separate folders (`frontend/`, `ui/`, `web/`, `backend/`, `*-service/`). Check each module.

```bash
# Build files (find every module)
find . -maxdepth 3 \( -name package.json -o -name pom.xml -o -name build.gradle -o -name build.gradle.kts \) -not -path '*/node_modules/*'

# Frontend: React / MUI / tooling
find . -maxdepth 3 -name package.json -not -path '*/node_modules/*' -exec grep -HE '"(react|react-dom|@mui/[a-z-]+|@emotion/react|typescript|vite|react-scripts|jest|vitest|@testing-library/react|eslint|prettier|@playwright/test|cypress)"' {} +
find . -maxdepth 3 -not -path '*/node_modules/*' \( -name tsconfig.json -o -name '.eslintrc*' -o -name 'eslint.config.*' -o -name '.prettierrc*' \)

# Backend: Java / Spring / DB drivers / migrations
find . -maxdepth 3 \( -name pom.xml -o -name 'build.gradle*' \) -exec grep -HE 'spring-boot|ojdbc|org.postgresql|flyway|liquibase|hibernate|mybatis|springdoc|spotless|checkstyle|junit|testcontainers' {} +
# Only report WHICH database vendors and WHICH files. Never print the URLs (they can hold hosts and credentials).
grep -rlE 'jdbc:(oracle|postgresql)' --include='application*.properties' --include='application*.yml' --include='application*.yaml' . 2>/dev/null
grep -rohE 'jdbc:(oracle|postgresql)' --include='application*.properties' --include='application*.yml' --include='application*.yaml' . 2>/dev/null | sort -u

# Migrations
find . -not -path '*/node_modules/*' \( -path '*/db/migration*' -o -path '*/db/changelog*' \) | head

# Existing Claude Code / agent config
ls -la .claude/ CLAUDE.md .mcp.json AGENTS.md .agents/skills/ .devin/ 2>/dev/null

# Env/secrets files and CI
find . -maxdepth 3 -name '.env*' -not -path '*/node_modules/*'; ls .github/workflows/ 2>/dev/null
```

Never print secret values (passwords, tokens) in your output.

**Key indicators:**

| Signal | Where | Informs |
|--------|-------|---------|
| React + `@mui/material` | `package.json` | context7 / MUI MCP, Playwright, ui-reviewer, new-component skill |
| TypeScript | `tsconfig.json` | type-check hook, typescript-lsp |
| ESLint / Prettier | config files | format and lint hooks |
| Jest / Vitest + Testing Library | `package.json` | frontend test hook, test-writer |
| Spring Boot, Maven/Gradle | `pom.xml` / `build.gradle` | Java hooks, jdtls-lsp, api-documenter |
| Spotless / Checkstyle / google-java-format | build file | Java format hook |
| `ojdbc*` / `jdbc:oracle` | build file / `application*.properties` | Oracle SQLcl MCP, db-reviewer |
| `org.postgresql` / `jdbc:postgresql` | build file / `application*.properties` | PostgreSQL MCP, db-reviewer |
| Flyway / Liquibase | build file, `db/migration`, `db/changelog` | create-migration skill, block-applied-migration hook |
| Both Oracle and PostgreSQL | both drivers | SQL portability review (dialect differences) |
| GitHub remote / Actions | `.git/config`, `.github/` | GitHub MCP |

## Phase 2: Generate Recommendations

### A. MCP Servers: see [references/mcp-servers.md](references/mcp-servers.md)

| Signal | Recommend |
|--------|-----------|
| React, MUI, Spring | **context7**: up-to-date library docs |
| `@mui/material` | **MUI MCP**: official MUI component docs |
| React UI with flows to test | **Playwright MCP**: drive the running app |
| PostgreSQL | **PostgreSQL MCP**: schema and read-only queries |
| Oracle | **Oracle SQLcl MCP**: schema and queries via SQLcl |
| GitHub repo | **GitHub MCP**: issues, PRs, Actions |

### B. Skills: see [references/skills-reference.md](references/skills-reference.md)

Claude Code skills go in `.claude/skills/<name>/SKILL.md`.

| Signal | Skill to create | Invocation |
|--------|-----------------|------------|
| MUI component library | **new-component** (MUI component + test template) | User-only |
| Flyway / Liquibase | **create-migration** (Oracle + Postgres aware) | User-only |
| Spring REST controllers | **api-doc** (springdoc/OpenAPI) | Both |
| JUnit / Jest suites | **gen-test** (with example tests) | User-only |
| Team conventions | **project-conventions** (MUI theming, Spring layering, SQL rules) | Claude-only |
| PR workflow | **pr-check** (checklist) | User-only |

### C. Hooks: see [references/hooks-patterns.md](references/hooks-patterns.md)

| Signal | Hook |
|--------|------|
| Prettier | PostToolUse: format edited JS/TS/JSX files |
| ESLint | PostToolUse: `eslint --fix` on edited files |
| `tsconfig.json` | PostToolUse: `tsc --noEmit` |
| Spotless / google-java-format | PostToolUse: format edited `.java` files |
| Java project | Stop: compile or run tests once when Claude finishes |
| `.env`, `application-*.properties` with credentials | PreToolUse: block edits |
| Applied Flyway/Liquibase migrations | PreToolUse: block edits to existing migration files |
| Lock files | PreToolUse: block direct edits |

### D. Subagents: see [references/subagent-templates.md](references/subagent-templates.md)

| Signal | Subagent |
|--------|----------|
| Spring Security, auth, raw SQL | **security-reviewer** |
| Both Oracle and Postgres, native queries | **db-reviewer** (dialect portability, JPA N+1, indexes) |
| MUI-heavy UI | **ui-reviewer** (accessibility, theme usage) |
| Low test coverage | **test-writer** (JUnit/Mockito, Jest/RTL) |
| Large codebase | **code-reviewer** |

### E. Plugins: see [references/plugins-reference.md](references/plugins-reference.md)

| Signal | Plugin |
|--------|--------|
| React + MUI UI work | **frontend-design** |
| TypeScript / JavaScript | **typescript-lsp** |
| Java | **jdtls-lsp** |
| PR workflow | **pr-review-toolkit** or **code-review** |
| Auth / sensitive data | **security-guidance** |

## Phase 3: Output Report

```markdown
## Claude Code Automation Recommendations

### Codebase Profile
- **Frontend**: React [version], MUI [version], [JS/TS], [Vite/CRA], tests: [Jest/Vitest/none]
- **Backend**: Java [version], [Spring Boot version], [Maven/Gradle], tests: [JUnit/none]
- **Databases**: [Oracle / PostgreSQL], access via [JPA/JDBC/MyBatis], migrations: [Flyway/Liquibase/none]

---

### 🔌 MCP Servers
#### [name]
**Why**: [evidence from the codebase]
**Install**: [command, confirmed current]

### 🎯 Skills
#### [name]
**Why**: [evidence]
**Create**: `.claude/skills/[name]/SKILL.md`
**Invocation**: User-only / Both / Claude-only

### ⚡ Hooks
#### [name]
**Why**: [evidence]
**Where**: `.claude/settings.json`

### 🤖 Subagents
#### [name]
**Why**: [evidence]
**Where**: `.claude/agents/[name].md`

### 📦 Plugins
#### [name]
**Why**: [evidence]
**Install**: `/plugin install [name]`

---

**Want more?** Ask for more options in any category (e.g. "more hooks for the Java backend").
**Want help implementing?** Ask and I can set up any of these.
```

## Configuration Tips

- **Share with the team**: commit `.mcp.json`, `.claude/settings.json`, `.claude/skills/` and `.claude/agents/`. Keep personal overrides in `.claude/settings.local.json`.
- **DB MCP servers**: point them at a dev or read-only database user, never production credentials. Load credentials from environment variables, not committed files.
- **Permissions** for this stack in `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Bash(npm test:*)", "Bash(npm run lint:*)", "Bash(./gradlew test:*)", "Bash(./mvnw test:*)"],
    "deny": ["Read(./.env)", "Read(./.env.*)"]
  }
}
```
