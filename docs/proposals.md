# Proposals and discovery

Use `propose` for an idea that still needs a decision, or `discover --from`
when existing work uncovers a follow-up idea. Both accept the same title,
`--scope` labels and `--after` prerequisites as `add`. Pass the first
individual label as positional `SCOPE` and each additional label with
`--scope`. BloodBoard joins these for the display field `scope`. On a
fresh board:

```sh
ideas=$(mktemp -d)
./bboard "$ideas" add A "Mix ink" inks
./bboard "$ideas" propose B "Print a kite" paper --scope press --after A
./bboard "$ideas" discover D "Trim kite tail" ribbon --from B --scope spool --after A
./bboard "$ideas" propose C "Fold a boat" paper
./bboard "$ideas" proposals
./bboard "$ideas" promote B "Use the new ink" --if-revision 4
./bboard "$ideas" promote D "Cut ribbon cleanly" --if-revision 5
./bboard "$ideas" proposals
./bboard "$ideas" decline C "Save paper for the kite" --if-revision 6
./bboard "$ideas" changes --since 0
./bboard "$ideas" summary
```

## Provenance and review

* `proposals` returns JSON with the board `revision` and pending `tasks` in
  creation order.
* `discover ID TITLE SCOPE --from EXISTING_ID` (with optional `--scope` and
  `--after`) records durable `origin` provenance distinct from `--after`
  prerequisites. It refuses unknown IDs and keeps `origin` attached through
  `proposals`, `promote`, `show`, `history`, snapshots, replay and `changes`.
* `promote` and `decline` require a nonblank reason and the current
  `--if-revision`. Reread `proposals` after any change; a stale or repeated
  decision fails without writing. The reason stays in the journal and appears in
  `note` until a claim clears it.
* Promotion moves the same ID to `ready` with its original creation order,
  current scopes and original prerequisites. Only a successful `claim` assigns work.
* A decline is final and keeps the ID reserved. Neither pending nor declined
  ideas hold scopes, appear in `active`, `list`, `ready`, `next` or `plan`,
  or qualify as `--after` prerequisites (promote an idea first).
* `summary` includes all IDs in `counts.total` and counts `proposed` and
  `declined` separately from `done`. Use `show ID` to inspect a decision. HTML
  and Markdown show pending proposals. Find declined ideas and their reasons
  in `history`.

## Correct an unclaimed declaration

Before promotion, use `scope-check ID LABEL [LABEL]...` with the intended
paths and review `declared_scopes`. If all trimmed parts of a comma-joined
label are nonempty and separately declared, the report lists that label
under `possible_compound_scopes`. A partial declaration like
`["red, blue", "red"]` leaves the field absent. Keep intentional labels.
The report preserves all declared labels in `recommended_scopes`.

If you accidentally used the display summary as a label, prefer
`decline ID REASON --if-revision N` at the returned revision while the
proposal is pending. Recreate it with a fresh ID, the first individual
label as `SCOPE`, and `--scope` for each additional label.

When every reader and writer is upgraded, use
`rescope ID SCOPE [--scope LABEL]... --if-revision REV` to replace all labels
on an unclaimed proposal or ready task at the revision from `scope-check`.
For example, after the walkthrough above, `./bboard "$ideas" scope-check D ribbon scissors`
reports revision 7. `./bboard "$ideas" rescope D ribbon --scope spool --scope scissors --if-revision 7`
keeps D ready with its original discovery link and prerequisite. No session,
assignment or handoff is allowed. Reread before promotion or claim.

The [MCP tools](../MCP.md#tools) accept `board_scope_check` with `id` and
`paths`, then `board_rescope` with `id`, `revision` and `scopes` in write mode.
For assigned work, follow the [ownership checks](workflow.md#check-and-correct-scopes).

## Journal compatibility

Existing boards need no migration. Before recording a [shared question](decisions.md),
upgrade every reader and writer. Earlier versions cannot replay question actions.

Untagged decisions retain their original
encoding. Upgrade every reader and writer before adding [tags](workflow.md#filter-by-tag).
Older versions cannot replay a tagged plan.

BloodBoard omits empty `origin` fields
so earlier `add` and `propose` records keep their original JSON.
Before using `discover`, upgrade every reader and writer. A version that
only understands `propose` cannot reopen a journal containing `discover`.
Likewise, upgrade every reader and writer before the first `rescope`.
Older versions cannot replay that decision. Never edit old records to correct scopes.
