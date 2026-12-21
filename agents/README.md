# Reviewed agents

The agents Krama lists as reviewed: a web researcher, a library documentation researcher, a reviewer and a writer. Each has one directory for every backend (`<agent>/<backend>/config.json`), and a pack refers to one of them pinned to a commit, for example `https://github.com/kramahq/krama-packs.git@<commit>#agents/reviewer/a2a-claude`.

| Agent | What it does | Tools it carries |
|---|---|---|
| `web-researcher` | Researches a question on the web and reports what it found, with its sources | `web-search`: the Brave Search MCP server (`@brave/brave-search-mcp-server@2.2.0`, started with `npx`), which reads the variable `BRAVE_API_KEY` |
| `docs-researcher` | Answers questions about a code library from its current documentation, with an example | `library-docs-hosted`: the Context7 hosted MCP server at `https://mcp.context7.com/mcp` |
| `reviewer` | Reviews a piece of work against what was asked and says what must change. It judges; it does not rewrite | none |
| `writer` | Writes a clear draft from the material it is given, for the reader it is told about | none |

The backends are `a2a-antigravity`, `a2a-claude`, `a2a-codex`, `a2a-copilot` and `a2a-opencode`. The model each config sets: `claude-opus-5-5` for `a2a-claude`, `gpt-5-codex` for `a2a-codex`, `gpt-4.1` for `a2a-copilot` and `gemini-3` for `a2a-antigravity`. The `a2a-opencode` configs set no model.

These files are generated from the agents' definitions in Krama (`apps/server/src/agents/shipped.ts`) and a test there checks they match, so change the definition and render again rather than editing a file here. Tools an agent carries are written into its `mcp` section from Krama's tool catalogue; no credential is stored, only the name of the variable it reads. See [CONTRIBUTING.md](../CONTRIBUTING.md).
