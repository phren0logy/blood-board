# Working on Blood Board

Use Blood 0.0.28 for the initial package. At task start and handoff run
`blood --version` in the checkout and verify the pin in `package.blood`
when present. Leave the host default and BLOOD_TOOLCHAIN alone. Check
the installed release's `share/skill/.version`, then read its matching
`share/skill/SKILL.md`. If missing, report it and use `blood guide` and
`blood guide std`.

Before writing code, including tests, check `blood guide list`, relevant
CLI help, `blood guide std`, `blood map --sig 'std.*keyword*'` and
`blood pkg search keyword` with relevant terms. Inspect likely matches
with `blood show --docs`. Record what you reused or why you needed a
local rule. Keep dependencies minimal. Use only invented examples.

Work in a separate checkout on a branch. Keep the rules in the pure
decision function. Run focused tests and demonstrate that a broken case
fails. On the combined package run `blood pkg fetch --frozen`,
`blood check`, `BLOOD_NO_VERDICT_CACHE=1 blood test --engine native`,
`blood lint` and `blood build`. Verify a new folder and a reopened one.
Never commit board state, local tool databases or private work history.
