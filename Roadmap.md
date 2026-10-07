The live list is the repository's [TODO](https://github.com/bosbevk/louis-agent/blob/main/TODO.md) — this page is a
summary of it. Each planned feature has a design doc with user stories in
[docs/features](https://github.com/bosbevk/louis-agent/blob/main/docs/features/README.md).

## Now: usage, budgets and cheaper responses

Today every request re-sends about 26,000 tokens of tool definitions and instructions, nothing is cached, and nothing
records what a turn or a fix cost. Five milestones fix that, each useful on its own:

| Milestone | Goal | Features |
|---|---|---|
| **M1 — See it** | Every request's tokens and cost recorded and visible | [F1 Usage ledger](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F01-usage-ledger.md) · [F2 Prices and cost](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F02-prices-and-cost.md) · [F3 Show usage](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F03-usage-display.md) |
| **M2 — Cheaper** | Stop paying full price for the same tokens | [F4 Prompt caching](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F04-prompt-caching.md) · [F5 Toolset profiles](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F05-toolset-profiles.md) |
| **M3 — In control** | Know the cost before; stop cleanly at a limit | [F6 Estimates](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F06-estimates.md) · [F7 Budgets](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F07-budgets.md) · [F8 Reliability](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F08-reliability.md) |
| **M4 — Long sessions** | Long chats and tasks don't grow without limit | [F9 Bounded history](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F09-context-management.md) · [F10 Route settings](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F10-route-settings.md) |
| **M5 — Reporting** | An overview, and a check against the bill | [F11 Usage tab and reconciliation](https://github.com/bosbevk/louis-agent/blob/main/docs/features/F11-usage-tab-and-reconciliation.md) |

## Next: build a whole microservice from runbooks

A new sample, next to the fix demo: each runbook becomes the spec for a method, louis-agent builds it on its own
branch, the orchestrator checks it against the runbook's examples, and a person merges it.

## Later (backlog)

- **Quality:** CI on every push; tests for the API and the web app; end-to-end tests for the orchestrator.
- **Orchestrator:** pull requests instead of local branches, a real error tracker, webhook triggers, self-healing beyond
  the POC.
- **Sessions and memory:** durable sessions, a context pipeline, long-term memory.
- **Web app and CLI:** chats synced across devices, a UI for skills and tool approval, resuming CLI sessions.

## Recently done

- Orchestrator demo in Docker (ten bugs → ten fix branches, a Markdown log of every message between the agents).
- Web app *Branches* tab: all commits, diffs, merges (queued, so no click is lost).
- Docs: a design doc per project, a guide to how agents and endpoints talk, runbooks, specs and the feature plan.

---
Previous: [[Documentation]] · Back to [[Home]]
