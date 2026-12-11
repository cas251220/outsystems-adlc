# AGENTS.md

Entry point for agents. Read `.github/copilot-instructions.md` (short), then only the files your agent file lists.

| Need | Where |
|---|---|
| Step commands | `.github/prompts/adlc-*.prompt.md` |
| Agent roles and Read lists | `.github/agents/*.agent.md` |
| Settings (Jira, Confluence, app type) | `adlc.config.md` |
| Jira and Confluence rules | `.github/skills/atlassian-sync/` |
| Service Studio MCP rules | `.github/skills/os-mcp-core/` |
| Best-practice rules | `.github/skills/os-best-practices-*/`, `.github/skills/os-team-rules/` |
| Gherkin unit test rules | `.github/skills/os-gherkin-tests/` |
| Playwright rules (optional mode) | `.github/skills/os-playwright-tests/`, `tests/` |
| QA bugs | `work/<EPIC>/bugs/<BUG-KEY>.md`, `/adlc-bug` |
| Page layout notes, module indexes | `knowledge/` |
| Work items | `work/<EPIC>/<STORY>/` |
| Human guide (not for agents) | `docs/GUIDE.md`, `docs/PROMPTING.md` |
