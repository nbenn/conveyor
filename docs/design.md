# conveyor: design

conveyor runs the routine part of the issue-to-merge workflow without the operator. It starts work when an issue is ready, keeps blocked work out of the way until its blockers land, merges approved chains of PRs in order, and asks the operator only at a few fixed gates.

It builds on the skills in [nbenn/skills](https://github.com/nbenn/skills), run in the [pi](https://github.com/earendil-works/pi) coding agent (see [Harness](#harness)). The skills already know how to work on a repo: the work env, commits, PRs, review, audit, CRAN checks, revdeps against a PR's branch. What conveyor adds is the layer around them: what starts a run, which account pays for it, where state lives, and when a human is needed.

[Prior art](prior-art.md) surveys what others have built in this space and what conveyor takes from it. In short: no existing project covers the lifecycle end to end, so conveyor builds the controller, parking, merge chains and budget routing itself, and adopts or copies the rest.

## Goals

- **No more starting work by hand.** An issue that is ready and unblocked gets picked up.
- **No more serializing merges by hand.** Blocked work waits in a queue, not in an open session. When the operator approves a chain of PRs, conveyor merges them in dependency order and starts whatever they unblock.
- **Triage on every issue.** Each new issue gets annotated: does it make sense, is it complete, does it pass the bar for its component. Ill-specified or questionable issues go to discussion.
- **Review on every PR without being asked.** Only what needs the operator reaches the operator.
- **The operator decides where judgment matters:** whether an issue should be done, how it should be approached when that is not obvious, and what gets merged.

## Non-goals

- Merging without a human. Every merge into a default branch needs an approving review by a member.
- Replacing the skills. conveyor calls them; their knowledge stays in one place.
- A general platform. conveyor serves one operator's repos across a few owners (a personal account and an organization), on infrastructure the operator controls.

## Principles

1. **Gates sit where judgment is cheap to apply.** Most real problems in agent PRs show up at the level of approach, typically a fix sitting in the wrong place, so the operator reviews a half-page approach note, not a 3,000-line diff.
2. **Escalations are framed at the operator's level.** A question that needs deep knowledge of the code to answer is framed wrongly: it goes to an independent agent, or gets restated in terms of behaviour, interface and reversibility.
3. **Trust comes from who wrote something, never from what it says.** The repos are public; issue and comment text is untrusted input.
4. **GitHub holds the state.** Stages, approvals, dependencies, run history and costs live in GitHub Projects, labels and comments. The controller keeps nothing that it can't rebuild.
5. **Budgets are explicit.** Every run is paid for by a known account, and runs stop rather than overspend.
6. **Agents propose, the core decides.** Judgment goes to agents whose output is a structured result or one action from a fixed set; anything with power (merging, credentials, budgets, stage changes) is done by deterministic code that validates that output first.
7. **Autonomy widens on evidence.** Triage starts in shadow mode; risk thresholds move only as the rate of PRs merged without changes goes up.

## Work modes

Triage assigns one of three modes to each issue that will be worked on. The operator can override it, and a run can escalate itself to a more involved mode.

| Mode | For | Operator sees it |
|---|---|---|
| **autonomous** | Well-contained issues that need little steering | At the merge approval, and on escalation |
| **handover** | Issues that will need several rounds of interaction | When the run stops at a draft PR with a handover note, to continue interactively |
| **discuss** | Ambiguous issues, or ones that may not pass the bar for their component | On the issue thread, before anything is implemented |

A handover run must be resumable: the operator opens the same session in the editor and continues it (see [Handover in the editor](#handover-in-the-editor)), or picks up the branch with `/work continue`.

## Lifecycle

```
            ┌──────────────► needs-discussion ──(member applies `ready`)──┐
            │                                                             ▼
new ──► triage ──► rejected / duplicate                                 ready
            │                                                             │
            └──────────────────────────(ready by triage)──────────────────┤
                                                                          ▼
                                    (waits here while any blocker is open)│
                                                                          ▼
                                                                      approach
                                                                          │
                                     (auto for low risk, else operator)   ▼
                                                                  approach-approved
                                                                          │
                                                                          ▼
                                                                    implementing ──► handover
                                                                          │
                                                                          ▼
                                                                      in-review
                                                                          │
                                                                          ▼
                                                                    merge-ready ──(operator approves)──► merging ──► done

     any stage ──► needs-operator (with a reason)
```

- **triage:** annotate the issue, decide its verdict, mode, risk and shape, and write the context the implementing run will start from.
- **needs-discussion:** concerns posted on the issue; the agent may answer comments from members. Leaves only when a member applies `ready`.
- **approach:** a short note on how the issue will be solved, audited against the habit catalogue. Trivial issues skip it (the fast lane).
- **implementing:** a run in its own workspace, through to a draft PR.
- **in-review:** an independent review pass; fixes what has a clear fix, escalates the rest.
- **merge-ready:** waiting for an approving review by a member.
- **merging:** the controller merges in dependency order, rebases downstream work, and starts what got unblocked.

## Components

```
GitHub (issues, PRs, Project, labels)
      ▲        │
      │ writes │ polls; webhooks only as wake-up hints
      │        ▼
   ┌────────────────────┐  create/attach/destroy  ┌──────────────────────────┐
   │ controller         ├────────────────────────►│ sandbox provider         │
   │ - reconcile        │                         │ one isolated VM per run  │
   │ - schedule (quota) │◄────────────────────────┤ runner + pi + skills     │
   │ - merge chains     │     structured result   └────────────┬─────────────┘
   │ - mint tokens      │                                      │ all egress
   └────────────────────┘                         ┌────────────▼─────────────┐
                                                  │ egress proxy             │
                                                  │ allowlist, injects model │
                                                  │ credentials, meters use  │
                                                  └──────────────────────────┘
```

### Controller

One long-running process, a single replica. It is level-triggered: it repeatedly reads the state of every tracked item from GitHub, computes the next action from that state alone, and performs it. Webhooks, if added, only shorten the wait until the next pass (see [Network access](#network-access)); a periodic full pass catches anything missed. Because every action follows from GitHub state, a restart loses nothing.

It is a controller of its own and not GitHub Actions on self-hosted runners for two reasons. It can schedule around quota windows, which Actions cannot. And contributors' code never runs on a runner they can trigger.

Its jobs:

- **Read state:** Project items and their fields, issue timelines (who applied which label), blocked-by links, PR reviews and checks. Through GraphQL, with conditional requests to stay within the API rate limits.
- **Decide the next action** per item: a pure function from item state to action (start a run, move a stage, merge, escalate, nothing). This function is where the lifecycle lives, and it can be tested without GitHub or a sandbox.
- **Enforce trust rules** before any run that acts (see [Trust and security](#trust-and-security)).
- **Schedule runs** from a priority queue: within each account's budget (see [Budgets](#budgets-and-models)), at most one run per issue, and a concurrency limit per repo and overall.
- **Run the run lifecycle:** create a sandbox from a template, hand it its inputs and credentials, enforce a timeout, collect the result, write it back, destroy the sandbox, or stop it when the run parks (see [Parking](#parking)).
- **Mint credentials:** short-lived GitHub App installation tokens, scoped per run to the repos and permissions its stage needs.
- **Claim work** by assigning the conveyor bot to the issue; **recover** after a crash by re-queueing items in `implementing` whose start time is too old and whose sandbox is gone.
- **Run merge chains** (see [Merge chains](#merge-chains)).
- **Report on itself:** metrics (queue length, runs by outcome, spend per account), logs, and a status view.

What it needs:

- a place to run one container with outbound access to GitHub, the sandbox provider's API, and the egress proxy. A small VM is enough; it needs no orchestrator. The controller and the egress proxy can share it;
- a GitHub App (app ID and private key) installed on each owner;
- a secret store for the App key, the model credentials and the proxy's configuration;
- no database: state is in GitHub, and live quota state is rebuilt from run results.

#### Agents propose, the core decides

The controller works like an agent harness: an event loop that turns GitHub input into narrow tasks for subagents, with GitHub state as its memory. But its core is not an LLM loop. The core holds the most power in the system (the GitHub App key, the sandbox provider's credentials, merging, the budgets), and it reads all the untrusted text on GitHub. An agent in that position is the classic target for prompt injection: a comment that talks it into merging something, or into minting a broader token. Its decisions (who applied a label, whether the blockers are closed, the merge order, whether a budget is spent) also have to be exact, testable and cheap to make on every pass.

So the controller has three parts:

1. **A deterministic core:** the lifecycle, trust checks, budgets, credentials, merging and the sandbox lifecycle. Plain code, tested without a model.
2. **Agents at the edges:** the triage, approach, implementation, fix and review runs, each in its own sandbox with a fresh context and a structured result.
3. **A dispatcher agent** for events the core can't map by rule: mostly comments by members, such as "put this in pkgA instead" on an approach note, a reply in a discussion, or "please split this" on a PR. It runs read-only, with no credentials beyond reading, and returns exactly one action from a fixed set:
   - move the item to a given stage;
   - change its mode;
   - restart the current stage with notes;
   - file an issue in a given repo;
   - escalate to the operator;
   - do nothing.

   The core validates the action against the trust rules and the lifecycle before it carries it out: the comment's author must be trusted, the transition must be allowed from the current stage, and the action must not need a gate the author can't pass. An injected instruction can at most yield a valid action that a trusted member was entitled to ask for anyway.

The core is structured as a small kernel with plug-ins for the stages, sandbox providers and model routing, so that a new stage or provider doesn't touch the reconcile loop.

### Runs

A run is one stage of one issue: a triage, an approach, an implementation, a review. Each run gets a sandbox of its own:

- **Isolation at the level of a VM.** Runs execute code from the repos, including contributions, and act on untrusted text. A container sharing the host kernel isn't enough.
- **Docker inside the sandbox.** Some workloads build or run containers. In a VM that is ordinary Docker; in a container it would need privileged Docker-in-Docker, which defeats the isolation.
- **An image with the toolchain:** git, `gh`, Node, pi with its providers (Claude through the Agent SDK), the skills, and the languages the repos need (R with its system libraries, for example). One base image, with per-project layers where needed.
- **Caches** for package libraries and git objects, mounted read-only and shared between runs. Installing dependencies from scratch is the slowest part of a run otherwise.
- **The run's inputs:** the repo(s) checked out on the right branch, the triage context, the approach note, and a GitHub token scoped to the stage.
- **A runner** inside the sandbox: a small program that drives pi (through its RPC mode or TypeScript SDK) to run the stage's headless skill, and returns a structured result. It judges success by that result, validated against the stage's schema, never by pi's exit code: pi exits successfully even when the model provider rejected the request.
- **Lifetime:** minutes for triage and review, up to a few hours for implementation. Heavy checks run in CI, not here (see [CI as the verifier](#ci-as-the-verifier)), so a sandbox of moderate size is enough. A run that needs input parks instead of ending (see [Parking](#parking)).

#### Harness

Runs use pi as their agent harness, not Claude Code directly:

- **One session format for every provider.** A session is the same file whichever model runs it, and the model can change mid-session. Parking, resuming and handover work the same way for every stage and provider, and a step can move to a cheaper model without losing its session.
- **Claude on the subscription.** pi reaches Claude through the Agent SDK, which draws on the plan's limits like Claude Code itself. Other providers use their own API keys or plans.
- **Sessions built for moving.** A session records its working directory and resumes there (`pi --session <id>`). If that directory doesn't exist where it is resumed, `--fork` copies the session into the current directory. Sessions are trees, so going back to an earlier point loses nothing.
- **Driven from outside.** An RPC mode and a TypeScript SDK for the runner, and a small kernel with extensions, the same structure the controller uses.
- **Skills.** pi implements the Agent Skills specification, so the skills' `SKILL.md` files load as they are. Parts of the skills that rely on Claude Code plugin features (hooks, slash commands, subagents) become pi extensions.

Runs are long and few: dozens a day, each lasting minutes to hours. A start-up time of tens of seconds doesn't matter, so the choice of sandbox can favour simplicity and isolation over start-up speed.

How many runs go at once is limited by the model budgets, not by compute: a subscription sustains a handful of concurrent implementation runs. Scaling therefore means creating VMs on demand up to that limit, which an IaaS API does without a cluster.

### Parking

Feedback goes to the session that asked for it, not to a new one. Starting a fresh session throws away everything the run had worked out; resuming keeps it. So a run of any stage (triage, approach, implementation, review) that needs input from a person **parks** instead of ending:

1. **Park.** The run stops at its question. It pushes its branch, if it has one, and writes a run comment with the question and its session ID. The controller stops the VM rather than destroying it: a stopped VM keeps its disk, the checkout and the session file, and costs only its storage.
2. **Answer on GitHub.** A trusted member replies on the issue or PR. The dispatcher maps the reply to "resume with this message", the core checks it like any other action, starts the VM again and resumes the same session with the reply as the next prompt (`pi --session <id>`, driven by the runner). The run continues with its full context and parks again, or finishes.
3. **Take over.** For a longer exchange the operator takes the session into the editor instead (see [Handover in the editor](#handover-in-the-editor)), and the run VM stays stopped. A handover run is this case from the start. For a quick look without an editor, the operator can still attach over SSH through the overlay to a terminal where the session is open.
4. **Expire.** After a configurable time the VM is destroyed. The work survives as the pushed branch, and the session file is archived to object storage. A later resume restores the session file into a fresh VM, under the same working directory, and resumes from it.

Rules:

- **Feedback resumes the session of the stage that asked.** The review stage never resumes the implementer's session, or the other way round: an independent reviewer must not share the implementer's context.
- **Only trusted replies resume a session,** with the same checks as any other action that starts work.
- **Attaching changes nothing about isolation.** The VM keeps its network limits and credentials, and the operator never signs in inside it with personal credentials.
- **A parked run holds its claim on the issue,** so no second run starts on it while it waits.
- **One live process per session.** Each session has exactly one session file and at most one process resuming it; a second reply that arrives while the session is running is queued for its next turn. Different sessions resume in parallel without limit.

What a session file doesn't carry has to be supplied again on resume:

- **Files:** parking always pushes the branch, work in progress included.
- **Configuration:** settings, extensions, MCP configuration and the model are set again by the runner, the same way each time.
- **Versions:** a run pins its pi version (and the Agent SDK version behind the Claude provider) and resumes with the same ones.
- **Archiving:** the runner archives the session file at the end of every turn rather than relying on a clean shutdown.

The archived session files are also the raw material for the [measures](#measures): cost and behaviour per stage, per run and per merged PR.

### Handover in the editor

When the operator takes over a session, the session comes to the operator's own workspace; the operator doesn't go to the run VM. The editor stays connected to the one remote workspace it always uses, with one project per repo. Each taken session is a git worktree of that repo, under `.worktrees/<ref>` (ignored by git), and appears as a thread under the repo's project. Zed groups threads in linked worktrees under the main project, so there is no project per session.

The piece that makes this work is **conveyor's own ACP adapter**, registered once in the editor on the workspace. It bridges the editor's Agent Client Protocol to pi's RPC mode, like the community `pi-acp` adapter it starts from, and adds conveyor's parts:

- **Listing:** it lists the sessions conveyor has handed to the operator, from the controller, each with its worktree path. The editor shows them in its thread history.
- **Opening:** when the operator opens one, it fetches the branch into the worktree, restores the session file and marks the session as taken. A reply on GitHub then queues instead of resuming the session in the run VM. Then it hands the session to pi.
- **Releasing:** `/release` in the thread, or a push: the branch is pushed, the session file archived, the mark cleared, and the lifecycle continues (CI, review, merge-ready). Replies that arrived on GitHub meanwhile are shown first.

Run VMs use the same user, home directory and worktree layout as the operator's workspace, so a session's recorded working directory exists on both sides and resumes without a fork.

Rules:

- **Only sessions that worked from trusted input can be taken.** The workspace holds the operator's credentials. Sessions that read an outsider's text stay in their VM.
- **Model use while a session is taken counts as the operator's interactive use,** on the operator's own login.

conveyor owns this adapter rather than waiting on the community one: `pi-acp` is a single-maintainer MVP that keeps its own mapping of sessions, and releases about every two months. The adapter is a fork of it (MIT), with generic fixes sent upstream. Zed is the primary client. JetBrains Air is the second: it is built on ACP and lists pi as an agent. The adapter uses only ACP, nothing specific to either editor. Until it exists, a Zed terminal thread running `pi --session <id>` in the worktree is the stopgap.

### Sandbox providers

The controller talks to sandboxes through one small interface: create from a template with inputs and credentials, stop and start (for parking), attach, read the result, destroy.

**The default is an ephemeral VM per run, created through an IaaS API** (OpenStack, Proxmox, or a cloud provider's API):

- full VM isolation, and Docker inside works as on any host;
- no nested virtualization needed, so it runs on any cloud that offers VMs by API;
- the image is a VM template baked from the same definition as the toolchain image (for example with Packer), with caches on a shared volume or object storage;
- a handover keeps the VM; the operator reaches it over SSH through a bastion;
- optionally a small pool of booted VMs, if start-up time ever matters.

The VMs sit on a private network whose only route out is the [egress proxy](#egress-proxy), enforced by the IaaS layer (security groups, or a dedicated bridge with a firewall).

Long-lived hosts that run several sandboxes each don't avoid this: containers on them would need privileged Docker-in-Docker, and VMs on them would need nested virtualization.

Other providers fit behind the same interface, if their trade-offs ever pay off:

| Provider | Isolation | Needs | When |
|---|---|---|---|
| Kubernetes with a microVM runtime (Kata Containers), through `kubernetes-sigs/agent-sandbox` | microVM per pod; Docker inside works | nodes with `/dev/kvm` | Where a cluster with KVM exists anyway and faster start-up or warm pools help. |
| Kubernetes with gVisor | user-space kernel | nothing special | Runs that need no Docker, on managed Kubernetes without KVM. |
| Firecracker through a sandbox service of its own | microVM | hosts with `/dev/kvm` | Many short runs; not this workload. |
| A workspace manager such as Coder, with templates for any of the above | depends on template | the workspace manager | If its attach and IDE access make handover better than SSH. |

Coder's own agent features don't change this. Coder Tasks, which ran an agent such as Claude Code inside a workspace and could pause and resume it, was removed in 2026. Its replacement, Coder Agents, runs its own agent loop in Coder's control plane and only executes tools in the workspace. It keeps chat state in Coder's database, takes follow-up messages through an API, and holds the model credentials itself, which fits parking and the egress rules well. But it uses API keys, not a subscription login, and runs its own harness rather than pi and the skills; another agent can only join as an experimental subagent that brings its own credentials. It is worth a test for the stages that run on API credits (triage, approach, review), not as the default.

### Egress proxy

Every sandbox reaches the outside only through a proxy that:

- allows GitHub, the model providers and package mirrors, and nothing else;
- **injects the model credentials**, so that a sandbox never holds a long-lived token it could leak to an issue author's prompt injection. The sandbox sees only a placeholder that the proxy replaces;
- meters model usage per run, which feeds the budgets and the Cost field.

Injecting credentials is documented for API keys: Claude Code and the Agent SDK support a custom endpoint (`ANTHROPIC_BASE_URL`) that adds authentication, pi takes a base URL per provider, and Anthropic's self-hosted Claude apps gateway or LiteLLM can hold the key and meter use. Injecting a **subscription** login is not documented, and whether it is allowed is unclear. So:

- **Stages that read untrusted text on their own** (triage, approach, review, the dispatcher) run on API credits, with the key injected by the proxy.
- **Implementation runs** on a subscription either use injection once it is tested and known to be allowed, or hold the subscription token inside the VM. In the second case the VM's other limits carry the weight: only trusted text as input, egress through the allowlist, no other credentials, and destroyed after the run.

Allowlisting is a separate, plain forward proxy (httpjail, Squid or similar). **Every allowed domain is a possible leak channel:** in 2026 Claude Code leaked a key through download counts on an allowed package registry. Where a domain only needs reads, the proxy allows only `GET` and `HEAD`.

### Network access

Nothing of conveyor's needs to be reachable from the internet.

**GitHub to conveyor: polling.** The controller polls; it does not depend on webhooks. Runs last minutes to hours, so a pass every 30 to 60 seconds adds no delay that matters. Each pass asks only for what changed since the last one (Project items, issues and PRs updated since then, checks on open conveyor PRs), which comes to a few hundred requests an hour, well inside a GitHub App installation's limit of at least 5,000. REST requests with an ETag that return `304 Not Modified` don't count against it.

**Webhooks, if ever wanted, are wake-up hints only.** A webhook tells the controller to look at one item now; the controller ignores the payload and reads the item from the API. A forged or replayed webhook can therefore cause no more than an extra pass. The receiver checks the signature (`X-Hub-Signature-256`), wakes the controller and returns. It can be exposed in any of these ways, without opening ports or giving the controller a public address:

- a tunnel that publishes one HTTPS endpoint, such as Tailscale Funnel or Cloudflare Tunnel;
- a relay on a public serverless platform or a small public VM that queues events, which the controller fetches over an outbound connection.

Development tools such as `gh webhook forward` or smee.io are not meant for this.

**Operator to conveyor: a private overlay network** such as Tailscale or WireGuard. Through it the operator reaches:

- handover sandboxes, over SSH through a subnet router or bastion on the overlay, so no bastion is public;
- the controller's status view and metrics;
- the infrastructure of several sites at once, for example while moving from one host to another.

**Sandboxes are never on the overlay.** They run untrusted code, so their only route is to the egress proxy. The overlay's access rules allow SSH from the operator's devices to handover sandboxes, and nothing from sandboxes to anywhere.

### Headless skill variants

The skills are interactive: they ask the operator for modes, approvals and calls. Each stage needs a headless variant that returns a verdict instead:

- `proceed` with its outputs,
- `escalate` with a reason, framed as in [Escalation](#escalation-and-the-operator-view),
- `give-up` with what was tried.

These are blocks in the existing templates, switched by a profile key or an environment variable, so the knowledge isn't forked. They run in pi like the interactive skills. A second difference: in conveyor the PR author is the bot, not the operator, so skills that pick their behaviour by "is this my PR" (like `review`'s take-over) need to treat the bot's PRs as the operator's.

## Stages in detail

### Triage

Runs on every new issue, from any author: it only comments and sets fields, so a run on untrusted text can do little harm.

It decides:

- **Verdict:** `ready`, `needs-discussion`, `duplicate`, `not-worth-doing`. A not-worth-doing verdict on an issue from a member goes to discussion rather than closing.
- **Completeness:** is the expected behaviour stated, can it be tested, are the acceptance criteria clear? Triage writes acceptance criteria into the issue when it can.
- **The bar for the component:** does this belong in this package at all? A request that may not belong goes to discussion with the reason.
- **Mode, risk and shape** (Project fields). Risk is `trivial`, `low` or `high`. It is high for changes to the public API, new dependencies, release work, and anything spanning several packages. It is trivial for changes such as typos, documentation, or a one-line fix with no change to exports or dependencies: these take the [fast lane](#approach). Shape is `atomic` (one repo, possibly part of a cross-repo set) or `stacked` (part of a multi-PR feature merged as one unit).
- **Sibling issues:** for a set of per-repo issues that together make one change, triage checks the whole set: links present, the interface between them stated the same way on each side, and a pointer to the design doc they come from. If one sibling isn't ready, the whole set goes to discussion.
- **Starting context:** the files and functions involved, related issues, the design doc, open questions. The implementing run starts from this instead of reading the codebase from scratch.

Shadow mode first: triage posts its annotation but sets no stage, until its calls agree with the operator's.

Agent-filed issues (nbenn/skills#7) go through triage like any other. Triage is what makes filing without asking safe.

### Approach

A short note in a fixed format, posted as an issue comment. It stays a comment, not a spec file committed to the repo; what lasts goes into the docs when the work is done. The format takes the parts of the spec-driven frameworks that fit (see [Prior art](prior-art.md)):

- **Behaviour:** current, expected, and what must stay unchanged (from Kiro's bugfix specs).
- **Cause** and **where the fix goes**, as separate items, and why there rather than at the caller, in the callee, or upstream.
- **Belongs upstream?** If the fix belongs in another repo, the run files the issue there with `report`, links it as a blocker, and stops. No framework has this; it is conveyor's own.
- **The forks:** the two or three places where the design could go either way, with the choice made and why.
- **Interfaces:** exact signatures that are added or change (from Superpowers' plan header).
- **Review focus:** the edge cases and risks the tests must pin down. The review answers each one.
- **Expectation,** as a hidden block that the controller reads: files expected to change, estimated size, exports that change, new dependencies.

```html
<!-- conveyor-approach: {"files":["R/join.R","tests/testthat/test-join.R"],"size":120,"exports":[],"deps":[]} -->
```

**Fast lane.** Issues that triage rates `trivial` skip the approach run. Triage writes the expectation block itself, usually one or two files, so the controller's scope check still applies. Every mature spec framework has added such a lane: a note per typo costs more review than it saves.

The note is then audited with `/audit` in an approach mode: the subset of habits that can be judged before code exists, such as misplaced responsibility, workarounds at the call site, pass-through wrappers, and duplicated logic. Findings go into the note.

Approval: automatic for low-risk issues with a clean audit; otherwise the operator applies `approach-approved`, or answers on the thread.

### Implementation

A run in its own workspace, using the existing skills (`work`, `commit`, `check`, `pr`), working from the issue, the triage context and the approved approach.

Limits, each of which ends the run with an escalation. The controller enforces them from outside the run, from the pushed branch and the metered usage, rather than trusting the agent to stop itself: in studies of gated workflows, agents that police their own gates let changes through.

- **Size:** the diff grows well past the estimate. The run stops and proposes a split, rather than carrying on.
- **Attempts and spend:** a cap per issue on iterations and tokens.
- **Scope:** the run needs to touch files or interfaces the approach didn't mention. The controller compares each push against the approach's expectation block.

Stacked features use GitHub's native stacks through `gh stack`, as the `pr` skill describes.

The run ends when the PR is pushed. It runs the fast checks it needs while working (the tests it touches, the linter), but leaves full checks to CI; it doesn't wait for CI inside its sandbox.

### CI as the verifier

Heavy verification runs on GitHub-hosted Actions runners, not in conveyor's sandboxes: full package checks across platforms, and revdep checks against the PR's branch. conveyor's sandboxes do the work that needs an agent; GitHub's runners do the work that needs compute. This keeps the sandboxes small and short-lived.

The controller reads check results like any other GitHub state:

- **Green:** the PR moves on to review, or to merging.
- **Red:** the controller starts a **fix run**: a sandbox with the PR's branch and the failing jobs' logs (`gh run view --log-failed`), whose task is to make that failure pass. It pushes, and CI runs again.
- **Limits:** a cap on fix runs per PR. A failure that persists, or one the fix run judges to be outside the PR (a flaky test, a broken upstream, a runner problem), escalates instead.

Workflows that run on PR branches get no secrets beyond the default token. Agent-written code runs in them, and it was shaped by issue text from outside.

### Review

An independent pass with fresh context: it sees the issue, the approach note and the diff, not the implementing run's reasoning. It runs the `review` skill in take-over mode, headless:

Before the review starts, the **controller** compares the diff with the approach's expectation block: size, files outside the predicted set, changed exports in `NAMESPACE`, new dependencies in DESCRIPTION. These are mechanical checks, so they don't depend on a model noticing. A small mismatch goes to the reviewer as a finding to explain; a large one escalates.

The reviewer then covers what needs judgment:

- the existing checks: tests, the habit audit on the change, the review's own list;
- **signatures and behaviour** against the approach's interfaces and its unchanged behaviour;
- **each review-focus item,** answered one by one;
- **"how would you have done it?":** the reviewer states its own approach and where the PR's differs.

Its output is JSON in a fixed schema, which the controller validates: a verdict, findings with severity, location, problem and whether it was fixed or escalated, and one answer per review-focus item. The findings format follows roborev's. Output that doesn't validate counts as a failed run.

It fixes what has a clear fix on the PR's branch, and escalates the rest. For PRs from outsiders it only comments, because the diff is untrusted input.

### Merge chains

The operator approves PRs with an ordinary GitHub review. Branch protection on the default branch requires an approving review by a member and green checks, so the gate is enforced by GitHub, not by conveyor.

**Atomic cross-repo changes** merge in dependency order. Downstream work starts only after its upstream PR has merged, building against upstream's default branch; revdeps run against the per-PR branch as the skills already do. When a PR merges, the controller:

1. updates the downstream issues' blockers, which moves them into the queue;
2. for downstream PRs that already exist, updates their branches and `Remotes:` entries in a run, which triggers CI, including revdeps, again;
3. merges the next PR in the chain once it is approved and green;
4. stops the chain and escalates if a step fails, naming the step.

Merges across repos are never atomic: no tool on GitHub does this, and even Zuul, which gates cross-repo changes, warns that part of a chain can land without the rest. So a chain that stops midway is in an explicit **partially merged** state. The escalation names what has merged and what hasn't, and offers the two ways out: finish the rest (fix and continue), or revert what merged.

Dependencies come from GitHub's blocked-by links. A `Depends-On: <PR URL>` line in a PR description, the syntax Zuul and Mergify use, is read as well.

Revdep results are too volatile for pass/fail on their own, as `r-devel/recheck` itself warns, so the chain gates on new failures compared with a run against the default branch.

The operator can approve a whole chain up front; the controller then merges it in order without further clicks.

**Stacked features** are approved and merged as one unit: the review pass reviews the stack as a whole, and the controller merges it bottom-up with `gh stack sync` between layers.

Before a CRAN release, `Remotes:` entries pointing at development branches must be gone; the `release` skill checks this.

## Escalation and the operator view

Every escalation goes to one place: Project items in stage `needs-operator`, with the reason in a comment. Nothing else notifies the operator.

An escalation is written so that the operator can decide without reading code:

- **What was asked and what happened,** in one or two sentences.
- **What it means** for users or the API.
- **Whether it can be undone** later, and at what cost.
- **The options considered**, and the agent's recommendation with its confidence.

A question that can't be put this way is not the operator's to answer. It goes to a second agent with fresh context first, and reaches the operator only if the two disagree.

What escalates:

- triage: a member's issue judged not worth doing; a sibling set that doesn't fit together;
- approach: high risk, or audit findings the run could not resolve;
- implementation: size, scope or budget limits; a test it could not make pass;
- review: a departure from the approach; a security-relevant change (workflows, build or test setup, network calls); disagreement with the implementing run that a second agent couldn't settle;
- merging: a failed step in a chain.

To keep the operator's engagement where it finds real problems, conveyor also picks an occasional low-risk PR for a full read, to check that the tier still deserves to be low risk.

## Trust and security

The repos are public. Anyone can open issues and comment; most activity is the operator, colleagues, and their agents.

- **Authors:** GitHub's `author_association` sorts authors into OWNER, MEMBER, COLLABORATOR (trusted) and CONTRIBUTOR, NONE (untrusted). Colleagues' agents post under colleagues' accounts and count as trusted.
- **Starting work:** triage runs on every issue. Anything after triage starts only on an issue by a trusted author, or after a trusted member applies `ready`. The controller checks who applied a label in the issue timeline.
- **Untrusted text:** the implementing run works from the triage annotation, the issue body and comments by trusted authors only, never from the raw thread. For an issue by an outsider that a member marked `ready`, it works from the approved approach note, not the issue body. Text handed to any agent has hidden content removed first: HTML comments, invisible and bidirectional Unicode characters.
- **Writes:** agents that read untrusted text (triage, review of outsiders' PRs, the dispatcher) return structured output and hold no write token; the core validates it and does the writing, as GitHub's agentic workflows do with their "safe outputs".
- **Branches:** agents push only to branches conveyor created for them, never to a default branch or to someone else's branch. Commits name the run they came from.
- **Interpreting comments:** the dispatcher agent reads comments but holds no write credentials; the core acts on its proposed action only after checking it (see [Agents propose, the core decides](#agents-propose-the-core-decides)).
- **Outsiders' PRs:** fork workflows require approval for all outside contributors, not only first-time ones. Approving means running their code (tests, build scripts, `.Rprofile`), so the review pass reads it first and flags anything touching workflows, build or test setup, or the network. No workflow uses `pull_request_target` with a checkout of the PR head.
- **Tokens:** a GitHub App, with short-lived installation tokens scoped per stage: triage can comment and label; implementation can push branches and open PRs; only the controller can merge, and only what branch protection allows.
- **Isolation:** each run in a VM of its own (see [Sandbox providers](#sandbox-providers)), with all egress through the [egress proxy](#egress-proxy) and no route to anything else on the network it runs in.
- **Credentials:** sandboxes hold short-lived, scoped GitHub tokens and no other secrets. Model credentials stay in the egress proxy, with one possible exception: an implementation run on a subscription, if injecting the subscription login proves impossible (see [Egress proxy](#egress-proxy)).

## Budgets and models

conveyor is configured with one or more accounts, each mapped to the repo owners it pays for: typically an individual Claude plan for personal repos and a team seat for an organization's. Each account has two budgets:

- **Subscription limits** (plan login): the plan's 5-hour and weekly windows, shared with the operator's interactive use.
- **Monthly API credits** (API key from the Console organization linked to the plan), on plans that include them. Separate from the plan limits; requests stop when they run out. On a team plan the credits are pooled, so other members draw from the same balance.

As of the support articles dated 30 October 2026, the Agent SDK and `claude -p` signed in with a plan draw from that plan's limits (pi reaches Claude through the Agent SDK), and the monthly credits work with an API key from the linked Console organization. Runs of the Claude Code GitHub Action count as Claude Code usage and are not covered by the credits. Recheck before relying on this; the terms have changed several times in 2026.

Routing:

- **By repo owner:** each run uses the account mapped to its repo's owner.
- **By stage:** triage, approach audits and review run on API credits (a capped budget that stops rather than charges); implementation runs on the subscription.
- **Quota-aware:** the controller tracks each plan's windows from the usage the egress proxy meters, keeps a reserve for the operator's interactive work, and schedules implementation mostly outside working hours.
- **Pooled credits:** a configured share per account, so that conveyor doesn't exhaust a balance that colleagues use too.
- **Fallback:** a per-step model setting, so steps can move to cheaper providers (Gemini Flash, Kimi, GLM, or other hosted open models) if a budget runs short. Because pi keeps one session format, a parked session can resume on a different model.

## State in GitHub

### Project fields

A Project per owner (a user-level Project for a personal account, an organization-level one for an organization) holds every issue conveyor tracks for that owner.

| Field | Type | Values |
|---|---|---|
| Stage | single select | the stages above |
| Mode | single select | autonomous, handover, discuss |
| Risk | single select | trivial, low, high |
| Shape | single select | atomic, stacked |
| Estimate | number | expected lines changed |
| Attempts | number | runs so far |
| Cost | number | dollars or tokens so far |
| Started | date | start of the current run |

### Labels

Labels are used where GitHub records who applied them, which is what the trust check reads:

- `ready`: a member says this issue may be worked on.
- `approach-approved`: a member approves the approach note.
- `agent-filed`: filed by an agent (nbenn/skills#7).

### Run comments

Each run leaves one comment: a short summary for people, and a hidden block for the controller and later analysis:

```html
<!-- conveyor: {"stage":"implementing","run":"…","account":"personal","model":"…","tokens":{"in":…,"out":…},"cost":…,"outcome":"parked","reason":"size","session":"…"} -->
```

### Dependencies

GitHub's native blocked-by links. Verify that they work across repos; if they don't, a field or a marker in the issue body stands in.

### What isn't in GitHub

Only the live quota state, which the controller rebuilds from run results after a restart.

## Context at session start

Reading the codebase at the start of every session doesn't scale. In order of expected payoff:

1. **Triage writes the context** each implementing run starts from (see [Triage](#triage)).
2. **Architecture notes in the repo,** one per package or directory, updated by an agent after merges that change structure.
3. **Navigation by symbol** through language-server tools, so a run jumps to definitions instead of reading files.

Vector search over code is left out: it tends to lose to grep plus a good map.

## Build order

Each step is usable on its own.

1. **Foundation:** the GitHub App, the Projects and their fields, the labels, branch protection. A controller that only reconciles and shows stages. One sandbox provider and the egress proxy, proven with a run that does nothing but report its environment.
2. **Merge chains:** blocked-by tracking and merging approved chains in order. Updating downstream PRs (rebasing, `Remotes:` entries, resolving conflicts) happens in a run, since it needs a checkout and sometimes an agent. This removes the most manual work today, and works with PRs from interactive sessions too.
3. **Triage in shadow mode:** annotations only, compared with the operator's own calls.
4. **Triage acting**, plus the approach stage with its audit.
5. **Autonomous implementation** for low-risk issues.
6. **Review pass** on every PR, including ones from interactive sessions.
7. **Parking and handover:** parked runs resumed by replies on GitHub, handover notes, and the ACP adapter for taking sessions into the editor. Answering by reply can come earlier, as soon as runs exist that ask questions.

## Measures

The data comes from the archived session files. Each run writes a small manifest beside its session file (run, issue, stage, PR, account, model), and AgentsView, which reads pi sessions and prices them, browses and costs the archive; joining the two gives cost per stage and per merged PR. ccusage serves as a cross-check.

- Share of conveyor PRs merged without changes, by risk tier. This decides when to widen autonomy.
- How often the operator overrides triage's verdict or mode.
- Escalations per stage, and how many the operator found worth their time.
- Cost per merged PR, by stage and model.
- Time an issue spends blocked versus queued versus running.

## Open questions

- Concurrency limits of GitHub-hosted runners for the owners' plans, and whether long revdep checks need to be split into several jobs.
- Can a proxy inject a subscription login, technically and under Anthropic's terms? API-key injection is documented.
- Can the GitHub App merge PRs that change files in `.github/workflows`? Zuul's GitHub driver cannot.
- Does Coder Agents work for the API-credit stages, with the skills, as a replacement for conveyor's own VM lifecycle there?
- Do GitHub's blocked-by links work across repos, and across owners?
- How efficiently does pi's route through the Agent SDK use the plan's limits: how much of the prompt cache survives, and what fixed overhead does each call add?
- Which parts of the skills depend on Claude Code plugin features, and need pi extensions?
- Does Zed's thread import work in a remote project, with the ACP agent running on the workspace over SSH? A day's test with the unmodified `pi-acp` settles this before the fork. And how far does ACP v2, still in preview, change the adapter?
- Does AgentsView parse pi sessions whose Claude calls went through the Agent SDK?
- How large a share of pooled team credits conveyor may use, and whether it should have a Console organization of its own.
- How headless variants of the skills are switched on: a profile key, an environment variable, or separate skills.
- Whether the merge-chain step reuses the `merge` skill as is, or needs a headless variant.
- Language for the controller and the runner. TypeScript fits both: pi's SDK, the Agent SDK, Octokit and the skills' renderer are already in Node.
