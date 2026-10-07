**Louis Agent** is a self-hosted AI coding agent for .NET. It works on your repository with real tools — files, git,
`dotnet`, Python, PowerShell, bash, web search, Azure DevOps and Paymo — and streams its thinking and every tool call as
it works. It runs on Claude by default; Ollama and OpenAI-compatible endpoints work too.

## Ways to use it

| | Where | What you get |
|---|---|---|
| 🌐 | **Web app** — http://127.0.0.1:5080 | Chats, a file browser, a git *Changes* view (stage, discard, commit) and a *Branches* view (review and merge) |
| 🧩 | **JetBrains Rider** | The agent in Rider's AI chat, with attached files |
| ⌨️ | **Terminal** | Interactive or one-shot prompts |
| 🔌 | **HTTP API** | Sessions with streamed, Claude-style events — for your own tools and other agents |
| 🧰 | **MCP server** | The agent's tools for any MCP client (the client brings its own model) |

## Start here

| I want to… | Go to |
|---|---|
| Install it and send my first prompt | [[Getting Started]] |
| Understand how it works | [[How It Works]] |
| See two agents fix ten bugs, then merge the fixes | [[Orchestrator Demo]] |
| Find any document | [[Documentation]] |
| See what's planned | [[Roadmap]] |

## What's new

- **Orchestrator demo** — a second agent watches a microservice's errors, decides with a *runbook* per API method what
  each needs, has louis-agent fix the bugs (one branch each) and checks every fix itself. All in Docker.
- **Branches tab** in the web app — every branch and commit, their diffs, and one-click merges.
- **Docs** — a design doc for every project, a guide to how the agents and endpoints talk, and a step-by-step plan for
  usage tracking, budgets and cheaper responses.

---
This wiki is the front door. The **[`docs/`](https://github.com/bosbevk/louis-agent/tree/main/docs) folder in the
repository is the source of truth**; these pages summarise it and link to it.
