# Design and recovery

Start with one trusted local folder and one coordinator. Only the coordinator
writes; agents report through it. Session IDs distinguish assignments and are
not passwords—anyone with write access can alter the files.

Start with the [parallel agent exercise](PARALLEL.md). The normal operator is
an agent coordinating several writers, while a person can follow progress via
views without approving routine transitions.

## Core lifecycle

1. Add a task with an ID, title and scope; it enters `ready`.
2. Claim it for a session. Competing claims fail. `block` and `resume` keep
   ownership.
3. If a writer disappears, preserve its work and `replace` the session. The old
   assignment cannot submit or close the new one.
4. `submit` a patch or revision for review; `return` sends corrections back to
   the same writer. Record verified landings with `done`.
5. Reopening the folder in a new process produces the same state.

The board records coordinator-supplied evidence only—it does not verify remote
repositories or enforce file access. Keep live folders on a local filesystem
and never let synchronized copies grant work.

## Internal contract

Single standalone Blood package `board` (namespace `board`). No network format
or long-term file compatibility is promised.

* `Task` holds `id`, `title`, `scope`, `lane`, `session`, `note`, `submission`,
  `landing`, `assignment: u64`, plus `handoff`, `scopes`, `prerequisites` and
  optional `origin`, `tags` and `return_reason` (omitted from JSON when empty).
  Replay derives the outstanding return reason from validated commands.
  Blocking and resuming preserve it. Resubmission and replacement clear it.
  Lanes are `ready`,
  `working`, `blocked`, `review`, `done`, `proposed` and `declined`.
* `Command` holds `action`, `id`, `session`, `value`, `scope` and `assignment`.
  Empty strings and `0` denote unused fields.
* `Board` holds `revision: u64` (starts at `0`) and `tasks: Vec<Task>`.
* Pure `decide(board: Board, command: Command) -> Decision` returns
  `.Applied(Board)` or `.Refused(str)`. Accepted changes advance `revision` by
  1; refusals leave the board unchanged. Inputs are validated on replay too.
* `load_board` and `save_board` need `std.sys.Fs` and fail with
  `std.sys.IoError` or `std.Malformed`. A missing root reads as empty; damaged
  records never read as empty. `save_board` returns `false` on conflict and
  never overwrites an existing decision or retries silently.
* Pure `render_html` and `render_markdown` produce standalone escaped snapshots
  with no remote assets, scripts or external requests.

## Command line

Use `bboard DIRECTORY ACTION ...`. Read commands print to stdout; errors print
JSON (`error`, `next`) to stderr with a nonzero exit. Common refusals add
`code` and `next_action` matching the [MCP error table](MCP.md#concurrency-and-recovery).
Run `bboard guide recovery` for offline instructions. See
[Coordinator workflow](docs/workflow.md) and [Proposals](docs/proposals.md) for
full read queries (`ready`, `next`, `plan`, `recommend`, `summary`, `health`,
`scope-check`, `changes`, `proposals`, `history`, `active`, `list`, `show`, `json`, `html`,
`markdown`).

| Action and arguments | Rule |
| --- | --- |
| `add ID TITLE SCOPE` | New unique ID; title in `value`. Optional `--scope`, `--after`, `--tag`. |
| `propose ID TITLE SCOPE` | Pending idea; no assignment or scope hold. Prerequisites must be ordinary tasks. |
| `discover ID TITLE SCOPE --from EXISTING_ID` | Pending follow-up with durable `origin` provenance distinct from `--after`. |
| `promote ID REASON --if-revision N` | Pending only; moves to `ready` keeping ID, order, scopes and prerequisites. |
| `decline ID REASON --if-revision N` | Pending only; final, excluded from completed work. |
| `claim ID SESSION [--if-revision N]` | Ready only; increments assignment and checks slash overlaps against held scopes. With `--if-revision N`, also requires the current revision. |
| `scope-check ID LABEL [LABEL]...` | Compare supplied labels to the declaration. Coverage runs from parent to child. Overlap runs both ways. No reservation changes. |
| `rescope ID SCOPE [--scope LABEL]... --if-revision REV` | Replace a proposed or ready declaration at the current revision. No ownership or handoff. |
| `rescope ID SESSION N SCOPE [--scope LABEL]... [--handoff REFERENCE] [--if-revision REV]` | Replace all scopes on the current working, blocked or review assignment. Keep the handoff unless replaced in the same decision. |
| `handoff ID SESSION N REFERENCE` | Active assignment; stores verbatim single-line reference (<=256 bytes). |
| `block ID SESSION N REASON` | Working to blocked; keeps scopes. |
| `resume ID SESSION N` | Blocked to working. |
| `replace ID SESSION N NEW_SESSION` | Active assignment to a different session; increments assignment, returns to working, clears stale evidence and handoff. |
| `submit ID SESSION N REFERENCE` | Working to review; keeps scopes. |
| `return ID SESSION N REASON` | Review to working; clears submission. |
| `done ID SESSION N EVIDENCE` | Review to done; preserves submission and landing, frees scopes. |

Outside `--if-revision`, `N` is the current assignment number. IDs and sessions
are 1–64 ASCII letters, digits, dots, underscores or hyphens. Never infer
authority from timestamps or free a claim on timeout.

Creation plans can carry [tags](docs/workflow.md#filter-by-tag). They are
immutable and play no part in ownership. `rescope` stores a canonical `Plan`
in `Command.scope` with empty prerequisites, no tags and no origin. `value` holds the optional private handoff. Only the scope list,
display string and explicit handoff can change. The assignment, lane, evidence,
links, creation intake and trial window survive. Replay checks exact conflicts
with other active claims. Live writes also check slash hierarchy and any
revision guard. This keeps older journals with historical slash overlaps
readable. Upgrade every reader and writer before the first `rescope` decision.
Older versions cannot replay it. See the [MCP schemas](MCP.md#tools) for
`board_scope_check` and `board_rescope`.

## Files, recovery and cutover

Each revision is one immutable `decision-N.md` containing a single canonical
fenced JSON command, paired with an empty `.board-revision-N` receipt. Replay
runs in numeric order through `decide`, ignoring unrelated notes and refusing
gaps, malformed files or missing decisions that have surviving receipts.
Publication uses an exclusive hard link and directory syncs; there is no
automatic retry on uncertain writes. See [Views and journal recovery](docs/views-and-recovery.md)
for details.

Before cutover from an existing register, test contention, replacement, stale
submissions, interrupted writes and reopening on invented tasks. Freeze the old
register, rehearse a one-way sanitized import, keep a verified backup and never
run two writable authorities. Future peer or VCS adapters are out of scope for
the local board.

## Activity design and acceptance example

A claim shows responsibility, not active work; review queue delay and active
review are distinct. Optional observations live outside the decision journal on
one host—no timer, polling or transcript access is required, and lost rows
never affect decisions. Background jobs (`job-*`) track separately and never
inflate the working agent count.

**Acceptance example:** Agent 1 codes minutes 0–6, reviews 6–8, then stops.
Agent 2 waits for capacity 0–4, codes 4–9, merges 9–10. A background check runs
2–7. The report spans 10 elapsed minutes: 4 minutes overlap, peak concurrency
2, average 1.4, coding 11 agent-minutes, review 2, merge 1, wait-capacity 4,
background job 5. Missing stops stay flagged as open intervals and are never
extended to read time.
