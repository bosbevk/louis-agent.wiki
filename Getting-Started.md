You need **Docker Desktop** and an **[Anthropic API key](https://console.anthropic.com)**. (For local models instead, see
[Models](https://github.com/bosbevk/louis-agent/blob/main/docs/MODELS.md).)

## 1. Configure

```bash
git clone https://github.com/bosbevk/louis-agent.git
cd louis-agent
cp config/.env.example config/.env
cp config/.env.secrets.example config/.env.secrets
```

- In `config/.env.secrets`, set `ANTHROPIC_API_KEY`.
- In `config/.env`, point `REPOSITORIES_PATH` (and, for Rider, `ACP_MOUNT_MAPPINGS`) at the folder that holds your
  repositories.

Both files are git-ignored. Every setting is explained in
[Setup](https://github.com/bosbevk/louis-agent/blob/main/docs/SETUP.md).

## 2. Start the web app

```bash
docker compose -f docker/docker-compose.yml --env-file config/.env up -d --build api
```

Open **http://127.0.0.1:5080** and try:

```text
What changed since the last commit?
Review src/louis-agent.api/GitEndpoints.cs for bugs, most important first
Build the solution and fix any compile errors
```

You'll see the agent's thinking and a card for every tool call. Use the **Changes** tab to read what it edited before
you commit, and **Branches** to review and merge branches. Pushing is always left to you.

## 3. Other ways in

- **Rider:** add the agent server from `config/rider-acp.example.json` in Rider's AI Assistant settings, then pick
  *Louis Agent* in the AI chat. Each new chat starts its own container.
- **Terminal:** `dotnet run --project src/louis-agent.cli` (needs the .NET 10 SDK), or add a prompt for a one-shot run.
- **HTTP API / other agents:** see
  [How the agents and endpoints talk](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_COMMUNICATION.md).

## If something goes wrong

| Message | Fix |
|---|---|
| *ANTHROPIC_API_KEY (or LLM_API_KEY) is required* | Add the key to `config/.env.secrets` and restart the container |
| The web app asks for an API key | Enter `AGENT_API_KEY` under *API key* in the sidebar |
| Committing from the web app fails with an identity error | Set `GIT_AUTHOR_*` / `GIT_COMMITTER_*` in `config/.env.secrets` and restart |
| A Rider chat behaves like old code | Start a **New Chat** |

More: [Quick start](https://github.com/bosbevk/louis-agent/blob/main/docs/QUICK_START_AGENT.md) ·
[Common errors](https://github.com/bosbevk/louis-agent/blob/main/docs/CLAUDE.md#common-errors)

---
Next: [[How It Works]]
