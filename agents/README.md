# Reviewed agents

The agents Krama lists as reviewed: a web researcher, a library documentation researcher, a reviewer and a writer. Each has one directory for every backend (`<agent>/<backend>/config.json`), and a pack refers to one of them pinned to a commit, for example `https://github.com/kramahq/krama-packs.git@<commit>#agents/reviewer/a2a-claude`.

These files are generated from the agents' definitions in Krama (`apps/server/src/agents/shipped.ts`) and a test there checks they match, so change the definition and render again rather than editing a file here. Tools an agent carries are written into its `mcp` section from Krama's tool catalogue; no credential is stored, only the name of the variable it reads.
