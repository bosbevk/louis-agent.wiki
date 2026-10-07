Two agents, one microservice, ten bugs. An **orchestrator** watches the service's errors, decides with a **runbook** per
API method what each one needs, has **louis-agent** fix the fixable ones — one branch and one commit each, never pushed
— and then checks every fix itself. You review and merge the branches in the web app. Everything runs in Docker.

![Merging the ten fix branches in the web app](https://raw.githubusercontent.com/bosbevk/louis-agent/main/samples/sample-output/merge_10_fix_branches.gif)

## Run it

```powershell
.\samples\run-demo.ps1            # a clean run, about 15 minutes
.\samples\run-demo.ps1 -Resume    # continue after a cut-short run (e.g. a usage limit)
```

Then open **http://127.0.0.1:5081** → **Branches**, review each fix and merge it. Needs Docker Desktop and an Anthropic
API key.

## What happens

| Step | Who | What |
|---|---|---|
| 1 | the demo service | Production traffic logs 13 exceptions |
| 2 | orchestrator | Reads each error and the runbook for its method: *expected*, *auto-fixable* or *escalate* |
| 3 | louis-agent | For each auto-fixable error: a branch from `main`, the smallest fix, a regression test, build, test, commit — then reports the result |
| 4 | orchestrator | Checks the claim: the commit in git, the failing request replayed (now `200`), the whole test suite |
| 5 | you | Review and merge the branches in the web app |

**A clean run:** 10 fixed, 2 ignored (a correctly rejected duplicate refund, a 404), 1 escalated (a crash in payments
code — the runbook says agents never touch payments). All ten branches merged without conflicts; 34/34 tests passed.

Every message between the two agents is written to one Markdown file — see the
[sample output](https://github.com/bosbevk/louis-agent/blob/main/samples/sample-output/README.md) for a real run's full
conversation, logs and branches.

## Runbooks

A runbook is the orchestrator's instruction sheet for one API method: what it does, which exceptions are normal, which
are bugs an agent may fix (and what *correct* means), and who to call otherwise. People set the policy in plain text;
the agents carry it out. Read [Runbooks](https://github.com/bosbevk/louis-agent/blob/main/docs/RUNBOOKS.md).

## Read more

[Demo README](https://github.com/bosbevk/louis-agent/blob/main/samples/README.md) ·
[Agent to agent](https://github.com/bosbevk/louis-agent/blob/main/docs/AGENT_COMMUNICATION.md#agent-to-agent-the-orchestrator-and-louis-agent) ·
[Orchestrator design](https://github.com/bosbevk/louis-agent/blob/main/docs/specs/ORCHESTRATOR_DESIGN.md)

---
Previous: [[How It Works]] · Next: [[Documentation]]
