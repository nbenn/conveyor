# conveyor: design

conveyor runs the routine part of the issue-to-merge workflow without the operator. It starts work when an issue is ready, keeps blocked work out of the way until its blockers land, merges approved chains of PRs in order, and asks the operator only at a few fixed gates.

It builds on the Claude Code plugins in [nbenn/skills](https://github.com/nbenn/skills). The skills already know how to work on a repo: the work env, commits, PRs, review, audit, CRAN checks, revdeps against a PR's branch. What conveyor adds is the layer around them: what starts a run, which account pays for it, where state lives, and when a human is needed.

## Goals

- **No more starting work by hand.** An issue that is ready and unblocked gets picked up.
- **No more serializing merges by hand.** Blocked work waits in a queue, not in an open session. When the operator approves a chain of PRs, conveyor merges them in dependency order and starts whatever they unblock.
- **Triage on every issue.** Each new issue gets annotated: does it make sense, is it complete, does it pass the bar for its component. Ill-specified or questionable issues go to discussion.
- **Review on every PR without being asked.** Only what needs the operator reaches the operator.
- **The operator decides where judgment matters:** whether an issue should be done, how it should be approached when that is not obvious, and what gets merged.

## Non-goals

- Merging without a human. Every merge into a default branch needs an approving review by a member.
- Replacing the skills. conveyor calls them; their knowledge stays in one place.
- A general platform. This serves the operator's repos and Cynkra's, on the operator's homelab first and Infomaniak later.

## Principles

1. **Gates sit where judgment is cheap to apply.** Most real problems in agent PRs show up at the level of approach, typically a fix sitting in the wrong place, so the operator reviews a half-page approach note, not a 3,000-line diff.
2. **Escalations are framed at the operator's level.** A question that needs deep knowledge of the code to answer is framed wrongly: it goes to an independent agent, or gets restated in terms of behaviour, interface and reversibility.
3. **Trust comes from who wrote something, never from what it says.** The repos are public; issue and comment text is untrusted input.
4. **GitHub holds the state.** Stages, approvals, dependencies, run history and costs live in GitHub Projects, labels and comments. The controller keeps nothing that it can't rebuild.
5. **Budgets are explicit.** Every run is paid for by a known account, and runs stop rather than overspend.
6. **Autonomy widens on evidence.** Triage starts in shadow mode; risk thresholds move only as the rate of PRs merged without changes goes up.

## Work modes

Triage assigns one of three modes to each issue that will be worked on. The operator can override it, and a run can escalate itself to a more involved mode.

| Mode | For | Operator sees it |
|---|---|---|
| **autonomous** | Well-contained issues that need little steering | At the merge approval, and on escalation |
| **handover** | Issues that will need several rounds of interaction | When the run stops at a draft PR with a handover note, to continue interactively |
| **discuss** | Ambiguous issues, or ones that may not pass the bar for their component | On the issue thread, before anything is implemented |

A handover run must be resumable: the operator attaches to the run's workspace and continues the same session (`claude --resume`), or picks up the branch with `/work continue`.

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
- **approach:** a short note on how the issue will be solved, audited against the habit catalogue.
- **implementing:** a run in its own workspace, through to a draft PR.
- **in-review:** an independent review pass; fixes what has a clear fix, escalates the rest.
- **merge-ready:** waiting for an approving review by a member.
- **merging:** the controller merges in dependency order, rebases downstream work, and starts what got unblocked.

## Components

```
GitHub (issues, PRs, Project, labels)
      ▲        │
      │ writes │ polls (outbound only)
      │        ▼
   ┌────────────────────┐        ┌─────────────────────────────┐
   │ controller         │ starts │ runs (one per stage/issue)  │
   │ - poll & reconcile ├───────►│ Coder workspace or k8s Job  │
   │ - schedule (quota) │        │ claude -p / Agent SDK       │
   │ - merge chains     │◄───────┤ + skills, headless variants │
   └────────────────────┘ result └─────────────────────────────┘
```

### Controller

A single long-running process in the homelab k8s cluster. It polls GitHub (no inbound access needed) and reconciles: for each item in the Project, it compares the stage with what GitHub shows (labels, blockers, reviews, CI) and starts the next run when one is due.

It is a poller and not GitHub Actions on self-hosted runners for two reasons. It can schedule around quota windows, which Actions cannot. And contributors' code never runs on a runner they can trigger.

Its jobs:

- **Reconcile stages** from GitHub state.
- **Schedule runs** from a priority queue, within each account's budget (see [Budgets](#budgets-and-models)).
- **Claim work** by assigning the conveyor bot to the issue; **recover** from crashes by re-queueing items in `implementing` whose start time is too old.
- **Run merge chains** (see [Merge chains](#merge-chains)).
- **Enforce trust rules** before any run that acts (see [Trust and security](#trust-and-security)).

### Runs

Each run gets a fresh workspace with the repo(s) checked out, a short-lived token scoped to its stage, the skills installed, and a model account chosen by the controller. A run ends with a structured result (verdict, outputs, reason for escalation, tokens used) that the controller writes back to GitHub.

Lean: run everything in Coder workspaces, so any run can be taken over without a separate path for handover. Fall back to k8s Jobs with a persistent volume for the transcript if Coder's API doesn't fit headless use.

### Headless skill variants

The skills are interactive: they ask the operator for modes, approvals and calls. Each stage needs a headless variant that returns a verdict instead:

- `proceed` with its outputs,
- `escalate` with a reason, framed as in [Escalation](#escalation-and-the-operator-view),
- `give-up` with what was tried.

These are blocks in the existing templates, switched by a profile key or an environment variable, so the knowledge isn't forked. A second difference: in conveyor the PR author is the bot, not the operator, so skills that pick their behaviour by "is this my PR" (like `review`'s take-over) need to treat the bot's PRs as the operator's.

## Stages in detail

### Triage

Runs on every new issue, from any author: it only comments and sets fields, so a run on untrusted text can do little harm.

It decides:

- **Verdict:** `ready`, `needs-discussion`, `duplicate`, `not-worth-doing`. A not-worth-doing verdict on an issue from a member goes to discussion rather than closing.
- **Completeness:** is the expected behaviour stated, can it be tested, are the acceptance criteria clear? Triage writes acceptance criteria into the issue when it can.
- **The bar for the component:** does this belong in this package at all? A request that may not belong goes to discussion with the reason.
- **Mode, risk and shape** (Project fields). Risk is high for changes to the public API, new dependencies, release work, and anything spanning several packages. Shape is `atomic` (one repo, possibly part of a cross-repo set) or `stacked` (part of a multi-PR feature merged as one unit).
- **Sibling issues:** for a set of per-repo issues that together make one change, triage checks the whole set: links present, the interface between them stated the same way on each side, and a pointer to the design doc they come from. If one sibling isn't ready, the whole set goes to discussion.
- **Starting context:** the files and functions involved, related issues, the design doc, open questions. The implementing run starts from this instead of reading the codebase from scratch.

Shadow mode first: triage posts its annotation but sets no stage, until its calls agree with the operator's.

Agent-filed issues (nbenn/skills#7) go through triage like any other. Triage is what makes filing without asking safe.

### Approach

A note of at most half a page, posted as an issue comment:

- **Cause** and **where the fix goes**, as separate items, and why there rather than at the caller, in the callee, or upstream.
- **Belongs upstream?** If the fix belongs in another repo, the run files the issue there with `report`, links it as a blocker, and stops.
- **The forks:** the two or three places where the design could go either way, with the choice made and why.
- **Expectation:** files expected to change, estimated size, exports or signatures that change, new dependencies. These go into Project fields too, so the diff can be compared against them later.

The note is then audited with `/audit` in an approach mode: the subset of habits that can be judged before code exists, such as misplaced responsibility, workarounds at the call site, pass-through wrappers, and duplicated logic. Findings go into the note.

Approval: automatic for low-risk issues with a clean audit; otherwise the operator applies `approach-approved`, or answers on the thread.

### Implementation

A run in its own workspace, using the existing skills (`work`, `commit`, `check`, `pr`), working from the issue, the triage context and the approved approach.

Limits, each of which ends the run with an escalation:

- **Size:** the diff grows well past the estimate. The run stops and proposes a split, rather than carrying on.
- **Attempts and spend:** a cap per issue on iterations and tokens.
- **Scope:** the run needs to touch files or interfaces the approach didn't mention.

Stacked features use GitHub's native stacks through `gh stack`, as the `pr` skill describes.

### Review

An independent pass with fresh context: it sees the issue, the approach note and the diff, not the implementing run's reasoning. It runs the `review` skill in take-over mode, headless:

- the existing checks: tests, the habit audit on the change, the review's own list;
- **diff against the approach:** size, files outside the predicted set, changed exports in `NAMESPACE`, changed signatures, new dependencies in DESCRIPTION;
- **"how would you have done it?":** the reviewer states its own approach and where the PR's differs.

It fixes what has a clear fix on the PR's branch, and escalates the rest. For PRs from outsiders it only comments, because the diff is untrusted input.

### Merge chains

The operator approves PRs with an ordinary GitHub review. Branch protection on the default branch requires an approving review by a member and green checks, so the gate is enforced by GitHub, not by conveyor.

**Atomic cross-repo changes** merge in dependency order. Downstream work starts only after its upstream PR has merged, building against upstream's default branch; revdeps run against the per-PR branch as the skills already do. When a PR merges, the controller:

1. updates the downstream issues' blockers, which moves them into the queue;
2. for downstream PRs that already exist, updates their branches and `Remotes:` entries, and reruns checks and revdeps;
3. merges the next PR in the chain once it is approved and green;
4. stops the chain and escalates if a step fails, naming the step.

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
- **Untrusted text:** the implementing run works from the triage annotation, the issue body and comments by trusted authors only, never from the raw thread.
- **Outsiders' PRs:** fork workflows require approval for all outside contributors, not only first-time ones. Approving means running their code (tests, build scripts, `.Rprofile`), so the review pass reads it first and flags anything touching workflows, build or test setup, or the network. No workflow uses `pull_request_target` with a checkout of the PR head.
- **Tokens:** a GitHub App, with short-lived installation tokens scoped per stage: triage can comment and label; implementation can push branches and open PRs; only the controller can merge, and only what branch protection allows.
- **Isolation:** runs in their own namespace, with network policy allowing GitHub, the model providers and package mirrors, and nothing in the rest of the homelab.

## Budgets and models

Two accounts, each with two budgets:

| | Subscription (plan login) | Monthly API credits (API key) |
|---|---|---|
| Ultra (personal) | the largest quota | $200/month |
| Team Premium seat (Cynkra) | its own quota | $100 into Cynkra's pool (cap $500), shared with colleagues |

As of the support articles dated 30 October 2026, the Agent SDK and `claude -p` signed in with a plan draw from that plan's limits, and the monthly credits work with an API key from the Console organization linked to the plan. Runs of the Claude Code GitHub Action count as Claude Code usage and are not covered by the credits. Recheck before relying on this; the terms have changed several times in 2026.

Routing:

- **By repo owner:** Cynkra repos use the Team seat and Cynkra's credits; the operator's own repos use Ultra.
- **By stage:** triage, approach audits and review run on API credits (a capped budget that stops rather than charges); implementation runs on the subscription.
- **Quota-aware:** the controller tracks each plan's 5-hour and weekly windows from the usage the runs report, keeps a reserve for the operator's interactive work, and schedules implementation mostly outside working hours.
- **Fallback:** a per-step model setting, so steps can move to cheaper providers (Gemini Flash, Kimi or GLM, Infomaniak's hosted models) if a budget runs short.

Agreement needed with Cynkra on how much of the shared credit pool conveyor may use.

## State in GitHub

### Project fields

An organization-wide Project (one per owner: the operator's account and Cynkra) holds every issue conveyor tracks.

| Field | Type | Values |
|---|---|---|
| Stage | single select | the stages above |
| Mode | single select | autonomous, handover, discuss |
| Risk | single select | low, high |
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
<!-- conveyor: {"stage":"implementing","run":"…","account":"ultra","model":"…","tokens":{"in":…,"out":…},"cost":…,"outcome":"escalate","reason":"size"} -->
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

1. **Foundation:** the GitHub App, the Projects and their fields, the labels, branch protection. A controller that only reconciles and shows stages.
2. **Merge chains:** blocked-by tracking and merging approved chains in order, including updating downstream PRs. This removes the most manual work today, and works with PRs from interactive sessions too.
3. **Triage in shadow mode:** annotations only, compared with the operator's own calls.
4. **Triage acting**, plus the approach stage with its audit.
5. **Autonomous implementation** for low-risk issues.
6. **Review pass** on every PR, including ones from interactive sessions.
7. **Handover mode:** resumable workspaces and handover notes.

## Measures

- Share of conveyor PRs merged without changes, by risk tier. This decides when to widen autonomy.
- How often the operator overrides triage's verdict or mode.
- Escalations per stage, and how many the operator found worth their time.
- Cost per merged PR, by stage and model.
- Time an issue spends blocked versus queued versus running.

## Open questions

- Coder workspaces or k8s Jobs for runs: does Coder's API support starting, tracking and attaching to headless runs well enough?
- Do GitHub's blocked-by links work across repos, and across owners (the operator's repos and Cynkra's)?
- How much of Cynkra's shared credit pool may conveyor use, and should it have its own Console organization?
- How headless variants of the skills are switched on: a profile key, an environment variable, or separate skills.
- Whether the merge-chain step reuses the `merge` skill as is, or needs a headless variant.
- When to move from the homelab to Infomaniak, and which parts first.
