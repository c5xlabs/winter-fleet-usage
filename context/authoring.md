# Changing this guidance

What belongs in this repository, and how a page here is written. This extension follows `winter-context:/index.md` for
shared engineering governance and `winter-canon:/index.md` for agent-facing Markdown.

## What belongs here

Author guidance directly in Markdown under `context/`. The root [index.md](../index.md) is the extension discovery entry
and routes to [index.md](./index.md). This repository teaches use of the product: it holds no live fleet state,
configured worker prompts, graph artifacts, or Winter Fleet's own engineering conventions.

- **Command schemas and implementation or deployment details** stay in the
  [Winter Fleet application](https://github.com/c5xlabs/winter-fleet). Prefer a small task example to a copied command
  reference.
- **Workspace-specific facts** stay in the adopting workspace: addresses, tenant and project identities, runtime paths,
  machine responsibilities, credentials, and local approval policy. Public examples use named shell variables.
- **Runtime data** stays in the fleet: prompts, graph declarations, assignments, and published system artifacts are not
  a second copy of this corpus.

The Markdown is the distributable source, published through Git. Do not embed it as hand-maintained application strings
or require a CLI release to ship a prose edit.

## Keep the editing copy apart

A workspace that edits this repository declares it twice: as a `[[project_repository]]` for the worktrees where edits
are made, and as the `[[standalone_repository]]` the [README](../README.md) shows, which is the adopted copy. Updating a
worktree does not refresh the standalone clone or a session that is already running, so review the adopted revision
separately.

[Back to usage](./index.md)
