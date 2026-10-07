Every document lives in the repository's [`docs/`](https://github.com/bosbevk/louis-agent/tree/main/docs) folder. In
reading order:

## 1. Use it

| Doc | For |
|---|---|
| [Project README](https://github.com/bosbevk/louis-agent#readme) | The overview, quick start, settings and endpoints at a glance |
| [Quick start](https://github.com/bosbevk/louis-agent/blob/main/docs/QUICK_START_AGENT.md) | The web app, Rider and CLI; example prompts; approving agent-built tools |
| [Setup](https://github.com/bosbevk/louis-agent/blob/main/docs/SETUP.md) | Every setting and secret, and how they're loaded |
| [Models](https://github.com/bosbevk/louis-agent/blob/main/docs/MODELS.md) | Claude, Ollama and OpenAI-compatible models; thinking and limits |
| [Paymo prompts](https://github.com/bosbevk/louis-agent/blob/main/docs/PAYMO-PROMPTS.md) | Logging time in Paymo in plain language |

## 2. Understand it

| Doc | For |
|---|---|
| [How a turn works](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_INTERACTION.md) | One message through the agent: tools vs skills, the loop, the guards |
| [How the agents and endpoints talk](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_COMMUNICATION.md) | The HTTP API and its event stream, the web app, Rider, MCP, and agent to agent |
| [Architecture](https://github.com/bosbevk/louis-agent/blob/main/docs/ARCHITECTURE.md) | Hosts, core abstractions, skills, tools, security, deployment |

## 3. Change it

| Doc | For |
|---|---|
| [Development guide](https://github.com/bosbevk/louis-agent/blob/main/docs/CLAUDE.md) | Building, testing, adding tools, skills, themes or another agent; design decisions; known limitations |
| [Project design docs](https://github.com/bosbevk/louis-agent/blob/main/docs/projects/README.md) | One per project: core, CLI, ACP server, API, web app, MCP server, orchestrator, tests, the demo service |

## 4. See it work

| Doc | For |
|---|---|
| [Orchestrator demo](https://github.com/bosbevk/louis-agent/blob/main/samples/README.md) | Running the two-agent demo in Docker |
| [Runbooks](https://github.com/bosbevk/louis-agent/blob/main/docs/RUNBOOKS.md) | How the orchestrator decides, with examples and a template |
| [Sample output](https://github.com/bosbevk/louis-agent/blob/main/samples/sample-output/README.md) | One real run: the full conversation, logs, branches and a recording |

## 5. What's next

| Doc | For |
|---|---|
| [TODO](https://github.com/bosbevk/louis-agent/blob/main/TODO.md) | What's planned, next and in the backlog; known limitations; what's done |
| [Features](https://github.com/bosbevk/louis-agent/blob/main/docs/features/README.md) | The step-by-step plan: 11 features in 5 milestones, with user stories |
| [Spec: usage, estimates and budgets](https://github.com/bosbevk/louis-agent/blob/main/docs/specs/USAGE_AND_BUDGETS.md) | Recording cost, estimating runs, budgets that warn, ask or stop |
| [Spec: response optimisation](https://github.com/bosbevk/louis-agent/blob/main/docs/specs/RESPONSE_OPTIMISATION.md) | Prompt caching, smaller toolsets, bounded history, reliability |
| [Design: session architecture](https://github.com/bosbevk/louis-agent/blob/main/docs/specs/SESSION_ARCHITECTURE.md) | Durable sessions, a context pipeline and memory (an idea) |
| [Design: orchestrators and self-healing](https://github.com/bosbevk/louis-agent/blob/main/docs/specs/ORCHESTRATOR_DESIGN.md) | Decisions, what the POC proved, what's open |

---
Previous: [[Orchestrator Demo]] · Next: [[Roadmap]]
