# Views and journal recovery

## Automatic HTML view

Run `./bboard "$root" enable-view` once to write `$root/bboard.html` at the
current revision and create an empty `.board-view` marker (works on a new
folder too). It prints the filename and revision as JSON and adds no decision.
While the marker exists, each saved decision refreshes `bboard.html`.
Reserve `bboard-history-N.html` in the same directory for the history pages.
`enable-view` rebuilds them, as does each new landing or decline. Each file
is replaced atomically. A refresh can stop between files. Remove `.board-view`
to stop updates. Existing pages stay on disk.

* **Needs attention** links to reviews, returned work and blocked cards.
  Each group shows up to two links. Expand the rest with the keyboard or a tap.
  A blocked return appears in both groups and keeps its owner and scopes.
  **Returned for changes** shows the last return reason for this assignment
  until resubmission or replacement, even through a block and resume.
* For a known hold, the exact tag `attention/pause` or `attention/decision`
  labels the blocked card in the summary. Both tags together, or neither,
  leave it under **Blocked**. The page never guesses from a note. Tags stay
  fixed at creation, so check the current reason before acting.
* Select the plan count to jump to Ready. **In this plan** marks cards
  that fit together in the oldest-first plan. Ready alternatives can be claimed
  individually but overlap a selected card. Cards that overlap held scopes
  appear in Waiting. Run `./bboard "$root" plan --limit 1` before claiming.
* When no work can start, the view shows the same read-only
  **Resume guidance** as `health` with its default options. Blocked claims
  with recorded handoffs have their own entry. Inspect blockers privately and
  preserve intentional holds until their reopen condition clears. Working
  cards with recorded handoffs and no flagged interruptions can appear
  alongside holds, reviews, proposals and waiting tasks. Use
  `health --as-of UTC --stale-after SECONDS` to check for overdue open observations.
* When work is waiting on an unfinished prerequisite, the overview links
  the first such pair. Follow any card’s Prerequisites or Origin links to
  inspect related work. An origin records where an idea came from and does
  not by itself block a claim.
* Use the status links to jump to each lane or to Capabilities when present.
  In progress means someone claimed the task. The snapshot cannot show
  whether they are still working.
* Done shows the five latest landings. **History** opens a separate page
  with up to 25 completed or declined tasks, newest first. Follow **Older**,
  **Newer** or **Back to board**. History shows the revision at its last
  refresh. Search all pages with `./bboard "$root" history --search TERM`.
  Add `--tag TAG` for an [exact match](workflow.md#filter-by-tag).
* `html` and `markdown` print the current board. When automatic history
  pages exist, save exports beside those pages so relative links work.
  The HTML board also includes recorded activity when available.
* Reload the local file in your browser to see updates—there is no background
  process. Reads and refused commands do not touch the page.

## Lightweight capabilities view

Group related cards by an optional capability and record an explicit evidence
level (`design`, `simulation`, `local`, `real-world`, or `unknown`), extra
concrete evidence, or remaining limitations on any existing card—including
`done` cards—without reopening the card, advancing the journal revision, or
changing claims:

```sh
./bboard "$root" context A --capability colors --evidence-level local --limitation "not tested under load"
./bboard "$root" capabilities
./bboard "$root" capabilities --capability colors
```

Context entries append to `.board-context.jsonl` beside the decision journal,
so existing journals stay readable and older clients safely ignore it.
`capabilities` and `bboard.html` reuse each card's recorded landing and
submission evidence, keep historical cards without context ungrouped and
`unknown`, and never treat `done` cards as automatic capability completion.
When automatic HTML views are enabled (`.board-view`), `context` refreshes
`bboard.html`. Its Capabilities section covers only the cards shown on the
board. Use `capabilities` for all cards.

* On Linux, this version serializes CLI and MCP decision saves through the
  refresh with a nonblocking directory lock. Keep manual view changes separate,
  use one coordinator and compare the displayed revision with `json` if unsure;
  the journal is authoritative.
* If a refresh fails after a save, the command still exits 0, prints the saved
  task JSON and writes a JSON warning to stderr. **Do not repeat the change.**
  Check folder permissions for the board and history pages, then rerun
  `enable-view`. For a one-time snapshot, use `html` or `markdown`.

## Journal recovery

Keep hidden files in backups. After flushing `decision-N.md` and syncing the
directory, the writer creates an empty `.board-revision-N` receipt and flushes
it and the directory before reporting success. Each revision has its own
receipt; an exclusive hard link determines the winner of each position.

* On reopen, every receipt must match a decision. If even the last acknowledged
  decision is missing, reads and writes fail. Stop assigning work and restore a
  verified copy containing that decision. **Never delete receipts to resume.**
  Use this version for all coordinators; older versions ignore receipts.
* Legacy decisions and complete decisions published just before an interruption
  can lack receipts and still replay, including any claims. Inspect the board
  before retrying an uncertain write. Opening a folder creates no receipts for
  earlier decisions.
* This local check catches a missing decision while its receipt survives. It
  cannot detect whole-folder rollback, loss of both files or deletion of an
  unreceipted final decision. There is no external service. Keep backups and
  stop writers before manual changes.

## Storage and privacy

Keep the board in a trusted local folder outside your repositories, with one
coordinator and no live synchronized copies. Session IDs are labels, not
passwords; anyone with write access can alter the files. Keep secrets,
credentials and private conversations out of task fields, handoffs and logs.
