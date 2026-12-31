# Reserve by lead

Run one read-only `reserve` query to evaluate independent candidate pools for
all leads at a single journal revision. On a fresh folder with invented tasks:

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

Here `sun` meets its target, `rain` waits for the parent scope and a
prerequisite, `mist` has no candidates and `moon` competes with `sun` for `wax`.

## Rules

* Each unique lead name uses the task ID grammar, a positive target and either
  `available` or `held`. A held lead selects nothing until cleared in a new
  query.
* Supply `--empty` or repeat `--only ID` per group. Duplicate IDs count once per
  group; unknown candidate or sample IDs reject the whole query.
* Every group runs the same greedy scan as `plan` across its full list, even
  beyond its target, at the shared top-level revision.
* `shortfall` counts missing choices down to zero. Blockers list the first plan
  refusal per skipped ready task and the lane of excluded tasks (including
  pending proposals); recheck after resolving a blocker because others may
  remain.
* Competition lists pairs of selected IDs across leads that are identical or
  have overlapping scopes. Do not sum independent plans. `reserve` grants no
  ownership and saves no hold.

## Optional estimates

Repeat `--sample ID` inside a group only for completed tasks you judge
comparable to **all** its choices; the board cannot verify that judgment. The
query reads the optional trial file only when `--sample` is given, as a separate
snapshot outside the journal revision. Missing evidence leaves the estimate
unknown; a malformed trial file fails the read.

For an available lead with choices, estimates require at least three distinct
samples in one fully specified launch cohort (no `unknown` or `other` fields),
where every final landed assignment has a finished trial with `failed=no` and
positive measured `elapsed_s`. For one serial worker, coverage in seconds is
`selected * mean(elapsed_s)` and estimated refill demand in tasks per hour is
`3600 / mean(elapsed_s)`. This estimates continuous-work consumption only—not
observed arrivals or agent activity—and uses no time from claims, submission
delays or open activity intervals. No logging is required.
