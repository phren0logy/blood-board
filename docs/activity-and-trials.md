# Activity and assignment trials

Both features are optional, stored in private local files beside the journal,
and never grant work or change the board revision.

## Optional activity report

A launcher or coordinator can record phase changes when it already has the
information, without any agent loop or timer.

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

* Use one short alias per concurrent agent or job (task ID token rules). Each
  observation closes the alias's previous phase, even across cards. Accepted
  phases: `coding`, `review`, `local-check`, `ci`, `merge`, `coordination`,
  `docs`, `wait-capacity`, `wait-review`, `wait-ci`, `wait-dependency`, `idle`,
  `unknown`, `end`. Prefix any phase with `job-` for a separate background
  timeline. Observations never claim a card or require it to exist.
* The JSON report spans the first through last accepted UTC observation in whole
  seconds. Average working agents is `working_seconds / elapsed_seconds` (0 for
  an instant). Overlap counts wall time with at least two working agents. Waits,
  `idle`, `unknown` and jobs add no working time. Open intervals are counted and
  excluded from durations; malformed or backwards rows are skipped and counted.
  Disabled, empty or unavailable logs report a distinct status. HTML updates
  totals on the next save, `html` call or `enable-view` refresh.
* `open_agent_phases` and `open_job_phases` count the last unclosed phase per
  alias on each timeline in the window. Counts include explicit `unknown`
  phases and sum to `open_intervals`. Job keys omit `job-`. An open phase
  may be stale and says nothing about liveness or CPU use. Check `status`
  before interpreting empty maps.
* `agent_observations` counts agent phase starts, including waits and idle.
  `closed_agent_intervals` counts those with an observed end. With no closed
  phases, zero `working_seconds` leaves work time unknown. Jobs and automatic
  board events alone can give the log status `observed`.
* `.board-activity.tsv` stores tab-separated `utc`, `agent`, `card`, `phase`
  columns. Keep it private with the board; move it away between writes to stop
  capture or start a new window. Capture stops at 4 MiB; oversized or nonregular
  files are unavailable. Rerunning `enable-activity` preserves an existing log.
  Saved blocks, submissions, returns, replacements and completions append best-effort
  rows under the reserved alias `@`. Only the last uninterrupted submission
  before closure feeds `submission_to_landing_seconds` (including queue time).
  Claims imply no activity. Lost rows can skew totals but never affect
  decisions. Reports omit aliases and card IDs.
* `--since` (inclusive) and `--until` (exclusive) accept whole UTC seconds from
  1970 onward in either order, once each, with end after start. Boundary events
  belong to the later window; both endpoints must fall inside the window to
  count time, and an interval open at `--until` stays open. Completions with
  earlier handoff transitions or no matching submission count toward
  `closed_tasks` and `missing_landings` only. For `matched_landings`,
  `median_seconds` averages the middle pair on even samples and `p90_seconds`
  uses nearest rank (both `null` without samples). `returns`, `replacements` and
  `first_pass` (one submission, no returns or replacements) reflect observed
  rows only.

## Optional assignment trials

One coordinator can record a launch forecast and observed outcome. Trials are
advisory—they never select a model, contact a provider, grant work or advance
the revision. Use the current session and assignment number.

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

Record one `trial-start` while working, before the first submission, using
confirmed launch time in whole UTC seconds. Give each field once in any order;
use `unknown` for missing evidence (except required time and assignment
identity). Omitted optional fields default to `unknown`.

| Field | Accepted values |
| --- | --- |
| component | board, server, client, web, desktop, worker, reader, cli, api, core, data, infra, tools, docs, evals, other |
| kind | feature, fix, test, docs, review, research, refactor, ops, other |
| pred, observed | 1 (known pattern), 2 (interacting rules), 3 (ambiguity or new invariant) |
| size, actual_size | S (1 deliverable), M (2–3), L (4+) |
| arm | light, usual, sol, astra, strong, protected |
| model | sol, astra, gpt-6.2-sol, gpt-6.3-sol, gpt-6.3-astra, gpt-5.5, gpt-5.4, gpt-5.4-mini, gpt-5.3-codex, gemini-4-neon, gemini-4-carbon, claude-sonnet-5-6, claude-opus-5-6, other |
| effort | none, minimal, low, medium, high, xhigh, max |
| actual | Up to 8 confirmed `model/effort` pairs in order, joined by `+` |
| escalated, failed | yes, no |
| Optional risk | ordinary, high |
| Optional why, cause, surprise | known-pattern, rule-interaction, ambiguity, new-invariant, shared-default, scope, dependency, review, defect, tooling, interruption, capacity, other, none |
| Optional fixes, elapsed_s, tokens | Whole decimal counts `0`–`1000000000000`, no leading zeroes |

* Keep reviews and high-risk work in `protected`. Record one `trial-end` after
  `done`, or a terminal `failed=yes` before `replace`. `failed` records whether
  the *assignment* failed to land, not whether an investigation or experiment
  produced a negative finding: after `done` (including a negative experimental
  outcome), pass `failed=no` (or `failed=unknown` when assignment failure is
  undetermined); while `working`, `blocked` or in `review`, `trial-end` accepts
  only `failed=yes` for a terminal assignment failure before `replace`. Leave
  unresolved assignments open. `replace` starts a new assignment; an escalation
  within the same assignment keeps its forecast and original arm (record all
  attempts together). Supply measured wall seconds and attributable token totals
  only when available; no cost is estimated. `trial-fixes` records a cumulative
  post-landing count (repeating the same count has no effect).
* `trial-report` selects launches in the same half-open UTC window as `activity`
  and includes their latest results even if recorded later. Status is
  `unrecorded`, `empty_window` or `ok`. Groups keep original forecast dimensions
  including `risk`; divide `total` by `known` only when `known > 0`.
  For difficulty (1 < 2 < 3), `difficulty_underestimated` counts forecasts below
  the observed grade and `difficulty_overestimated` counts forecasts above it.
  These counts plus `difficulty_correct.total` sum to `difficulty_correct.known`.
  The same rule applies to `size_underestimated`, `size_overestimated` and
  `size_correct` (S < M < L). A missing forecast or observation makes only
  that comparison unknown. Missing or conflicting finishes make both unknown.
  `surprises_by_reason` counts recorded surprise codes from consistent finishes,
  excluding `none` and `unknown`, regardless of forecast accuracy.
  `failures_by_cause` counts each confirmed `failed=yes` assignment (using
  `unknown` when omitted) and sums to `failures.total`.
* Submissions, returns, replacements and landings come only from validated
  journal decisions. First pass needs a finish and a landing on one submission
  with no return; `failed=unknown` after `done` keeps failure unknown while
  still computing first pass from transitions. Missing finishes and failures
  contradicted by a later landing are counted in `missing_finishes` and
  `conflicts`. Assignments without a forecast are excluded.
* Keep private `.board-trials-v1.json` beside its journal. Writes are serialized
  by the single coordinator via atomic replace, capped at 2,048 assignments and
  1 MiB (leave room for finishes). A damaged, oversized or ambiguous file stops
  trial commands; ordinary board commands never read it. Inspect before retrying
  an uncertain write. Reports omit IDs and free text, but small groups may still
  reveal individual results—keep reports private.

## Assignment windows

Record `trial-start` at dispatch. With `enable-activity` in place, the
coordinator's usual board changes supply timestamps automatically. No agent
updates are required. Read `trial-report` for assignment time and `activity`
for observed phases. Time assigned can include waits and says nothing about
how long an agent spent coding.

The `execution` totals use one window per recorded launch. A claim alone
starts none. The first block, submission, replacement or completion ends
the window. A resume, return or second submission never extends it.
Replacement needs a new launch to start another window. A terminal failed
`trial-end` before any other stop uses measured `elapsed_s` when available.
Elapsed time through landing can include review and cannot stand in for
a missing submission time.

* `closed_intervals` includes measured zeroes. `ends_by_action` counts their
  endpoints. `assignment_seconds` sums durations. `covered_seconds` counts
  wall seconds covered by at least one assignment and `overlap_seconds` by
  at least two. `peak_assignments` counts simultaneous assignments.
* Launches without a stop or with a stop at or after `--until` count as
  `open_intervals`. Known stops without usable timing count as `missing_ends`.
  Neither contributes time. The log has no assignment numbers, so timestamps
  are matched in journal order only when counts agree for that task and
  action across all assignments. Missing repeated events, backwards times,
  an end after a later dispatch and older logs without block
  capture can leave gaps.
