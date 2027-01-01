---
name: bloodboard
description: Use when changing BloodBoard task ownership, shared decisions, journal replay, activity reports or snapshots.
---

# BloodBoard development

Verify the package pin and read the matching compiler skill per
[AGENTS.md](../../../AGENTS.md). Use invented tasks in a disposable folder.
Activity observations and views must never grant ownership.

For offline CLI options and multi-step workflows, start with `bboard --help`
and `bboard guide list` / `bboard guide <topic>` (`workflow`, `scopes`,
`recovery`, `trials`, `mcp`; alias `--guide`). Bare `guide` and `--guide` never
read disk; use `./guide` (or any path with a directory separator) to open a
board directory named `guide`. Keep CLI help, offline guides, docs, and MCP
tool metadata aligned with their shared definitions.

## Choose checks by risk

For prose or skill edits alone, follow [AGENTS.md](../../../AGENTS.md). For
code, name the failure first.

Check pure claim decisions and time accounting in the VM. Include indirect
callers when changing a report. Keep native checks for competing writes,
reopening a journal and publishing a snapshot.

Use the pinned release skill and `blood guide testing` for current syntax.
Inspect callers and preview selection with `blood test TARGET --list` when scope is unclear, widen
with `--all-reaching` for indirect callers, check executed counts and replay a
failing seed or token first. Record proof bounds and reachability. A sample or
inconclusive run is not a proof.

Use `--slowest` or phase profiling for slow runs. Reuse evidence only for
matching inputs, compiler, dependencies and assumptions. Give combined checks
one owner.

## Choose a useful example

Start with a coordinator decision a current command cannot answer.
Try the existing health, history or capability view on invented cards.
If it answers the question, cite the command and stop. For a change to
counts, check that a standing assignment can disappear from the reported
workload while still preventing an overlapping claim.

## Track a shared decision

Check `decisions` and `decision-history` before asking. Use one question
across related tasks and one presenter in the existing conversation.
Summarize choices, tradeoffs and a recommendation. Keep every field safe
for all board readers. Record an explicit answer only, including any
conditions. A named owner is a label. Check authority separately.
After a lost reply, check both lists before repeating anything. Reassess
linked work separately. See `bboard guide workflow` and
[shared decisions](../../../docs/decisions.md).
