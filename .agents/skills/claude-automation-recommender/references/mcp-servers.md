# MCP Server Recommendations (React + MUI / Java / Oracle + PostgreSQL)

MCP servers connect Claude Code to external tools and services. Configure them in a checked-in `.mcp.json` so the whole team shares them, or with `claude mcp add`.

Install commands change often. If web access is allowed, confirm the current command by searching the public tool name only. Otherwise mark it "verify before use".

**Enterprise note:** Every server here is third-party software, and some send data outside your network (context7 and MUI MCP query hosted doc services; GitHub MCP talks to GitHub). In each recommendation, say whether it runs locally or calls an external service, so the user can check it against company policy.

## Documentation

### context7
**Recommend when**: `react`, `@mui/*`, `spring-boot`, Hibernate or Flyway are in use (almost always).
**Value**: Claude reads current docs for the exact library versions instead of relying on training data. This matters for MUI (v4 → v5+ API changes such as `makeStyles` → `sx`/`styled`) and Spring Boot 2 → 3 (`javax` → `jakarta`).

### MUI MCP
**Recommend when**: `@mui/material` in `package.json`.
**Value**: Official MUI server that answers from MUI's own docs, so component props and examples are real.

## Browser

### Playwright MCP
**Recommend when**: React UI with forms, data grids or multi-step flows. Especially if `@playwright/test` is already present.
**Value**: Claude drives the running app, fills forms, takes screenshots and checks UI behavior after a change.

## Databases

Point these at a dev or read-only DB user. Never use production credentials. Pass credentials through environment variables.

### PostgreSQL MCP
**Recommend when**: `org.postgresql:postgresql` dependency or `jdbc:postgresql` URL.
**Value**: Inspect schemas, run read-only queries, check `EXPLAIN` plans while debugging JPA or native queries.
**Note**: Several community Postgres MCP servers exist. Prefer one that supports read-only mode.

### Oracle SQLcl MCP
**Recommend when**: `com.oracle.database.jdbc:ojdbc*` dependency or `jdbc:oracle` URL.
**Value**: Oracle's SQLcl includes an MCP server mode. Claude can inspect schemas, run queries and look at execution plans using saved SQLcl connections, so passwords stay out of the config.

## Version Control

### GitHub MCP
**Recommend when**: GitHub remote and/or `.github/workflows/`.
**Value**: Issues, PR review, Actions run logs (e.g. failing Gradle/Maven or npm builds).
**Alternative**: If `gh` CLI is installed, Claude can use it directly. Mention this as the lighter option.

## Quick Reference

| Look for | Suggest |
|----------|---------|
| `react`, `@mui/*`, `spring-boot` | context7 |
| `@mui/material` | MUI MCP |
| React app with UI flows, `@playwright/test` | Playwright MCP |
| `org.postgresql`, `jdbc:postgresql` | PostgreSQL MCP |
| `ojdbc*`, `jdbc:oracle` | Oracle SQLcl MCP |
| GitHub remote | GitHub MCP (or `gh` CLI) |
