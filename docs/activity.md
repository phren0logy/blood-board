# Activity

Activity capture is optional. It writes to a private local file beside the
journal and never grants work or changes the board revision.

## Record and read activity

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
  Saved submissions, returns, replacements and completions append best-effort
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

## Read trial records from an earlier version

Versions up to `1ae4203` could record assignment trials in
`.board-trials-v1.json` and use them for `reserve --sample` estimates.
Current versions have neither feature. They never read, change or delete
that file. Keep it private with the board.

To read an old report, build the earlier version in a separate checkout
with the toolchain pinned in its `package.blood`. Run it on a disposable
copy, never on the live board.

```sh
# From a BloodBoard checkout. Set board to the folder that holds decision-1.md.
old=$(mktemp -d)
git worktree add --detach "$old/source" 1ae4203
(cd "$old/source" && blood pkg fetch --frozen && blood build -o "$old/bboard")
cp -a "$board/." "$old/copy"
"$old/bboard" "$old/copy" trial-report
"$old/bboard" "$old/copy" trial-report --since 2030-01-01T00:00:00Z --until 2030-01-02T00:00:00Z
```

Copy the board while no command is writing to it. Bring the journal, its
receipts, `.board-trials-v1.json` and `.board-activity.tsv` together. The
report joins all of them. If the activity log was archived, restore the
matching one in the copy or assignment times will be missing. The old
version cannot replay journal actions added after it, so keep a copy
from before the upgrade if you need these reports. Current versions no
longer log `block` events, so later blocks count as `missing_ends`. See the
[earlier guide](https://github.com/phren0logy/blood-board/blob/1ae4203/docs/activity-and-trials.md)
for the fields. When finished, run `git worktree remove "$old/source"`
and delete the folder with the copy.
