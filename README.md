# krama-packs

First-party packs for [Krama](https://github.com/kramahq/krama): versioned agent teams you install from git. This repository also holds the reviewed agents that Krama lists as its official source.

## What a pack is

A pack is a folder with a `krama-pack.yaml`. The file names one **orchestrator** and the agents it can call, and says which agent may call which. Each agent is one of the coding agents you already have (Claude Code, Codex, GitHub Copilot, OpenCode or Antigravity), reached through its [a2a-wrapper](https://github.com/shashikanth-gs/a2a-wrapper) backend. How the team works, including its phases and the points where a person decides, is written in the orchestrator's prompt. Nothing about phases or gates is built into Krama.

A pack is installed from git at a ref you choose, so it is pinned to one commit. Krama shows what the pack asks for (network hosts, MCP servers, secrets, scripts) before it installs anything, and installs only what you allow.

> **Status: early alpha** (every pack is `0.1.0`). The packs validate against Krama's real backends and install from git. They have not been run end to end against live agents yet. Expect rough edges, and tell us about them in the [issues](https://github.com/kramahq/krama-packs/issues).

## The packs

| Pack | What it does | Team |
|---|---|---|
| [`sdlc`](sdlc) | Takes a Jira story through analysis, design, development, review and testing. A person approves the requirements and the design. | `lead`, analyst, architect, developer, reviewer, qa, and a read-only second reviewer taken from the a2a-wrapper repository |
| [`tech-debt`](tech-debt) | Fixes a security or dependency finding with the smallest safe change. A person approves the plan before any code changes. | `lead`, security-architect, patch-developer, reviewer, qa |
| [`ai-dlc`](ai-dlc) | The AI-Driven Development Life Cycle (Ideation, Inception, Construction, Operation) with a person validating at each gate. | `lead`, 11 domain agents and 2 reviewers |
| [`aws-aidlc`](aws-aidlc) | An independent rendering of the AI-DLC that AWS publishes (AI-DLC Workflows 2): workflow profiles pick the stages, and a person approves every stage. Not affiliated with AWS. | `conductor`, 11 domain agents, 2 reviewers and a composer |
| [`deck`](deck) | Turns source files and a brief into a presentation: a briefing, an outline you approve, then a self-contained HTML deck. | `lead`, researcher, writer, designer |

Each pack folder has its own README with its team, its gates, what it asks for at install, and its limits.

## Install a pack

You need Krama running. The guide is [Getting started](https://github.com/kramahq/krama-docs/blob/main/docs/guides/getting-started.md). In short:

```
npx kramahq serve
```

To run from a checkout of [krama](https://github.com/kramahq/krama) instead, for example to change Krama:

```
pnpm install && pnpm build
node apps/cli/dist/main.js serve
```

Then, in the web app, open **Packs**. The packs in this repository are listed there as _Official_. To install one yourself (or from a fork), choose **Add pack** and enter:

- the repository: `https://github.com/kramahq/krama-packs.git`
- a ref: a tag, or a full commit to pin
- the directory of the pack, for example `sdlc`

Choose **Preview**, read the permissions the pack asks for, allow each one, and choose **Install**. See [Manage packs and agents from Git](https://github.com/kramahq/krama-docs/blob/main/docs/guides/git-library.md).

To try a pack from a local clone of this repository without installing it, start the server with `--pack`:

```
git clone https://github.com/kramahq/krama-packs.git
node apps/cli/dist/main.js serve --pack ../krama-packs/deck
```

Start a run. A pack's id is `pack_` followed by its name:

```
node apps/cli/dist/main.js run pack_deck --input "Make a five slide deck about our Q3 results" --attach q3.xlsx --param audience=board --watch
node apps/cli/dist/main.js inbox
```

When a run needs a person, it creates a decision in the inbox. `krama decide` (or the web app) answers it. The [command line reference](https://github.com/kramahq/krama-docs/blob/main/docs/guides/cli.md) lists every command.

## What the packs need

| Pack | Backends | MCP servers it reaches | Inputs |
|---|---|---|---|
| `sdlc` | `a2a-claude` for the lead and the second reviewer, `a2a-copilot` for the specialists | `mcp-atlassian` and `bitbucket` for the team, and `playwright` for qa (started with `npx`) | the request text: a Jira story key and any instructions |
| `tech-debt` | `a2a-claude` for the lead, `a2a-copilot` for the specialists | `mcp-atlassian` and `bitbucket`; `sonar`, `blackduck` and `artifactory-maven` for the security architect; `sonar` also for the patch developer | the request text: a ticket key and any instructions |
| `ai-dlc` | `a2a-claude` throughout | none | the request text: the intent |
| `aws-aidlc` | `a2a-claude` throughout | none | the request text: the intent, and optionally `scope`, `collaborators`, `review`, `summary` and `checkpoints` |
| `deck` | `a2a-claude` throughout | none | the request text, attached files, and optionally `audience`, `slides` and `tone` |

- **Backends.** A backend must be installed on the machine that runs the agents, signed in, and allowed by your Krama policy.
- **MCP gateway (`sdlc`, `tech-debt`).** Jira, SonarQube, Black Duck and Artifactory are reached through an MCP gateway at `http://127.0.0.1:4300/servers/<name>/sse` (names `mcp-atlassian`, `sonarqube`, `blackduck`, `artifactory-maven`), and Bitbucket at `http://localhost:4104/mcp`. These addresses are written in the pack files and are shown as network permissions when you install. They are not services Krama provides: you run them, or you change the addresses in your own copy of the pack.
- **Playwright (`sdlc`).** The qa agent starts `npx -y @playwright/mcp@latest` as a process. Krama marks a server it starts as a process as higher risk in the install review, so read it before you allow it.
- **Secrets.** The packs declare no secrets and store no credential. The backends read their own sign-in from your environment, and the MCP servers handle their own credentials.
- **Models.** For now every agent in these packs is set to a small model (Haiku) so that testing is cheap: the orchestrators and the `ai-dlc`, `aws-aidlc` and `deck` agents use `claude-haiku-5-5`, and the `sdlc` and `tech-debt` specialists use `claude-haiku-4.5` on `a2a-copilot`. Change the `model` lines in your own copy for real work, or revert commit `c3a34bc` to restore the earlier settings.

## The official source and pinning

Krama refers to this repository as its **official source**. The packs here and the reviewed agents under [`agents/`](agents) are what a Krama server lists as _Official_, pinned to one commit of this repository.

- A pack is any top-level directory that holds a `krama-pack.yaml`. There is no index file to keep up to date.
- The pin is a full commit SHA. A branch or a tag is refused for the official source, so an update is always a person moving the pin. A new pack here appears in Krama once a release (or an operator, with `KRAMA_OFFICIAL_SOURCE_SHA`) moves the pin to a commit that has it.
- Krama only reads this repository. It refuses to write to it. Changes come through reviewed pull requests.
- To run your own set, fork this repository and start Krama with `KRAMA_OFFICIAL_SOURCE=<your fork>` and `KRAMA_OFFICIAL_SOURCE_SHA=<commit>`. Setting `KRAMA_OFFICIAL_SOURCE=off` shows no official packs and fetches nothing.
- An agent that a pack takes from another repository is pinned to a commit in the pack file, as `url`, `ref` and `path`. Update the pin on purpose, after reading what changed.

## Check a pack

`krama pack validate` checks the agent graph, each agent's configuration, files, secrets and variables against the backends Krama knows. It exits 0 when every pack is valid.

```
krama pack validate .            # every pack in this repository
krama pack validate sdlc         # one pack
krama pack validate . --online   # also fetch the agents taken from other repositories, at their pinned commits
```

The repository's `validate` workflow runs `pack validate . --online`.

## Layout

```
agents/<id>/<backend>/config.json   the reviewed agents, one config for each backend
<pack>/
  krama-pack.yaml                   the pack: orchestrator, agents, who may call whom
  agents/<agent>/...                the instructions and skills an agent's config points at
  README.md
```

## Contributing

A new pack is a top-level folder with a `krama-pack.yaml` and a README. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the rules that apply to packs, and the [organisation's guide](https://github.com/kramahq/.github/blob/main/CONTRIBUTING.md) for commits, sign-off and conduct. To suggest a pack without writing it, open a pack request.

Licensed under [Apache-2.0](LICENSE).
