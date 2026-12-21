# Contributing to krama-packs

This file covers what is specific to packs. For everything else (picking a task, branches, Conventional Commits, the DCO sign-off with `git commit -s`, the code of conduct) follow the [organisation's contributing guide](https://github.com/kramahq/.github/blob/main/CONTRIBUTING.md).

Krama is in early alpha, and so is this repository. If you are unsure whether a pack belongs here, open a [pack request](https://github.com/kramahq/krama-packs/issues/new/choose) first.

## What goes where

| Path | What it is | How it changes |
|---|---|---|
| `<pack>/` | A pack: a top-level folder with a `krama-pack.yaml` | A pull request here |
| `agents/<id>/<backend>/config.json` | A reviewed agent, one config for each backend | Generated from Krama's definitions. Do not edit by hand (see below) |

A pack is any top-level folder that holds a `krama-pack.yaml`. There is no index to update.

## Add a pack

1. Create a top-level folder named after the pack. The `name` in the pack file uses lowercase letters, digits and hyphens, and the `version` is a semantic version such as `0.1.0`.
2. Write `krama-pack.yaml`: a `description`, the `orchestrator`, and the agents with their configuration. The orchestrator's prompt is where the method lives. Say in it where a person decides, with a `request_decision`.
3. Put what an agent's config points at in `<pack>/agents/<agent>/`: its instructions and skills. Paths in the pack file are relative to the pack folder.
4. Write `<pack>/README.md` (see below).
5. Run `krama pack validate` on it (see below) and fix every error.
6. Open a pull request. Say what the pack is for, who would use it, and what it needs from the machine and the network.

## Rules for packs

- **No credentials.** A pack holds no password, token or key, and no value that looks like one. A secret an agent needs is a name that a person binds when installing (an environment variable name or a reference), never the value.
- **Say what it asks for.** Every MCP server, network host and process an agent starts is shown to the person who installs the pack. Keep the list as short as the work allows, prefer a remote server to one started as a process, and describe each one in the README.
- **Pin what you take from elsewhere.** An agent taken from another repository is written with `url`, `ref` and `path`, and `ref` should be a full commit, not a branch or a tag, so that what runs never changes under you. Say in the README where it comes from. Update the pin on purpose, after reading what changed. A reviewed agent from this repository is pinned the same way: `https://github.com/kramahq/krama-packs.git@<commit>#agents/<id>/<backend>`.
- **Name the backend and the model on purpose.** A pack names the backend each agent runs on (`a2a-claude`, `a2a-codex`, `a2a-copilot`, `a2a-opencode`, `a2a-antigravity`). Say in the README which backends must be installed.
- **Keep the method in the prompt.** Phases, gates and loop rules are the orchestrator's prompt. Nothing about them is built into Krama, so do not describe in the README a gate that the prompt does not ask for.
- **Third-party material.** If a pack is based on someone else's work, say whose, which version and under what licence, and make sure the licence allows you to include it here.
- **Do not change behaviour in a documentation change.** A pull request that fixes wording should not also change a prompt, an address or a pin.

## Check a pack

`krama pack validate` checks the agent graph, each agent's configuration, files, secrets and variables against the backends Krama knows. See the [command line reference](https://github.com/kramahq/krama-docs/blob/main/docs/guides/cli.md) for how to run Krama from a checkout.

```
krama pack validate <pack>           # one pack
krama pack validate .                # every pack in the repository
krama pack validate . --online       # also fetch the agents taken from other repositories, at their pinned commits
```

It exits 0 when every pack is valid. A warning is not a failure, but read it.

The `validate` workflow in `.github/workflows/validate.yml` runs `pack validate . --online`. It is skipped unless the repository variable `CI_ENABLED` is `true` or someone starts it by hand, so run the command yourself before you open a pull request and paste the result.

## The pack README

Every pack has a `README.md`. Take each fact from the pack's own files, and leave out what you cannot verify. It covers:

- what the pack does, and the version and status;
- the team: each agent, its backend, its role, and the MCP servers it reaches;
- how a run goes, and the gates where a person is asked;
- what it asks for at install: network hosts, MCP servers, processes, secrets and variables;
- inputs and outputs, with an example of starting a run (`krama run pack_<name> --input "..."`);
- limits, including what is not included and what has not been tested.

## The reviewed agents

`agents/<id>/<backend>/config.json` holds the reviewed agents: a web researcher, a library documentation researcher, a reviewer and a writer, each with one config for every backend. They are generated from the agents' definitions in [krama](https://github.com/kramahq/krama) (`apps/server/src/agents/shipped.ts`), and a test there checks that the files match. To change one, change the definition in the krama repository, render it into a checkout of this repository, and open a pull request here with the result:

```
KRAMA_AGENTS_DIR=../krama-packs KRAMA_AGENTS_WRITE=1 pnpm --filter @kramahq/server test agent-catalogue
```

Do not edit a file under `agents/` by hand: the next render overwrites it, and the check in krama fails if they differ. A tool an agent carries is written into its `mcp` section from Krama's tool catalogue, and only the name of the variable it reads is written, never a credential. A new reviewed agent is a change to Krama first.

## Review and release

Pull requests are reviewed by the code owners listed in `CODEOWNERS`. Merging here does not change what a Krama server offers: a Krama release (or an operator who sets `KRAMA_OFFICIAL_SOURCE_SHA`) moves the pin to a commit that has your change. See [The official source and pinning](README.md#the-official-source-and-pinning).
