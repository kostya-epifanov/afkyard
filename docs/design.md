# afkyard — specification

Nov 23, 2026 · @Konstantin Epifanov

## Why afkyard

afkyard is designed up front: one core with a single state, isolation by OS means, and a flow that does not stumble for days.

**Success criteria** (draft, numbers to be refined together):

| Criterion | Goal |
| --- | --- |
| Autonomy | The factory runs for 3 days without anyone opening a terminal |
| Volume in 3 days | Question: how many tasks of what size |
| Completion rate | Question: what share of tasks reaches a green PR without intervention |
| Review | The owner looks only at PRs above the risk threshold of their trust level; in guest and factory — every one |
| Budget | The factory stays within the daily budget knob without manual stops |
| Security | A run cannot merge, push to master, read other projects’ secrets or forge an approval; verified by probes |

## Invariants

These rules are held by the structure of the system, not by text in a prompt. A component that breaks even one of them is redone.

1. **One state.** Everything that happens to tasks, runs, money and approvals is written as an event to the factoryd journal. No state files on the side.
2. **The task source says “what to do”, factoryd knows “what is happening”.** Tasks are created and changed by a human, the planner or intake under project policy; a run writes to no tracker.
3. **The judge is out of reach.** “Green” is decided by the verifier on a clean checkout with the gate config from master. A run cannot influence the verdict. The tests are out of its reach too: existing ones are taken from master, acceptance tests are written by a separate role before implementation.
4. **Separation comes from the OS, not from rules.** The run, verifier, publisher and approver work under different users or in different containers. A rule that a run can rewrite is not protection.
5. **A run holds no keys to the outside world.** Only the publisher has the GitHub token, only the bot has the Telegram token, only intake has the tracker keys. A run’s network goes through an allowlist. One exception is the Claude subscription token in the run: it gives inference only (section “Isolation and secrets”).
6. **Master changes only through the publisher.** The merge is done by the publisher under the risk policy, or by a human. In someone else’s repo the publisher never merges: master there is changed by the client’s team.
7. **One kill switch.** Everything that spends tokens or changes repositories asks it before every step.
8. **A worker can disappear.** A run holds its task on a lease with a heartbeat; without a heartbeat the task returns to the queue and continues from the saved phase.
9. **The factory does not change itself unattended.** Changes to the factory’s code are never merged automatically and are deployed by version, not by merge.
10. **A component is replaceable.** Every part talks to the others only through the event journal and a narrow interface. A ready-made tool is hidden behind an adapter, so replacing a part (an own dashboard instead of a ready-made one, another proxy, another gateway) is a new adapter, not a rework of the core.
11. **The core is separated from the workers by the network.** A worker talks to the core only through the API: no shared file system and no direct access to the database, even when they sit on the same machine. So moving the core to another machine is a change of address, not a rework.

## Components and trust boundaries

Every external key lives in exactly one service, and every service has its own Unix user. An agent run holds no key except the Claude subscription token, which gives inference only (invariant 5): everything else it needs it gets through a service that decides what it is allowed.

![Every key has one owner; a worker reaches the core only through the API](diagrams/components-and-trust-boundaries.svg)

*components and trust boundaries · control and executing part, 9 services*

| Service | Holds | Can | Cannot |
| --- | --- | --- | --- |
| factoryd | The journal owner role | Plan, queue, hand out leases and resources, keep tasks and contracts, choose the model for a role | Push to GitHub, merge, approve on the owner’s behalf |
| intake | Narrow tracker tokens (Linear, GitHub Issues) | Fetch tasks, return status, publish outbound items by policy levels | Touch code, push, merge; hand a task from an untrusted author into work |
| keeper | 1Password service token | Give a run the test secrets named in the task contract | Give out production keys; give out anything without a contract |
| llm-proxy | API keys of AI providers | Pass run requests to the allowed providers, count spend, stop on budget | Go anywhere except the allowed providers |
| verifier | Nothing external | Take a branch from the git server, run the gate on a clean checkout (the gate executes on a worker in a clean container, the decision on the verdict stays in the core), record the verdict | Change code; put a verdict under someone else’s name |
| publisher | GitHub token, deploy keys | Publish a green branch, open a PR, merge by policy, deploy, check the rollout and roll back to the previous version | Publish a branch without a green verdict; merge or deploy in someone else’s repo |
| approver | Telegram bot token | Ask the owner and record the signed answer | Answer for the owner |
| git server | — | Accept run branches | Accept a push to master |
| egress | Tokens of the projects’ private registries | Let a run into the network by allowlist (package registries; into private ones it inserts the project token itself) | Let it go anywhere else |

**How the services talk.** Through the journal in Postgres. Every service has its own role in the database and can write only its own event types: only the verifier writes a verdict, only the approver an approval, only the publisher a merge. Someone else’s event cannot be forged even with full control over a run: a run has no role in the database at all.

**One exception is keeper.** Task secrets arrive in the container when the run starts. Inside the container the agent can read them, so keeper gives out only test keys and only those named in the contract.

**Ready-made and own.** Own code is written only where it is the product. The rest is ready-made tools behind a thin wrapper that writes events to the journal and takes its config from the core.

| Part | Implementation | The boundary behind which it can be replaced |
| --- | --- | --- |
| Core, verifier, publisher, intake, approver | Own code in Rust | Event journal and API |
| git server | Plain git over SSH with a hook that rejects a push to master | The git protocol |
| egress | A ready-made proxy with an allowlist | HTTP proxy; the allowlist is generated by the core from project policy |
| llm-proxy | A ready-made LLM gateway | Provider protocols; spend goes to the journal as budget events |
| keeper | The 1Password CLI with a service token and a thin wrapper | The command “give out secrets by contract” |
| Dashboard, first versions | A ready-made BI tool on top of Postgres, read-only; actions go through Telegram | The read-API and database views, not raw tables |

A ready-made tool on a trust boundary gets its own Unix user and the same prohibitions an own service would have; its version is pinned. An own dashboard in TypeScript appears when it becomes clear which screens are missing, and connects to the same read-API.

## Task lifecycle

The owner takes part at several points: approves the epic plan, looks at PRs above the risk threshold, reads the report, triages tasks from untrusted authors, approves batches of outbound items and the publication of PRs to other people’s repos, confirms contract amendments that change the “what”, puts into 1Password the keys a task is waiting for, sorts out blocked tasks, unlocks the volume of a locked node and releases mobile builds to the stores himself. Everything else the factory does on its own.

![The owner steps in where the call is his: triage, plan, “what”, risky PR, report](diagrams/task-lifecycle.svg)

*task lifecycle · 5 owner steps on the diagram, 4 more in the note*

A small task goes the same way without plan approval and without an epic report.

**Epic and sweep.** A parent task has two kinds, and the kind determines delivery. An epic: the tasks depend on each other and together give one feature; it ships as a whole. A sweep: the tasks are independent and grouped to set a direction; each one travels separately, with its own PR, merge and verdict, and a stuck task does not hold the others. What a sweep keeps in common is one batch approval, one report, priority and budget.

A sweep that the owner assembled from mirror subtasks always goes per task. In other cases the planner chooses the kind from the graph: there are dependencies — epic, none — sweep. The kind is visible in the plan, and the owner changes it with one field. Related tasks inside a sweep the planner links into a chain without touching the rest.

**Epic delivery** is set by project policy. In production an epic is by default assembled on an epic branch, passes the common gate on it and reaches master with one merge and one deploy: users do not see half a feature. If the project has feature flags, policy switches to per-task merge behind a flag. In experimental and product the tasks of an epic are merged into master one by one. The target branch (master, develop, a release branch), the PR format and the link to the source task are also set by project policy.

**Contract dispute.** A contract can be wrong too: ambiguous, infeasible, with a wrong acceptance check, more than an hour of work, or outdated after the source task was edited. A run does not edit the contract. A small ambiguity with a safe option it resolves on the spot and records under “Decisions made without the owner”. In other cases it stops at a save point and files a dispute: kind, evidence, proposed amendment.

- The amendment is issued by the planner, not by the implementer. Contract versions are immutable: a next version appears, and the author of the acceptance tests updates the checks for it. The red-team sees the difference between versions; weakening the acceptance raises the risk.
- The amendment refines the “how” (interfaces, file layout) — the planner decides itself. The amendment changes the “what” (behavior or scope relative to the source task) — the owner confirms with one tap. In other people’s repos a question about the “what” goes back to the source in a batch, on the owner’s behalf.
- A task larger than an hour: the planner cuts it into parts without a new approval if the total scope of the approved epic has not changed.
- The source task was changed after the freeze: intake notices the edit, the “decision” role tells cosmetics from substance. On a substantial change the run stops at a save point and the contract is assembled anew.
- The limit is two disputes per task. After that the task is blocked and goes to the owner. The frequency of disputes is shown on the “Quality” screen as a measure of the planner’s work.

**Special states** (the task leaves the queue and returns to it):

- **Waiting for a key.** The run needs a secret that is not in the project’s vault in 1Password. factoryd asks the owner and takes other tasks; the key has appeared — the task is back in the queue.
- **The worker is gone.** No heartbeat — the lease expires, the task returns to the queue and continues from the saved phase.
- **Retries exhausted.** After N red verdicts the task is blocked, and the owner gets the reason in one message.
- **Kill switch.** New steps do not start, live runs reach the nearest save point.
- **Attended session.** The owner works himself in a session on a worker. This is a run of a special type: the same boundaries, the same budget accounting, the same verifier.
- **Node locked.** After a reboot the data volume is closed. The tasks of this node wait until the owner unlocks the volume with one command; the other nodes keep working.

## Task sources

**A task in the core is not a copy.** The source (Linear, GitHub Issues, someone else’s Linear) remains the main place of the task: the text and the discussion are there. The core keeps a short record: namespace, a link to the original, execution state and the contract. The contract is a neutral specification that the planner assembles from the source text at the moment the task is taken, and freezes. Contract versions are immutable: an amendment is a new version, and it appears only through a contract dispute (section “Task lifecycle”). A run sees only the contract, without the tracker’s fields and structure.

**Adapters.** For every kind of source there is an adapter in the intake service: fetch a task, return status, file a new task for a gap that was found. The intake tokens are narrow (in GitHub — Issues only and only the needed repos). It has no rights to code, push or merge: it reads untrusted text.

**Trusted authors.** Every source has its own list of trusted authors. A task from a trusted author the factory takes on its own; the rest goes to triage and enters work only after the owner approves or rewrites it. Comments follow the same rule.

**Writing outward goes by levels in project policy.**

- Immediately: open a PR for a task from a trusted author, a service status (“PR opened”, link).
- In a batch: new tasks for gaps that were found and substantive comments on the owner’s behalf. Drafts accumulate, the owner approves the whole batch with one tap and can remove individual items.
- Always ask: closing someone else’s task and anything that changes arrangements with the client.

For own repos almost everything goes “immediately”, for client repos — “in a batch”.

**Linear as the control panel.** External tasks are mirrored into the owner’s Linear, a project per namespace. The core synchronizes status, the discussion stays in the original. The owner can create a parent sweep task in Linear and hang mirror subtasks on it: the factory handles it as a sweep (section “Task lifecycle”): one batch approval and one report per sweep, a separate PR, merge and verdict for each subtask.

## Other people’s repositories

In someone else’s repo the factory is a guest: it prepares PRs on the owner’s behalf and never merges or deploys. Master there is moved by other people, “green” is also decided by someone else’s CI, and review is done by live teammates. This is the guest trust level.

**Guest rights.** The publisher pushes a branch and opens a PR, nothing more. Where possible, the work goes through a fork: then the token physically has no rights to merge into the client’s repo. Where a fork is impossible, merge is forbidden in the publisher itself, and this is verified by a security probe.

**The PR goes out under the owner’s name.** So the threshold is stricter than in production: by default any PR to someone else’s repo is published only after the owner’s approval (the “in a batch” level from the section “Task sources”). The owner sees the report, the red-team review summary and the verdict. Project policy can lower the threshold to “immediately” for low risk once statistics accumulate for the project.

**Upstream moves on its own.** The factory’s git server keeps a mirror of the other repo. The base commit is recorded in the contract; before a run and before publication the branch is synchronized with upstream. A conflict returns the task to the queue as rework, it does not break the run.

**Epic and sweep in someone else’s repo.** The merge queue there is not ours, so an epic is always assembled on an epic branch: dependent tasks build on it and do not wait until the client merges the previous PR. The client gets one PR per epic or a PR per task — by project policy. A sweep gives a PR per task, with a link to the source task.

**A baseline instead of absolute green.** The client’s master can be red, tests can flake or be absent. The verifier runs the gate on the base commit and on the branch and compares: “green” means “no worse than the baseline and the contract’s acceptance checks pass”. Flaky tests are found during onboarding by repeated runs on master and do not block. If there are no tests, the acceptance checks remain the only gate, and the task’s risk goes up a level.

**External verdict.** After publication the publisher reads the status of the client’s CI and writes it to the journal as an external verdict. A red client CI returns the task to the fix loop the same way a red verifier does.

**Review by people.** Members of the client’s team are added to the project’s list of trusted authors. Their comments on a PR intake turns into a rework task on the same PR, without triage by the owner. Replies in the thread go “in a batch”, on the owner’s behalf. Comments from everyone else are untrusted text and go to triage. After N rounds of rework the PR goes to the owner.

**Private dependencies.** Private registries and git dependencies require a token at build time, while the run and the verifier hold no keys. The client’s tokens live in the registry proxy in egress: a run addresses the registry without a token, the proxy inserts it itself. The tokens are stored in the project’s vault.

**No test keys.** A startup often has only a shared `.env`. Keeper gives a run only those keys that the owner explicitly marked in the project’s vault as allowed; production keys are not given out here either. A task that cannot do without them waits: the owner sets up a test environment or takes the task out of the factory.

**Isolation between clients.** Build caches, images, volumes and transcripts are separated by namespace. One client’s code and context do not get into another’s runs; conclusions from runs are not carried between namespaces automatically.

**Leaving a project.** The retention period for transcripts is set by project policy and overrides the general “30 days and a year”. The offboard command deletes the transcripts, the repo mirror, the caches and images of the namespace, revokes the tokens and closes the vault. Only anonymized metrics and the deletion event remain in the journal.

**Project configuration.** Every project has its own environment, and it is described in `project.toml`: which nodes, resources and devices its tasks need. A resource is any named thing a worker has declared: two Android emulators, an iOS simulator on a Mac, a connected iPhone or Android phone. The core does not know resource types, it only hands them out together with the lease. Any node in the mesh can be a worker, including a Mac. A node with a simulator, emulator or phone works as a test executor, not as a worker with an agent (section “Nodes and deployment”).

**Project onboarding** is a mandatory step before the first task. The result is `project.toml` and `playbook.md`, which the owner approves.

1. Check that the contract and the NDA allow sending code to the chosen providers; fill in the project’s list of providers.
2. Take the gate baseline on master and mark flaky tests.
3. Describe the environment configuration: nodes, resources, devices.
4. List the private dependencies and put their tokens into the project’s vault.
5. Mark the sensitive zones of the code for risk calculation.
6. Write the team’s rules into the playbook: branches, commit format, PR template.
7. Fill in the list of trusted authors and the transcript retention period.

## Isolation and secrets

Every run goes in its own rootless podman container. Of secrets it has only what the task needs, and it reaches the network only through a proxy with an allowlist.

| Option | What it is | Isolation strength | Complexity | Decision |
| --- | --- | --- | --- | --- |
| Separate Unix users | Different file permissions in one system | Weak: shared network, shared system files, no per-run memory limit | Low | For core services (verifier, publisher, approver) |
| Rootless container (podman) | A run has its own file system, its own memory limit, its own network | Good for our threats: a mistake or a prompt injection does not leave the container | Medium | **For runs** |
| MicroVM (Firecracker, Kata, gVisor) | A run has its own kernel or an imitation of one | Strong: also protects against holes in the Linux kernel | High | Later, if needed; the runner is designed so that it can be replaced |

**Secrets.** Every project has its own vault in 1Password. Keeper gives a run only the keys named in the task contract, and only test ones. Runs never have production keys; those are held by the publisher’s deploy step.

**Claude login in a run.** A run needs access to the subscription, and any token inside the container can be read by the agent.

- **Subscription lane.** A token from `claude setup-token` in the variable `CLAUDE_CODE_OAUTH_TOKEN`. It lives for a year and gives inference only: session history and Remote Control cannot be obtained with it. A leak means someone else spending your limit, and the network allowlist prevents carrying the token away. A separate token for the factory, so that it can be revoked separately. Spend and limit percentages are taken from Claude Code’s own telemetry.
- **API key lane.** The key lives only in llm-proxy, in the control part. A run reaches the provider through the proxy with a dummy key, and the proxy inserts the real one and counts spend. For API keys this is the standard scheme. For the subscription token no substitution is done: it is not documented, and the subscription is meant for ordinary use of Claude Code.

## Gates, risk and automerge

Who merges is decided by **project policy** — a file in the factory config that the owner changes with one line. A project can be moved from experiment to production without touching the factory’s code.

**Project trust levels** (ready-made presets, any rule can be overridden):

| Level | Low risk | Medium | High | Example |
| --- | --- | --- | --- | --- |
| experimental | automerge | automerge | automerge + notification | new experimental products |
| product | automerge | automerge | owner review | a small own product |
| production | automerge | owner review | owner review | a product with real users |
| guest | PR after the owner’s approval | PR after the owner’s approval | PR after the owner’s approval | someone else’s repo: a client, a startup team; no merge and no deploy (section “Other people’s repositories”) |
| factory | owner review | owner review | owner review | the factory’s own code (invariant 9, not changed by config) |

**How risk is calculated.** The basis is a script over the facts of the diff: the paths touched (the list of “sensitive” zones in project policy: migrations, payments, authorization, CI, secrets), size, new dependencies. A model review can only raise the risk. Risk always goes up to “review” if the run made a decision without the owner in the factory itself or in a sensitive zone.

**Gate layers.** The fast layer goes inside the run and fits the project’s time budget. The full set, e2e and the contract’s acceptance checks are run by the verifier. A red verdict goes to factoryd, which decides about a retry.

**Test independence.** “Green” must not depend on the implementer’s honesty, so the tests are protected by two layers.

- Mechanical checks by the verifier, for every task. Existing tests are taken in the version from master and must pass on the new code. The run’s new tests must fail on the base commit and pass on the branch. The number of skipped tests and the coverage thresholds do not get worse. A changed or deleted existing test is not forbidden, but it raises the risk to owner review and goes into the report as a separate line with the reason.
- A separate author of acceptance tests, for tasks that change behavior (feature, bugfix). Before implementation another role writes acceptance checks from the contract alone, without seeing the code, at the level of behavior: HTTP, CLI, a scenario in the interface. The checks are stored in the core, the implementer cannot change them, the verifier runs them. Refactoring, documentation and configs are covered by the first layer.

If the implementer considers an acceptance check wrong, it does not edit it but opens a contract dispute. Mutation testing is not part of the gate: it is a metric of test strength in the evals (step 7).

**Areas and the merge queue.** The planner writes areas into the contract — the modules and paths the task touches. An area is a resource: the core does not start two tasks with overlapping areas at the same time. A dependent task starts after its predecessor is merged (in an epic with a branch — after the merge into the epic branch); there are no stacks of PRs on top of each other. If a run went outside the declared areas, the risk goes up a level.

The merge goes through a queue in the publisher, one branch per repo at a time. The branch is rebased onto the fresh target branch, the verifier runs the gate on the result of the merge, and only a green result is merged. A conflict returns the task to the queue as rework. A flaky test that failed is examined by the “decision” role, which restarts the check; the queue does not stall because of it.

**After the merge.** The factory’s responsibility does not end at the deploy.

- Smoke: after every rollout the publisher runs a short set from the playbook — the service responds, the key scenarios pass — and writes the result to the journal as a verdict.
- Auto-rollback: on a red smoke the publisher, without asking, returns the previous version by redeploying the previous build. The task is reopened with the logs, the owner gets one message.
- Staging: in production a rollout first goes to a test stand and passes smoke there; in product — by project policy.
- An observation window on monitoring (a spike of errors after a rollout) is a starred task.

In two cases there is no rollback. Database migrations: the factory writes only backward-compatible migrations, so that the previous version of the code works on the new schema; any migration is a sensitive zone and goes to owner review. Mobile apps: the factory itself delivers a build only as far as internal testing (TestFlight, the internal track of Google Play); release to a store is always the owner’s button, at any trust level.

Rollbacks and reopened tasks give the “Quality” screen data about low-risk PRs that later had to be fixed.

**Evidence for review** is configured in the same policy:

- **A report per epic** is the main path of review. An artifact in plain language: what was done, which decisions were made without the owner, how to check, links to PRs and previews.
- **A preview deploy** — only for projects with an interface and only for changes that alter behavior (a feature, visible UI). Web — a link, Android — an APK.
- **Screenshots and e2e videos** are attached to the PR and the report where e2e exists.
- **The diff on GitHub** stays for those who want to read code, but is not required.

## Budget, pacing, WIP limit and kill switch

The factory’s budget is a knob in dollars per day that the owner sets himself. Next to it works the subscription limit guard.

- **The knob.** For example, more in an ordinary week and less in a busy one. It is changed from the dashboard, from Telegram or through an external assistant. The dollars are the API-price equivalent that Claude Code itself calculates, not real money.
- **Accounting.** Spend is taken from the own telemetry of every factory session, including attended ones, review and conflict resolution. No blind spots.
- **Pacing.** The daily budget is spread over the hours instead of burning in 10 minutes after midnight. A rate limit error from Anthropic is a signal to stop and wait, not a reason to fail the task.
- **A run without a result** is charged by actual telemetry, not by the full limit.
- **WIP limit.** No more than N PRs waiting for the owner’s review; once reached, the factory takes only low-risk tasks.
- **Kill switch.** One flag in factoryd; before every step that spends tokens or changes repositories everyone asks it: planner, runner, verifier, publisher.

**Subscription limit guard.** The factory reads the percentages of the five-hour and weekly windows of the subscription. The ceiling for the factory is 60% of the weekly limit, the rest stays with the owner for attended work; the ceiling is changed the same way as the knob. New tasks are not taken if spend runs ahead of the even pace of the week or has reached the ceiling. The knob in dollars stays for accounting and comparison.

**Two payment lanes with one provider.** “Subscription” and “API key” are two separate candidates in the role lists, with their own budgets. Attended sessions always go on the subscription. Autonomous runs go on the subscription while the terms allow it, and are moved to the API key with one config line. Anthropic’s rules for automation on a subscription already changed in 2026, so changing the lane must not require rework.

**Real money.** API credits included in the plan are spent freely. Beyond them a separate ceiling in real dollars applies, zero by default: the factory stops until the owner raises it.

**The price of a task** in API prices is shown on the dashboard from day one, per task and per model: at any moment it is visible what the factory would cost without a subscription.

**Plan B is the balance of providers.** If keeping the factory on Anthropic becomes uneconomical, the order of candidates in the roles changes, not the structure of the factory. Switching is real only when at least one adapter of another provider has passed the evals (step 7); until then the fallback is Anthropic’s API lane.

## Providers and roles

afkyard is not tied to one AI provider. Right now one works — Claude through Claude Code — but the foundation is laid from the start: a new provider is later added with an adapter, not by reworking the core. The factory stays Claude-centric for a long time; the first natural step aside is a reviewer or red-team on another vendor, because that role only reads a diff and writes a verdict.

**The abstraction is at the harness level, not the API level.** The core knows only an executor: on the input a contract, a playbook and a working copy; on the output commits to the factory’s git server, a report, events and spend. Every harness works in its native form under its own adapter: Claude Code now; next, in order of priority, Gemini CLI, Grok Build and a harness on top of OpenRouter; local models — when a node with large unified memory appears. There will be no own “universal agent” on top of a bare API: it would level all harnesses down to the lowest one. The verifier, publisher and gates judge the diff, not the model, so they do not depend on the provider.

**What is laid from the first step.**

- In the journal the provider, harness and model are ordinary fields; spend is in tokens and in dollars with the provider named; there are no events specific to one provider.
- In the core there is an executor interface; the first and so far only implementation is Claude Code.
- llm-proxy is a gateway per protocol: Anthropic now, OpenAI-compatible next.
- The playbook is neutral; the adapter turns it into CLAUDE.md, AGENTS.md or whatever the harness reads.
- Transcripts are stored in the native format, plus a normalized view for the dashboard.
- Budget: a total limit in dollars plus a limit per provider.

**Choosing the model for a role.** The roles: epic plan, acceptance tests, implementation, review, red-team, summaries. For every role the config has an ordered list of candidates (provider, harness, model); a project can override it. The core chooses, deterministically, not a model: the first candidate that passes all the conditions is taken.

1. The provider is allowed to see this project’s code.
2. The provider has budget and no rate limit.
3. The model has the needed capability: long context, images for checking screenshots and so on.
4. Independence: red-team, and where possible review too, is done by a vendor other than the one that wrote the code.

Escalation is a shift along the list; the current “from the second failure — Opus” becomes a special case. Every choice is written to the journal with the reason, and the dashboard compares providers by the share of green gates and the price of a task.

**Trust in a provider is a security boundary too.** Sending code to a model means showing it to the provider. Project policy has a list of providers allowed to see its code. Aggregators like OpenRouter, where it is unclear on whose server the model runs, are only for experimental and public code. Every provider has its own key in llm-proxy and its own domain in the egress allowlist; runs still do not see API keys.

**Gantry.** The logic (branches, ship, sync, checks) moves into a neutral CLI, the Claude Code plugin becomes a thin wrapper over it; another harness calls the same CLI.

**The “decision” role.** Fast classifiers (System One: Jev and the like) take text and predefined options as input and return a typed decision with probabilities. This is one more role with candidates: Jev, Haiku with structured output as the fallback, a local model later. The principle: a classifier only routes and raises the alarm, but allows nothing — it does not lower risk and does not let anything past the gate. A classifier’s mistake costs an extra question to the owner, not a hole. For an external API the same project provider list applies: client code under NDA is not sent to it. Calibration is checked on the evals (step 7).

Uses, in order of value:

1. Triage of a failed gate: a flaky test, the environment, a rate limit, a timeout or a real bug → restart, escalation or pause.
2. Sorting at the input: the type of the task, whether it fits into an hour, whether an epic plan is needed, whether there is enough clarity for a contract; if there is no clarity — a question back to the source.
3. Notification filter: the owner is needed now, or the event waits for the morning digest.
4. (starred) Stuck-run detector: progress, a loop, or work not by the contract.
5. (starred) Checking untrusted text for instructions addressed to the agent; found — the task goes to triage.

**For the future:** a model of the owner’s taste trained on his approvals and rejections — only what it is unsure about goes to him; checking every agent step against the contract; cheap rubric-based scoring of evals; automerge by a threshold of calibrated probability per trust level — only with own data.

## Nodes and deployment

afkyard starts local-first: everything lives at home in the Tailscale mesh. The placement of the core is a deployment setting, not a property of the architecture.

**Control part and executing part.** The control part is light: factoryd, Postgres, intake, approver, publisher, keeper, llm-proxy, the dashboard. The executing part is heavy and lives on the workers: runs in containers, gate execution for the verifier, device executors, egress next to the runs. The decision on the verdict and its recording stay in the core, while the gate itself runs on a worker in a clean container. The transcript archive lies on a worker with a disk, the core keeps only links.

**Moving the core.** At first the core and a worker can sit on one machine. Later the core moves to a separate small machine or a dedicated server: the database dump is restored on the new node, the services are brought up from the private configuration repo, the workers get a new core address. A core outside the home survives a power or internet outage: Telegram answers, tasks are collected, the kill switch is available, and the workers come back into service later.

**Node roles.** A core node, a worker and a device test executor. The list of real nodes, their names and declared resources lie in the private configuration repo (section “What goes open source”).

**Worker resources.** Every worker declares its limited resources: memory, “rust-build ×1”, “android-emulator ×2”. A project declares what its tasks need. The core hands out resources together with the task lease. Attended sessions take resources from the same pool, so the factory does not start a build while the owner is running the emulator himself.

**Attended mode** is the herdr mesh: leads and the owner’s sessions on any node. For afkyard these are runs of a special type: the same resources, the same budget, the same verifier.

**Device executors.** A node with a simulator, emulator or phone is a test executor, not a worker: no agent is started on it, and it has no factory keys and no access to an LLM. The agent works in its own container on Linux and controls the app through the executor’s narrow command set: build a commit from the git server, install and launch, do a hot reload, perform steps in the interface, take a screenshot, the widget tree and logs. Inside, the executor wraps ready-made tools — fdb (Flutter Debug Bridge) and Maestro; there are no arbitrary shell commands in the set. The verifier gets the final verdict through the same executor.

**Executor isolation** comes in two classes. The class is recorded in the node’s declaration, and project policy says which class is enough for it.

- Strong: a Mac on Apple Silicon, every task goes in a disposable macOS VM from a golden image with Xcode. Apple’s license allows no more than two such VMs per Mac.
- Weak: an old or shared Mac without a VM. The executor has a separate macOS user without administrator rights, builds lie in its home folder and are deleted after the task; other users’ data is closed by file system permissions. Suitable for own and experimental projects; client code under NDA gets onto such a node only if project policy explicitly allows it.

In Tailscale the executor is marked with a tag: only the core goes to it, and it itself can neither give commands to the API nor reach other nodes.

**Real devices** are a starred task, after the simulator. A test phone without a personal Apple ID; only a development certificate on the executor, store keys stay with the publisher.

**Reliability at home.**

- A UPS for the core node and the router.
- The transcript archive lies on a worker with a disk, local database snapshots — on the core machine; the archive lies in a separate folder of the archiver service, other data on the same disk is closed to all factory users. The Postgres dump additionally goes encrypted to another site every night: a disk in the same machine is an archive, not a backup.
- No inbound ports from the internet: Telegram, GitHub and Linear work over outbound connections, the owner comes in through Tailscale.
- Power or internet is gone — tasks wait, leases expire and after the return continue from the saved phase.

**Two-level encryption** — on any machine with secrets or client code, at home and on a rented server. The system volume unlocks itself through the TPM, and the machine returns to the network after a reboot. The data volume is opened by the owner with one command from the phone through Tailscale: on the core it holds the service tokens and the database, on a worker — repo mirrors and transcripts. Until then the node stays in the “locked” state.

**Restore check** — once a month, automatically: the dump is restored into a temporary database and reconciled with the journal; the result is visible on the “Health” screen. This is the same procedure as moving the core, so the check also serves as a rehearsal of the move. All node setup lies as code in the private configuration repo.

**Reconciliation at start.** The core compares the journal with reality in GitHub and the trackers and writes the missing events. Losing the last day of the journal does not break the state, so a nightly dump is enough.

**There is no standby node.** The machine with the core broke — the factory stands still. The goal: bring the core up on any Linux machine within a day. A laptop that runs around the clock has its battery charge limited in the BIOS, and disk health is shown on the “Health” screen.

**Deploying the factory itself.** A new version is rolled out by tag, at a moment when there are no live runs. The factory’s master does not equal a deploy.

**External assistant.** Voice input and digests are not part of afkyard. The assistant lives on a separate device with its own accounts and browsers. It talks to the factory only through the tracker: files tasks and reads status. ACLs in Tailscale close its access to the factory’s nodes. It never approves, never merges and holds no factory keys.

## Observability: journal, API, dashboard

Everything visible on the dashboard is a query to the event journal. A new screen does not require a new script.

**Journal.** One append-only table: time, the role of the service that wrote the event, type, task, run, data. The current state of tasks, runs and budget is derived tables recomputed from the journal.

| Group | Events | Who writes |
| --- | --- | --- |
| task | filed, planned, plan\_approved, queued, waiting\_key, blocked, reopened, done | factoryd, approver (plan\_approved) |
| contract | frozen, disputed, amended, amendment\_approved | factoryd, approver (amendment\_approved) |
| run | leased, phase, heartbeat, finished, lease\_expired | factoryd, runner through factoryd |
| resource | acquired, released | factoryd |
| verdict | green, red (with a reason) | verifier |
| pr | opened, review\_requested, merged, deployed, smoke\_green, smoke\_red, rolled\_back, merge\_queued, merge\_conflict, ci\_green, ci\_red (the external verdict of the client’s CI) | publisher |
| approval | asked, allowed, denied, timed\_out | approver |
| budget | spent, paced, paused, limit\_sampled, limit\_reached, real\_cap\_reached | llm-proxy, factoryd |
| switch | on, off | approver (the owner’s command) |
| playbook | proposed, accepted | factoryd, publisher |
| source | imported, triaged, changed (an edit of the source task after the freeze), feedback\_imported (a review comment on a PR), outbound\_drafted, outbound\_posted | intake, approver (batch approval) |
| routing | model\_selected (with a reason), decision (the answer of the “decision” role) | factoryd |
| secret | issued, denied | keeper |
| egress | blocked | egress |
| node | locked, unlocked | factoryd |
| recovery | restore\_checked (with the result), reconciled (reconciliation at start) | factoryd |
| project | onboarded, offboarded | factoryd |

**Transcripts.** Every run writes a transcript into its own folder by run id, with a link from the events. Secrets are scrubbed before writing. Retention: 30 days in full, then a compressed archive for at least a year; transcripts marked by the owner — forever. The size of the archive is on the order of tens of gigabytes a year (estimate of 2026-12-09, to be refined by measurement).

**API.** HTTP inside Tailscale.

- Reading — the dashboard and an external assistant. The assistant gets a narrow token: file a task and read status.
- Commands — only the owner, his identity is determined by Tailscale: kill switch, budget, retry, answer to a question, plan approval.
- Workers — leases of tasks and resources, heartbeat, run events and the gate result; a worker has no other path to the core (invariant 11).
- Real-time updates: Postgres LISTEN/NOTIFY → an event stream to the dashboard.

**Dashboard screens (responsive layout: equally convenient on a phone and a laptop):**

1. **Waiting on you** — questions, approvals, epic plans, PRs above the threshold. Empty means the factory works without you.
2. **Now** — live runs: task, phase, time, spend, resources; the queue with the reason for waiting.
3. **Task history** — a feed from issue to merge, with links to transcripts.
4. **Budget** — spend against the planned curve of the day, by tasks, models and phases.
5. **Quality** — green on the first attempt, retries, escalations, contract disputes, low-risk PRs that later had to be fixed.
6. **Health** — nodes and their volumes (locked or open), resources, the kill switch, the factory version, blocked network requests, disk health, the date of the last restore check.

**Telegram** — only what requires the owner, and the morning digest.

## What goes open source

The rule: code and format are open; everything that describes the owner and his projects is closed.

| Public — the afkyard repo | Private — the configuration repo and the nodes |
| --- | --- |
| The core and own services in Rust, wrappers of ready-made tools | The real project.toml and playbook.md |
| The dashboard | The list of nodes, names in Tailscale |
| The playbook format and its schema | References to secrets in 1Password |
| Documentation: architecture, threat model, installation | External assistants and their accesses |
| 2–3 example playbooks on made-up projects | Transcripts and the event journal |

**Private configuration repository.** afkyard is meant to work in a pair with the owner’s private repo. It holds everything that describes a specific installation: `project.toml` and `playbook.md` of every project, project policy, declarations of nodes and their resources, node setup as code, references to secrets in 1Password. The core takes its configuration from there, and when the core is moved the services are brought up from it too. The private repo knows about afkyard and pins its version; afkyard knows nothing about a specific private repo except the format. The public repo holds the format, the schema, documentation and examples on made-up projects in `examples/` — a private repo of one’s own is assembled from them. The owner also keeps the specification of his installation (nodes, projects, decision log) there, with a link to this document.

**Repo layout.** A monorepo: `crates/` (core, intake, verifier, publisher, approver; keeper and llm-proxy are not own crates but wrappers over ready-made tools), `dashboard/`, `docs/`, `examples/`. Splitting into separate repos — only if someone wants to take one part. gantry stays a separate public plugin for manual work inside a session; afkyard is the backend for work without the owner.

**When to open.** The repo is public from the first commit, development goes in the open. The specification is translated into English in `docs/design.md` when the build order is ready. The threat model is published: the protection does not rest on the secrecy of the design, only the specifics of the installation are closed. Every closed stage is material for a post.

**A public repo is an entry point for prompt injection.**

- From GitHub the factory takes tasks only from trusted authors (section “Task sources”): issues, PRs and comments from strangers are untrusted text, they go to the owner’s triage.
- No self-hosted runners on a public repo: a PR from a fork would execute someone else’s code on a node. CI — only on GitHub’s runners, without secrets.

**External contributions.** Issues are open to everyone, PRs — after discussion in an issue. No CLA, MIT license. afkyard itself is at the factory trust level: there is never automerge, every change is looked at by the owner.

**Hygiene.** gitleaks in pre-commit and in CI from the first PR, clean history. Nothing from work for the employer and from client projects under NDA — not even as an example. Example playbooks — only on made-up projects like `acme/app`.

## Build order step by step

Every step ends with a working result, the next one starts when the previous one is ready.

This is the full build order of the target factory. A minimal roadmap for the current products is drawn up separately and may take the steps in a different order.

**Step 1 — the node and the payment lanes.** Preparing the node: Postgres, rootless podman, Unix users for the services, Tailscale, a UPS, a disk check, two-level encryption, a battery charge limit. Two Claude lanes: a separate subscription token from `claude setup-token` for runs and an API key of the linked Console organization in llm-proxy. A check that the limit guard gets the percentages of the five-hour and weekly windows in headless mode.

**Step 2 — the core skeleton.** The event journal, roles in the database, the API, the kill switch, the budget knob, task intake from Linear, a read-only dashboard. No runs yet.

**Step 3 — one run from start to finish.** A container without keys, except the subscription token → llm-proxy → the factory’s git server → verifier → the publisher opens a PR. No automerge. The trial project is at the experimental level.

**Step 4 — protection.** The egress allowlist, keeper, the approver in Telegram, security probes, a red-team reviewer. Test independence: mechanical checks in the verifier and the role of the acceptance test author. Only after this — automerge for experimental. From this step afkyard can build its non-critical parts itself, every time with the owner’s review.

**Step 5 — scale.** The planner, epics and sweeps, areas as a resource, the merge queue, worker resources, leases, a second worker, attended mode through herdr. First in this step — other people’s repos in attended mode: the guest level, project onboarding, the gate baseline, the proxy for private registries. Gantry moves to a CLI core with a thin Claude Code plugin. The “decision” role: triage of a failed gate, sorting at the input, the notification filter; the stuck-run detector and the check of untrusted text are starred tasks.

**Step 6 — products.** The product and production levels, preview deploys, staging, smoke after deploy and auto-rollback, delivery of mobile builds up to internal testing, epic reports, a slot for an external assistant. For other people’s repos — autonomous runs: the external verdict of the client’s CI, the review loop with people, offboard. An iOS test executor on the simulator; real devices are a starred task.

**Step 7 — evals.** A set of reference tasks with a verifiable result (on the trial project and anonymized examples). It is run on a change of model, harness, playbook or model selection rules; the share of green gates, price, time and test strength by mutation testing go to the dashboard. Without evals the choice of providers and edits to playbooks are made blind, so the second provider is connected after them. A separate set is for gantry.

## Open questions

- [ ] The size of the monthly API credits of the Max plan and the way the limit guard gets the percentages in headless mode: check in step 1
- [ ] Other people’s repos: at what statistics to lower the PR publication threshold from “in a batch” to “immediately”
- [ ] Success criteria: “Volume in 3 days” and “Completion rate” still stand as questions — set the numbers
- [ ] The external assistant and the core: in “Nodes and deployment” it talks to the factory only through the tracker, in the API section it gets a narrow token to the core, and the budget knob can be changed through it — choose one together with the scope of access
- [ ] The budget knob after the limit guard: does it stay a limiter (pacing, stopping on budget, the “Budget” criterion) or only accounting — the paragraph on the guard says “for accounting and comparison”, the rest of the section describes it as a limit
- [ ] The subscription lane and llm-proxy: does a run’s traffic go through llm-proxy without key substitution or directly through egress — step 3 and stopping on budget depend on it
- [ ] Placement of the git server: it is assigned neither to the control nor to the executing part, while the repo mirrors, per the paragraph on encryption, lie on a worker; along with it — how a device executor gets a commit if it cannot reach other nodes
- [ ] Android emulators on a worker: in “Worker resources” this is a resource of a worker with an agent, while in “Device executors” a node with an emulator is a test executor without an agent
- [ ] Build order: no step is named for the contract dispute, reconciliation at start, the monthly restore check, the GitHub Issues adapter and the levels of writing outward
