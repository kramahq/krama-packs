# tech-debt

Fixes one security or dependency finding with the smallest safe change. Give it a CVE, an advisory, a scanner's report or the text of a ticket, and the Git repository it is about.

It needs no MCP servers and no API keys: the agents use the web search, the file tools and the terminal that come with Claude, and your own `git`.

## The team

`lead` is the orchestrator. It plans the work, calls the specialists one phase at a time and does not change code. The principle of the team is a small, safe change: the patch developer fixes only what the approved plan names and records anything else it notices without acting on it.

| Agent | Role | Writes |
|---|---|---|
| `lead` | Orchestrator | the plan of the run and its outcome |
| `security-architect` | Clones the repository, researches the finding on the web, checks whether this code is affected and proposes the smallest safe change | `tech-debt/plan.md` |
| `patch-developer` | Applies the approved plan on a branch, with no change in behaviour | a commit, `tech-debt/fix.patch`, `tech-debt/patch.md` |
| `reviewer` | Reviews the diff against the plan. Answers APPROVED or CHANGES REQUESTED | `tech-debt/review.md` |
| `qa` | Runs the tests and the audit, and confirms that the finding is gone | `tech-debt/test-results.md` |

Every agent runs on `a2a-claude` with `claude-haiku-5-5`.

## Start a run

```
krama run pack_tech-debt --param repository=https://github.com/you/your-app.git --input "CVE-2021-23337 in lodash. Fix only this finding." --watch
```

| Input | What it is |
|---|---|
| the request text | The finding, and any instructions |
| `repository` | The Git repository: an address, or a folder on the machine that runs the agents |
| `deliver` | `patch` (the default) leaves a commit and a patch file in the run's workspace. `pull-request` also pushes the branch and opens a pull request, after you approve it |

The run works on its own clone in `repo/`. Your folder is not changed.

## Where a person is asked

- After `research`: approve the change, the risks and what will not be fixed. No code changes before that.
- When an agent wants to run a command that is not on its list. Reading, cloning, `npm test` and local commits are on the list; installing packages, pushing and anything else is asked first. The lead answers for routine work inside the workspace and passes the rest to you.
- With `deliver=pull-request`: before the branch is pushed.
- When the same problem keeps coming back after loops, and when the budget is spent.

The decisions arrive in the Krama inbox (`krama inbox`, `krama decide`, or the web app).

## What it needs

- `a2a-claude`, installed, signed in and allowed by your Krama policy.
- `git`, and the tools your project needs to build and test, on the machine that runs the agents.
- For `deliver=pull-request`: `gh` or `glab`, signed in.

## Limits

- No agent merges.
- It does not read Jira, SonarQube, Black Duck or another scanner by itself. Paste the ticket or the report into the request, or add an MCP server in your own copy of the pack.
- The agents are on a small model so that testing is cheap. Change the `model` lines in your own copy for real work.
