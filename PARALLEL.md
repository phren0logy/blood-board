# One coordinator, many coding agents

The coordinator should be able to stop halfway through a busy day and
let another agent take over without reading the previous conversation.
This is the acceptance plan for the first board. It also identifies the
work still needed before a live switch.

## Start with the next decision

The coordinator asks for active assignments and ready work. Keep both
answers short. Fetch the full brief only for tasks worth starting.
When a job returns, check its assignment before spending time on review.
Fill a free slot with independent work while the previous result is being
verified. A free slot alone is never a reason to create a task.

| Question | Evidence the coordinator needs |
| --- | --- |
| Can two agents start now? | Their prerequisites have landed, their write scopes are disjoint, and their hosts have capacity. |
| Who is working? | Task ID, current session, assignment number, scope and last reported blocker. |
| Can this result enter review? | Matching assignment, accessible commit or patch, intended base and an actual diff inside the grant. |
| Is a dependent task ready? | The required change is present in the target and the required checks passed together. |
| Can I recover a missing reply? | The durable decision and current task state, plus the launcher or remote target when an external action is in doubt. |

## Exercise a real scheduling conflict

Use two disposable repositories with invented content. Reserve one
checkout and tool store per active writer. A scope identifies a shared
resource across checkouts, so changing a branch name cannot free it.

| Task | Writes | Start condition |
| --- | --- | --- |
| A — Change the reader | library / reader | Ready immediately |
| B — Explain the output | manual / usage | Ready immediately |
| C — Adjust the same reader | library / reader | Wait for A to release its scope |
| D — Check both together | examples / consumer | Wait for A and B to land |

1. Claim A and B for separate sessions before launching either. Ask for
   ready work. C must be excluded even under a different branch or host.
   Keep D out of the ready list until both inputs exist.
2. Block A on a missing example. B can still finish. Review B, verify the
   published revision and record the landing. C remains reserved by A.
3. Restart the coordinator. It must see the blocker, B's landed revision
   and the outstanding prerequisite for D. A missing launch reply calls
   for checking the launcher. Never launch a second writer on a guess.
4. Preserve A's patch and explicitly replace its session. Submit from
   both sessions. Only the new assignment can enter review. Keep C out
   until A has landed. A stale submission cannot reopen a completed task.
5. C and D can now proceed in parallel if D uses the verified A and B
   revisions. If C changes the base before D lands, the integrator checks
   whether D's evidence still applies. A failed check goes back to its
   writer with a reason. It never silently frees the scope.

## Keep the first implementation small

The first command set uses one exact resource label per task. Give
overlapping work the same broad label. The coordinator checks paths,
shared interfaces and prerequisites before adding a task to Ready. In
this version, keep D in the project plan until A and B land. A ready
query alone cannot discover a dependency that was never recorded.

Before replacing an existing board, support a short list of prerequisite
IDs and resource labels on a task. Exclude unmet prerequisites and
conflicting reservations in the same decision that grants the claim.
Reject cycles and missing IDs. Check all requested resources together or
reserve none. Keep the simple one-label command valid. Prefer explicit
labels over a general scheduling language.

Give each assignment a small private handoff containing the brief link,
repository and base, permitted paths, host and checkout, launcher
reference, expected check and submitted revision. Keep paths and
launcher references off shared displays by default. The coordinator
owns scheduling and judgment. The board owns the durable facts it can
check. No daemon, embedded agent, chat archive or account directory is
required.

A person watching the work should see active tasks, blockers, pending
reviews and recent landings without needing to know any command syntax.
