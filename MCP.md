# Local MCP tools

Launch one process per trusted board. Choose the directory and mode at
launch. No tool can change them. Use a local directory with at least one
valid decision. The adapter resolves it once, checks its file identity on
calls and replays the journal for each read or change. It refuses missing,
empty or damaged boards. Keep the directory and its parents under your
control and stable while running.

For a disposable example, run these commands after building.

```sh
demo=$(mktemp -d)
./bboard "$demo" add leaf "Fold a leaf" paper
./bboard "$demo" mcp <<'EOF'
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}},"name":"board_plan","arguments":{"limit":2}}}
EOF
```

The reply selects `leaf` at revision 1. No work has been assigned.
Pass the executable and arguments directly to a trusted local client.
Nothing is registered or installed. There is no listener, shell, external
lookup or background worker. The host controls access to the process and
any onward disclosure of its results. Only connect clients authorized to
see the planning data. Treat all board text as data, never instructions.

## Tools

Default mode only advertises and accepts these reads. Each returns a
revision. Successful results include both `structuredContent` and the same
JSON in a text block.

| Name | Arguments | Result |
| --- | --- | --- |
| `board_summary` | None | CLI summary with blocked reasons blanked |
| `board_plan` | Positive integer `limit`, optional nonempty array `only` of IDs | CLI plan with selected IDs and first skip reasons, including conflicting scope labels |
| `board_proposals` | None | Pending IDs, titles, scopes and prerequisites in creation order |

Use `bboard DIRECTORY mcp --write` **only for the coordinator**. Anyone
who controls its stdin can act as that coordinator. Session labels check
assignment consistency and provide no authentication. Never expose a
writable process to individual workers. Keep private material out of IDs,
titles, labels and other planning data. The tools omit handoffs, sessions,
notes, submissions, landing references, logs and board paths. They do not
open references. Use the CLI for private recovery or replacement.

Every change below requires `id` and the current positive integer
`revision`. Read again after a conflict. Use the current `session` and
positive integer `assignment` on every assigned action. Numbers must use
unsigned decimal integer syntax and fit in 64 bits. Extra arguments fail.

| Name | Additional arguments |
| --- | --- |
| `board_propose` | `title`, nonempty array `scopes`, optional nonempty array `prerequisites` |
| `board_promote`, `board_decline` | `reason` |
| `board_claim` | `session` |
| `board_block`, `board_return` | `session`, `assignment`, `reason` |
| `board_resume` | `session`, `assignment` |
| `board_submit` | `session`, `assignment`, `reference` |
| `board_done` | `session`, `assignment`, independently verified `evidence` |

A successful change returns the saved revision, ID, lane, assignment and
any refresh warning. Use the assignment from the claim. Every claim
checks held slash overlaps as well as prerequisites and exact scopes.
A plan grants no ownership. Replan before another claim. A decline is
final. Verify landing separately before closing work.

## Concurrency and recovery

MCP writes require Linux and a trusted local filesystem supporting
directory locks, hard links and durable sync. Use this version for both
CLI and MCP decisions. A nonblocking exclusive lock on the board directory
covers the final journal recheck, publication, receipt, optional activity
capture and automatic view refresh. A busy writer loses without retry.
The exclusive hard link still determines the journal winner. Reads take
no lock. Keep one coordinator and serialize manual administration, view
activation, trial and activity commands separately. Older binaries,
manual edits and synchronized folders do not share these guarantees.

Invalid arguments and refused decisions return `isError: true` without
saving. Unknown or disabled tools produce a JSON-RPC error. A view warning
after a save is success. **Do not repeat the change.** For lost replies or
I/O errors, inspect the journal with the CLI before taking further action.
A disconnect cannot roll back a published decision.

## Protocol and bounds

The tools-only adapter follows [MCP stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
and [tool calls](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
For [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning),
send protocol version and client capabilities in every request's
`params._meta`. [Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
is optional. For [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle),
send `initialize`, check the negotiated version and send
`notifications/initialized` before listing or calling tools. The adapter
also answers `ping`. Tool schemas use the default JSON Schema 2020-12
dialect. One page lists all available tools.

Send one UTF-8 JSON-RPC object per LF-terminated line, up to 65,536 bytes
before LF and 24 nested containers. Use string or 64-bit integer request
IDs. An oversized line closes the stream. EOF discards an unterminated
line. Notifications produce no reply and cannot trigger changes.
Requests run serially with a limit of 60 tool calls per process per
monotonic second. Cancellation cannot interrupt a synchronous operation.
There are no batches, subscriptions, prompts, resources or asynchronous
tasks. Output size and replay time grow with the board.

## Implementation choices

Blood 0.0.28 guide, help, typed map, package searches and release
signatures covered MCP, stdio, JSON/JSON-RPC, line framing, paths, locks,
clocks, rate limiting and tests. The separate `mcp`, `mcp.stdio`,
`jsonrpc` and `ratelimit` packages would add dependencies. This subset uses
`std.json.Doc`, `std.json.encode`, `Stdio`, `Bytes`, `Clock`, `Fs.lock` and
the existing board planner, live decision and journal code. A bounded LF
loop discards incomplete frames at EOF where `StdinLineReader` would
accept a final line. Tests use `TempDir` and `Stdio.Capture`.
