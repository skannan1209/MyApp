# Hooks Recommendations (React + MUI / Java / Oracle + PostgreSQL)

Hooks run shell commands automatically on Claude Code events. They go in `.claude/settings.json`. The hook receives JSON on stdin. The edited file is at `.tool_input.file_path`.

## Frontend (React + MUI)

### Prettier format on edit
**Detect**: `.prettierrc*`, `prettier.config.*`, or `prettier` in `package.json`.
**Hook**: PostToolUse, matcher `Edit|Write`, run Prettier on edited `.js/.jsx/.ts/.tsx/.css` files.

### ESLint fix on edit
**Detect**: `.eslintrc*` or `eslint.config.*`.
**Hook**: PostToolUse, `npx --no-install eslint --fix <file>` on edited JS/TS files. Catches React hooks rule violations early.

### Type-check
**Detect**: `tsconfig.json`.
**Hook**: PostToolUse `npx --no-install tsc --noEmit` (or a Stop hook if the project is large and tsc is slow).

### Frontend tests
**Detect**: `jest` or `vitest` + `@testing-library/react`.
**Hook**: Stop hook running related tests (`npx --no-install jest --findRelatedTests <files>` / `npx --no-install vitest related <files>`).

## Backend (Java)

### Java format on edit
**Detect**: Spotless plugin, `google-java-format`, or Checkstyle in `pom.xml` / `build.gradle`.
**Hook**: PostToolUse on `.java` files. Prefer the `google-java-format` CLI on the single file (fast). `./gradlew spotlessApply` / `./mvnw spotless:apply` work but are slower per edit, so they fit better as a Stop hook.

### Compile / test when Claude finishes
**Detect**: `pom.xml` or `build.gradle`.
**Hook**: Stop hook running `./gradlew compileJava` / `./mvnw -q compile` (or the module's tests). Running Gradle/Maven after every single edit is too slow. Once per turn is the right trade-off.

## Protection

### Block secrets and environment files
**Detect**: `.env*`, `application-*.properties` / `application-*.yml` containing `spring.datasource.password`, `credentials.json`.
**Hook**: PreToolUse on `Edit|Write`, exit code 2 to block edits to these paths.

### Block edits to applied migrations
**Detect**: Flyway (`db/migration/V*__*.sql`) or Liquibase changelogs.
**Hook**: PreToolUse that blocks edits to existing migration files (new files allowed). Editing an applied Flyway migration breaks its checksum on every environment, so changes must be a new version.

### Block lock file edits
**Detect**: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `gradle.lockfile`.
**Hook**: PreToolUse blocking direct edits. Lock files should change only through npm/yarn/Gradle.

## Example `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path'); case \"$f\" in *.js|*.jsx|*.ts|*.tsx|*.css) npx --no-install prettier --write \"$f\" ;; *.java) command -v google-java-format >/dev/null && google-java-format -i \"$f\" ;; esac; exit 0"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path'); case \"$f\" in *.env|*.env.*|*/db/migration/V*.sql) [ -e \"$f\" ] && { echo \"Blocked: $f is protected (secrets or applied migration)\" >&2; exit 2; } ;; esac; exit 0"
          }
        ]
      }
    ]
  }
}
```

`npx --no-install` uses only tools already in `node_modules` and never downloads packages at hook time. Adjust paths for the repo layout (e.g. `frontend/` and `*-service/` subfolders) and check that `jq` is installed.

## Quick Reference

| If you see | Recommend |
|------------|-----------|
| Prettier config | Format JS/TS on edit |
| ESLint config | `eslint --fix` on edit |
| `tsconfig.json` | `tsc --noEmit` |
| Jest/Vitest | Related tests on Stop |
| Spotless / google-java-format | Format `.java` on edit |
| Maven/Gradle | Compile/test on Stop |
| `.env`, datasource passwords | Block edits |
| Flyway/Liquibase | Block edits to existing migrations |
| Lock files | Block edits |
