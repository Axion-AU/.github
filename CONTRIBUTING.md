# Contributing to Axion repositories

Thanks for considering a contribution. Each repository's own `CONTRIBUTING.md`
takes precedence where one exists; this file is the organisation-wide default
for repositories that don't have one yet.

## AI-assisted contributions are welcome

Using AI coding assistants is fine — most of our own tooling is built that way
too. Contributions are judged on the resulting engineering, not on how the
code was authored. The standard is the same either way, and it is
uncompromising:

- Correctness against the linked issue and its acceptance criteria.
- Tests that genuinely cover the new behaviour, including edge cases.
- Appropriate scope: a pull request should do what the issue asks, no more.
- No unnecessary abstractions, defensive bloat, or filler comments.
- Synthetic fixtures only — never real project data, customer data, or secrets.

Passing CI is necessary but not sufficient: maintainers review independently
(they run the tests themselves and probe edge cases), so please run the test
suite locally before opening a pull request and say what you ran in the PR
description. If you are unsure whether a change fits, comment on the issue
first.

Participation is voluntary and self-directed, governed by each repository's
licence. There are no mandatory hours, delivery quotas, or commercial
obligations, and contributions are not a substitute for paid employment or
contracting at Axion Ventures.
