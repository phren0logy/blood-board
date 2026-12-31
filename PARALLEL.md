# Parallel agent exercise

One coordinator should be able to stop mid-day and hand off to another without
reading prior conversation. This acceptance plan exercises scheduling conflicts
and recovery on invented data.

## Coordinator questions

Keep `active` and `ready` answers short; fetch full briefs only for tasks worth
starting. Verify an assignment before spending time on review, and fill free
slots with independent work while reviewing—never invent tasks just to fill a
slot.

| Question | Evidence needed |
| --- | --- |
| Can two agents start now? | Prerequisites landed, write scopes disjoint, host has capacity. |
| Who is working? | Task ID, session, assignment number, scope and last blocker. |
| Can this enter review? | Matching assignment, accessible patch/commit, intended base, diff within scope. |
| Is a dependent ready? | Required change present in target and required checks passed together. |
| How to recover a missing reply? | Durable decision and task state, plus launcher or remote target when external state is in doubt. |

## Exercise a scheduling conflict

Use two disposable repositories with invented content, reserving one checkout
and tool store per active writer. A scope names a shared resource across
checkouts, so a new branch cannot free it.

| Task | Writes | Start condition |
| --- | --- | --- |
| A — Change the reader | library / reader | Ready immediately |
| B — Explain the output | manual / usage | Ready immediately |
| C — Adjust the same reader | library / reader | Wait for A to release its scope |
| D — Check both together | examples / consumer | Wait for A and B to land |

1. Claim A and B for separate sessions before launching either. `ready` must
   exclude C (held scope) and D (unfinished prerequisites).
2. Block A on a missing example. B finishes independently; verify B's landing
   and mark it `done`. C stays reserved by A.
3. Restart the coordinator. It must see A's blocker, B's landing and D's
   remaining prerequisite. Never launch a second writer on a guess—check the
   launcher first.
4. Preserve A's patch and `replace` its session. Submit from both old and new
   sessions; only the new assignment enters review. C stays blocked until A
   lands, and a stale submission cannot reopen completed work.
5. C and D can run in parallel once A and B land. If C changes the base before
   D lands, verify whether D's evidence still applies. A failed check returns
   to its writer with a reason and never silently frees the scope.

## Scope of the local board

Record shared labels with `--scope` and D's prerequisites with `--after A
--after B`. Use `summary`, `next --limit 2`, `plan` or `recommend` to pick
disjoint work, confirm host capacity and claim before launching. Store a short
private handoff per assignment (brief, repo/base, paths, host/checkout,
launcher ref) and keep paths and launcher references off shared views by
default. The coordinator owns judgment; the board owns verifiable durable
facts, with a readable view for observers.
