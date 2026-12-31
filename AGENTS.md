# Working on BloodBoard

Use Blood 0.0.28 for this package. At start and handoff, run `blood --version`
in the checkout and match `toolchain` in `package.blood`. Leave the host
default and `BLOOD_TOOLCHAIN` unchanged. Check the installed release's
`share/skill/.version` and read its `share/skill/SKILL.md` (if missing, report
it and use `blood guide` and `blood guide std`).

Before writing code or tests, check `blood guide list`, relevant CLI help,
`blood guide std`, `blood map --sig 'std.*keyword*'` and
`blood pkg search keyword`. Inspect matches with `blood show --docs`, record
what you reused or why a local rule was needed, keep dependencies minimal and
use invented examples only.

Follow `blood guide naming` and `blood guide style`: use meaningful Blood names
and types that prevent invalid states, and write errors with the effect and
next safe action without exposing private data.

Work on a branch in a separate checkout. Keep rules in pure decision functions.
Run focused tests and show a broken case fails. On the combined package run
`blood pkg fetch --frozen`, `blood check`,
`BLOOD_NO_VERDICT_CACHE=1 blood test --engine native`, `blood lint` and
`blood build`. Verify a new folder and a reopened one. Never commit board
state, local tool databases or private history.

## Documentation and skills

For prose or skill edits alone, skip builds and test suites. Verify changed
commands, paths, links and claims against sources. Apply code rules to
executable examples, generated inputs, dependencies and check-runner changes.

Read the [BloodBoard skill](.agents/skills/bloodboard/SKILL.md) for local
verification choices.
