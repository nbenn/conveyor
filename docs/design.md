# conveyor: design

conveyor is build automation for coding agents that a human can step into. Work flows from a task tracker through agent runs to merged changes without anyone starting it by hand. At any point the agent can pull a human in, by parking with a question, and a human can step in uninvited: watch a run, steer it, take it over into their own editor, and hand it back. The automation carries on from wherever the human leaves it.

Everything else is plumbing that such a system needs: a controller that reads the tracker and decides the next step, isolated sandboxes for runs, gates where a human decides, and merging in dependency order. The plumbing is generic. The tracker and the code host are adapters, with GitHub as the first for both. Knowledge about languages and ecosystems lives in skills and [ecosystem packs](#ecosystem-packs), not in conveyor. Models come from any provider, with open-weights models as the default.

[Prior art](prior-art.md) surveys what others have built and what conveyor takes from it. In short: nobody lets a human step into automated agent runs and hand them back, so that is what conveyor is built around; the rest is adopted or copied where possible.

## Goals

- **Step in anywhere.** Every run can be watched, steered, taken over and handed back. A run that needs a human parks and resumes the same session when it gets an answer, instead of starting over.
- **No more starting work by hand.** A task that is ready and unblocked gets picked up.
- **No more serializing merges by hand.** Blocked work waits in a queue, not in an open session. Approved changes that depend on each other merge in order, and whatever they unblock starts.
- **Triage every task, review every change.** Only what needs a human reaches a human.
- **Humans decide where judgment matters:** whether a task should be done, how it should be approached when that is not obvious, and what gets merged.
- **Any model provider.** Open-weights models by default, so that no provider's limits or pricing decide how the team works.

## Non-goals

- Merging without a human. Every merge into a default branch needs an approval by a trusted member.
- Replacing the skills. conveyor runs them; knowledge about how to work on a codebase stays in the skills and the ecosystem packs.
- A hosted, multi-tenant service. A team runs conveyor on infrastructure it controls.
- A task tracker of its own, at first. conveyor starts with GitHub's, behind an adapter; a tracker of its own stays possible, at the cost of the integration with the code that GitHub's has.

## Principles

1. **Humans can step in at any point, and the automation picks up after them.** A run is never a black box that has to finish or be killed. Its session can be joined, and what a human does in it is part of the run.
2. **Gates sit where judgment is cheap to apply.** Most real problems in agent changes show up at the level of approach, typically a fix sitting in the wrong place, so a human reviews a short approach note, not a 3,000-line diff.
3. **Escalations are framed at the operator's level.** A question that needs deep knowledge of the code to answer is framed wrongly: it goes to an independent agent, or gets restated in terms of behaviour, interface and reversibility.
4. **Trust comes from who wrote something, never from what it says.** Repos may be public; task and comment text is untrusted input.
5. **The tracker holds the state.** Stages, approvals, dependencies, run history and costs live in the tracker. The controller keeps nothing that it can't rebuild.
6. **Agents propose, the core decides.** Judgment goes to agents whose output is a structured result or one action from a fixed set; anything with power (merging, credentials, spending, stage changes) is done by deterministic code that validates that output first.
7. **Costs are explicit.** Every run has a price and a cap, and runs stop rather than overspend.
8. **Autonomy widens on evidence.** Triage starts in shadow mode; risk thresholds move only as the rate of changes merged without changes goes up.

## Work modes

Triage assigns one of three modes to each task that will be worked on. A human can override it, and a run can escalate itself to a more involved mode. Stepping in works in every mode; the mode only says where a human is expected.

| Mode | For | A human is expected |
|---|---|---|
| **autonomous** | Well-contained tasks that need little steering | At the merge approval, and on escalation |
| **handover** | Tasks that will need several rounds of interaction | When the run stops at a draft PR with a handover note, to continue in the editor |
| **discuss** | Ambiguous tasks, or ones that may not pass the bar for their component | On the task's thread, before anything is implemented |

## Lifecycle

```
            ┌──────────────► needs-discussion ──(member marks it ready)───┐
            │                                                             ▼
new ──► triage ──► rejected / duplicate                                 ready
            │                                                             │
            └──────────────────────────(ready by triage)──────────────────┤
                                                                          ▼
                                    (waits here while any blocker is open)│
                                                                          ▼
                                                                      approach
                                                                          │
                                     (auto for low risk, else a human)    ▼
                                                                  approach-approved
                                                                          │
                                                                          ▼
                                                                    implementing ──► handover
                                                                          │
                                                                          ▼
                                                                      in-review
                                                                          │
                                                                          ▼
                                                                    merge-ready ──(member approves)──► merging ──► done

     any stage ──► needs-operator (with a reason)
     any run   ──► parked (waiting for a human) ──► resumed
```

- **triage:** annotate the task, decide its verdict, mode, risk and shape, and write the context the implementing run will start from.
- **needs-discussion:** concerns posted on the task; the agent may answer comments from members. Leaves only when a member marks it ready.
- **approach:** a short note on how the task will be solved, audited against the habit catalogue. Trivial tasks skip it (the fast lane).
- **implementing:** a run in its own sandbox, through to a draft PR.
- **in-review:** an independent review pass; fixes what has a clear fix, escalates the rest.
- **merge-ready:** waiting for an approving review by a member.
- **merging:** the controller merges in dependency order, updates downstream work, and starts what got unblocked.
- **parked:** not a stage but a state of a run in any stage: it waits for a human with its session intact (see [Stepping in](#stepping-in)).

## Stepping in

This is what conveyor is built around. Two directions:

- **The agent pulls a human in.** A run that needs input parks with a question. An answer on the task's thread resumes the same session; a human can also take it into their editor and answer there.
- **A human steps in uninvited.** A human can watch any run live, add a message that the run picks up at its next step, take the run over into their editor, and hand it back.

Either way the session continues. Starting a fresh session would throw away everything the run had worked out; joining it keeps that. The closest existing analogy is a CI job you can SSH into when it fails, but for agent sessions, and with handing back as a first-class step.

### Parking

1. **Park.** The run stops at its question. It pushes its branch, if it has one, and writes a run comment with the question and its session ID. The controller stops the VM rather than destroying it: a stopped VM keeps its disk, the checkout and the session file, and costs only its storage.
2. **Answer on the tracker.** A trusted member replies on the task or PR. The dispatcher maps the reply to "resume with this message", the core checks it like any other action, starts the VM again and resumes the same session with the reply as the next prompt. The run continues with its full context and parks again, or finishes.
3. **Or take it over** into the editor (see [Taking over in the editor](#taking-over-in-the-editor)); the run VM stays stopped. A handover run is this case from the start.
4. **Expire.** After a configurable time the VM is destroyed. The work survives as the pushed branch, and the session file is archived to object storage. A later resume restores the session file into a fresh VM, under the same working directory, and resumes from it.

### Joining a running run

- **Watch.** The runner streams the session's events to the controller as the run goes; a human follows them live in the editor, as a read-only thread, or in the status view.
- **Steer.** A message from a trusted human, typed in the editor or written on the tracker, is queued by the controller and delivered to the run at its next step. The run doesn't stop.
- **Take over.** The run stops at its next step and parks, and the human takes it into the editor.
- **Hand back.** The human releases the session (see below). The automation resumes the same session, with whatever the human changed and said, or moves the task on in its lifecycle if the human finished the work.

The dispatcher also maps plain requests on the tracker to these actions, such as "pause this" or "hand it to me".

### Taking over in the editor

When a human takes over a session, the session comes to the human's own workspace; the human doesn't go to the run VM. The editor stays connected to the one workspace it always uses, with one project per repo. Each taken session is a git worktree of that repo, under `.worktrees/<ref>` (ignored by git), and appears as a thread under the repo's project. Zed groups threads in linked worktrees under the main project, so there is no project per session.

The piece that makes this work is **conveyor's own ACP adapter**, registered once in the editor on the workspace. It bridges the editor's Agent Client Protocol to the harness's RPC mode, like the community `pi-acp` adapter it starts from, and adds conveyor's parts:

- **Listing:** it lists the sessions conveyor offers this human, from the controller: parked ones, handed-over ones, and running ones to watch. Each comes with its worktree path. The editor shows them in its thread history.
- **Opening:** when the human opens one, it fetches the branch into the worktree, restores the session file and marks the session as taken. A reply on the tracker then queues instead of resuming the session in the run VM. Then it hands the session to the harness.
- **Releasing:** `/release` in the thread, or a push: the branch is pushed, the session file archived, the mark cleared, and the automation carries on. Replies that arrived on the tracker meanwhile are shown first.

Run VMs use the same user, home directory and worktree layout as the human's workspace, so a session's recorded working directory exists on both sides and resumes without a fork.

conveyor owns this adapter rather than waiting on the community one: `pi-acp` is a single-maintainer MVP that keeps its own mapping of sessions, and releases about every two months. The adapter is a fork of it (MIT), with generic fixes sent upstream. Zed is the primary client. JetBrains Air is the second: it is built on ACP and lists pi as an agent. The adapter uses only ACP, nothing specific to either editor. Until it exists, a Zed terminal thread running `pi --session <id>` in the worktree is the stopgap. For a quick look without an editor, a human can also attach over SSH through the overlay to a terminal where the session is open.

### Rules

- **Feedback goes to the session of the stage that asked.** The review stage never resumes the implementer's session, or the other way round: an independent reviewer must not share the implementer's context.
- **Only trusted humans step in,** with the same checks as any other action that starts work.
- **Only sessions that worked from trusted input can be taken into a workspace.** The workspace holds the human's credentials. Sessions that read an outsider's text can be watched and steered, but stay in their VM.
- **Stepping in changes nothing about the run's isolation.** The VM keeps its network limits and credentials, and nobody signs in inside it with personal credentials.
- **A parked or taken run holds its claim on the task,** so no second run starts on it.
- **One live process per session.** Each session has exactly one session file and at most one process running it; a message that arrives while the session is running is queued for its next step. Different sessions run in parallel without limit.
- **Model use while a session is taken** goes to the provider and account the human chooses in the editor.

What a session file doesn't carry has to be supplied again on resume:

- **Files:** parking always pushes the branch, work in progress included.
- **Configuration:** settings, extensions, MCP configuration and the model are set again by the runner, the same way each time.
- **Versions:** a run pins its harness and provider versions and resumes with the same ones.
- **Archiving:** the runner archives the session file at the end of every turn rather than relying on a clean shutdown.

## Components

```
tracker (GitHub Issues + Projects, …)    code host (GitHub repos, PRs, checks, …)
                 ▲  │                                  ▲  │
                 │  │  polls; webhooks only as hints   │  │
                 │  ▼                                  │  ▼
   ┌────────────────────────────────────────────────────────┐
   │ controller                                             │
   │ - tracker and code host adapters                       │
   │ - reconcile, schedule within caps                      │
   │ - stepping in: park, steer, take over, hand back       │
   │ - merge chains, mint tokens                            │
   └──────┬─────────────────────────────────┬───────────────┘
          │ sessions offered,               │ create, stop, start, destroy;
          │ taken, released                 │ session events and results
          ▼                                 ▼
   ┌───────────────────┐          ┌──────────────────────────┐
   │ ACP adapter in a  │          │ sandbox provider         │
   │ human's editor    │          │ one isolated VM per run  │
   └───────────────────┘          │ runner + pi + skills     │
                                  └────────────┬─────────────┘
                                               │ all egress
                                  ┌────────────▼─────────────┐
                                  │ egress proxy             │
                                  │ allowlist, injects API   │
                                  │ keys, meters use         │
                                  └──────────────────────────┘
```

### Controller

One long-running process, a single replica. It is level-triggered: it repeatedly reads the state of every tracked item from the tracker and the code host, computes the next action from that state alone, and performs it. Webhooks, if added, only shorten the wait until the next pass (see [Network access](#network-access)); a periodic full pass catches anything missed. Because every action follows from the tracker's state, a restart loses nothing.

It is a controller of its own, not a CI system such as GitHub Actions, because runs have to be joinable: a CI job can't park with its session intact, be watched and steered, or be handed to a human and back. And contributors' code never runs on a runner they can trigger.

Its jobs:

- **Read state:** tasks and their fields, who changed what (who marked a task ready, who approved), dependencies, PRs, reviews and checks.
- **Decide the next action** per item: a pure function from item state to action (start a run, move a stage, park, resume, merge, escalate, nothing). This function is where the lifecycle lives, and it can be tested without a tracker or a sandbox.
- **Enforce trust rules** before any run that acts (see [Trust and security](#trust-and-security)).
- **Schedule runs** from a priority queue: within the spending caps (see [Providers and cost](#providers-and-cost)), at most one run per task, and a concurrency limit per repo and overall.
- **Run the run lifecycle:** create a sandbox from a template, hand it its inputs and credentials, enforce a timeout, relay session events and queued messages, collect the result, write it back, then destroy the sandbox, or stop it when the run parks.
- **Broker stepping in:** offer sessions to the ACP adapter, hold the "taken" mark, queue messages, resume on release.
- **Mint credentials:** short-lived code host tokens, scoped per run to the repos and permissions its stage needs.
- **Claim work** by assigning the conveyor bot to the task; **recover** after a crash by re-queueing items whose run has been gone too long.
- **Run merge chains** (see [Merging](#merging)).
- **Report on itself:** metrics (queue length, runs by outcome, spend), logs, and a status view.

What it needs:

- a place to run one container with outbound access to the tracker, the code host, the sandbox provider's API, and the egress proxy. A small VM is enough; it needs no orchestrator. The controller and the egress proxy can share it;
- credentials for the tracker and the code host (for GitHub: a GitHub App, installed on each owner);
- a secret store for those, the provider API keys and the proxy's configuration;
- no database: state is in the tracker, and spending is rebuilt from run results.

#### Adapters

The controller talks to the tracker and the code host through two interfaces, so that neither is built in:

- **Tracker:** list tasks with their fields; read who changed a field or label and when; read and write comments; read dependencies between tasks; set fields. Any tracker that records who did what can back it. The trust rules depend on that record.
- **Code host:** branches, PRs, reviews, checks and their logs, merging under branch protection, and short-lived scoped tokens for runs.

GitHub is the first adapter for both: Issues and Projects as the tracker, repositories and PRs as the code host. Others fit the same interfaces: Linear or Jira as trackers, GitLab or Forgejo as both. A tracker of conveyor's own is possible too; what it loses is the link between tasks and code that a code host's own tracker has.

#### Agents propose, the core decides

The controller works like an agent harness: an event loop that turns tracker input into narrow tasks for subagents, with the tracker as its memory. But its core is not an LLM loop. The core holds the most power in the system (the code host credentials, the sandbox provider's credentials, merging, spending), and it reads all the untrusted text in the tracker. An agent in that position is the classic target for prompt injection: a comment that talks it into merging something, or into minting a broader token. Its decisions (who marked a task ready, whether the blockers are closed, the merge order, whether a cap is reached) also have to be exact, testable and cheap to make on every pass.

So the controller has three parts:

1. **A deterministic core:** the lifecycle, trust checks, caps, credentials, merging, stepping in and the sandbox lifecycle. Plain code, tested without a model.
2. **Agents at the edges:** the triage, approach, implementation, fix and review runs, each in its own sandbox with a fresh context and a structured result.
3. **A dispatcher agent** for events the core can't map by rule: mostly comments by members, such as "put this in pkgA instead" on an approach note, a reply in a discussion, "please split this" on a PR, or "pause this". It runs read-only, with no credentials beyond reading, and returns exactly one action from a fixed set:
   - move the item to a given stage;
   - change its mode;
   - resume a parked run with a message, or queue a message for a running one;
   - park a run, or offer it to a human;
   - restart the current stage with notes;
   - file a task in a given repo;
   - escalate to the operator;
   - do nothing.

   The core validates the action against the trust rules and the lifecycle before it carries it out: the comment's author must be trusted, the transition must be allowed from the current stage, and the action must not need a gate the author can't pass. An injected instruction can at most yield a valid action that a trusted member was entitled to ask for anyway.

The core is structured as a small kernel with plug-ins for the adapters, stages, sandbox providers, model providers and ecosystem packs, so that a new one doesn't touch the reconcile loop.

### Runs

A run is one stage of one task: a triage, an approach, an implementation, a review. Each run gets a sandbox of its own:

- **Isolation at the level of a VM.** Runs execute code from the repos, including contributions, and act on untrusted text. A container sharing the host kernel isn't enough.
- **Docker inside the sandbox.** Some workloads build or run containers. In a VM that is ordinary Docker; in a container it would need privileged Docker-in-Docker, which defeats the isolation.
- **An image with the toolchain:** git, the code host's CLI, Node, pi, the skills, and per ecosystem pack a layer with its languages and system libraries.
- **Caches** for package libraries and git objects, mounted read-only and shared between runs. Installing dependencies from scratch is the slowest part of a run otherwise.
- **The run's inputs:** the repo(s) checked out on the right branch, the triage context, the approach note, and a code host token scoped to the stage.
- **A runner** inside the sandbox: a small program that drives pi (through its RPC mode or TypeScript SDK) to run the stage's headless skill, streams the session's events to the controller, delivers queued messages, and returns a structured result. It judges success by that result, validated against the stage's schema, never by pi's exit code: pi exits successfully even when the model provider rejected the request.
- **Lifetime:** minutes for triage and review, up to a few hours for implementation. Heavy checks run in CI, not here (see [CI as the verifier](#ci-as-the-verifier)), so a sandbox of moderate size is enough. A run that needs input parks instead of ending.

#### Harness

Runs use [pi](https://github.com/earendil-works/pi) as their agent harness:

- **Any provider, one session format.** A session is the same file whichever model runs it, and the model can change mid-session. Parking, resuming and taking over work the same way for every stage and provider, and a step can move to another model without losing its session.
- **Sessions built for moving.** A session records its working directory and resumes there (`pi --session <id>`). If that directory doesn't exist where it is resumed, `--fork` copies the session into the current directory. Sessions are trees, so going back to an earlier point loses nothing.
- **Driven from outside.** An RPC mode and a TypeScript SDK for the runner, and a small kernel with extensions, the same structure the controller uses.
- **Skills.** pi implements the Agent Skills specification, so `SKILL.md` files load as they are. Parts of skills that rely on Claude Code plugin features (hooks, slash commands, subagents) become pi extensions.

Runs are long and few: dozens a day, each lasting minutes to hours. A start-up time of tens of seconds doesn't matter, so the choice of sandbox can favour simplicity and isolation over start-up speed. How many runs go at once is limited by the spending caps and the providers' rate limits, not by compute; scaling means creating VMs on demand up to that limit, which an IaaS API does without a cluster.

### Sandbox providers

The controller talks to sandboxes through one small interface: create from a template with inputs and credentials, stop and start (for parking), attach, stream events, read the result, destroy.

**The default is an ephemeral VM per run, created through an IaaS API** (OpenStack, Proxmox, or a cloud provider's API):

- full VM isolation, and Docker inside works as on any host;
- no nested virtualization needed, so it runs on any cloud that offers VMs by API;
- the image is a VM template baked from the same definition as the toolchain image (for example with Packer), with caches on a shared volume or object storage;
- optionally a small pool of booted VMs, if start-up time ever matters.

The VMs sit on a private network whose only route out is the [egress proxy](#egress-proxy), enforced by the IaaS layer (security groups, or a dedicated bridge with a firewall).

Long-lived hosts that run several sandboxes each don't avoid this: containers on them would need privileged Docker-in-Docker, and VMs on them would need nested virtualization.

Other providers fit behind the same interface, if their trade-offs ever pay off:

| Provider | Isolation | Needs | When |
|---|---|---|---|
| Kubernetes with a microVM runtime (Kata Containers), through `kubernetes-sigs/agent-sandbox` | microVM per pod; Docker inside works | nodes with `/dev/kvm` | Where a cluster with KVM exists anyway and faster start-up or warm pools help. |
| Kubernetes with gVisor | user-space kernel | nothing special | Runs that need no Docker, on managed Kubernetes without KVM. |
| Firecracker through a sandbox service of its own | microVM | hosts with `/dev/kvm` | Many short runs; not this workload. |
| A workspace manager such as Coder, with templates for any of the above | depends on template | the workspace manager | If it serves the humans' own workspaces anyway. |

Coder's own agent product, Coder Agents, runs its own agent loop in Coder's control plane and keeps chats in Coder's database. Its sessions are not pi sessions, so stepping in would go through Coder's interface rather than the human's editor. Worth watching, not a fit.

### Egress proxy

Every sandbox reaches the outside only through a proxy that:

- allows the code host, the model providers and package mirrors, and nothing else;
- **injects the provider API keys**, so that a sandbox never holds a key it could leak to a prompt injection. The sandbox sees only a placeholder that the proxy replaces. pi takes a base URL per provider, which points at the proxy;
- meters model usage per run, which feeds the caps and the Cost field.

LiteLLM or a thin reverse proxy can hold the keys and meter use. Allowlisting is a separate, plain forward proxy (httpjail, Squid or similar). **Every allowed domain is a possible leak channel:** in 2026 Claude Code leaked a key through download counts on an allowed package registry. Where a domain only needs reads, the proxy allows only `GET` and `HEAD`.

If a provider is used through a subscription login rather than an API key (Claude through the Agent SDK, for example), injecting that login isn't documented. Such runs either hold the token inside the VM, with only trusted text as input and the VM destroyed afterwards, or the provider is used through an API key instead.

### Network access

Nothing of conveyor's needs to be reachable from the internet.

**Tracker and code host to conveyor: polling.** The controller polls; it does not depend on webhooks. Runs last minutes to hours, so a pass every 30 to 60 seconds adds no delay that matters. Each pass asks only for what changed since the last one. On GitHub that comes to a few hundred requests an hour, well inside a GitHub App installation's limit of at least 5,000, and REST requests with an ETag that return `304 Not Modified` don't count against it.

**Webhooks, if ever wanted, are wake-up hints only.** A webhook tells the controller to look at one item now; the controller ignores the payload and reads the item through the API. A forged or replayed webhook can therefore cause no more than an extra pass. The receiver checks the signature, wakes the controller and returns. It can be exposed without opening ports or giving the controller a public address:

- a tunnel that publishes one HTTPS endpoint, such as Tailscale Funnel or Cloudflare Tunnel;
- a relay on a public serverless platform or a small public VM that queues events, which the controller fetches over an outbound connection.

**Humans to conveyor: a private overlay network** such as Tailscale or WireGuard. Through it they reach:

- the controller, for the ACP adapter and the status view;
- run sandboxes over SSH, through a subnet router or bastion on the overlay, so no bastion is public;
- the infrastructure of several sites at once, for example while moving from one host to another.

**Sandboxes are never on the overlay.** They run untrusted code, so their only route is to the egress proxy, and their session events go to the controller over the private network. The overlay's access rules allow SSH from humans' devices to sandboxes, and nothing from sandboxes to anywhere.

### Headless skill variants

Skills are usually interactive: they ask for modes, approvals and calls. Each stage needs a headless variant that returns a verdict instead:

- `proceed` with its outputs,
- `escalate` with a reason, framed as in [Escalation](#escalation-and-the-operator-view),
- `park` with a question,
- `give-up` with what was tried.

These are blocks in the existing skill templates, switched by a profile key or an environment variable, so the knowledge isn't forked. A second difference: in conveyor the PR author is the bot, so skills that pick their behaviour by "is this my PR" need to treat the bot's PRs as the operator's.

## Stages in detail

### Triage

Runs on every new task, from any author: it only comments and sets fields, so a run on untrusted text can do little harm.

It decides:

- **Verdict:** `ready`, `needs-discussion`, `duplicate`, `not-worth-doing`. A not-worth-doing verdict on a task from a member goes to discussion rather than closing.
- **Completeness:** is the expected behaviour stated, can it be tested, are the acceptance criteria clear? Triage writes acceptance criteria into the task when it can.
- **The bar for the component:** does this belong in this component at all? A request that may not belong goes to discussion with the reason.
- **Mode, risk and shape.** Risk is `trivial`, `low` or `high`. It is high for changes to the public interface, new dependencies, release work, and anything spanning several repos. It is trivial for changes such as typos, documentation, or a one-line fix with no change to the public interface or dependencies: these take the [fast lane](#approach). Shape is `atomic` (one repo, possibly part of a cross-repo set) or `stacked` (part of a multi-PR feature merged as one unit).
- **Sibling tasks:** for a set of per-repo tasks that together make one change, triage checks the whole set: links present, the interface between them stated the same way on each side, and a pointer to the design doc they come from. If one sibling isn't ready, the whole set goes to discussion.
- **Starting context:** the files and functions involved, related tasks, the design doc, open questions. The implementing run starts from this instead of reading the codebase from scratch.

Shadow mode first: triage posts its annotation but sets no stage, until its calls agree with the humans'.

Agent-filed tasks go through triage like any other. Triage is what makes filing without asking safe.

### Approach

A short note in a fixed format, posted as a comment on the task. It stays a comment, not a spec file committed to the repo; what lasts goes into the docs when the work is done. The format takes the parts of the spec-driven frameworks that fit (see [Prior art](prior-art.md)):

- **Behaviour:** current, expected, and what must stay unchanged (from Kiro's bugfix specs).
- **Cause** and **where the fix goes**, as separate items, and why there rather than at the caller, in the callee, or upstream.
- **Belongs upstream?** If the fix belongs in another repo, the run files the task there, links it as a blocker, and stops. No framework has this; it is conveyor's own.
- **The forks:** the two or three places where the design could go either way, with the choice made and why.
- **Interfaces:** exact signatures that are added or change (from Superpowers' plan header).
- **Review focus:** the edge cases and risks the tests must pin down. The review answers each one.
- **Expectation,** as a hidden block that the controller reads: files expected to change, estimated size, changes to the public interface, new dependencies.

```html
<!-- conveyor-approach: {"files":["src/join.ts","test/join.test.ts"],"size":120,"interface":[],"deps":[]} -->
```

**Fast lane.** Tasks that triage rates `trivial` skip the approach run. Triage writes the expectation block itself, usually one or two files, so the controller's scope check still applies. Every mature spec framework has added such a lane: a note per typo costs more review than it saves.

The note is then audited with the audit skill in an approach mode: the subset of habits that can be judged before code exists, such as misplaced responsibility, workarounds at the call site, pass-through wrappers, and duplicated logic. Findings go into the note.

Approval: automatic for low-risk tasks with a clean audit; otherwise a member marks the approach approved, or answers on the thread.

### Implementation

A run in its own sandbox, using the repo's skills, working from the task, the triage context and the approved approach.

Limits, each of which ends the run with an escalation. The controller enforces them from outside the run, from the pushed branch and the metered usage, rather than trusting the agent to stop itself: in studies of gated workflows, agents that police their own gates let changes through.

- **Size:** the diff grows well past the estimate. The run stops and proposes a split, rather than carrying on.
- **Attempts and spend:** a cap per task on iterations and cost.
- **Scope:** the run needs to touch files or interfaces the approach didn't mention. The controller compares each push against the approach's expectation block.

Stacked features use the code host's stacks (on GitHub, `gh stack`).

The run ends when the PR is pushed. It runs the fast checks it needs while working (the tests it touches, the linter), but leaves full checks to CI; it doesn't wait for CI inside its sandbox.

### CI as the verifier

Heavy verification runs on the code host's CI, not in conveyor's sandboxes: full checks across platforms, and the expensive checks an ecosystem pack defines (for R, reverse-dependency checks against the PR's branch). conveyor's sandboxes do the work that needs an agent; CI does the work that needs compute. This keeps the sandboxes small and short-lived.

The controller reads check results like any other state:

- **Green:** the PR moves on to review, or to merging.
- **Red:** the controller starts a **fix run**: a sandbox with the PR's branch and the failing jobs' logs, whose task is to make that failure pass. It pushes, and CI runs again.
- **Limits:** a cap on fix runs per PR. A failure that persists, or one the fix run judges to be outside the PR (a flaky test, a broken upstream, a runner problem), escalates instead.

Checks whose results are too noisy for pass or fail on their own are judged against a baseline run on the default branch; the ecosystem pack says which.

Workflows that run on PR branches get no secrets beyond the default token. Agent-written code runs in them, and it was shaped by task text from outside.

### Review

An independent pass with fresh context: it sees the task, the approach note and the diff, not the implementing run's reasoning.

Before the review starts, the **controller** compares the diff with the approach's expectation block: size and files outside the predicted set, plus the checks the ecosystem pack adds for the public interface and dependencies. These are mechanical checks, so they don't depend on a model noticing. A small mismatch goes to the reviewer as a finding to explain; a large one escalates.

The reviewer then covers what needs judgment, with the repo's review skill run headless:

- the skill's own checks: tests, the habit audit on the change, its list;
- **signatures and behaviour** against the approach's interfaces and its unchanged behaviour;
- **each review-focus item,** answered one by one;
- **"how would you have done it?":** the reviewer states its own approach and where the PR's differs.

Its output is JSON in a fixed schema, which the controller validates: a verdict, findings with severity, location, problem and whether it was fixed or escalated, and one answer per review-focus item. The findings format follows roborev's. Output that doesn't validate counts as a failed run.

It fixes what has a clear fix on the PR's branch, and escalates the rest. For PRs from outsiders it only comments, because the diff is untrusted input.

### Merging

Members approve PRs with an ordinary review. Branch protection on the default branch requires an approving review by a member and green checks, so the gate is enforced by the code host, not by conveyor.

**Atomic cross-repo changes** merge in dependency order. Downstream work starts only after its upstream PR has merged, building against upstream's default branch. When a PR merges, the controller:

1. updates the downstream tasks' blockers, which moves them into the queue;
2. for downstream PRs that already exist, updates them in a run: rebasing, plus whatever the ecosystem pack needs for the PR to build against the new upstream. That triggers CI again;
3. merges the next PR in the chain once it is approved and green;
4. stops the chain and escalates if a step fails, naming the step.

Merges across repos are never atomic: no code host does this, and even Zuul, which gates cross-repo changes, warns that part of a chain can land without the rest. So a chain that stops midway is in an explicit **partially merged** state. The escalation names what has merged and what hasn't, and offers the two ways out: finish the rest (fix and continue), or revert what merged.

Dependencies come from the tracker's links between tasks (on GitHub, blocked-by links). A `Depends-On: <PR URL>` line in a PR description, the syntax Zuul and Mergify use, is read as well.

A member can approve a whole chain up front; the controller then merges it in order without further clicks.

**Stacked features** are approved and merged as one unit: the review pass reviews the stack as a whole, and the controller merges it bottom-up.

## Ecosystem packs

conveyor knows nothing about languages. What it needs to know about an ecosystem comes from a pack, which lives with the skills:

- **Toolchain:** an image layer with the languages, system libraries and package caches.
- **Skills:** how to work on, check and release code in that ecosystem.
- **Mechanical checks** the controller runs on a diff: what counts as a change to the public interface, and as a new dependency.
- **CI workflows** for the heavy checks, and which of their results are judged against a baseline.
- **Downstream update:** what a downstream PR needs so that it builds against a new upstream, used by [merge chains](#merging).
- **Release rules:** what must be true before a release.

The first pack is for R, in [nbenn/skills](https://github.com/nbenn/skills):

- **Toolchain:** R with its system libraries, and Posit Package Manager binaries.
- **Mechanical checks:** exports in `NAMESPACE`, dependencies in `DESCRIPTION`.
- **CI:** package checks across platforms, and reverse-dependency checks with `r-devel/recheck`, judged against a baseline because its own README calls revdep results too volatile for pass or fail.
- **Downstream update:** point `Remotes:` entries at the merged upstream, or remove them.
- **Release rules:** no `Remotes:` entries pointing at development branches before a CRAN release.

## Escalation and the operator view

Every escalation goes to one place: tasks in stage `needs-operator`, with the reason in a comment. Nothing else notifies the operator.

An escalation is written so that the operator can decide without reading code:

- **What was asked and what happened,** in one or two sentences.
- **What it means** for users or the interface.
- **Whether it can be undone** later, and at what cost.
- **The options considered**, and the agent's recommendation with its confidence.

A question that can't be put this way is not the operator's to answer. It goes to a second agent with fresh context first, and reaches the operator only if the two disagree. Any escalation can also be answered by stepping in: taking the run into the editor instead of replying.

What escalates:

- triage: a member's task judged not worth doing; a sibling set that doesn't fit together;
- approach: high risk, or audit findings the run could not resolve;
- implementation: size, scope or spending limits; a test it could not make pass;
- review: a departure from the approach; a security-relevant change (workflows, build or test setup, network calls); disagreement with the implementing run that a second agent couldn't settle;
- merging: a failed step in a chain.

To keep the operator's engagement where it finds real problems, conveyor also picks an occasional low-risk PR for a full read, to check that the tier still deserves to be low risk.

## Trust and security

Repos may be public. Anyone can open tasks and comment; most activity is the team and their agents.

- **Authors:** the tracker and code host must say who wrote something and who changed what. On GitHub, `author_association` sorts authors into OWNER, MEMBER, COLLABORATOR (trusted) and CONTRIBUTOR, NONE (untrusted), and the issue timeline says who applied a label. Colleagues' agents post under colleagues' accounts and count as trusted.
- **Starting work:** triage runs on every task. Anything after triage starts only on a task by a trusted author, or after a trusted member marks it ready.
- **Stepping in:** only trusted members can steer, take over or answer a parked run.
- **Untrusted text:** the implementing run works from the triage annotation, the task body and comments by trusted authors only, never from the raw thread. For a task by an outsider that a member marked ready, it works from the approved approach note, not the task body. Text handed to any agent has hidden content removed first: HTML comments, invisible and bidirectional Unicode characters.
- **Writes:** agents that read untrusted text (triage, review of outsiders' PRs, the dispatcher) return structured output and hold no write token; the core validates it and does the writing, as GitHub's agentic workflows do with their "safe outputs".
- **Branches:** agents push only to branches conveyor created for them, never to a default branch or to someone else's branch. Commits name the run they came from.
- **Interpreting comments:** the dispatcher agent reads comments but holds no write credentials; the core acts on its proposed action only after checking it (see [Agents propose, the core decides](#agents-propose-the-core-decides)).
- **Outsiders' PRs:** CI on outside contributions requires approval for all outside contributors, not only first-time ones. Approving means running their code (tests, build scripts, startup files), so the review pass reads it first and flags anything touching workflows, build or test setup, or the network. On GitHub, no workflow uses `pull_request_target` with a checkout of the PR head.
- **Tokens:** short-lived tokens scoped per stage: triage can comment and set fields; implementation can push branches and open PRs; only the controller can merge, and only what branch protection allows.
- **Isolation:** each run in a VM of its own (see [Sandbox providers](#sandbox-providers)), with all egress through the [egress proxy](#egress-proxy) and no route to anything else on the network it runs in.
- **Credentials:** sandboxes hold short-lived, scoped code host tokens and no other secrets. Provider API keys stay in the egress proxy.

## Providers and cost

Runs use any provider pi supports. **Open-weights models are the default:** hosted by providers that sell plain API access at a price per token, such as Infomaniak's OpenAI-compatible LLM API (hosted in Switzerland) or the many hosts of Kimi, GLM, Qwen and DeepSeek models. No provider's usage windows, plan rules or price changes then decide how the team works, and credentials are plain API keys that the egress proxy injects.

Frontier models stay an option per stage, through an API key or, for Claude, a subscription through the Agent SDK. They are a choice, not a dependency: conveyor doesn't schedule around a plan's usage windows.

- **Per stage:** each stage has a model setting. The measures show, stage by stage, which model is good enough; weaker models mean more parking and stepping in, which conveyor is built for.
- **Prices:** a price per token per provider, so each run's cost is known from the metered usage.
- **Caps:** per run, per task and per month. Runs stop rather than overspend, and a cap reached is an escalation.
- **Fallback:** a step can move to another provider if one is down or a cap is near. Because pi keeps one session format, a parked session can resume on a different model.

## State in the tracker

conveyor's state is a small model that any tracker adapter maps: per task, a set of fields, marks with a record of who set them, comments, and links between tasks. On GitHub it looks like this.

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
| Cost | number | cost so far |
| Started | date | start of the current run |

### Labels

Labels are used where GitHub records who applied them, which is what the trust check reads:

- `ready`: a member says this issue may be worked on.
- `approach-approved`: a member approves the approach note.
- `agent-filed`: filed by an agent.

### Run comments

Each run leaves one comment: a short summary for people, and a hidden block for the controller and later analysis:

```html
<!-- conveyor: {"stage":"implementing","run":"…","provider":"…","model":"…","tokens":{"in":…,"out":…},"cost":…,"outcome":"parked","reason":"size","session":"…"} -->
```

### Dependencies

GitHub's native blocked-by links. Verify that they work across repos; if they don't, a field or a marker in the issue body stands in.

### What isn't in the tracker

Live session events and queued messages, which only matter while a run is going, and the spending of the current period, which the controller rebuilds from run results after a restart.

## Context at session start

Reading the codebase at the start of every session doesn't scale. In order of expected payoff:

1. **Triage writes the context** each implementing run starts from (see [Triage](#triage)).
2. **Architecture notes in the repo,** one per component or directory, updated by an agent after merges that change structure.
3. **Navigation by symbol** through language-server tools, so a run jumps to definitions instead of reading files.

Vector search over code is left out: it tends to lose to grep plus a good map.

## Build order

Each step is usable on its own. Stepping in comes early, because it is what conveyor is for.

1. **Foundation:** the GitHub adapters, the Projects and their fields, the labels, branch protection. A controller that only reconciles and shows stages. One sandbox provider, the egress proxy and one open-weights provider, proven with a run that does nothing but report its environment.
2. **Runs that park:** implementation runs that can park with a question and resume the same session on a reply.
3. **Stepping in:** the ACP adapter for taking runs into the editor and handing them back, then watching and steering running runs.
4. **Merge chains:** dependency tracking and merging approved chains in order, with the R pack's downstream update. This removes the most manual work today, and works with PRs from interactive sessions too.
5. **Triage** in shadow mode, then acting, plus the approach stage with its audit.
6. **Review pass** on every PR, including ones from interactive sessions.
7. **Autonomy widening** for low-risk tasks, as the measures allow.

## Measures

The data comes from the archived session files. Each run writes a small manifest beside its session file (run, task, stage, PR, provider, model), and AgentsView, which reads pi sessions and prices them, browses and costs the archive; joining the two gives cost per stage and per merged PR. ccusage serves as a cross-check.

- Share of conveyor PRs merged without changes, by risk tier and by model. This decides when to widen autonomy, and which model each stage gets.
- How often humans step in, where, and whether they hand the run back or finish it themselves.
- How often humans override triage's verdict or mode.
- Escalations per stage, and how many the operator found worth their time.
- Cost per merged PR, by stage and model.
- Time a task spends blocked versus queued versus running versus parked.

## Open questions

- Can pi's RPC mode take a message in the middle of a turn, for steering, or only between turns? And can a running session's events be streamed to a read-only thread in the editor?
- How good are today's open-weights models at each stage, on these repos? The measures answer this; the first runs should compare a few.
- Does Zed's thread import work in a remote project, with the ACP agent running on the workspace over SSH? A day's test with the unmodified `pi-acp` settles this before the fork. And how far does ACP v2, still in preview, change the adapter?
- What exactly does the tracker adapter interface need, so that a second tracker (Linear, or one of conveyor's own) fits without changing the core?
- Concurrency limits of the code host's CI for the owners' plans, and whether long checks such as revdeps need to be split into several jobs.
- Can the GitHub App merge PRs that change files in `.github/workflows`? Zuul's GitHub driver cannot.
- Do GitHub's blocked-by links work across repos, and across owners?
- Which parts of the skills depend on Claude Code plugin features, and need pi extensions?
- Does AgentsView parse every provider's pi sessions, including ones whose Claude calls went through the Agent SDK?
- How headless variants of the skills are switched on: a profile key, an environment variable, or separate skills.
- Language for the controller and the runner. TypeScript fits both: pi's SDK, the ACP libraries and Octokit are in Node.
