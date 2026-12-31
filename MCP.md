# Local MCP tools

Launch one process per trusted board with a fixed directory and mode (no tool
can change them). The directory must be local and hold at least one valid
decision. The adapter resolves it once, checks its file identity on every call
and replays the journal for each read or change. It refuses missing, empty or
damaged boards. Keep the directory and its parents stable and under your
control.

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
tools. Each returns a revision, with both `structuredContent` and the same JSON
in a text block.

| Name | Arguments | Result |
| --- | --- | --- |
| `board_summary` | None | CLI summary with blocked reasons blanked |
| `board_plan` | Positive integer `limit`, optional nonempty array `only` of IDs | CLI plan with selected IDs and first skip reasons |
| `board_recommend` | Optional positive integer `limit` and optional nonempty array `only` of IDs | Compatible picks ranked by direct dependents freed, with reasons and blocked alternatives |
| `board_health` | Optional positive integer `writers` | Availability, blockers, proposals and reviews that could unblock waiting tasks. With `writers`, reports how many compatible choices two batches still need. Claims needing attention include only `id`, `lane`, `assignment` and `has_handoff` |
| `board_changes` | Nonnegative integer `since` | Ordered transitions after `since`, with the current `revision` and no sessions |
| `board_proposals` | None | Pending IDs, titles, scopes, prerequisites and any `origin` in creation order |
| `board_reserve` | Nonempty array `leads` of `{name, target, status, candidates}` (`status` is `available` or `held`, `candidates` may be empty) | Independent lead plans, cross-lead `competition`, one disjoint `joint` allocation and per-lead `two_batch` shortfall (`shared`, `waiting`, `held`) at one revision; held leads select nothing; no sample or trial inputs |

Recommendations default to all compatible picks. Planning tools (`board_plan`,
`board_recommend`, `board_reserve`) never claim work or save holds.
`board_reserve` follows [reserve rules](docs/reserve.md) without sample or trial
inputs and never reads trial files. Health reports worker capacity and agent
liveness as unknown.

Start `board_changes` with `{"since":0}` for the full history. Pass the returned
`revision` as the next `since`. The current revision returns an empty `changes`
array and a future revision fails. Each transition includes `revision`, `id`,
`action`, `from_lane`, `lane`, `assignment` and any `origin`.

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
| `board_propose` | `title`, nonempty array `scopes`, optional nonempty array `prerequisites` |
| `board_discover` | Same as `board_propose` plus `origin`, an existing task ID |
| `board_promote`, `board_decline` | `reason` |
| `board_claim` | `session` |
| `board_block`, `board_return` | `session`, `assignment`, `reason` |
| `board_resume` | `session`, `assignment` |
| `board_submit` | `session`, `assignment`, `reference` |
| `board_done` | `session`, `assignment`, independently verified `evidence` |

`board_discover` records a pending follow-up. Its `origin` corresponds to CLI
`--from` and adds no prerequisite. Check [journal compatibility](docs/proposals.md#journal-compatibility)
before using it.

A successful write returns the saved `revision`, `id`, `lane`, `assignment` and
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

Invalid arguments and refused decisions return `isError: true` without saving;
unknown or disabled tools return a JSON-RPC error. A view warning after a save
is success—**do not repeat the change.** For lost replies or I/O errors,
inspect the journal with the CLI first; a disconnect cannot roll back a
published decision.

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
