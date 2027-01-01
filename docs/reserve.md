# Reserve by lead

Run one read-only `reserve` query to see each lead’s independent options and
one joint selection at the same journal revision. For example, set `demo` to
a fresh folder and try these invented tasks.

```sh
./bboard "$demo" add oak Tree wood
./bboard "$demo" claim oak jay
./bboard "$demo" add bark Bark wood/bark
./bboard "$demo" add leaf Leaf green --after oak
./bboard "$demo" add ink Ink paint
./bboard "$demo" add wax Wax seal
./bboard "$demo" reserve \
  --lead sun 2 available --only ink --only wax \
  --lead rain 2 available --only bark --only leaf \
  --lead mist 1 available --empty \
  --lead moon 1 available --only wax
```

Both `sun` and `moon` meet their targets independently, but both count `wax`.
In `joint`, `moon` gets its only choice, `wax`, and `sun` gets `ink`. That leaves
one place open for `sun`. Both places for `rain` stay open because `oak` holds
the parent scope of `bark` and must finish before `leaf`. The empty list for
`mist` adds one more open place. Overall, two of six places are filled.

## Rules

Each `selected` list in `leads`, `joint` and `two_batch` has a matching
`selected_tasks` list of IDs, titles and literal scope arrays, in order.
These fields are visible over MCP. Private notes stay off the report.

* Each unique lead name uses the task ID grammar, a positive target and either
  `available` or `held`. A held lead selects nothing until cleared in a new
  query.
* Supply `--empty` or repeat `--only ID` per group. Duplicate IDs count once per
  group. Unknown candidate or sample IDs reject the whole query.
* In `leads`, each available group runs the same greedy scan as `plan` across
  its full list, even beyond its target, at the shared top-level revision.
  The independent `shortfall` counts missing choices down to zero.
* For available leads, both `leads` and `joint` report why candidates are
  blocked. For a ready task waiting on prerequisites or held scopes,
  `blockers` lists all unfinished prerequisites in declaration order, then
  every overlapping label pair with each active holder’s lane and ID.
  This includes scopes held by the prerequisites themselves.
* Candidates outside Ready show `lane <lane>`, for example `lane proposed`.
  For a held lead, `leads` reports `lead held` for ready candidates and
  the lane for the others. `joint` skips that lead’s candidate checks.
* Once prerequisites and held scopes are clear, a batch conflict names
  only the first conflicting pick. In `leads` the reason says `planned task`.
  In `joint` it says `selected task` or `same task` and ends with `for lead NAME`.
* `competition` lists pairs of independent selections that share a task or
  overlap in scope across leads. Do not sum independent plans. `reserve`
  grants no ownership and saves no hold.

## Reading the joint selection

`joint` has one row per lead in query order. For each available lead,
`selected` stops at its target and `shortfall` counts the places still open.
Held leads take no tasks and contribute zero open places until cleared.
Sum the lengths of the joint selections to count distinct tasks. Sum their
shortfalls to count open places.

The query starts with every listed candidate that passes the current lane,
claim, prerequisite and held-scope checks. The lead with the fewest remaining
choices gets the next pick. Ties follow lead order in the query. Each pick
uses the earliest created task in that pool and removes its ID and overlapping
scopes from every remaining pool, including that lead’s own. The query repeats
until every available lead is full or out of choices. This greedy rule can
miss a better combination.

For an open place, check `next` and `blockers`. The joint plan records
conflicts with picks only while the lead still has an open place. One pick
can exclude several candidates, so use `shortfall` to count open places.
Rerun `reserve` after resolving blockers or supplying disjoint alternatives.
The new batch may have different conflicts.

Each `joint` row also includes `two_batch` (omitted if `2 * target` would
overflow) to flag low independent work before a lead reaches zero. After batch
one fills, `reserve` continues the same disjoint greedy rule on the remaining
pools up to `2 * target` without displacing any batch-one choice. `two_batch`
reports `status` (`ready`, `low`, `empty`, or `held`), `selected`, `shortfall`,
`shared` (candidates displaced by another lead’s pick), `waiting` (candidates
blocked by prerequisites, held scopes, or non-ready lanes), and `next`. Held
leads stay `held` with zero shortfall. Rebalance shared work, unblock waiting
work, or hold a lead rather than inventing filler tasks.

## Optional estimates

Estimates apply only to the independent results in `leads`.
Repeat `--sample ID` inside a group only for completed tasks you judge
comparable to **all** its choices. The board cannot verify that judgment. The
query reads the optional trial file only when `--sample` is given, as a separate
snapshot outside the journal revision. Missing evidence leaves the estimate
unknown. A malformed trial file fails the read.

For an available lead with choices, estimates require at least three distinct
samples in one fully specified launch cohort (no `unknown` or `other` fields),
where every final landed assignment has a finished trial with `failed=no` and
positive measured `elapsed_s`. For one serial worker, coverage in seconds is
`selected * mean(elapsed_s)` and estimated refill demand in tasks per hour is
`3600 / mean(elapsed_s)`. This estimates continuous-work consumption. It
excludes observed arrivals, agent activity, time from claims, submission
delays and open activity intervals. No logging is required.
