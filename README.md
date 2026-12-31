# Blood Board

One coordinator assigns tasks to parallel coding agents and records what
landed. Keep the board in a trusted local folder outside your repositories.
Only the coordinator writes. Agents report their task ID, session, assignment
number and patch or revision to that coordinator.

## Try it

With Blood 0.0.28 and Clang 16+ installed, run these commands from the
checkout. The example uses invented tasks and a fresh temporary directory.

```sh
blood pkg fetch --frozen
blood build
./board --help
root=$(mktemp -d)

./board "$root" add A "Parse colors" parser
./board "$root" add B "Write examples" docs
./board "$root" add C "Check both" samples --scope palette --after A --after B
./board "$root" ready
./board "$root" claim A fox
./board "$root" claim B owl
./board "$root" handoff A fox 1 briefs/colors
./board "$root" active

# Preserve fox's work before handing A to lynx. B continues independently.
./board "$root" replace A fox 1 lynx
# Expect a nonzero exit and a JSON refusal on stderr.
./board "$root" submit A fox 1 patch-old || ./board "$root" show A

./board "$root" submit A lynx 2 patch-blue
# After verifying the landing, record the evidence.
./board "$root" done A lynx 2 commit-blue
# C still needs B. Review and verify B before recording its landing.
./board "$root" ready
./board "$root" submit B owl 1 patch-guide
./board "$root" done B owl 1 commit-guide
./board "$root" ready
./board "$root" list
./board "$root" html > "$root/view.html"
./board "$root" markdown > "$root/view.md"
```

## Coordinator workflow

* Use `add ID TITLE SCOPE` with optional, repeatable `--scope LABEL` and
  `--after ID` pairs. Each prerequisite must already exist. The board
  fixes these links at creation, so they cannot form a cycle. Duplicate
  labels or duplicate prerequisites within a task are refused.
* `ready` and the snapshots probe the same decision as `claim`. A task
  in the ready lane waits until every prerequisite is done and every
  requested label is free. A claim reserves all labels together. Working,
  blocked and review tasks keep them until `done`.
* Compare the JSON `scopes` and `prerequisites` arrays for exact values.
  `scope` is for display. A quoted label like `"red, blue"` stays one
  label. Give overlapping paths or shared interfaces a common label,
  even across checkouts. Verify the actual landing before recording it.
* `active` returns all unfinished tasks as a JSON array. `list` summarizes
  them for people. `show ID` returns one task and `json` includes the
  revision and all tasks, including completed work.
* Each successful change prints the saved task as JSON. Use the session
  and assignment from the latest claim or replacement. Use `block` and
  `resume` to pause work, or `return` to request a correction in review.
* Use `handoff ID SESSION N REFERENCE` while working, blocked or in review.
  Supply a nonblank, single-line label or path of up to 256 bytes. The board
  stores it verbatim without opening it. Read `handoff` in `active` or
  `show ID` before replacing a session. Replacement clears the field.
  Earlier references remain in the local journal, so keep credentials and
  brief contents out of references.
* On failure, read `error` and `next` on stderr. If a reply is lost or a
  write is uncertain, inspect the board and decision records before retrying.

Regenerate snapshots after changes. Keep one writable folder and avoid
live synchronized copies. Session IDs are labels. Anyone with write access
can alter the files. Keep secrets and private conversations out of the board.

## Journal recovery

Keep hidden files in backups. After flushing each `decision-N.md` and its
directory entry, the writer creates an empty `.board-revision-N` file and
flushes it and the directory before reporting success. Each revision has
its own receipt, so writers can finish in either order. The decision still
wins its position through an exclusive hard link.

On reopen, every receipt must match a decision. If even the last acknowledged
decision is missing, reads and writes fail. Stop assigning work and restore
a verified copy including that decision. Never delete receipts to resume.
Use this version for all coordinators. Older versions ignore receipts.

Legacy decisions and complete decisions published just before an interruption
can lack receipts. They still replay, including any claims. Inspect the board
before retrying an uncertain write. Opening a folder creates no receipts for
earlier decisions.

This local check detects a missing decision while its receipt survives.
It cannot detect rollback of the whole folder, loss of both files, or
deletion of an unreceipted final decision. There is no external service
or independent history outside the folder. Keep backups and stop writers
before making any manual changes.

[Design and recovery](DESIGN.md) · [MIT license](LICENSE)
