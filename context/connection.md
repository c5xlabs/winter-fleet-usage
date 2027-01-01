# Connect to the intended fleet

Resolve the workspace's deployment binding before making a fleet call. CLI defaults are not a binding: a default
loopback address may refer to nothing, or to the wrong service on this machine.

## Workspace binding

The adopting workspace supplies these facts, in its own context rather than this repository:

| Fact                       | What the binding must establish                                                                      |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| Hub                        | The intended API/board base URL and whether it is production, test, or a local development hub.      |
| Tenant and project         | The tenant identity and project identity used for this task; a name alone may be ambiguous.          |
| Session role and authority | Whether this is an interactive assistant, worker, or host operator, and which actions are permitted. |
| CLI access                 | The approved executable/invocation and authentication procedure.                                     |
| Machine ownership          | Whether a runner host is reachable here and where its runbook lives.                                 |
| Local work policy          | Any approval, readiness, priority, or manual-only restrictions beyond the product's capabilities.    |

An agent entry can eagerly load the small usage router and point to the local binding, for example:

```markdown
- IMPORTANT: @.winter/ext/winter-fleet-usage/index.md — how to use Winter Fleet
- Before fleet calls, read context/blizzard-binding.md for this workspace's target and authority.
```

Those paths are illustrative and belong to the consuming workspace. Keep credentials in its approved secret/session
storage, not in Markdown. Do not print tokens while diagnosing access.

If the binding, authentication, or CLI is missing, ask the operator for setup. Do not guess localhost, search sibling
checkouts for an executable or credentials, install tools, start a daemon, or enroll a runner to make an inspection
work.

## Check access and scope

Use the approved CLI's `--version` and the relevant command's `--help` locally. Compare its version with the hub's
reported version from the approved health surface or board. A Git update of this corpus proves neither that a command
exists in your installed CLI nor that the hub supports it. If they disagree, stop at the unsupported operation and
request a supported invocation or upgrade; do not upgrade a live service on your own.

The examples use shell variables supplied from the binding: `HUB_URL`, `TENANT`, and `PROJECT`. `CHUNK` and other
resource variables come from verified reads. They are not built-in environment variables. Set them explicitly in your
shell before using an example; do not copy an unset placeholder into a live call.

For a hub requiring human sign-in, follow its approved login flow:

```sh
winter hub login --hub-url "$HUB_URL"
```

Use `--paste` only when the approved headless flow needs it. A human session and a runner's machine token are different
identities; never borrow the runner token to bypass human access. A permission refusal calls for the right access, not a
different identity.

While `agent-access` is on at the hub, sessions the fleet launches carry `WR_FLEET`, and hub commands in them never use
the machine's sign-in or an access key installed there. They use only the token that step was given, and most steps are
given none; [workers.md](./workers.md) covers those that are.

Start with a scoped read:

```sh
winter hub project get "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
winter hub status --project "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

Confirm the returned project, linked sources, and repositories match the task. Project-scoped list commands accept
`--project`; commands addressing a chunk by ID generally do not. Read the chunk and verify its project before a
mutation. The board's project lens only filters what is shown; what you can reach is decided by your access.

## What your access means

Access is a **role** in an **area**. A role is a named set of verbs, such as `fleet:view` or `chunk:control`, and the
area is the whole tenant or one project. From 0.8.0 a hub can also give roles in single projects, so you may hold
different roles in different projects, and none in others. That takes the hub flag `project-access`, which is off by
default; while it is off, new roles are given across the tenant only. An access key or a fleet step can hold less than
the person it acts for.

The refusals below are worded as from 0.8.0. An earlier hub's refusal begins `missing permission`, names the verb and
gives no area.

| What you see                                                 | What it means                                                                                                                                                                                            |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A project, or a chunk in it, is missing or answers not found | It may not exist, or you may hold no role that reaches it. The hub answers both the same way, so report both possibilities. Do not recreate it, and do not conclude that nobody holds it.                |
| A list or the queue looks short                              | Without a tenant-wide role it holds only what you can reach, numbered from there, and does not say that anything is left out.                                                                            |
| `needs chunk:control in blizzard`                            | You reach the record but lack that verb. The refusal names the verb and the area to ask for: a project's slug, or `tenant`.                                                                              |
| `needs chunk:control in project`                             | You hold that verb nowhere, and the hub refused before looking the record up, so this does not show that it exists. `project` is the word itself, not a slug: ask for the verb in the project you meant. |

From 0.8.0, `winter hub whoami` shows who you act as, and `winter hub verb list` says what each verb allows.

When access is missing, ask the operator for that verb in that area, and stop there. If the area is a project, say that
a role in one project needs `project-access` on, so the operator may have to choose between that and a role across the
tenant. Granting roles, inviting people and [handing work over](./work/inspect.md#find-what-waits-for-a-person) are the
operator's to do, even when your own access would allow them. Never widen your own access, or look for another command,
key or identity that gets past a refusal.

On connection or authorization failure, report the target, command, and sanitized error. Preserve the distinction
between unreachable hub, expired login, denied permission, and unknown resource; none justifies silently switching
targets.

[Back to usage](./index.md)
