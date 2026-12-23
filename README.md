# ❄️ winter-fleet-usage

Teaches your agents to use [Winter Fleet](https://github.com/c5xlabs/winter-fleet), which runs autonomous fleets of
coding agents. Add it to a workspace, and an agent there can queue work, follow it, answer the fleet's questions and see
it land, by following a page for each task. The pages read just as well for people.

📚 **Documentation:** <https://paul-gross.github.io/winter-docs/fleet/>

## ✨ Features

- **Work, start to finish**: prepare work and bring it in, inspect it, steer or stop it, and answer when a worker asks
- **Operator passes**: ready-made procedures for getting the backlog scheduled, tending the garden, and deciding on the
  proposals the fleet writes
- **Delivery, explained**: what should happen when a change lands, and how to diagnose one that is stuck without
  bypassing the graph
- **Runners and workers**: check and operate a runner host, and carry out a step as a worker the fleet started
- **The right fleet**: your workspace says which hub, tenant and project its agents use, and what they may do there
- **Only what a task needs**: a short index sends an agent to one page at a time

## 🚀 Installation & Setup

1. Add it to your [Winter workspace](https://github.com/c5xlabs/winter-workspace)'s `.winter/config.toml`:

   ```toml
   [[standalone_repository]]
   name = "winter-fleet-usage"
   url = "https://github.com/c5xlabs/winter-fleet-usage.git"
   path = ".winter/ext/winter-fleet-usage"
   ```

2. Run `winter workspace setup`. It clones the repository and lists its index in the instructions your agents load.
3. Write down your fleet's details in your workspace's own context: the hub's address, the tenant and project, how
   agents sign in, and what they may do. [Workspace binding](./context/connection.md#workspace-binding) lists each one.
   This repository never holds them.

Agents call the fleet through the `winter hub` and `winter runner` clients, which
[Winter Fleet's installation](https://github.com/c5xlabs/winter-fleet#-installation) covers.

Without a Winter workspace, clone the repository and link its [index.md](./index.md) from the instructions your agents
read.

## 🏔️ Quick start

Ask an agent in the workspace for what you want, for example:

```text
Queue this for the fleet: the login page should keep the email after a failed attempt.
What is the fleet working on, and does anything need me?
Marshal the backlog.
```

To read the pages yourself, start at [Using Winter Fleet](./context/index.md).

## 🔄 Updating

Pull the clone under `.winter/ext/` when you want newer guidance, and look over what changed, or pin a revision when you
need the guidance to stay fixed. An agent session that is already running may need to read it again. Updating these
pages does not upgrade your hub, clients or runners, so a page may describe a command your version lacks; `--help` on
the command settles it.

## Contributing

winter-fleet-usage is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
