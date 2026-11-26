# afkyard

Self-hosted software factory for Claude Code: sandboxed runs, an independent verifier, and merges by policy, not by trust.

> **Status: design in progress.** Nothing here runs yet. The repository is public from day one so the design and its decisions can be followed as they are made.

## The idea

Queue well-planned work, go AFK, come back to green pull requests.

You file issues or epics in Linear. afkyard plans them, runs Claude Code agents on machines you own, has an independent verifier judge every result, and merges or hands it to you according to a policy you set per project. You step in at three points only: approving an epic's plan, reviewing a pull request above your risk threshold, and reading the epic's report.

## Design principles

- **One state.** Every task, run, cost and approval is an event in one journal. No side files that disagree with each other.
- **The judge is out of reach.** "Green" is decided by a verifier on a clean checkout with the gate config from the default branch. A run cannot influence its own verdict.
- **Separation comes from the operating system, not from rules.** Runs live in rootless containers; the verifier, publisher and approver run as separate users. A rule a run can rewrite is not a guard.
- **Runs hold no keys to the outside world.** Only the publisher talks to GitHub with write access. Network access from a run goes through an allowlist.
- **Merges by policy.** Each project declares a trust level (experimental, product, production) that decides what merges automatically and what waits for a human.
- **A budget you set.** A daily spend knob, paced over the day, and one kill switch that every component checks.
- **Workers may disappear.** Runs hold leases with heartbeats and resume from their last saved phase.
- **The factory does not change itself unattended.** Changes to afkyard itself are always reviewed by a human.

## Relation to gantry

[gantry](https://github.com/kostya-epifanov/claude-gantry) is the Claude Code plugin that drives a single task from worktree to pull request. afkyard is the yard around it: planning, scheduling, isolation, verification, publishing and budget.

## License

[MIT](LICENSE)
