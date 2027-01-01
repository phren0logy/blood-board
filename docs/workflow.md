# Coordinator workflow

The coordinator is the only writer. Keep one writable local folder outside
your repositories and avoid live synchronized copies. Session IDs are labels,
not authentication; anyone with write access can alter the files. Keep secrets
and private conversations out of the board.

## First-use workflow

For concise CLI reference run `bboard --help`. For offline multi-step
walkthroughs (`workflow`, `scopes`, `recovery`, `trials`, `mcp`) without the
repository, run `bboard guide list` or `bboard guide <topic>` (or `--guide`).
Bare `guide` and `--guide` are reserved for offline help and never read disk;
to open a board directory named `guide`, include a directory separator such as
`./guide`, `parent/guide`, or `/abs/path/guide` (for example,
`bboard ./guide add ...`, `bboard ./guide list`, `bboard ./guide mcp`).

For routine agent reads, prefer bounded planning (`plan` / `recommend`) and
journal deltas (`changes --since N`) over full dumps:

1. Pick disjoint work: `bboard DIR plan --limit 2` (or `recommend --limit 2`).
2. Claim with the returned revision: `bboard DIR claim ID SESSION --if-revision N`.
3. Submit and close with verified evidence: `submit ID SESSION A REF`, then `done ID SESSION A EVIDENCE`.
4. Optionally link capability/evidence context (even on `done` cards): `bboard DIR context ID --capability echo-map --evidence-level local --limitation "bench only"`.
5. If a reply is lost, [check the original assignment](#recover-a-lost-reply) before acting.

## Add tasks and scopes

For `add`, `propose`, and `discover`, pass the first individual label as
positional `SCOPE` and repeat `--scope LABEL` for each additional label.
For example, `bboard DIR add kite "Fold kite" craft/frame --scope craft/tail`
declares two labels. Each `--after ID` prerequisite must already be a task.
Links are fixed at creation, so they cannot form a cycle. Duplicate labels
or prerequisites within a task are refused.

Compare the JSON `scopes` and `prerequisites` arrays for exact values.
BloodBoard joins the labels automatically in the display field `scope`.
A quoted label like `"red, blue"` stays one label. With `--scope red`,
the declaration is `["red, blue", "red"]`. Give overlapping paths or
shared interfaces a common label, even across checkouts.

## Filter by tag

Upgrade all readers and writers before saving the first tag. Repeat `--tag`
on `add`, `propose` or `discover` to group one task in several ways.

```sh
./bboard "$root" add bridge "Link shelves" joint --tag repo/acme/reader --tag repo/acme/store
./bboard "$root" active --tag repo/acme/reader
./bboard "$root" list --tag repo/acme/store
```

Both reads find the same task. It counts once and holds only its declared
scopes when claimed. Tags stay fixed through promotion, replacement and
scope changes. Use distinct tags. Each slash-separated part takes 1–64
ASCII letters, digits, dots, underscores or hyphens.

Filter with an exact, case-sensitive `--tag` on `active`, `list`, `ready`, `proposals`,
`json` or `history`. A prefix like `repo/acme` matches neither tag above.
Only `history` accepts several distinct `--tag` options. It returns records
carrying any of them, each once. Other commands take one.
`ready` still checks all holders and prerequisites. Untagged tasks stay
untagged even if their scopes look like tags.

## Check and correct scopes

Compare the actual changed paths and shared labels with the brief before
review. Pass distinct nonblank labels to
`scope-check ID [--prefix PREFIX] [--stdin | --stdin-nul | --patch] [LABEL]...`.
It reads the journal (and stdin when a stream flag is passed), never invokes
`git` and never inspects working-tree files. For example, suppose task `kite`
holds `paint` and also needs `paper`.

```sh
bboard DIR scope-check kite paint/red paper
```

To compose directly from `git diff` or a unified patch without shell munging,
choose one stream flag (`<= 1 MiB` on stdin) and optional `--prefix PREFIX`:

* `--stdin` parses LF/CRLF `git diff --name-only` and `--name-status` lines
  (capturing both sides of `R*`/`C*` renames and copies, skipping blank lines,
  and failing closed on C-quoted paths with a hint to use `--stdin-nul`).
* `--stdin-nul` parses NUL-delimited `git diff -z --name-only` and
  `--name-status` streams (capturing both rename/copy paths and preserving
  spaces in filenames).
* `--patch` parses unified Git patches (`diff --git`, `rename from/to`,
  `copy from/to`, and `--- a/...` / `+++ b/...` headers outside `@@` hunk
  bodies, ignoring `/dev/null`).
* `--prefix PREFIX` validates a relative forward-slash prefix (normalizing a
  single trailing `/` and rejecting leading `/`, `.`, `..`, or `contract:`) and
  prepends `PREFIX/` to repo-relative stdin paths while leaving `contract:`
  labels and positional `[LABEL]...` operands unchanged.
* Stream modes deduplicate stdin and positional labels in first-seen order and
  treat an empty diff as `within_scope=true` with no conflicts. Without a
  stream flag, duplicate or missing labels are still refused.

```sh
git diff -z --name-status origin/main...HEAD \
  | bboard DIR scope-check kite --prefix workshop --stdin-nul contract:ink
```

The JSON gives `revision`, `id`, `lane`, `declared_scopes`, `has_handoff` and
`next`. Review the result before acting.

* `covered` and `uncovered` partition the input. `within_scope` means every
  label is covered. A declared `paint` covers `paint/red`. A declared
  `paint/red` cannot cover `paint`. Use exact matches for `contract:` labels.
* `held_conflicts`, `ready_overlaps` and `waiting_overlaps` list other IDs
  overlapping the input in either direction. The latter two distinguish
  individually claimable tasks from those still waiting. Only holders
  reserve scopes. Leave occupied work with its owner.
* `recommended_scopes` keeps the original labels and adds uncovered ones.
  Check authority and the entire proposed set before using it. The report
  grants no permission. A conflict can still prevent a write.
* `possible_compound_scopes` appears when a comma-joined label has every
  trimmed part declared separately and no empty part. It is advisory.
  Every declared label retains its literal meaning and stays in
  `recommended_scopes`.

Before promoting a proposal, check its intended paths and review
`declared_scopes`. If you accidentally included the display summary as a label,
prefer [declining and recreating the pending proposal](proposals.md#correct-an-unclaimed-declaration).

Upgrade every reader and writer before using `rescope`. An older version
cannot reopen the journal after the first correction. Never edit a decision
file. **Supply the complete replacement list.** Omitting a label can release
part of an active reservation. Confirm the writer has stopped using it first.

For working, blocked or review tasks use
`rescope ID SESSION N SCOPE [--scope LABEL]... [--handoff REFERENCE] [--if-revision REV]`.
For example, if the check returned revision 8 and the owner is `lark` on
assignment 1, save the expanded reservation and updated private reference
together with `bboard DIR rescope kite lark 1 paint --scope paper --handoff brief-v2 --if-revision 8`.
Omit `--handoff` to keep the existing reference. Use the revision guard to
reject intervening decisions. Reread after any conflict.

The same assignment keeps its lane, note, submission, prerequisites, origin
and trial timing, including after a return. A correction adds one revision
and does not resubmit work. Check `show ID` and replan before dispatch.
For proposed or ready tasks use
`rescope ID SCOPE [--scope LABEL]... --if-revision REV`. These declarations
grant no claim. Done and declined tasks are closed. The equivalent
[MCP tools](../MCP.md#tools) keep private handoff changes CLI-only.

## Plan and recommend work

Both `plan` and `recommend` keep the `selected` ID list and add
`selected_tasks` in the same order. Each entry contains only `id`, `title`
and the array of literal `scopes`. These fields are visible over MCP.
Keep private information out of titles and scope labels.

* `ready` lists ready tasks whose prerequisites are `done` and whose scopes do
  not slash-overlap any working, blocked or review task.
* `next --limit N` returns a JSON array of up to `N` (positive unsigned decimal)
  original tasks in creation order using the same held-scope and slash-overlap
  rules as live claims. It is maximal up to `N`—an older task can exclude newer
  ones—and saves nothing. Claim each task before launching work.
* `plan --limit N [--only ID]... [--avoid-scope LABEL]...` adds an advisory slash-overlap check against
  working, blocked, review and already-selected tasks. JSON includes `revision`,
  `selected` IDs in creation order and `skipped` IDs with reasons.
  `plan`, `recommend`, `health` and both [reserve plans](reserve.md) list
  all unfinished prerequisites in declaration order, then every overlapping
  label pair for every active holder with its lane and ID. This includes
  scopes held by the prerequisites themselves. If only the proposed batch conflicts,
  the reason names the first conflicting pick.
  A literal `paint` conflicts with `paint/red`, while `paint/red`,
  `paint/redder` and `paint/blue` can run together. Paths are never normalized.
  Labels starting with `contract:` match exactly, even with slashes (use one
  shared `contract:ink` label for shared interfaces). It takes no lock and saves
  nothing.
  * With `--only ID` (repeatable), only listed tasks can be selected or skipped.
    Creation order still wins, repeated IDs count once, and unknown IDs fail.
    Held scopes and prerequisites still apply across the whole board.
  * To check a minimum of `N` workers, compare `selected.len()` with `N`. This
    greedy size is a lower bound because an older `paint` task can exclude both
    `paint/red` and `paint/blue`.
* `recommend [--limit N] [--only ID]... [--inspect ID]... [--avoid-scope LABEL]...` applies the same prerequisite,
  held-scope and slash-overlap checks as `plan`, ranking independent claimable
  tasks by how many direct `ready` dependents completing each task would make
  claimable right now. Creation order breaks ties. JSON includes `revision`,
  `selected`, `picks` (with `frees_count`, `frees` and `reason`), `blocked`
  tasks and `alternatives` (`replaces`, `narrower`, `selected`, `frees_count`,
  `reason` and `next`) whenever `selected` is below `--limit` and deferring one
  broad pick unlocks two or more mutually compatible narrower tasks while
  keeping every other selected pick (producing a strictly wider batch within
  `--limit`). Default `selected` ordering never changes automatically; claim
  from an alternative `selected` set one task at a time with `--if-revision`
  and rerun `recommend` before each next claim.
  * Use `--inspect ID` to explain an existing task alongside the picks.
    It changes only `unblock_requirements`, even outside `--only`. Repeated
    IDs count once in request order. If no picks fit, the remaining ready
    candidates waiting on prerequisites or held scopes within the filter
    follow in creation order. Without inspection a batch with picks has no rows.
  * Each row gives `id`, `lane` and `next`. For ready tasks and proposals,
    `unfinished_prerequisites` (by `id`) and `other_scope_holders` (by
    `holder`) include each task's lane and distinct `colliding_held_scopes`.
    `conflicting_picks` lists every overlapping pick in selection order by
    `pick` and its distinct `colliding_pick_scopes`. A prerequisite appears
    only in the first list, even if selected or holding an overlapping scope.

    For example, `bboard DIR recommend --inspect glaze` can still select
    oar and sail. Suppose glaze needs kiln to land, needs a file under
    `craft/press` held by blocked task press, and shares `craft/shared.blood`
    with oar. Kiln must reach `done` because `rescope` cannot remove
    `--after`. Preserve the press reservation until its reopen condition
    clears. Sail can proceed independently. If only the overlap with oar
    remains, you can defer oar, claim glaze with the current revision and
    replan. Inspection never reserves a scope or changes a claim.
  * `doc_overlaps` flags ready tasks with completed prerequisites and at least
    one non-Markdown scope. Every collision across all holders and selected
    picks must be an exact shared `.md` label outside `contract:`. Each entry
    gives the candidate `id`, the blocking task ID in `blocking_pick`, its
    `blocking_lane` (`recommended`, `working`, `blocked` or `review`),
    `shared_docs`, `disjoint_scopes` and `next`. If kiln and loom share only
    `craft/docs/guide.md`, keep one owner for that file and pass the other
    writer's proposed prose in the handoff. The advice remains after kiln
    claims the guide. The reservation still blocks loom.

### Plan around shared scopes

Repeat `--avoid-scope LABEL` on `plan` or `recommend` to fill a batch with
work that avoids the supplied paths and contracts. For example, run
`bboard DIR recommend --limit 2 --avoid-scope craft/lathe --avoid-scope contract:ink --inspect chisel`.
Use nonblank single-line labels without NUL, CR or LF. Either direction
of slash overlap excludes a task. Labels starting with `contract:` match
exactly.

`avoided_scopes` lists each supplied label once, in request order.
`avoided_collisions` lists otherwise-ready tasks within the `--only` filter
in journal order, even after the batch fills. Each entry includes the task
`id` and its distinct `colliding_scopes` pairs (`task_scope` and
`avoided_scope`). The list can be empty. Skip and block reasons append
avoided overlaps after any prerequisite or local holder reasons.
Inspection and empty-batch guidance report `colliding_avoided_scopes` on
affected tasks. Recommendation forecasts exclude overlapping tasks and
discount overlapping direct dependents.

Only requests with avoided scopes include these details. The labels are
advisory and save no hold. Check the shared scopes again before claiming
with the current revision. Live claim checks use the journal.

### Check what a holder blocks

`recommend` and `health` report `held_bottlenecks` even when no picks fit.
Each row gives a `holder`, its `lane` and the `colliding_held_scopes` for
ready tasks whose prerequisites are done and whose only active blocker is
that holder. For example, a working task holding `hound` can block both
`hound/share.blood` and `hound/tags.blood`.

`unblocks_compatible` shows which additional tasks could fit together if
that holder's scopes cleared. It keeps existing picks and uses the usual
ranking within the remaining `--limit` slots. A full batch leaves this list
empty. `--only` filters candidates, while all active holders still count.
`health` uses the full batch. `frees_count` counts direct dependents that
finishing those additional tasks individually could free under the same
assumption. Each row is a separate forecast. Do not combine rows or count
them as available work.

Follow `next` before dispatch. Keep intentional holds until their reopen
condition clears. For working or review tasks, compare actual paths with
`scope-check` before any `rescope` on an upgraded board. Preserve every
required reservation and replan before claiming. Reports release nothing.

## Claim, hand off and finish

* `claim ID SESSION [--if-revision N]` enforces `plan`'s slash-overlap rules
  against working, blocked and review tasks on every live claim (CLI and MCP),
  while historical replay through `decide` keeps older journals readable.
  Adding `--if-revision N` also requires board `revision` `N`. Any
  intervening change makes `N` stale; rerun `plan` or `recommend` before each
  claim, including after a successful claim. A refusal saves nothing; success
  records an ordinary claim and advances the revision once. Both guarded and
  unguarded live claims require a ready task with completed prerequisites and
  no held slash overlaps.
* Every successful change prints the saved task as JSON. Use the session and
  assignment number from the latest `claim` or `replace` on `handoff`, `block`,
  `resume`, `replace`, `submit`, `return` and `done`. Verify the actual landing
  before recording `done`.
* `handoff ID SESSION N REFERENCE` records a nonblank, single-line label or
  path (up to 256 bytes) while working, blocked or in review. The board stores
  it verbatim without opening it. Read `handoff` in `active` or `show ID` before
  replacing a session; `replace` clears it. Earlier references remain in the
  local journal, so keep credentials and brief contents out of references.
* On failure, read `error` and `next` on stderr. Never retry a write automatically.

## Recover a lost reply

Use the number from the original claim or replacement. Suppose a reviewer
returned `patch-v1` and you lost the response to `patch-v2` on assignment 1.
Either read can confirm what the journal accepted.

```sh
bboard DIR show kite --assignment 1 --expect patch-v2
bboard DIR changes --since 0 --only kite --assignment 1 --expect patch-v2
```

Read `assignment_check` in `show` or one entry per distinct ID in
`assignment_checks` in `changes`. If someone replaced assignment 1 and
assignment 2 landed, expect `reassigned_after_submit`, two submissions,
one return and `expected_submission_match` true. Even though `current_lane`
is `done`, `landing_accepted` is false for assignment 1. **Do not retry.**

| Status | Next step |
| --- | --- |
| `not_granted` | Confirm the task and assignment number with the coordinator. |
| `working_unsubmitted` | Verify ownership and inspect the work before submitting. |
| `accepted_in_review` | Wait for review. |
| `returned_to_working` | Check the requested corrections privately before submitting revised work. |
| `blocked` | Check the blocker with the coordinator. |
| `reassigned_without_submit`, `reassigned_after_submit` | Leave the new owner in control. |
| `landed` | The journal recorded completion on this assignment. |

The optional `--expect` takes a nonblank single line of at most 512 UTF-8
bytes. It compares exactly with the **latest** accepted submission and the
landing on that assignment. A return preserves the comparison until another
submission is accepted. A mismatch alone cannot tell you whether an earlier
submission succeeded. Keep private values out of shared command logs.

For private inspection, `show ID` includes `assignments` once claimed.
Each entry lists the session, claim revision, disposition, ordered submission
references and revisions, return count and last return revision, and any
replacement or landing evidence. These reads never grant ownership or verify
the underlying patch. If replay fails, [recover the journal](views-and-recovery.md#journal-recovery)
before writing.

## Status, health, changes and history

On refusal, read the JSON error and next step on standard error.
The following `code` and `next_action` pairs also work over [MCP](../MCP.md#concurrency-and-recovery).

| Code | Next action | How to recover |
| --- | --- | --- |
| `unknown_task` | `check_ids` | Verify the directory and compare IDs with `json` privately. |
| `ownership_mismatch` | `verify_ownership` | Stop. Verify the owning session and assignment with `show ID`. |
| `unmet_prerequisites` | `check_prerequisites` | Read `summary`, wait for every prerequisite to land and replan. |
| `stale_revision` or `claim_refused` on a claim | `replan` | Run `plan --limit 1` and reconsider the claim. |

* `show ID`, `active` and `json` keep the stored `lane` and add `claimable`
  and `waiting_on`. Only a task in the `ready` lane can be claimable.
  For that lane, `waiting_on` lists all unfinished prerequisites and scope
  conflicts across the full board, even with a tag filter. Other lanes have
  `claimable: false` and an empty list. `list` prints `waiting` and the reasons
  for an unclaimed task that cannot start. `return_reason` on a private read
  records outstanding corrections through a block and resume.
* `summary` returns `revision`, `counts` (including `total`, `done`, `ready`,
  `compatible`, `occupied`, `conflicting`, `proposed` and `declined`), `alert`
  (warns at 0 or 1 compatible choice; otherwise empty) and five disjoint groups:
  `ready`, `active` (working only), `review`, `waiting` (ID and all reasons)
  and `blocked` (ID and recorded reason). `counts.ready` counts individually
  claimable tasks. Of those, `counts.compatible` fit the oldest-first plan
  and `counts.conflicting` are alternatives that overlap an earlier pick.
  `ready_alternatives` lists this subset of `ready` with the conflicting pick.
  `counts.occupied` counts waiting tasks that overlap held scopes, including
  those also waiting on prerequisites. Inspect review submissions
  with `show ID` and private recovery fields with `active`.
* `health` returns read-only JSON showing whether claimable work is available,
  separating `unclaimed_choices` (`independent_choices` and
  `conflicting_choices`) from ready tasks in `blocked_prerequisites` and
  `blocked_scopes`, alongside `pending_proposals`, `outstanding_review`,
  `missing_handoffs`, `sessions`, `handoff_check` and
  `claims_needing_attention`. Inspect session names and blocker notes privately
  with `show ID` or `active`. `sessions` counts distinct session labels holding
  active cards (`distinct_sessions`, `multi_card_sessions`,
  `shared_session_cards`) without treating session labels as people.
  `handoff_check` lists actionable IDs (`action_ids`) and per-card `items`
  (`severity`: `info` for informational `shared_session`-only entries vs
  `check_needed`) across missing handoffs, shared-session cards, returned cards
  without resubmission, pending reviews, blocked claims, and—only when explicit
  `--as-of YYYY-MM-DDTHH:MM:SSZ --stale-after SECONDS` is passed—old open
  observations from `.board-activity.tsv`. Informational `shared_session` items
  and named `held` leads in `reserve` never authorize automatic dispatch, retry,
  or claim release. `resume` (`status`: `ready_work_available`, `no_ready_work`,
  `empty`, or `complete`, plus ordered `options` with `kind`, `ids`, `evidence`,
  and `next`) explains how to resume when no ready work is claimable.
  `interrupted_handoffs` lists active cards with a missing handoff, a return
  without resubmission, or an overdue open observation. `blocked_claims` lists
  blocked cards with a recorded handoff and no overdue observation, with
  `blocked_with_handoff` evidence. Inspect the blocker privately and preserve
  intentional holds until their reopen condition clears.
  `active_work_in_progress` lists working cards with recorded handoffs and no
  flagged interruptions, even alongside `outstanding_review`,
  `pending_proposals`, `blocked_scopes`, or `blocked_prerequisites`.
  The guidance is read-only. `observability` marks
  `worker_capacity` and `agent_liveness` as `unknown` without inventing live
  telemetry.
  * `bboard DIR health --set-aside kiln_schedule` separates a known assignment
    from `remaining_working` and `active_work_in_progress`. Repeat
    `--set-aside ID` for more existing task IDs. Only requests with
    `--set-aside` return `remaining_working` and `blocked_tasks` (task IDs in
    journal order, including empty lists), `set_aside` (IDs and lanes in first
    occurrence order), and `counts.remaining_working` and
    `counts.set_aside_working` (including zero counts). `counts.working` always
    counts all working cards. When the only open work
    consists of set-aside working cards with no handoff issues, resume gives
    `only_set_aside_working`. All held scopes and handoff checks still apply.
  * `health --writers 3` asks whether two batches of three fit. The
    `refill` object gives `writers`, `target`, `shortfall` and `next`. Only
    the mutually compatible `independent_choices` from `recommend` count.
    Four such choices leave two places to fill. Held scopes, proposals and
    waiting tasks contribute nothing. This greedy selection can miss a
    better combination; when a broad pick crowds out multiple mutually
    compatible narrower tasks, `summary`, `next` and `refill.next` point to
    `recommend` `alternatives`. Supply a positive count up to
    9223372036854775807 or omit the writer count to leave `refill` null.
  * A task waiting on both prerequisites and scopes stays in
    `blocked_prerequisites`. Its reason lists both. When there are no picks,
    the corresponding resume option includes `held_scope_overlap` evidence.
  * `integration_candidates` and the snapshot flag a waiting task only when
    every unfinished prerequisite is in review and no task outside that
    review set holds an overlapping scope. Check the IDs in `awaiting_review`,
    verify the submissions and record each landing or return. A return keeps
    the scopes held and dependents waiting. Replan before claiming. Every
    `--after` must still be done and scopes must be free.
* `changes --since REVISION` returns an ordered read-only journal delta after
  `REVISION` with `since`, the current `revision` cursor and transition entries
  (`revision`, `id`, `action`, `from_lane`, `lane`, `session`, `assignment`,
  `intake` (`add`, `propose`, or `discover`, derived from the card's creation
  record during replay), plus `origin` when present). Pass `0` for the full
  journal or the current revision for an empty check; future or malformed
  revisions fail. Repeat `--only ID` to restrict the rows to existing tasks.
  With at least one ID, add `--assignment N` for a positive assignment number.
  A replacement appears for both the outgoing `replaced_assignment` and the
  incoming `assignment`. The cursor limits rows only. [Assignment checks](#recover-a-lost-reply)
  use the full journal even when the delta is empty.
* `wake --since REVISION [--only ID]...` runs a deterministic dry-run recovery
  check for an external launcher without waking a planner. It compares the
  board at `REVISION` against the current board and emits `status: "wake"` with
  role-targeted signals (`reviewer` for `unhandled_submission`, `worker` for
  `newly_eligible_claim`), stable `dedupe_key` (`review:ID:aN:rSUBMIT_REV` or
  `claim:ID:aN`), and `revision_guard`. Repeating with `next_cursor` returns
  `status: "quiet"` when state is unchanged; passing `--since 0` on restart
  catches any open submission in `review`. Blocked claims, shared sessions, old
  observations, empty queues, and unknown authority never trigger reassignment.
* `watch --state PATH --only ID [--only ID]... [--rebind] [--interval-ms N] [--max-polls N | --once]`
  checks the journal for pending wakes. Between polls (50–60000 ms, default
  500 ms), it skips replay when the decision count is unchanged. Plain
  `watch` leaves a missing state file absent.
* `wake-ack --state PATH --key DEDUPE_KEY --only ID [--only ID]... [--rebind]`
  records one delivered key for an ID in scope. Other pending wakes remain
  available. Until acknowledged, a wake can appear again after restart.

  The first successful `wake-ack` or explicit `--rebind` creates the state
  file and binds it to the exact set of `--only` IDs. Order and repetitions
  do not matter. Both commands refuse additions and removals unless you
  pass `--rebind` with the complete replacement set. Every ID must exist in
  the journal. The atomic update keeps acknowledgements for retained IDs,
  drops those for removed IDs and includes the supplied key on `wake-ack`.
  Newly included tasks (including those added back) can wake immediately
  if actionable. Neither command claims or reassigns work.
  Stop the old watcher before changing scope and serialize writes to each path.
* `active` returns unfinished tasks as a JSON array; `list` formats them for
  people; `show ID` returns one task (plus linked `capability`, `evidence_level`,
  `evidence`, `limitation`, `context_updates` and `context_revision` when
  present); `json` returns the revision and all tasks.
* `context ID [--capability NAME] [--evidence-level LEVEL] [--evidence TEXT] [--limitation TEXT]`
  appends card context to `.board-context.jsonl` (including on `done` cards)
  without reopening the card or advancing the journal `revision`. Capability
  names use 1–64 ASCII letters, digits, dots, underscores or hyphens with no
  spaces (for example, `echo-map`). Evidence levels are `design`, `simulation`,
  `local`, `real-world` and `unknown`.
* `capabilities [--capability NAME]` groups cards by capability, reuses
  recorded landing/submission evidence, reports `context_revision` separately
  from journal `revision` so context freshness is clear, keeps historical
  unknowns `unknown`, and never auto-completes a capability from `done` cards.
* `history` returns done and declined tasks in reverse closure order, 25 per page (`page`, `count`,
  `total`, `tasks`), including each card's replay-derived creation `intake`
  (`add`, `propose` or `discover`), `lane`, any `tags` and `origin`, and the
  `reason` for a decline. It omits handoffs and blanks matching submissions.
  `--search` matches a literal substring of ID, title, scope, origin, landing
  or decline reason, ignoring ASCII case. Repeat `--tag` to match any of
  several exact tags; a record matching more than one counts once. Search and
  tag filtering
  apply together before pagination. Pages past the end return an empty list.

```sh
./bboard "$root" history
./bboard "$root" history --search paper --page 2
./bboard "$root" history --tag repo/acme/store --search bridge
./bboard "$root" history --tag repo/acme/reader --tag repo/acme/store
```
