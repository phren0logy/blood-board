# The first usable board

Start with a trusted local folder and one coordinator. The coordinator
is the only writer. Agents can request work or report results through
that coordinator. Session IDs distinguish assignments and are not
passwords. Anyone with write access to the folder can change its files.

Start with the [parallel agent exercise](PARALLEL.md). The normal operator
is an agent coordinating several writers. A person can check progress
without approving routine transitions.

## A short day on the board

1. Add a task with an ID, title and scope. It appears in Ready.
2. Claim it for a session. Another claim must fail even if the agents
   share a display name. Block and resume without losing ownership.
3. If the writer disappears, preserve the old work and explicitly replace
   the session. The old assignment cannot submit or close the new one.
4. Submit a revision or a patch reference for review. A correction goes
   back to the same writer. Record the verified landing or the conclusion
   of a research task. Done work leaves the default active list.
5. Reopen the folder in a new process. It must give the same answers.

The board records evidence supplied by the coordinator. It cannot verify
a remote repository or enforce access to source files. Keep live folders
on a local filesystem. Never let two synchronized copies grant work.

## Initial integration contract

Use a single standalone Blood package named `board`, namespace `board`.
The following shapes describe the first internal interface. No network
format or long-term file compatibility is promised.

* `Task` has string fields `id, title, scope, lane, session, note, submission, landing`
  and a u64 `assignment`. Stable lane values are `ready`, `working`,
  `blocked`, `review` and `done`. Ideas use `proposed` and `declined`.
* `Command` has string fields `action, id, session, value, scope` and a
  u64 `assignment`. Empty strings and zero denote unused fields.
* `Board` has a u64 `revision` and `tasks: Vec<Task>`. The first empty
  board has revision zero. Derive equality and standard JSON for all three.
* The pure function `decide(board: Board, command: Command) -> Decision`
  returns `.Applied(Board)` or `.Refused(str)` with a useful reason.
  Only an accepted change advances revision, exactly once. Refusals leave
  the original untouched. Validate inputs on replay as well as first use.
* `load_board(root: str) -> Board` and
  `save_board(root: str, before: Board, command: Command, after: Board) -> bool`
  need std.sys.Fs and fail with std.sys.IoError or std.Malformed. A missing
  root reads as empty. A damaged record must never read as empty. False
  means the position was taken or the snapshot was stale. Never replace
  an existing decision or silently retry a conflicting command.
* Pure `render_html(board: Board) -> str` and
  `render_markdown(board: Board) -> str` produce standalone views.
  Neither creates a second source of authority. Escape untrusted text.
  Keep remote assets, scripts and external requests out of the page.

## Command line

Use `bboard DIRECTORY ACTION ...`. Read commands are `ready`, `next --limit N`,
`summary`, `proposals`, `active`, `list`, `show ID`,
`json`, `html` and `markdown`. Send output to stdout so a user can
save a page wherever they want. Send errors to stderr and exit nonzero.
An HTML page is a snapshot. Regenerate after changes.

| Action and arguments | Rule |
| --- | --- |
| `add ID TITLE SCOPE` | New unique ID. Put the title in value. |
| `propose ID TITLE SCOPE` | Same plan options as add. No assignment or scope reservation. Only ordinary tasks can be prerequisites. |
| `promote ID REASON --if-revision N` | Pending only. Keep the ID and plan. Move to Ready without claiming. |
| `decline ID REASON --if-revision N` | Pending only. Final, excluded from completed work. |
| `claim ID SESSION` | Ready only. Increment assignment. Refuse an exact scope already held by another active task. |
| `claim ID SESSION --if-revision N` | Require board revision N and apply the plan's slash overlap checks to held scopes. Save an ordinary claim. |
| `block ID SESSION N REASON` | Working to blocked. Keep the scope. |
| `resume ID SESSION N` | Blocked to working. |
| `replace ID SESSION N NEW_SESSION` | Require current identity and a different new session in value. Increment assignment. Return to working and clear stale evidence. |
| `submit ID SESSION N REFERENCE` | Working to review. Keep the scope. |
| `return ID SESSION N REASON` | Review to working. Clear submission. |
| `done ID SESSION N EVIDENCE` | Review to done. Preserve both submitted and landed evidence. Free the scope. |

Proposal decisions check the live revision from `proposals` and record the
reason in value. Replay checks the transition and restores the reason in note.
Outside `--if-revision`, N is the current assignment number. The last argument after N, when
present, goes in value. Check current session and number on every assigned
action. IDs and sessions are short ASCII tokens. Scopes are explicit
resource labels. Bare claims compare for exact equality. The coordinator still checks
overlapping paths and shared interfaces. Do not infer authority from a
timestamp or free a claim on timeout.

## Files and recovery

Store one immutable Markdown decision per revision with one fenced JSON
command. Replay in numeric order through the same decision function.
Ignore unrelated notes. Refuse gaps, malformed decisions and invalid
transitions. Publish a complete record without replacing a prior writer's
record. Confirm durability before reporting success. If a reply disappears,
inspect current state and the decision before repeating an action.
The first release has no automatic retry of an uncertain write.

## Cutover

Use invented tasks until claim contention, replacement, stale submissions,
interrupted writes and reopening pass. Then rehearse a one-way import of
a sanitized board snapshot. Compare active owners, assignments, blockers,
submission references and landing evidence. Freeze the previous register
before switching. Retain a readable backup and a tested way back. Never
operate two writable authorities.

A future peer adapter can carry proposals and committed decisions using
Circulation. A future Jujutsu adapter can attach change IDs alongside
verified commit IDs. Neither is required to use the local board.

## How much work is happening at once?

A task can spend half an hour in review while the reviewer works on
something else. Count the queue delay and the review separately. A claim
shows responsibility. Only an observed start shows that an agent began
working.

Keep optional observations outside the decision journal. A coordinator
or launcher can supply a session alias, task ID and phase when it already
has a reason to contact the board. Record the time on one host. No timer,
polling, transcript access or per-agent reporting loop is required. Loss
of these observations affects the report alone. It cannot change a claim,
reverse a decision or make an accepted command look like a failed write.

Report the observation window, peak and average working agents, time by
phase, and closed tasks. Distinguish writing code, reviewing, running
local checks, CI, integration and coordination. Show waits separately.
A background build can outlive its author. Its minutes belong to the job
and never increase the agent count. Keep unclassified work visible.
When no usable observations exist, say so. Show when the data ends so a
snapshot left open overnight cannot imply that agents are still running.

### Acceptance example

One agent codes from minute zero to six, reviews until minute eight, then
stops. Another waits for capacity from zero to four, codes until minute
nine and merges until minute ten. A background check runs from minute
two to seven.

The report covers ten elapsed minutes. Two agents overlap for four
minutes. Peak concurrency is two and average concurrency is 1.4. Coding
accounts for eleven agent-minutes, review for two and merging for one.
Show four minutes waiting for capacity and five minutes of background
checks separately. If the last stop is missing, flag the open interval.
Do not quietly extend it to the time someone happens to read the report.
