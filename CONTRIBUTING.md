# Contributing

## Read first

- [context/authoring.md](./context/authoring.md): changing a page, or deciding whether something belongs here

## Delivery

- **Landing**: direct push. Maintainers push to `master`, since only they and their agents write here and the checks
  they run first are enough.
- **History**: linear and rebased by convention, so each commit is one complete change. GitHub does not enforce it or
  protect `master`.
- **Required checks**: none, and no CI runs here. Whoever lands a change runs the checks first.

## Commit messages

Conventional Commits with a scope: the part of the guidance changed, such as `workflows`, or `usage` for a change across
it.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.
