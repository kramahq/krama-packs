# tech-debt

Fixes one security or dependency finding raised as a Jira ticket, with the smallest safe change.

Version `0.1.0`, early alpha. This pack has not been run end to end against live agents yet.

## The team

`lead` is the orchestrator. It plans the work, calls the specialists one phase at a time and keeps the ticket's status and comments up to date. It does not change code. The principle of the team is a small, safe change: the patch developer fixes only what it is assigned and records anything else it notices without acting on it, and the lead holds every agent to that.

| Agent | Backend and model | Role | Reaches (MCP) |
|---|---|---|---|
| `lead` | `a2a-claude`, `claude-haiku-5-5` | Orchestrator | `mcp-atlassian` |
| `security-architect` | `a2a-copilot`, `claude-haiku-4.5` | Researches the vulnerability or finding, checks whether the upgrade is safe for this code, and creates the remediation sub-tasks in Jira | `mcp-atlassian`, `bitbucket`, `sonar`, `blackduck`, `artifactory-maven` |
| `patch-developer` | `a2a-copilot`, `claude-haiku-4.5` | Applies one sub-task: a dependency upgrade or a security patch with no change in behaviour. Opens a pull request. Logs anything else it sees without acting on it | `mcp-atlassian`, `bitbucket`, `sonar` |
| `reviewer` | `a2a-copilot`, `claude-haiku-4.5` | Reviews the pull request for correctness and for anything beyond the assigned fix. Answers APPROVED or CHANGES REQUESTED | `mcp-atlassian`, `bitbucket` |
| `qa` | `a2a-copilot`, `claude-haiku-4.5` | Checks the fix did not break anything and that the finding is gone. Files bugs | `mcp-atlassian`, `bitbucket` |

Each specialist has a playbook in `agents/<agent>/memory/`, and the reviewer and qa also have skills there.

## How a run goes

1. The lead sets a plan with four phases, each depending on the one before: `research` (security-architect), `patch` (patch-developer), `review` (reviewer) and `testing` (qa).
2. After `research`, the lead asks a person to approve the plan. Nothing changes in code before that.
3. The patch developer gets one sub-task at a time. A change beyond the assigned fix is a reason for the reviewer to send the work back, even if the code is correct.
4. A review that answers CHANGES REQUESTED, a regression found by QA, or a finding that is still reported loops back to `patch`. The platform caps the number of loops. If the same problem returns, the lead stops and asks a person.
5. The lead moves the ticket through its statuses as each phase starts and ends, and does not mark it Done until every sub-task is Done, Skipped or Won't Do. It ends with a final comment: the phases run, the sub-tasks done out of the total, anything found but not fixed, and the final status.

## Where a person is asked

- After `research`: approve the findings, the upgrade or patch proposed for each one, the compatibility risks and the sub-tasks that will be created. If the research finds the upgrade is not safe, the lead says so and offers alternatives instead of starting `patch`.
- When the same problem keeps coming back after loops, and when the budget is spent.

The decisions arrive in the Krama inbox (`krama inbox`, `krama decide`, or the web app).

## What it asks for at install

Krama lists each of these for you to allow before it installs the pack.

- **MCP servers.** All are reached over the network, none is started as a process by the pack:
  - `mcp-atlassian` (SSE) at `http://127.0.0.1:4300/servers/mcp-atlassian/sse`
  - `sonar` (SSE) at `http://127.0.0.1:4300/servers/sonarqube/sse`
  - `blackduck` (SSE) at `http://127.0.0.1:4300/servers/blackduck/sse`
  - `artifactory-maven` (SSE) at `http://127.0.0.1:4300/servers/artifactory-maven/sse`
  - `bitbucket` (HTTP) at `http://localhost:4104/mcp`
- **Network hosts.** `127.0.0.1:4300` and `localhost:4104`.
- **Secrets and variables.** None are declared and none are stored in the pack. The backends and the MCP servers read their own credentials.

The addresses are the ones the original Tech Debt Terminator used. They are not services Krama provides: run an MCP gateway there, or edit the addresses in your own copy of the pack.

Backends: `a2a-claude` and `a2a-copilot` must be installed, signed in and allowed by your Krama policy.

## Inputs and outputs

**Input.** The request text: the ticket key and any instructions.

```
krama run pack_tech-debt --input "SEC-456. Fix the finding; do not touch unrelated dependencies." --watch
```

`SEC-456` is a placeholder for a ticket in your Jira.

**Output.** The work happens in your systems: the ticket's status and comments, the remediation sub-tasks, the pull requests the patch developer opens, and any bug sub-tasks QA files. The lead keeps the phase results as artifacts of the run and ends with the final comment on the ticket.

## Limits

- No agent merges the pull requests.
- The Tavily web-search server that the original security architect used is not included: it needs an API key, which a pack must not carry. The security architect's playbook still mentions Tavily, so add a search server and a secret binding in your own copy if you want it.
- The `qa` agent's prompt mentions Playwright tools, but this pack does not give `qa` a Playwright server. It has the backend's own file and shell tools.
- All agents are on small models for now (see the repository README).
- The security architect and patch developer playbooks are one long document each, as they were originally, minus the parts about the old runtime's messaging.
