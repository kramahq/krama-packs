# sdlc

Takes one Jira story from analysis to tested pull requests, with a person approving the requirements and the design.

Version `0.1.0`, early alpha. This pack has not been run end to end against live agents yet.

## The team

`lead` is the orchestrator. It plans the work, calls the specialists one phase at a time, judges what they bring back and keeps the Jira story's status and comments up to date. It does not write code or tests.

| Agent | Backend and model | Role | Reaches (MCP) |
|---|---|---|---|
| `lead` | `a2a-claude`, `claude-haiku-5-5` | Orchestrator | `mcp-atlassian` |
| `analyst` | `a2a-copilot`, `auto` | Refines the story into requirements with testable Given/When/Then acceptance criteria | `mcp-atlassian` |
| `architect` | `a2a-copilot`, `auto` | Designs the solution, writes the decision record, creates the implementation sub-tasks in Jira. It does not write code | `mcp-atlassian`, `bitbucket` |
| `developer` | `a2a-copilot`, `auto` | Implements one sub-task per call and opens a pull request. Also fixes review feedback and bugs | `mcp-atlassian`, `bitbucket` |
| `reviewer` | `a2a-copilot`, `auto` | Reviews the pull request and answers APPROVED or CHANGES REQUESTED | `mcp-atlassian`, `bitbucket` |
| `qa` | `a2a-copilot`, `auto` | Writes and runs tests against the acceptance criteria and files bugs as sub-tasks | `mcp-atlassian`, `bitbucket`, `playwright` |
| `code-reviewer` | `a2a-claude` | A read-only second opinion that the reviewer can ask for on large or risky changes | none |

`code-reviewer` is not in this repository. It is the wrapper's own `a2a-claude/agents/read-only-reviewer`, taken from [`a2a-wrapper`](https://github.com/shashikanth-gs/a2a-wrapper) at a pinned commit (see `krama-pack.yaml`). Update the pin on purpose, after reading what changed.

Each specialist has a playbook and skills in `agents/<agent>/memory/`.

## How a run goes

1. The lead sets a plan with up to five phases: `refinement` (analyst), `design` (architect), `development` (developer), `review` (reviewer) and `testing` (qa). It drops the ones the request does not need. Each phase depends on the one before it.
2. After each phase the lead records the outcome, moves the story through its Jira statuses (To Do, In Refinement, In Design, In Development, In Review, In QA, Done) and posts a short comment.
3. A review that answers CHANGES REQUESTED, or QA filing bugs, loops back to the developer. The platform caps the number of loops. If the same problem returns, the lead stops and asks a person.
4. The reviewer reviews all the pull requests together, and QA tests the whole change together.
5. The lead does not move the story to Done until every sub-task is Done, Skipped or Won't Do. It ends with a final comment on the story: the phases run, the sub-tasks done out of the total, anything skipped and the final status (Done, Halted or Partial).

## Where a person is asked

- After `refinement`: approve the requirements and the acceptance criteria before design starts.
- After `design`: approve the design and the list of sub-tasks before development starts.
- When an agent is blocked by a missing answer that the lead and the other agents cannot supply.
- When the lead is about to stop because repeated loops did not fix the problem, and when the budget is spent.

The decisions arrive in the Krama inbox (`krama inbox`, `krama decide`, or the web app).

## What it asks for at install

Krama lists each of these for you to allow before it installs the pack.

- **MCP servers.** `mcp-atlassian` (SSE) at `http://127.0.0.1:4300/servers/mcp-atlassian/sse`, `bitbucket` (HTTP) at `http://localhost:4104/mcp`, and `playwright`, which the qa agent starts as a process with `npx -y @playwright/mcp@latest`. Krama marks a server it starts as a process as higher risk.
- **Network hosts.** `127.0.0.1:4300` and `localhost:4104`. The pinned `code-reviewer` is fetched from `github.com` when the pack is previewed.
- **Secrets and variables.** None are declared and none are stored in the pack. The backends and the MCP servers read their own credentials.

The addresses are the ones the original Software Factory used. They are not services Krama provides: run an MCP gateway there, or edit the addresses in your own copy of the pack.

Backends: `a2a-claude` and `a2a-copilot` must be installed, signed in and allowed by your Krama policy.

## Inputs and outputs

**Input.** The request text: a Jira story key and any instructions.

```
krama run pack_sdlc --input "PROJ-123. Keep the change behind the existing feature flag." --watch
```

`PROJ-123` is a placeholder for a story in your Jira. Use `krama inbox` to see what is waiting for you, and `krama decide <decisionId> <optionId>` to answer.

**Output.** The work happens in your systems: the story's status and comments, the sub-tasks the architect creates, the pull requests the developer opens, and the bug sub-tasks QA files. The lead keeps the phase results as artifacts of the run, and ends with the final comment on the story.

## Limits

- The Jira statuses above must exist in your workflow, and the lead moves the story through them.
- No agent merges the pull requests. The reviewer is told not to merge, and the pack has no devops agent, so a person merges.
- The Copilot agents use `auto`: Copilot picks a model from your plan. The other agents are on small models for now (see the repository README).
- A sub-task meant for someone who is not on this team cannot be done: the lead moves it to Skipped or Won't Do with a comment.

## Differences from the original Software Factory

The phases, gates and loop rules that the engine used to hold are now the lead's prompt. The devops, documenter and clarifier agents are not included yet. The specialists no longer use a `store_artifact` tool (they return their deliverable and the lead keeps it) and the memory and terminal MCP servers are dropped: the backends have their own file and shell tools in the workspace.
