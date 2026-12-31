# Views and journal recovery

## Automatic HTML view

Run `./bboard "$root" enable-view` once to write `$root/bboard.html` at the
current revision and create an empty `.board-view` marker (works on a new
folder too). It prints the filename and revision as JSON and adds no decision.
While the marker exists, every successful CLI change atomically replaces
`bboard.html` using the same renderer as `html`. Remove `.board-view` to stop
updates; the last HTML file stays until removed. Older `board.html` files stay
untouched.

* Select a status count to jump to its section. In progress means claimed, not
  live agent telemetry.
* Done shows the five most recent completions ordered by landing revision;
  expand **History** for older tasks (25 per page). All pages live in the file
  for browser Find (`Ctrl+F` / `Cmd+F`); select **Expand all** if Find skips
  closed disclosures, or use `./bboard "$root" history`.
* Reload the local file in your browser to see updates—there is no background
  process. Reads and refused commands do not touch the page.
* On Linux, this version serializes CLI and MCP decision saves through the
  refresh with a nonblocking directory lock. Keep manual view changes separate,
  use one coordinator and compare the displayed revision with `json` if unsure;
  the journal is authoritative.
* If a refresh fails after a save, the command still exits 0, prints the saved
  task JSON and writes a JSON warning to stderr. **Do not repeat the change.**
  Check folder permissions so `bboard.html` can be replaced, then rerun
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
