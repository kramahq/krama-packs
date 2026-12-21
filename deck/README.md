# deck

Turns source files and a brief into a presentation: a briefing with the evidence, an outline you approve, then a self-contained HTML deck with speaker notes.

Version `0.1.0`, early alpha. This pack has not been run end to end against live agents yet.

## The team

`lead` is the orchestrator. It runs the making of one presentation and decides when it is good enough to show. It does not write or design itself.

All agents run on `a2a-claude`, currently on `claude-haiku-5-5`.

| Agent | Role | What it does |
|---|---|---|
| `lead` | Orchestrator | Plans the work, checks every number on a slide against the briefing, sends work back when it does not match |
| `researcher` | Researcher | Reads the attached files and sources and writes a briefing: three to seven points, each with its evidence, numbers exactly as the source gives them, and what the sources do not say. Written to `deck/briefing.md` |
| `writer` | Writer | Writes the outline (`deck/outline.md`), then the slides with speaker notes (`deck/slides.md`). Every figure keeps its source in the notes |
| `designer` | Designer | Builds the deck as one self-contained HTML file, `deck/deck.html` |

## How a run goes

1. The lead sets a plan with four phases, each depending on the one before: `research`, `outline`, `build` and `check`.
2. **research.** The researcher reads the request and the files and writes the briefing.
3. **outline.** The writer writes the storyline and the slide list. The lead then asks you to approve it or say what to change. If you ask for changes, the writer is called again with your words and you are asked again.
4. **build.** The writer writes the slides, then the designer builds the deck.
5. **check.** The lead reads the slides and the deck. Every number on a slide must match the briefing, every slide must make its point in its title, and the length and tone must match the request. If something is wrong the work goes back to the stage that made it. The platform caps the number of loops. If the same problem returns, the lead stops and asks you.

## Where a person is asked

- After the outline: approve the storyline and the slide list before the deck is built. The lead does not start `build` without it.
- When the same problem keeps coming back after loops, and when the budget is spent.

## What the deck is

One HTML file that opens in any browser with no network and no build step: all CSS and JavaScript inline, and no external fonts or images unless you attached them. One slide per screen, keyboard navigation (arrows and space), a visible slide number, a print style that puts one slide on each page, charts as inline SVG built from the exact numbers in the slides, and speaker notes shown with the `n` key and never on the slide itself. The designer checks contrast and that nothing overflows at 1280 by 720.

## What it asks for at install

- **MCP servers and network hosts.** None.
- **Secrets and variables.** None.
- **Backend.** `a2a-claude`, installed, signed in and allowed by your Krama policy.

## Inputs and outputs

**Input.** The request text and attached files (documents, spreadsheets, data). Optionally:

| Input | Type | Meaning |
|---|---|---|
| `audience` | text | Who the deck is for |
| `slides` | whole number, 1 to 60 | About how many slides |
| `tone` | text | For example: formal, plain, upbeat |

```
krama run pack_deck --input "Make a deck about our Q3 results" --attach q3-results.xlsx --attach notes.docx --param audience=board --param slides=8 --param tone=plain --watch
```

The file names are placeholders for your own files.

**Output.** `deck/deck.html` in the run's workspace, with the briefing (`deck/briefing.md`), the outline (`deck/outline.md`) and the slide text (`deck/slides.md`) beside it. The lead tells you where the deck is, how many slides it has, which numbers came from which source, and anything it could not support from the sources. The briefing, the outline and the deck are also kept as artifacts of the run.

## Limits

- The deck is only as good as the sources you attach. The researcher is told never to estimate or fill in a number, and the lead checks the numbers against the briefing, but nothing here replaces reading the deck before you present it.
- The designer works from text. It uses no images unless you attach them, and its charts are inline SVG.
- The agents are on a small model for now (see the repository README).
