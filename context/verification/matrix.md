# Verifying winter-fleet-usage

The verification methods for a change to this repository.

## Commands

Run from the repository root. `./scripts/check-build.sh` runs both and prints the command that fixes each failure. This
repository has no CI and no tests of its own, so nothing else runs them.

| Method                           | Command                         |
| -------------------------------- | ------------------------------- |
| `blizzard-usage:markdown-format` | `npx --yes dprint@0.55.2 check` |
| `blizzard-usage:markdown-lint`   | `uvx rumdl@0.2.54 check .`      |

`npx --yes dprint@0.55.2 fmt` applies the formatting.

## Manual testing

### Links and routing (`blizzard-usage:manual-routing`)

Follow every route from [the root index](../../index.md). A pass reaches every page, and every link and anchor resolves.

### Behaviour (`blizzard-usage:manual-behaviour`)

Owed when a command example or a claim about the product changes. Compare it with the application's current operator
docs and its exported CLI contracts: `projects/hub-cli/commands.json` and `projects/runner-cli/commands.json` for the
`winter hub` and `winter runner` commands these pages teach, and `contracts/cli/` for `winter-fleet`. Then check which
deployed versions it applies to. A pass leaves no command, option, or claim the application does not support. Never run
an example against a live fleet to validate prose, and keep evidence that work was delivered out of this repository.
