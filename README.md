# BloodBoard

BloodBoard is a local command-line tool for coordinating coding agents.
Give it a list of tasks, the files each task may change and what needs to
finish first. It suggests which tasks can run together and records who
took each one, what they submitted and what made it into the project.

In this example of the [offline view](docs/views-and-recovery.md#automatic-html-view),
one agent draws a coastline while another writes a guide. A third agent
needs the updated map to label the towns. Once the coordinator marks
the coastline done, that agent can edit the map while work on the guide
continues.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/board.png">
  <img src="docs/media/board.gif" width="960" alt="BloodBoard links the two edits to map.svg. Once the coastline is done, the town labels move from Waiting to Ready to In progress.">
</picture>

[Watch the silent walkthrough (20 seconds)](docs/media/board.gif?raw=true) · [See why the labels wait](docs/media/board.png)

One coordinator, human or agent, writes to the board and starts the agents.
BloodBoard can only spot overlaps in the work you describe. Each agent
reports its task ID, session, assignment number and patch or revision to
the coordinator. Keep the board in a trusted local folder outside your
repositories. Leave secrets and private conversations out of it.

When several tasks need one choice, [record a shared question](docs/decisions.md).
The board shows outstanding decisions and keeps earlier answers searchable.
Ask in whichever interface you already use.

## Try it

With Blood 0.0.30 and Clang 16+ installed, run these commands from the
checkout. The example uses invented tasks and a fresh temporary directory.

```sh
blood pkg fetch --frozen
blood build
./bboard --help
./bboard guide list
root=$(mktemp -d)

./bboard "$root" add A "Parse colors" parser
./bboard "$root" add B "Write examples" docs
./bboard "$root" add C "Check both" samples --scope palette --after A --after B
./bboard "$root" ready
./bboard "$root" next --limit 2
./bboard "$root" plan --limit 2
./bboard "$root" recommend --limit 2
./bboard "$root" summary
./bboard "$root" health --writers 2
./bboard "$root" changes --since 0
./bboard "$root" claim A fox
./bboard "$root" claim B owl
./bboard "$root" handoff A fox 1 briefs/colors
./bboard "$root" active

# Preserve fox's work before handing A to lynx. B continues independently.
./bboard "$root" replace A fox 1 lynx
# Expect a nonzero exit and a JSON refusal on stderr.
./bboard "$root" submit A fox 1 patch-old || ./bboard "$root" show A

./bboard "$root" submit A lynx 2 patch-blue
# After verifying the landing, record the evidence.
./bboard "$root" done A lynx 2 commit-blue
# C still needs B. Review and verify B before recording its landing.
./bboard "$root" ready
./bboard "$root" submit B owl 1 patch-guide
./bboard "$root" done B owl 1 commit-guide
# Record optional capability context (including on done cards) without advancing journal revision.
# Capability names use 1-64 ASCII letters, digits, dots, underscores or hyphens (no spaces).
./bboard "$root" context A --capability color-tools --evidence-level local --limitation "not tested under load"
./bboard "$root" show A
./bboard "$root" capabilities
./bboard "$root" ready
./bboard "$root" list
./bboard "$root" html > "$root/view.html"
./bboard "$root" markdown > "$root/view.md"
```

The default build writes `./bboard`. To install it into an existing directory
on your `PATH`, run `blood build -o "$HOME/.local/bin/bboard"`. The package
namespace remains `board`. For offline multi-step walkthroughs without the
repository, run `bboard guide list` or `bboard guide <topic>` (`--guide` is an
alias). Bare `guide` and `--guide` never read disk; to open a board directory
named `guide`, pass a path with a directory separator such as `./guide`
(`bboard ./guide add ...`, `bboard ./guide list`, `bboard ./guide mcp`).
Check [reader compatibility](docs/proposals.md#journal-compatibility) before recording questions, using `discover` or adding [tags](docs/workflow.md#filter-by-tag).

## Guides and references

| Task | Guide |
| --- | --- |
| Plan, recommend, claim, hand off, check `summary`/`health`/`changes`, or search `history` | [Coordinator workflow](docs/workflow.md) |
| Record ideas with `propose` or `discover --from`, promote or decline, and check journal compatibility | [Proposals and discovery](docs/proposals.md) |
| Plan across multiple leads and check optional trial-based estimates | [Reserve by lead](docs/reserve.md) |
| Enable automatic HTML snapshots, group cards by optional capability/evidence level, verify receipts, recover from interrupted writes, and protect privacy | [Views and journal recovery](docs/views-and-recovery.md) |
| Record optional local activity timelines and assignment trial forecasts/outcomes | [Activity and assignment trials](docs/activity-and-trials.md) |
| Expose one existing board over local stdio MCP (read-only by default; `--write` for a trusted coordinator on Linux) | [Local MCP tools](MCP.md) |
| Review the internal contract, file format, cutover plan, and parallel agent exercise | [Design and recovery](DESIGN.md) · [Parallel exercise](PARALLEL.md) |

[MIT license](LICENSE)
