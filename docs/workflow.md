# Coordinator workflow

The coordinator is the only writer. Keep one writable local folder outside
your repositories and avoid live synchronized copies. Session IDs are labels,
not authentication; anyone with write access can alter the files. Keep secrets
and private conversations out of the board.

## Add tasks and scopes

Use `add ID TITLE SCOPE` with optional, repeatable `--scope LABEL` and
`--after ID` pairs. Each prerequisite must already be a task. Links are fixed
at creation, so they cannot form a cycle. Duplicate labels or prerequisites
within a task are refused.

Compare the JSON `scopes` and `prerequisites` arrays for exact values; `scope`
is for display. A quoted label like `"red, blue"` stays one label. Give
overlapping paths or shared interfaces a common label, even across checkouts.

## Plan and recommend work

* `ready` probes the same exact-label decision as bare `claim`. A ready task
  waits until every prerequisite is `done` and every requested label is free.
  Working, blocked and review tasks hold their labels until `done`.
* `next --limit N` returns a JSON array of up to `N` (positive unsigned decimal)
  original tasks in creation order, reserving exact labels for the rest of the
  query. It is maximal up to `N`—an older task can exclude newer ones—and saves
  nothing. Claim each task before launching work.
* `plan --limit N [--only ID]...` adds an advisory slash-overlap check against
  working, blocked, review and already-selected tasks. JSON includes `revision`,
  `selected` IDs in creation order and `skipped` IDs with the first refusal
  reason. A literal `paint` conflicts with `paint/red`, while `paint/red`,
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
* `recommend [--limit N] [--only ID]...` applies the same prerequisite,
  held-scope and slash-overlap checks as `plan`, ranking independent claimable
  tasks by how many direct `ready` dependents completing each task would make
  claimable right now. Creation order breaks ties. JSON includes `revision`,
  `selected`, `picks` (with `frees_count`, `frees` and `reason`) and `blocked`
  alternatives.

## Claim, hand off and finish

* `claim ID SESSION [--if-revision N]` enforces `plan`'s slash-overlap rules
  against working, blocked and review tasks on every live claim (CLI and MCP),
  while historical replay through `decide` keeps older journals readable.
  Adding `--if-revision N` also requires board `revision` `N`. Any
  intervening change makes `N` stale; rerun `plan` or `recommend` before each
  claim, including after a successful claim. A refusal saves nothing; success
  records an ordinary claim and advances the revision once. Bare `claim ID
  SESSION` checks exact label matches only. Both require a ready task with
  completed prerequisites.
* Every successful change prints the saved task as JSON. Use the session and
  assignment number from the latest `claim` or `replace` on `handoff`, `block`,
  `resume`, `replace`, `submit`, `return` and `done`. Verify the actual landing
  before recording `done`.
* `handoff ID SESSION N REFERENCE` records a nonblank, single-line label or
  path (up to 256 bytes) while working, blocked or in review. The board stores
  it verbatim without opening it. Read `handoff` in `active` or `show ID` before
  replacing a session; `replace` clears it. Earlier references remain in the
  local journal, so keep credentials and brief contents out of references.
* On failure, read `error` and `next` on stderr. If a reply is lost or a write
  is uncertain, inspect the board and decision records before retrying.

## Status, health, changes and history

* `summary` returns `revision`, `counts` (including `total`, `done`, `ready`,
  `compatible`, `occupied`, `conflicting`, `proposed` and `declined`), `alert`
  (warns at 0 or 1 compatible choice; otherwise empty) and five disjoint groups:
  `ready`, `active` (working only), `review`, `waiting` (ID + first claim
  refusal) and `blocked` (ID + recorded reason). `counts.ready` counts
  individually claimable tasks; `counts.compatible` counts how many fit together
  in the full plan. Remaining ready tasks overlap a held scope
  (`counts.occupied`) or an earlier plan selection (`counts.conflicting`, where
  "proposed task" refers to that earlier selection). Inspect review submissions
  with `show ID` and private recovery fields with `active`.
* `health` returns read-only JSON showing whether claimable work is available,
  separating `unclaimed_choices` (`independent_choices` and
  `conflicting_choices`) from ready tasks in `blocked_prerequisites` and
  `blocked_scopes`, alongside `pending_proposals`, `outstanding_review`,
  `missing_handoffs` and `claims_needing_attention`. `observability` marks
  `worker_capacity` and `agent_liveness` as `unknown` without inventing live
  telemetry.
  * `health --writers 3` asks whether two batches of three fit. The
    `refill` object gives `writers`, `target`, `shortfall` and `next`. Only
    the mutually compatible `independent_choices` from `recommend` count.
    Four such choices leave two places to fill. Held scopes, proposals and
    waiting tasks contribute nothing. This greedy selection can miss a
    better combination. Supply a positive count up to 9223372036854775807
    or omit the writer count to leave `refill` null.
  * `integration_candidates` lists each waiting task whose remaining
    prerequisites are all in review. Check the IDs in `awaiting_review`,
    verify the submissions and record each landing or return. Replan before
    claiming. Every `--after` must still be done and scopes must be free.
* `changes --since REVISION` returns an ordered read-only journal delta after
  `REVISION` with `since`, the current `revision` cursor and transition entries
  (`revision`, `id`, `action`, `from_lane`, `lane`, `session`, `assignment`,
  plus `origin` when present). Pass `0` for the full journal or the current
  revision for an empty check; future or malformed revisions fail.
* `active` returns unfinished tasks as a JSON array; `list` formats them for
  people; `show ID` returns one task; `json` returns the revision and all tasks.
* `history` returns completed tasks newest first, 25 per page (`page`, `count`,
  `total`, `tasks`), omitting handoffs and blanking matching submissions.
  `--search` matches a literal ASCII case-insensitive substring of ID, title,
  scope or landing before pagination. Pages past the end return an empty list.

```sh
./bboard "$root" history
./bboard "$root" history --search paper --page 2
```
