# Proposals and discovery

Use `propose` for an idea that still needs a decision, or `discover --from`
when existing work uncovers a follow-up idea. Both accept the same title,
`--scope` labels and `--after` prerequisites as `add`. On a fresh board:

```sh
ideas=$(mktemp -d)
./bboard "$ideas" add A "Mix ink" inks
./bboard "$ideas" propose B "Print a kite" paper --scope press --after A
./bboard "$ideas" discover D "Trim kite tail" ribbon --from B --after A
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
  scopes and prerequisites. Only a successful `claim` assigns work.
* A decline is final and keeps the ID reserved. Neither pending nor declined
  ideas hold scopes, appear in `active`, `list`, `ready`, `next`, `plan` or
  `history`, or qualify as `--after` prerequisites (promote an idea first).
* `summary` includes all IDs in `counts.total` and counts `proposed` and
  `declined` separately from `done`. Use `show ID` to inspect a decision. HTML
  and Markdown show Proposals and Declined sections when populated.

## Journal compatibility

Existing boards need no migration. BloodBoard omits empty `origin` fields
so earlier `add` and `propose` records keep their original JSON.
Before using `discover`, upgrade every reader and writer. A version that
only understands `propose` cannot reopen a journal containing `discover`.
