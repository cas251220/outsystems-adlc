# OutSystems 11 ADLC for GitHub Copilot

Takes a Jira Story through our development process with Copilot agents, the Service Studio MCP and the Atlassian connector. You can stop anywhere and resume later.

| Step | Command | What happens |
|---|---|---|
| 1 Epic | `/adlc-1-epic <key>` | Reads the Epic from Jira |
| 2 Story | `/adlc-2-story <key>` | Reads the Story, lists what is missing |
| 3 Design | `/adlc-3-design <story>` | Sub tasks, design, Gherkin unit tests, Jira sub tasks, Confluence updates |
| 4 Design review | `/adlc-4-design-review <story>` | Whoever did not write the design reviews it |
| 5 Development | `/adlc-5-build <story>` | One sub task per run, manual or agent mode |
| 5b Code review | `/adlc-5b-code-review <story>` | Best practices, security, compliance |
| 6 Unit test | `/adlc-6-unit-test <story>` | Finalises the Gherkin unit test file |

After QA: `/adlc-bug <BUG-KEY>` reads a bug QA logged in Jira, finds the cause and designs the fix; then `/adlc-5-build` and `/adlc-5b-code-review` with the bug key.
Optional: `/adlc-6-playwright <story>` turns the Gherkin scenarios into Playwright tests and runs them only when you ask (needs Node.js).
Helpers: `/adlc-next`, `/adlc-feedback`, `/adlc-back`, `/adlc-rename`, `/adlc-check`, `/adlc-setup-check`.

**Start here:** [docs/GUIDE.md](docs/GUIDE.md) (step-by-step walkthrough). Copy-paste prompts: [docs/PROMPTING.md](docs/PROMPTING.md).

## What is where

| Path | What |
|---|---|
| `adlc.config.md` | Your Jira, Confluence, app type and test settings |
| `work/<EPIC>/<STORY>/` | Everything about one story |
| `.github/skills/os-team-rules/` | Your team's own rules. Edit this |
| `docs/compliance/checklist.md` | Your compliance checklist. Fill this in |
| `.github/skills/os-best-practices-*/` | OutSystems best-practice rules by app type |
| `work/<EPIC>/bugs/` | One file per QA bug |
| `tests/` | Optional Playwright tests, one folder per story |
| `knowledge/` | Page layout notes and module name indexes (small caches) |
| `vendor/servicestudio-mcp-oml/` | Official OutSystems MCP skill (MIT, pinned to 2026-12-03) |

## Not verified yet

This repo has not been run in Copilot, Service Studio or Atlassian. Expect to adjust on first use: the tool names in the agents' `tools:` lists, the Atlassian server URL in `.vscode/mcp.json`, `scripts\rename-key.cmd`, and the Playwright starter files in `tests/` (the login helper needs your login screen's fields). `/adlc-setup-check` is the first thing to run. See "Troubleshooting" in the guide.

`vendor/servicestudio-mcp-oml` is © OutSystems, MIT licence (`LICENSE-OutSystems-MIT` inside). The best-practice rules are written in our own words from the official OutSystems 11 documentation, which is listed as the source in each file.
