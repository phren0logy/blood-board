# BloodBoard

One coordinator assigns tasks to parallel coding agents and records what
landed. Keep the board in a trusted local folder outside your repositories.
Only the coordinator writes. Agents report their task ID, session, assignment
number and patch or revision to that coordinator.

## Try it

With Blood 0.0.28 and Clang 16+ installed, run these commands from the
checkout. The example uses invented tasks and a fresh temporary directory.

```sh
blood pkg fetch --frozen
blood build
./bboard --help
root=$(mktemp -d)

./bboard "$root" add A "Parse colors" parser
./bboard "$root" add B "Write examples" docs
./bboard "$root" add C "Check both" samples --scope palette --after A --after B
./bboard "$root" ready
./bboard "$root" next --limit 2
./bboard "$root" plan --limit 2
./bboard "$root" recommend --limit 2
./bboard "$root" summary
./bboard "$root" health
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
./bboard "$root" ready
./bboard "$root" list
./bboard "$root" html > "$root/view.html"
./bboard "$root" markdown > "$root/view.md"
```

The default build writes `./bboard`. To install it into an existing directory
on your PATH, use `blood build -o "$HOME/.local/bin/bboard"`. The package
namespace remains `board`. Existing folders need no migration.

## Optional local MCP

Start `./bboard "$root" mcp` for read-only planning on one existing board.
Only a trusted coordinator should start `./bboard "$root" mcp --write`
to enable decisions on Linux. The adapter uses stdin and stdout and
exits at EOF. See [tools, privacy and operating limits](MCP.md) before
giving a client access.

## Review proposals

Use `propose` for an idea that still needs a decision. It takes the same
title, scopes and prerequisites as `add`. On a fresh board, try this sequence.

```sh
ideas=$(mktemp -d)
./bboard "$ideas" add A "Mix ink" inks
./bboard "$ideas" propose B "Print a kite" paper --scope press --after A
./bboard "$ideas" discover D "Trim kite tail" ribbon --from B --after A
./bboard "$ideas" propose C "Fold a boat" paper
./bboard "$ideas" proposals
./bboard "$ideas" promote B "Use the new ink" --if-revision 4
./bboard "$ideas" promote D "Cut ribbon cleanly" --if-revision 5
./bboard "$ideas" proposals
./bboard "$ideas" decline C "Save paper for the kite" --if-revision 6
./bboard "$ideas" changes --since 0
./bboard "$ideas" summary
```

`proposals` returns JSON with the board `revision` and pending `tasks` in
creation order. Use `discover ID TITLE SCOPE --from EXISTING_ID` (with
optional `--scope LABEL` and `--after ID`) when existing work uncovers a
follow-up idea. `--from` records durable `origin` provenance distinct from
`--after` prerequisites, refuses unknown IDs, and stays attached through
`proposals`, `promote`, `show`, `history`, snapshots, replay and `changes`.
Both `promote` and `decline` require a nonblank reason and the current revision.
After any change, read the queue again before deciding. A stale or repeated
decision fails without a write. The reason stays in the journal and appears
in `note` until a claim clears it.

Promotion moves the same ID to Ready with its original creation order,
scopes and prerequisites. B must still wait for A to land and for both
labels to be free. Only a successful claim assigns work. A decline is final
and keeps the ID reserved. Neither pending nor declined ideas hold scopes,
appear in `active`, `list`, `ready`, `next`, `plan` or `history`, or qualify
as prerequisites. Promote an idea before using its ID with `--after`.

`summary` includes all IDs in `counts.total` and counts `proposed` and
`declined` separately from `done`. Use `show ID` to inspect a decision.
HTML and Markdown show Proposals and Declined sections when populated.
Use this version for all readers and writers before recording proposals.
Older versions cannot replay the new actions.

## Coordinator workflow

* Use `add ID TITLE SCOPE` with optional, repeatable `--scope LABEL` and
  `--after ID` pairs. Each prerequisite must already be a task. The board
  fixes these links at creation, so they cannot form a cycle. Duplicate
  labels or duplicate prerequisites within a task are refused.
* `ready` and the snapshots probe the same decision as bare `claim`. A task
  in the ready lane waits until every prerequisite is done and every
  requested label is free. A claim reserves all labels together. Working,
  blocked and review tasks keep them until `done`.
* Compare the JSON `scopes` and `prerequisites` arrays for exact values.
  `scope` is for display. A quoted label like `"red, blue"` stays one
  label. Give overlapping paths or shared interfaces a common label,
  even across checkouts. Verify the actual landing before recording it.
* `next --limit N` returns a JSON array of up to N original tasks. Use a
  positive unsigned decimal integer. In creation order, each eligible task
  reserves its exact labels for the rest of this query. The result is
  maximal up to the limit. An older task can exclude several newer ones.
  No assignments are saved. Claim each task before launching work.
* `plan --limit N` adds an advisory overlap check. JSON includes the
  revision, selected IDs in creation order and skipped IDs with the first
  reason encountered before filling N slots. Working, blocked, review and
  tasks already selected in this plan reserve labels for this calculation. A literal
  `paint` conflicts with `paint/red`, while `paint/red`, `paint/redder`
  and `paint/blue` can run together. Paths are never normalized. Use the
  same `contract:ink` label for shared interfaces. Labels starting with
  `contract:` match exactly, even with slashes. The query takes no lock
  and saves nothing.
  To plan from a shortlist, run `bboard DIRECTORY plan --limit 2 --only B --only A`.
  Only listed tasks can be selected or skipped. Creation order still wins,
  repeated IDs count once, and unknown IDs fail the query. Held scopes
  and prerequisites still count across the whole board.
  To check a minimum of N, run `plan --limit N` and compare the length of
  `selected` with N. For example, three IDs from `plan --limit 3` meet a
  three-worker target. Fewer IDs mean this greedy plan fell short. Its
  size is a lower bound on the maximum because an older `paint` task can
  exclude both `paint/red` and `paint/blue`. No setting is saved.
* `recommend [--limit N] [--only ID]...` applies the same prerequisite,
  held-scope and slash-overlap checks as `plan`, ranking independent
  claimable tasks by how many direct `ready` dependents completing each task
  would actually make claimable right now. Creation order breaks ties. JSON
  includes `revision`, `selected`, `picks` (with `frees_count`, `frees` and
  `reason`) and `blocked` alternatives.
* Use `bboard DIRECTORY claim ID SESSION --if-revision N` to enforce the
  plan's overlap rules against working, blocked and review tasks. Pass the
  unsigned decimal board `revision` from the plan. For example, if the
  plan at revision 6 selects A, run `bboard DIRECTORY claim A fox --if-revision 6`.
  Any intervening change, even to another task, makes that revision stale.
  Rerun the plan before each claim, including after a successful claim.
  A refusal saves nothing. Success records an ordinary claim and advances
  the revision once. Bare `claim ID SESSION` keeps exact label matching.
  Both forms require a ready task with completed prerequisites.
* `summary` returns the revision, counts (including total and done), and
  five disjoint groups. `ready`, `active` (working only) and `review` list IDs.
  `waiting` gives each ID and the first claim refusal. `blocked` gives each
  ID and its recorded reason. Inspect review submissions with `show ID`.
  Use `active` for private recovery, including session, assignment and handoff.
  HTML and `summary` also show how many individually claimable tasks
  (`counts.ready`) fit together in the full plan (`counts.compatible`).
  The remaining ready tasks overlap a held scope (`counts.occupied`) or
  an earlier plan selection (`counts.conflicting`), checking held scopes first.
  In a plan refusal, "proposed task" refers to that earlier selection.
  See `plan` for the IDs and reasons. Unfinished prerequisites and exact
  scope holds already appear in `waiting` and are excluded from ready.
  The snapshot and JSON `alert` warn at zero or one compatible choice.
  Otherwise `alert` is empty.
* `health` returns read-only JSON explaining whether claimable work is
  available, separating `unclaimed_choices` (`independent_choices` and
  `conflicting_choices`) from `ready` tasks in `blocked_prerequisites` and
  `blocked_scopes`, alongside `pending_proposals`, `outstanding_review`,
  `missing_handoffs` and `claims_needing_attention`. `observability` marks
  `worker_capacity` and `agent_liveness` as `unknown` without inventing live
  agent telemetry.
* `changes --since REVISION` returns a read-only ordered journal delta after
  `REVISION` with `since`, the current `revision` cursor and compact transition
  entries (`revision`, `id`, `action`, `from_lane`, `lane`, `session`,
  `assignment` and `origin` when present). Use `0` for the full journal or the
  current revision for an empty check; future or malformed revisions fail.
* `active` returns all unfinished tasks as a JSON array. `list` summarizes
  them for people. `show ID` returns one task and `json` includes the
  revision and all tasks, including completed work.
* Each successful change prints the saved task as JSON. Use the session
  and assignment from the latest claim or replacement. Use `block` and
  `resume` to pause work, or `return` to request a correction in review.
* Use `handoff ID SESSION N REFERENCE` while working, blocked or in review.
  Supply a nonblank, single-line label or path of up to 256 bytes. The board
  stores it verbatim without opening it. Read `handoff` in `active` or
  `show ID` before replacing a session. Replacement clears the field.
  Earlier references remain in the local journal, so keep credentials and
  brief contents out of references.
* On failure, read `error` and `next` on stderr. If a reply is lost or a
  write is uncertain, inspect the board and decision records before retrying.

Keep one writable folder and avoid
live synchronized copies. Session IDs are labels. Anyone with write access
can alter the files. Keep secrets and private conversations out of the board.

## Reserve by lead

Run one read-only query for all leads. For example, on a fresh folder
with the following invented tasks, the first lead meets its target,
the second waits for the parent scope and a prerequisite, and the
third has no candidates. The fourth competes with the first for wax.

```sh
./bboard "$demo" add oak Tree wood
./bboard "$demo" claim oak jay
./bboard "$demo" add bark Bark wood/bark
./bboard "$demo" add leaf Leaf green --after oak
./bboard "$demo" add ink Ink paint
./bboard "$demo" add wax Wax seal
./bboard "$demo" reserve \
  --lead sun 2 available --only ink --only wax \
  --lead rain 2 available --only bark --only leaf \
  --lead mist 1 available --empty \
  --lead moon 1 available --only wax
```

Each unique lead name uses the task ID grammar. Give a positive target
and either `available` or `held`. A held lead selects nothing until the
caller clears that hold in a new query. Supply `--empty` or repeat
`--only ID` within each group. Duplicate IDs count once per group.
Unknown candidate or sample IDs reject the entire query.

The top-level journal revision applies to every group. Each runs the
same greedy scan as `plan` across its full list, even beyond the target.
Shortfall counts missing choices down to zero. Blockers include the
first plan refusal per skipped ready task and the lane of excluded
tasks, including pending proposals. Check again after resolving a
blocker. Other blockers may remain. Competition lists pairs of selected
IDs that are identical or have overlapping scopes across leads. Do not
sum independent plans. No choice grants ownership or saves a hold.

### Optional estimates

Repeat `--sample ID` inside a group only for completed tasks you judge
comparable to **all** its choices. The board has no launch predictions
for unassigned work and cannot verify that judgment. The query reads
the optional trial file only when requested. Its measurements are a
separate snapshot, outside the journal revision. Missing evidence leaves
the estimate unknown. Malformed trial files fail the read.

For an available lead with choices, require at least three distinct
examples, all in one fully specified launch cohort (no unknown or other
fields). Every final landed assignment must have a finished trial with
`failed=no` and positive measured `elapsed_s`. The report gives requested
and qualifying counts and total measured seconds. For one serial worker,
coverage in seconds is the number selected times mean elapsed seconds.
The estimated refill demand in tasks per hour is 3600 divided by that
mean. This estimates consumption under continuous work, not observed
arrivals or agent activity. No time comes from claims, submission delays
or open activity intervals. No logging is enabled or required.

## Automatic HTML view

Run `./bboard "$root" enable-view` once to create or replace
`$root/bboard.html` at the current revision and leave an empty
`.board-view` marker in the folder. This works on a new folder too.
The command prints the filename and revision as JSON and adds no decision.
While the marker exists, every successful CLI change atomically replaces
that page using the same renderer as `html`. The destination is fixed.
Remove the marker to stop updates. The last page remains until you remove it.
Existing markers still work. Older `board.html` files stay untouched.

Select a status count to jump to its section. In progress means a session
has claimed the task. The board does not monitor live agent activity.
Done shows the five most recent completions first, ordered by the journal
revision that recorded each landing. Expand **History** for older tasks,
25 per numbered page. Opening a page closes the previous one in browsers
that support grouped disclosures. Expand any task for its details.

Use browser Find (Ctrl+F or Command+F). All pages are in the file. If Find
skips closed sections, open History and select **Expand all** where supported,
or use the CLI search below.

Open the file locally and reload the browser tab to see changes. There is
no background process. Reads and refused commands leave the page alone.
An interruption, a failed refresh, an older writer or overlapping writers
can leave it stale. On Linux this version serializes CLI and MCP decision
saves through the refresh with a nonblocking directory lock. Keep manual
view changes separate. Use one coordinator and compare the displayed revision
with `./bboard "$root" json` if unsure. The journal is authoritative.

If a refresh fails after a save, the change still exits successfully and
prints the saved task as JSON. A JSON warning goes to stderr. **Do not
repeat the change.** Check folder access and make sure `bboard.html` can
be replaced, then rerun `./bboard "$root" enable-view` to refresh manually.
For a one-time snapshot without enabling updates, use `html` or `markdown`
as shown above.

## Completed work for agents

```sh
./bboard "$root" history
./bboard "$root" history --search paper --page 2
```

History returns JSON with `page`, `count` on this page, `total` matches and
`tasks` newest first. Page 1 starts with the latest completion, including
the five shown above History in HTML. Each page holds up to 25 tasks.
Pages beyond the last return an empty list. Search matches a literal
substring of the ID, title, scope or landing, ignoring ASCII letter case
before pagination. Results omit handoffs and blank any matching submission.

## Journal recovery

Keep hidden files in backups. After flushing each `decision-N.md` and its
directory entry, the writer creates an empty `.board-revision-N` file and
flushes it and the directory before reporting success. Each revision has
its own receipt, so writers can finish in either order. The decision still
wins its position through an exclusive hard link.

On reopen, every receipt must match a decision. If even the last acknowledged
decision is missing, reads and writes fail. Stop assigning work and restore
a verified copy including that decision. Never delete receipts to resume.
Use this version for all coordinators. Older versions ignore receipts.

Legacy decisions and complete decisions published just before an interruption
can lack receipts. They still replay, including any claims. Inspect the board
before retrying an uncertain write. Opening a folder creates no receipts for
earlier decisions.

This local check detects a missing decision while its receipt survives.
It cannot detect rollback of the whole folder, loss of both files, or
deletion of an unreceipted final decision. There is no external service
or independent history outside the folder. Keep backups and stop writers
before making any manual changes.

[Design and recovery](DESIGN.md) · [MIT license](LICENSE)

## Optional activity report

A launcher or coordinator can record phase changes when it already has
the information. No agent loop or timer is needed.

```sh
./bboard "$root" enable-activity
./bboard "$root" observe fox A coding
./bboard "$root" observe kiln A job-local-check
./bboard "$root" observe fox A end
./bboard "$root" observe kiln A job-end
./bboard "$root" activity
./bboard "$root" activity --since 2030-01-01T00:00:00Z
./bboard "$root" activity --since 2030-01-01T00:00:00Z --until 2030-01-02T00:00:00Z
```

Use one short alias per concurrent agent or job, with the same token
rules as task IDs. Each observation closes the alias's previous phase
even across cards. Use coding, review, local-check, ci, merge, coordination,
docs, wait-capacity, wait-review, wait-ci, wait-dependency, idle, unknown
or end. Prefix any phase with job- for a separate background timeline.
An observation never claims a card or requires one to exist.

The JSON report spans the first through last accepted UTC observation.
Durations are whole seconds. Average working agents equals working seconds
divided by elapsed seconds (zero for an instant). Overlap counts wall time
with at least two working agents. Waits, idle, unknown and jobs contribute
no working time. Open intervals are counted and excluded from durations.
Malformed or backwards rows are skipped and counted. A disabled, empty or
unavailable log has a distinct status. HTML shows totals on the next
board save, direct html request or enable-view refresh.

The private local file `.board-activity.tsv` uses tab-separated utc,
agent, card and phase columns. Keep it with the private board. Move it
away between writes to disable capture or start a new window. Capture
stops at 4 MiB. Oversized or nonregular files are unavailable. Running
enable-activity again preserves an existing log. Saved submissions,
returns, replacements and completions append best-effort rows under the
reserved alias @. Only the last uninterrupted submission before a closure
contributes to submission_to_landing_seconds. This includes queue time.
Claims imply no activity. Lost rows can distort totals, but have no
effect on decisions. Activity reports omit aliases and card IDs.

Use either bound alone or both in either order, once each. Supply whole UTC
seconds from 1970 onward as shown above. The start (`--since`) is inclusive
and the end (`--until`) is exclusive. The end must follow the start.
Adjacent windows count events at their shared boundary only in the later
window. Both observations must fall inside the window to contribute time.
An interval still open at the end stays open even if a later row closes it.
A completion with earlier handoff transitions or no matching submission
counts toward `closed_tasks` and `missing_landings` only. For the remaining
`matched_landings`, `median_seconds` averages the middle pair for even
samples and `p90_seconds` uses nearest rank. Both are null without samples.
`returns` and `replacements` count observed events on those matched tasks.
`first_pass` counts tasks with one observed submission and neither event.
Missing log rows can hide earlier attempts. These are observed counts only.

## Optional assignment trials

One coordinator can record a forecast at launch and the observed result at
disposition. The choice is advisory. These commands never select a model,
contact a provider, grant work or change the board revision. Use the
current session and assignment number, just as for a submission.

```sh
demo=$(mktemp -d)
./bboard "$demo" add K "Check kite folds" paper
./bboard "$demo" claim K owl
./bboard "$demo" trial-start K owl 1 utc=2030-01-01T00:00:00Z component=board \
  kind=test pred=1 size=S risk=ordinary why=known-pattern arm=light model=gpt-6.2-sol effort=low
./bboard "$demo" submit K owl 1 draft
./bboard "$demo" return K owl 1 "Check both folds"
./bboard "$demo" submit K owl 1 revised
./bboard "$demo" done K owl 1 checked
./bboard "$demo" trial-end K owl 1 observed=2 actual_size=M actual=gpt-6.2-sol/low+astra/high \
  escalated=yes failed=no elapsed_s=900 fixes=0 cause=rule-interaction surprise=none
./bboard "$demo" trial-fixes K owl 1 1
./bboard "$demo" trial-report --since 2030-01-01T00:00:00Z --until 2030-01-01T01:00:00Z
```

Record one start while working, before the first submission. Use the
confirmed launch time in whole UTC seconds. Supply each named field once,
in any order. Use `unknown` for missing evidence except for the required
time and assignment identity. Omitted optional fields default to `unknown`.

| Field | Accepted values |
| --- | --- |
| component | board, server, client, web, desktop, worker, reader, cli, api, core, data, infra, tools, docs, evals, other |
| kind | feature, fix, test, docs, review, research, refactor, ops, other |
| pred, observed | 1 for a known pattern, 2 for interacting rules, 3 for ambiguity or a new invariant |
| size, actual_size | S for one deliverable, M for two or three, L for four or more |
| arm | light, usual, sol, astra, strong, protected |
| model | sol, astra, gpt-6.2-sol, gpt-6.3-sol, gpt-6.3-astra, gpt-5.5, gpt-5.4, gpt-5.4-mini, gpt-5.3-codex, gemini-4-neon, gemini-4-carbon, other |
| effort | none, minimal, low, medium, high, xhigh, max |
| actual | Up to eight confirmed model/effort pairs in order, joined by + |
| escalated, failed | yes, no |
| Optional risk | ordinary, high |
| Optional why, cause, surprise | known-pattern, rule-interaction, ambiguity, new-invariant, shared-default, scope, dependency, review, defect, tooling, interruption, capacity, other, none |
| Optional fixes, elapsed_s, tokens | Whole decimal counts from 0 through 1000000000000, without leading zeroes |

Keep reviews and high-risk work in the protected arm. Record one finish
after `done`, or record a terminal failure with `failed=yes` before
replacement. Leave unresolved assignments open. Replacement starts a new
assignment even if an earlier session returns. An escalation within the
same assignment keeps its forecast and original arm. Record all attempts
together. Supply measured launch-to-disposition wall seconds and
attributable provider token totals only when available. No cost is
estimated. Use `trial-fixes` for a cumulative post-landing count. Repeating
the same count has no effect on totals.

The report selects launches in the same half-open UTC window as activity.
It includes their latest results even if they arrived later. Status is
`unrecorded` without forecasts, `empty_window` without matching launches,
or `ok`. Each group holds the original forecast dimensions including risk.
`actual` counts confirmed sequences and unknowns. For each measure, divide
`total` by `known` for the rate or mean only when `known` is positive.
`unknown` counts missing observations. Accuracy counts exact matches.
Each cohort's `failures_by_cause` counts one entry for the recorded cause
of each confirmed `failed=yes` assignment, using `unknown` when the cause
was omitted. The bucket counts sum to `failures.total`. A cohort with no
confirmed failures has an empty object. Returns and resubmissions have
their own journal counts, including when the assignment later succeeds.

Only validated journal decisions supply submissions, returns, replacements
and landings for the same task and assignment. Do not enter them manually.
A first pass needs a finish and a landing on one submission with no return.
After `done`, a finish with `failed=unknown` keeps the failure metric
unknown. The report still determines first pass independently from the
board transitions.
A missing finish or a failure contradicted by a later landing contributes
to journal counts but leaves outcome measures unknown. The report counts
these separately as `missing_finishes` and `conflicts`. Assignments without
a forecast are outside the sample.

Keep the private `.board-trials-v1.json` beside its own journal. It contains
local task IDs and assignment numbers. Serialize writes with the board's
single coordinator. Each write atomically replaces this file, capped at
2,048 assignments and 1 MiB. Leave space for finishes. A damaged, oversized
or ambiguous file stops trial commands. Ordinary board commands never read
it. Check the private file before retrying an uncertain write and restore
a verified copy if necessary. The report omits identifiers and free text.
Small groups may still reveal individual results, so keep reports private.
