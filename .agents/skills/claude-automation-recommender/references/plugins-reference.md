# Plugin Recommendations (React + MUI / Java / Oracle + PostgreSQL)

Plugins bundle skills, agents, hooks and MCP servers. Install with `/plugin install <name>` from Anthropic's official marketplace.

## Relevant official plugins

| Plugin | Recommend when | Provides |
|--------|----------------|----------|
| **frontend-design** | React + MUI UI work | Polished, non-generic UI output |
| **typescript-lsp** | React in JS or TS | Go-to-definition, diagnostics for JS/TS |
| **jdtls-lsp** | Java backend | Java language server (diagnostics, references) |
| **pr-review-toolkit** | PR-based workflow | Review agents for code, tests, types |
| **code-review** | Automated PR review | Multi-agent review with confidence scoring |
| **commit-commands** | Git workflow | `/commit`, `/commit-push-pr` |
| **feature-dev** | Features spanning UI + API + DB | End-to-end feature workflow |
| **security-guidance** | Auth, payments, personal data | Warnings on security issues while editing |
| **hookify** | Team wants custom guardrails | Create hooks from conversation |

## Quick Reference

| Signal | Plugin |
|--------|--------|
| `react`, `@mui/material` | frontend-design, typescript-lsp |
| `pom.xml` / `build.gradle` | jdtls-lsp |
| GitHub PRs | pr-review-toolkit or code-review |
| Spring Security, sensitive data | security-guidance |

LSP plugins need the language server installed locally (`typescript-language-server` for JS/TS, Eclipse JDT LS for Java). Mention this in the recommendation.
