One engine, several ways in. Every host is a thin adapter; the behaviour lives in `louis-agent.core`.

```mermaid
flowchart LR
    Browser["Web app"] -- "REST + SSE" --> Api["louis-agent.api"]
    Rider["Rider"] -- "ACP (stdio)" --> Acp["louis-agent.acp-server"]
    Term["Terminal"] --> Cli["louis-agent.cli"]
    McpClient["MCP client"] --> Mcp["louis-agent.mcp-server<br/>(tools only)"]
    Orch["Orchestrator agent"] -- "sessions + SSE" --> Api
    Api --> Engine["AgentEngine<br/>tools · skills · tool loop"]
    Acp --> Engine
    Cli --> Engine
    Mcp --> Engine
    Engine --> Model["Claude / Ollama /<br/>OpenAI-compatible"]
    Engine --> Repo[("Your repository")]
```

## A turn in brief

1. You send a message (with attached files, if any).
2. The engine sends the conversation, the tool definitions and the system prompt (built from **skills** — Markdown
   guidance in `Skills/`) to the model.
3. The model thinks, then answers or calls tools; the engine runs each call — files, git, `dotnet`, scripts, web — and
   feeds the result back. Up to 10 tool rounds per message.
4. Everything streams to you as it happens, and the whole turn is kept, so follow-ups have full context.

Guards keep it safe and bounded: files stay inside the workspace, secret files (`.env`, keys) are off-limits, commands
take arguments as data (never a shell string), oversized tool output is summarised, and a tool call cut off by the
output limit is never run.

## Tools and skills

- **Tools** are C# methods the model can call — 100+ of them, from `ReadWorkspaceFile` to `DotNetTest` to `WebSearch`.
- **Skills** are Markdown files that tell the agent how and when to use them, plus repeatable procedures.
- The agent can write new skills, and build its own tools, which wait for your `/approve <Name>`.

## Read more

| Topic | Doc |
|---|---|
| One message, step by step | [How a turn works](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_INTERACTION.md) |
| Clients, the HTTP API and its event stream, Rider, MCP, agent to agent | [How the agents and endpoints talk](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_COMMUNICATION.md) |
| Components, security, deployment | [Architecture](https://github.com/bosbevk/louis-agent/blob/main/docs/ARCHITECTURE.md) |
| Each project in detail | [Project design docs](https://github.com/bosbevk/louis-agent/blob/main/docs/projects/README.md) |
| Choosing a model | [Models](https://github.com/bosbevk/louis-agent/blob/main/docs/MODELS.md) |

---
Previous: [[Getting Started]] · Next: [[Orchestrator Demo]]
