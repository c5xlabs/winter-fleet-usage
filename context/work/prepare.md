# Prepare work to run

Use the workspace binding and local work policy from [connection.md](../connection.md). The product's ability to ingest
or promote something is not approval to run it. A workspace may require review, a manual-only lane, or a particular
scheduling policy.

For an end-to-end backlog pass rather than an individual preparation operation, enter
[operator workflows](../workflows/index.md).

## Check the destination

Read the project before creating work:

```sh
winter hub project get "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
winter hub chunk list --all --project "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

Confirm that the work source and landing repositories are linked to that project, the intended graph is available, and
existing chunks do not already own the work. From 0.8.0 the plain list leaves out chunks that finished long ago and
`--all` includes them; an earlier client has no `--all` and always lists every chunk, so drop the option there.
Tenant-owned sources and repositories are not automatically linked to every project. A Git clone or a new workspace
repository declaration does not register or link anything in the live hub. Ask for separate authorization when
configuration is missing.

## Shape the chunk

Ingest work-item URLs or the source-qualified references accepted by the installed command. `POINTER` below is a
verified reference from the intended source. A batch of pointers mints one chunk, so batch only work intended to run
together.

```sh
winter hub chunk ingest "$POINTER" --project "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

A graph can mark steps that act on the hub. `--run-as` chooses the access those steps get; every other step gets none,
whatever you choose. It needs `agent-access` on at the hub, and the command says so when it is off.

| Choice             | What steps that act on the hub may do                                                                                            |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `builder`          | Nothing on the hub. The default.                                                                                                 |
| `person`           | What the person the work answers to may do. Promoting a chunk can change who that is.                                            |
| An identity's name | What both that automation identity and the person the work answers to may do. Use its id when it is named `builder` or `person`. |

```sh
winter hub chunk ingest "$POINTER" --run-as "$IDENTITY" --project "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

`item create`, `routine run`, `cadence create`, and `cadence edit` take it too, and `chunk set` changes it on an
existing chunk. You can choose only access you hold yourself: a refusal names the verb you lack. Leave the default
unless the work must act on the hub, and then prefer an identity with only the access it needs.

Read back the returned chunk before proceeding. Ingest is not the same as promoting work into the ready queue.

| Operation                             | Choose it when                                                                                                                                               |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `chunk group SURVIVOR MERGED...`      | Unclaimed, unfinished chunks in the same project should become one unit. The survivor gains their items and dependencies; this is not an ordering operation. |
| `chunk depend DEPENDENT PREREQUISITE` | One chunk must wait until another is done. The dependent is the first argument.                                                                              |
| `chunk promote CHUNK`                 | The work is approved and sufficiently prepared to become claimable.                                                                                          |
| `queue move CHUNK --front`            | You are changing ready-queue priority, not declaring a prerequisite. `--after CHUNK` and the other forms are in its `--help`.                                |

Each takes its own verb in the chunk's project. Ingesting takes `chunk:ingest`. Grouping, declaring a prerequisite and
promoting take `chunk:control`. Reordering the queue or the backlog takes `queue:reorder`, so you may be able to do one
and not another. Promoting a chunk, or grouping others into a promoted one, also makes it answer to you.

Group only after checking each chunk's scope and dependency edges. The product refuses invalid states and dependency
cycles; do not bypass refusals by minting duplicate work. A prerequisite blocks until it is **done**: stopping it does
not satisfy the dependent, and hand-completing it just to unblock work misrepresents its outcome.

Declare real prerequisites before promotion:

```sh
winter hub chunk depend "$CHUNK" "$PREREQUISITE" --tenant "$TENANT" --hub-url "$HUB_URL"
winter hub chunk promote "$CHUNK" --tenant "$TENANT" --hub-url "$HUB_URL"
winter hub queue get --project "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

Queue order is not a dependency guarantee. Ready work still needs an eligible runner with capacity, compatible
capabilities, and no remaining holds. Inspect those facts through [inspect.md](./inspect.md) if a promoted chunk does
not start.

The tenant has one queue, shared by its projects. With `queue:reorder` across the tenant, a move may pass other
projects' chunks, so inspect the full queue and local priority policy first. From 0.8.0 you may hold it in some projects
only. Then your chunks move among the places those projects already hold, and every other chunk stays where it was.

[Back to work](./index.md)
