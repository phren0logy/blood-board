# Track one choice across tasks

A proposal suggests work. A question asks someone to choose. A block
holds an assignment until its owner can continue. Use them separately.
For example, two tasks may need the same ink choice while folding can
continue without it.

**Upgrade every reader and writer before the first question.** The same
journal holds task and question changes. Older readers cannot replay the
new actions. The task list and task history still count only tasks.

Keep every field suitable for sharing with board readers, including
read-only [MCP clients](../MCP.md). Use role names and short summaries.
Keep conversations, private references and secrets outside the board.
The named owner identifies who decides. BloodBoard cannot authenticate
an answer or deliver a message.

## Try a shared question

Use an empty disposable directory. The revision numbers below assume
these are the only writes. On an existing board, read the current revision
from `decisions` before each change.

```sh
root=$(mktemp -d)
bboard "$root" add leaf "Print a leaf" paper/leaf
bboard "$root" add stem "Print a stem" paper/stem
bboard "$root" decisions
bboard "$root" question D1 artist "Which ink for both prints?" "Blue dries faster" \
  --option "Blue dries fast but costs more" --option "Red costs less but dries slowly" \
  --task leaf --task stem --tag repo/demo/leaf --tag repo/demo/stem --if-revision 2
bboard "$root" enable-view
bboard "$root" asked D1 jay --if-revision 3
bboard "$root" decisions --tag repo/demo/stem
bboard "$root" answer D1 artist "Blue for both, on recycled paper" --if-revision 4
bboard "$root" decision-history --search ink
bboard "$root" changes --since 2 --only D1
```

Open **Decisions needed** on the HTML board after enabling the view.
Expand the question to see both task links and the tradeoffs. The example
assumes Jay presented the question once and the artist gave the exact
reply shown. After the answer, reload the board. The question leaves
the active view. Both tasks keep their previous state.

## Record and recover

- Search both lists before opening a question. Use one presenter. After
  a handoff, check whether the owner already saw it before asking again.
  Recording `asked` twice fails. A reply given directly can answer an open
  question without a separate presentation step.
- Use a fresh ID distinct from all task and question IDs. Owner and
  presenter use the same ID spelling rules. Options, task links and
  [tags](workflow.md#filter-by-tag) are optional and must be distinct.
  Link existing task IDs. A question can also stand alone. Use nonblank
  single lines of up to 2,048 UTF-8 bytes for each text field.
- Record only an explicit reply, including custom wording. Silence,
  a suggested default or a dismissed prompt leaves the question pending.
  Recheck permission, prerequisites and current assignments before taking
  action. No decision command changes task lanes, wakes a worker or
  reserves files.
- Use `withdraw ID REASON --if-revision N` to close an unanswered question.
  For changed circumstances create a new question, then use
  `supersede ID NEWER_ID --if-revision N`. The replacement must be newer
  and open, asked or answered. The earlier record keeps any answer.
- After a stale revision, interruption or lost reply, read `decisions`
  and `decision-history` again. Check the ID, status and recorded answer
  before retrying. A stale page alone never justifies repeating a write.
  Use [view recovery](views-and-recovery.md) if needed.

Both lists accept `--page N` (25 per page), `--tag TAG` (exact) and
`--search TEXT` (substring ignoring ASCII case). Open questions appear
oldest first and closed questions newest first by creation. Restart
paging when the revision changes. The change feed reports question
status transitions with intake `question` and assignment zero.
