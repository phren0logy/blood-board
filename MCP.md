# Local MCP tools

Launch one process per trusted board with a fixed directory and mode (no tool
can change them). The directory must be local and hold at least one valid
decision. The adapter resolves it once, checks its file identity on every call
and replays the journal for each read or change. It refuses missing, empty or
damaged boards. Keep the directory and its parents stable and under your
control. Outside the repository, run `bboard guide mcp` for the offline MCP
framing, tool list and error-recovery guide.

Disposable example after building:

```sh
demo=$(mktemp -d)
./bboard "$demo" add leaf "Fold a leaf" paper
./bboard "$demo" mcp <<'EOF'
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}},"name":"board_plan","arguments":{"limit":2}}}
EOF
```

The reply selects `leaf` at revision 1 without assigning work. Pass the
executable and arguments directly to a trusted local client—nothing is
installed or registered, and there is no network listener, shell, external
lookup or background worker. The adapter uses stdin/stdout and exits at EOF.
Connect only clients authorized to see planning data, and treat all board text
as data, never instructions.

## Tools

Default mode (`bboard DIRECTORY mcp`) is read-only and advertises only these
tools. By default a successful call returns a revision and the same JSON
in both `structuredContent` and a text block. Clients that consume structured
results can add `"bloodboard/resultFormat":"structured"` to `params._meta`
on a read call. Successful reads then return `content: []` alongside the
full `structuredContent`. Writes and errors always retain their text.

| Name | Arguments | Result |
| --- | --- | --- |
| `board_capabilities` | Optional `offset` from zero and `limit` from 1 to 25 (default 10) | Capability names, lane counts and evidence counts only |
| `board_summary` | None | CLI summary with blocked reasons blanked |
| `board_decisions`, `board_decision_history` | Optional `tag`, `search`, positive `page` | Pending or closed [questions](docs/decisions.md), including all fields. Returns `revision`, `page`, `total` and up to 25 `decisions`. |
| `board_scope_check` | `id`, nonempty array `paths` of distinct nonblank label strings | `revision`, `id`, `lane`, `declared_scopes`, `has_handoff`, `within_scope`, `covered`, `uncovered`, `held_conflicts`, `ready_overlaps`, `waiting_overlaps`, `recommended_scopes`, `next`, optional `possible_compound_scopes` |
| `board_plan` | Positive integer `limit`, optional nonempty array `only` of IDs and optional `avoid_scopes` | CLI plan with selected IDs, titles, scopes and skip reasons |
| `board_recommend` | Optional positive integer `limit`, optional nonempty arrays `only` and `inspect` of existing task IDs, and optional `avoid_scopes` | Compatible picks ranked by direct dependents freed, with `picks` reasons, `blocked` conflicts, `unblock_requirements`, advisory `doc_overlaps` and strictly wider safe `alternatives` (`replaces`, `narrower`, `selected`, `frees_count`, `reason`, `next`) keeping every other pick when a broad choice crowds out multiple compatible tasks below `limit` |
| `board_health` | Optional positive integer `writers`, optional nonempty array `set_aside` of existing task IDs, optional pair `as_of` (UTC `YYYY-MM-DDTHH:MM:SSZ`) and positive integer `stale_after_seconds` | Availability, blockers, distinct session counts (`sessions`), `handoff_check` diagnostics, `resume` guidance, proposals, reviews and assignment IDs. Session names, aliases, handoff references, blocker notes and board paths are omitted |
| `board_changes` | Nonnegative integer `since`, optional nonempty array `only` of existing IDs, optional positive integer `assignment` requiring `only`, optional string `expect` requiring `assignment` | Ordered transitions after `since`, current `revision` and, when requested, full-journal `assignment_checks` |
| `board_proposals` | Optional exact, case-sensitive `tag` | Pending IDs, titles, scopes, prerequisites, tags and any `origin` in creation order |
| `board_reserve` | Nonempty array `leads` of `{name, target, status, candidates}` (`status` is `available` or `held`, `candidates` may be empty) | Independent lead plans, cross-lead `competition`, one disjoint `joint` allocation and per-lead `two_batch` shortfall (`shared`, `waiting`, `held`) at one revision; held leads select nothing; no sample or trial inputs |
| `board_wake` | Nonnegative integer `since`, optional nonempty array `only` of IDs | Dry-run launcher wake check (`status`: `wake` or `quiet`, `next_cursor`, `wakes` with `id`, `role`, `reason`, `dedupe_key`, `revision_guard`). Quiet when repeated with acknowledged cursor; `since: 0` catches open reviews on restart; never triggers reassignment |

For a short overview call `board_capabilities` with `{"limit":3}`. The
`capabilities` array follows first appearance in task order. Each entry
has `capability`, `lane_counts` and `evidence_counts`. Add the number
returned to `offset` until you reach `total` groups or get an empty page.
`ungrouped_count` counts tasks without a capability. No card titles, IDs,
evidence text, references or limitations appear. Use nonprivate capability
names. Counts alone cannot establish completion.

The returned `revision` covers journal decisions and `context_revision` counts
appended entries in `.board-context.jsonl`. Context edits advance
`context_revision` without changing `revision`; restart pagination from
`offset` `0` whenever either `revision` or `context_revision` changes. Context
entry stays CLI-only because the journal revision cannot guard a competing
context change. Use small pages and journal deltas to keep both result formats
short. Journal deltas omit context edits.

`board_summary.ready` lists individually claimable tasks. The subset
`ready_alternatives` names conflicts with earlier picks in the oldest-first
plan. Waiting tasks include every unfinished prerequisite
and every held overlap, including parent and child paths. `board_scope_check`
separates claimable `ready_overlaps` from `waiting_overlaps`.

`board_plan` and `board_recommend` keep their top-level `selected` IDs.
The parallel `selected_tasks` list gives only `id`, `title` and `scopes`
in selection order. For example, a selection of `["leaf"]` could have
`[{"id":"leaf","title":"Fold leaf","scopes":["paper","edge"]}]`.
Each `board_reserve` selection includes the same fields. Promotion notes,
return reasons and blocker notes stay private.

Recommendations default to all compatible picks. Planning tools (`board_plan`,
`board_recommend`, `board_reserve`) never claim work or save holds.
These tools and `board_health` list all unfinished prerequisites in declaration
order, then every overlapping label pair with each holder's lane and ID,
including holders that are also prerequisites. Conflicts within a batch
name the first conflicting pick.

To fill a batch around shared scopes, pass
`{"limit":2,"avoid_scopes":["craft/lathe","contract:ink"]}` to `board_plan`
or `board_recommend`. The array must be nonempty and contain only nonblank
single-line strings without NUL, CR or LF. Invalid values return
`invalid_arguments` without echoing the labels. Path overlap is checked
in both directions and `contract:` labels match exactly.

With this option the result includes the distinct `avoided_scopes` in
request order and `avoided_collisions`, which may be empty. Each collision
lists the `id` of an otherwise-ready candidate within `only` in journal
order and distinct `colliding_scopes` pairs with `task_scope` and
`avoided_scope`. Recommendation picks and forecasts exclude overlapping
tasks and discount overlapping direct dependents. When an inspected or
empty-batch row overlaps, `unblock_requirements` reports its
`colliding_avoided_scopes` and advises checking them before considering the
task. The option is advisory and saves no hold. Live claims still check the
journal at the supplied revision.

For example, call `board_recommend` with
`{"only":["oar","sail"],"inspect":["glaze"]}` to explain glaze alongside
the same picks. Only `unblock_requirements` changes. It lists inspected
tasks in request order, once each, even outside `only`. When `selected`
is empty, it also lists any remaining ready candidates in the filter
waiting on prerequisites or scopes. With picks and no `inspect` it is empty.
Invalid or unknown inspection IDs fail the whole call without echoing them.

Each row gives `id`, `lane` and `next`. For ready and proposed tasks,
`unfinished_prerequisites` (by `id`) and `other_scope_holders` (by `holder`)
include lanes and distinct `colliding_held_scopes`. The `conflicting_picks`
array gives every overlapping `pick` in selection order and its distinct
`colliding_pick_scopes`. A prerequisite appears only in the first list,
even when selected or holding scopes. Every prerequisite must reach `done`.
`board_rescope` cannot clear one. If only picks conflict, defer those picks
to claim the inspected ready task with the current revision. Replan after
each claim.

Pass `{"set_aside":["kiln_schedule"]}` to omit that task from
`remaining_working` and `active_work_in_progress`. Only requests with
`set_aside` return `remaining_working` and `blocked_tasks` (task IDs in journal
order, including empty lists), `set_aside` (IDs and lanes in first occurrence
order), and `counts.remaining_working` and `counts.set_aside_working`
(including zero counts). `counts.working` always counts all working cards.
If only set-aside working
cards with no handoff issues remain open, resume reports
`only_set_aside_working`. Scopes and handoff checks still cover every active
claim. Malformed arrays or IDs give `invalid_arguments`. Unknown IDs give
`unknown_task`.

`handoff_check` lists `missing_handoffs`, `shared_session_cards`,
`returned_without_resubmission`, `old_open_observations`, `action_ids` and
`items` with severity `info` or `check_needed`. With no claimable work,
`resume` gives a status and options for outstanding reviews, interrupted
handoffs, blocked claims, pending proposals, scope and prerequisite blockers,
and active work. Informational `shared_session` items and named `held` leads
never authorize automatic dispatch, retry, or claim release.

`board_health` keeps tasks with both kinds of blocker in `blocked_prerequisites`
and adds `held_scope_overlap` to that resume option's evidence.
`integration_candidates` lists a waiting task only if every unfinished
prerequisite is in review and no holder outside `awaiting_review` overlaps it.

`board_recommend` returns one `doc_overlaps` entry per blocker when a ready
task has completed prerequisites, at least one non-Markdown scope and only
exact shared `.md` collisions outside `contract:` across all picks and holders.
Each entry contains `id`, the blocking task ID in `blocking_pick`,
`blocking_lane` (`recommended`, `working`, `blocked` or `review`),
`shared_docs`, `disjoint_scopes` and `next`. Keep each shared document with
one owner and pass proposed prose in the handoff. `board_claim` still
enforces Markdown reservations.

`board_recommend` and `board_health` return advisory `held_bottlenecks`.
Each `holder` is the sole active blocker of at least one ready task with
completed prerequisites. The row includes its `lane`, `colliding_held_scopes`
and `next`. If its scopes cleared, `unblocks_compatible` could fit alongside
existing picks in rank order. The recommendation respects `only` and
`limit`, and health considers all candidates. `frees_count` counts the
direct dependents those extra tasks could individually free in this forecast.
Each row stands alone. It exposes declared labels and task IDs without
sessions, private notes, handoff references or board paths.

No forecast releases a reservation. Preserve intentional holds until their
reopen condition clears. For working or review tasks use `board_scope_check`
with actual paths before any `board_rescope` on an upgraded board, then replan.

`board_reserve` follows [reserve rules](docs/reserve.md) without sample or trial
inputs and never reads trial files (optional `trial-*` commands are CLI-only).
Health reports worker capacity and agent liveness as unknown.

Start `board_changes` with `{"since":0}` for the full history. Pass the returned
`revision` as the next `since`. The current revision returns an empty `changes`
array and a future revision fails. Each transition includes `revision`, `id`,
`action`, `from_lane`, `lane`, `assignment`, replay-derived creation `intake`
(`add`, `propose`, `discover` or `question`), and any `origin`, without sessions or notes.
Restrict the rows with `only`. Invalid or unknown IDs fail the whole request.
Only a replacement includes `replaced_assignment`. Filtering by either the
outgoing number or the incoming `assignment` keeps that transition.

After losing a submission reply, call `board_changes` with the original
assignment number, for example
`{"since":0,"only":["kite"],"assignment":1,"expect":"patch-v2"}`.
Read `assignment_checks` even when `changes` is empty. Each distinct ID has
one [status and next step](docs/workflow.md#recover-a-lost-reply), acceptance
flags, submission and return counts, available event revisions and the
current assignment and lane. A later owner's landing leaves
`landing_accepted` false on the earlier assignment.

Supply `expect` only for an exact comparison with the latest accepted
submission and the recorded landing for that assignment. Use a nonblank
single line of at most 512 UTF-8 bytes. The response includes
`expected_submission_match` and `expected_landing_match` only when asked.
It omits both the supplied value and the stored references. A return keeps
the last accepted submission in history. A newer submission can turn a
previous match into a mismatch. Never infer permission to retry from it.

Use `bboard DIRECTORY mcp --write` **only for the coordinator**. Anyone who
controls stdin can act as that coordinator; session labels check assignment
consistency and provide no authentication. Never expose `--write` to workers.
Keep private material out of IDs, titles, labels and other planning data. MCP
tools omit handoffs, sessions, notes, submissions, landing references, logs and
board paths, and never open references. Use the CLI for private recovery or
replacement.

Every write requires `id` and the current positive integer `revision` (reread
after a conflict), plus `session` and positive integer `assignment` on assigned
actions. Integers must be unsigned 64-bit decimal; extra arguments fail.

| Name | Additional arguments |
| --- | --- |
| `board_question` | `owner`, `question`, `recommendation`, optional nonempty arrays `tasks`, `tags`, `options` |
| `board_asked` | `presenter` |
| `board_answer` | `owner`, `answer` from the named owner |
| `board_withdraw` | `reason` |
| `board_supersede` | `replacement` (newer question ID) |
| `board_propose` | `title`, nonempty array `scopes`, optional nonempty arrays `prerequisites` and `tags` |
| `board_discover` | Same as `board_propose` plus `origin`, an existing task ID |
| `board_promote`, `board_decline` | `reason` |
| `board_claim` | `session` |
| `board_rescope` | Nonempty array `scopes` of distinct nonblank strings. Include both `session` and `assignment` for working, blocked or review tasks. Omit both for proposed or ready tasks. |
| `board_block`, `board_return` | `session`, `assignment`, `reason` |
| `board_resume` | `session`, `assignment` |
| `board_submit` | `session`, `assignment`, `reference` |
| `board_done` | `session`, `assignment`, independently verified `evidence` |

`board_discover` records a pending follow-up. Its `origin` corresponds to CLI
`--from` and adds no prerequisite. Check [journal compatibility](docs/proposals.md#journal-compatibility)
before using it.

Upgrade readers and writers before using [tags](docs/workflow.md#filter-by-tag).
Supply distinct values such as `["kit/kite","team/blue"]`. Tags never hold scopes.

Use one literal label per `scopes` entry for `board_propose`,
`board_discover`, and `board_rescope`. For two labels, pass
`["paper/red","ink"]`. The display summary is joined automatically.
A string such as `"red, blue"` represents one literal label.

Use `board_scope_check` with `{"id":"leaf","paths":["paper/red","ink"]}`
to compare supplied labels. A parent covers a child in one direction only.
`contract:` labels match exactly. Overlap lists give other IDs in either
direction. Check authority before adopting any recommendation. Only a boolean
reports handoff presence. Keep private paths out of planning labels.

Before promoting, review `declared_scopes`. The optional advisory
`possible_compound_scopes` lists comma-joined labels whose trimmed parts
are all nonempty and separately declared. `recommended_scopes` keeps
every declared label. If a pending proposal accidentally includes a
display summary, prefer `board_decline` with the returned revision and
then recreate the proposal with a fresh ID and individual labels.

Upgrade every reader and writer before the first `board_rescope`. Older
versions cannot replay the new decision. For example,
`{"id":"leaf","revision":1,"scopes":["paper","ink"]}` replaces the complete
declaration on the unclaimed example above. Omitted labels lose protection.
Active corrections refuse overlaps with other held tasks and preserve
ownership, lane and evidence. Closed tasks cannot change. Use the
[CLI](docs/workflow.md#check-and-correct-scopes) to replace a private handoff
in the same decision. MCP keeps the existing reference and rejects `handoff`.

Upgrade all readers before using [shared decisions](docs/decisions.md).
All question fields, including answers, are visible to read-only clients.
Question writes return `revision`, `id`, `status` and `warning`. They do not
send messages or authorize work. Use `board_changes` with `only` and the
question ID to recover status transitions. Omit assignment filters.

A successful task write returns the saved `revision`, `id`, `lane`, `assignment` and
any refresh `warning`. Every `board_claim` enforces held slash-overlap checks,
prerequisites and exact scopes; replan before another claim. A decline is final.
Verify landing separately before `board_done`.

## Concurrency and recovery

MCP writes require Linux and a trusted local filesystem with directory locks,
hard links and durable sync. Use this version for both CLI and MCP writes. A
nonblocking exclusive directory lock covers final journal recheck, publication,
receipt, optional activity capture and automatic view refresh; a busy writer
fails without retry, and the exclusive hard link still decides the journal
winner. Reads take no lock. Serialize manual administration, `enable-view`,
trial and activity commands separately. Older binaries, manual edits and
synchronized folders do not share these guarantees.

Tool failures keep the text explanation and set `isError` to true.
Read `structuredContent.code` and `structuredContent.next_action` to
recover without parsing the message. Unknown or disabled tools and
malformed requests still use JSON-RPC errors.

| Code | Next action | What to do |
| --- | --- | --- |
| `stale_revision`, `board_conflict`, `claim_refused` | `replan` | Nothing saved. Call `board_plan` with `{"limit":1}` and reconsider the action at the new revision. Never just replace the revision and retry. |
| `decision_refused` | `review_decision` | Check the lane in `board_summary` and verify assignment details privately in the CLI. |
| `future_revision` | `read_summary` | Check the board and revision before choosing a change cursor. |
| `unknown_task` | `check_ids` | Compare IDs with `board_summary` or check with the coordinator. |
| `ownership_mismatch` | `verify_ownership` | Stop. Verify the owning session and current assignment privately with `show ID` before proceeding. |
| `unmet_prerequisites` | `check_prerequisites` | Inspect `board_summary.waiting`, wait for all prerequisites to land and replan. |
| `invalid_arguments` | `check_schema` | Read the input schema in `tools/list`. |
| `decision_too_large` | `shorten_input` | Shorten the decision before resubmitting. |
| `rate_limited` | `wait_one_second` | Wait one second before calling again. |
| `board_changed`, `missing_journal` | `stop` | Verify the directory and journal locally. |
| `context_unavailable` | `inspect_context` | Have the coordinator inspect local context before relying on counts. |
| `board_unavailable` | `inspect_journal` | A change may have been saved. Inspect the journal privately before repeating it. |

A view warning after a save is success. **Do not repeat the change.**
For a lost reply, check `board_changes` or inspect the journal privately
with the CLI. Disconnecting cannot roll back a published decision.

## Protocol and bounds

This tools-only adapter follows [MCP stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
and [tool calls](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
For [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning),
include protocol version and client capabilities in `params._meta`
([discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
is optional). For [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle),
send `initialize`, check the negotiated version and send
`notifications/initialized` before listing or calling tools. `ping` is
supported. Tool schemas use JSON Schema 2020-12 and fit on one page.

Send one UTF-8 JSON-RPC object per LF-terminated line, up to 65,536 bytes
before LF and 24 nested containers, with string or 64-bit integer request IDs.
An oversized line closes the stream; EOF discards an unterminated line.
Notifications produce no reply and cannot mutate state. Requests run serially
(limit: 60 tool calls per process per monotonic second); cancellation cannot
interrupt a synchronous call. There are no batches, subscriptions, prompts,
resources or async tasks. Output size and replay time grow with the board.

## Implementation choices

Blood 0.0.28 guides, typed maps and package searches were checked before
implementing. To avoid extra dependencies (`mcp`, `mcp.stdio`, `jsonrpc`,
`ratelimit`), this subset uses `std.json.Doc`, `std.json.encode`, `Stdio`,
`Bytes`, `Clock`, `Fs.lock` and the existing planner, decision and journal
modules. A bounded LF loop discards incomplete frames at EOF where
`StdinLineReader` would accept a final line. Tests use `TempDir` and
`Stdio.Capture`.
