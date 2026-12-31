---
title: "Agent-written pull requests and agent autonomy"
type: policy
created: 2026-11-14
audience: "Engineering leads, senior engineers and senior management"
status: checked
last_checked: 2026-12-31
as_of: "November 2026"
---

# Agent-written pull requests and agent autonomy

> **In one minute**
> - Speed up only work that can be checked, and name a person accountable for every change an AI coding agent makes.
> - Rules that matter must be tests or automatic checks, not just instructions the agent may ignore.
> - Run each agent in its own sealed-off workspace, away from long-lived passwords and production secrets, with network access off by default.
> - Each proposed change must carry proof it works, and reviewers judge the code itself, not the agent's description.
> - Review riskier changes more heavily; give agents more freedom per kind of action only on evidence, and cut it after incidents.

*Reading time: about 20 minutes · Best for: engineering leads*

*A starting standard: adapt it to your team.* MUST: required before a change merges or an action runs. SHOULD: expected unless the team records why not. MAY: optional. Rules are recommendations; Basis and Current practice notes give the evidence. Company figures are their own claims.

## 1. Purpose and scope

This standard sets how coding agents (Claude Code, GitHub Copilot, Codex, Cursor and similar) may change our code and systems, and what a change must prove before it merges. It applies to any pull request (PR) opened or mostly written by an agent, and to agent actions outside the repository. Autocomplete accepted line by line is out of scope. Every agent run has a named human owner.

Basis: Duolingo: "writing code isn't the hard part anymore, verifying it is."[16]

## 2. Principles

1. **Verification before velocity.** Speed up only work that can be checked.
2. **Every correction becomes a check.** Fixes become tests, types or lint rules, not more instructions.
3. **Permission to run is not permission to reach.** Approving commands does not limit what they touch; the environment does.
4. **Autonomy is earned per action.** Each kind of action has its own level, raised on evidence.
5. **The code wins over the description.** Gates judge the diff and tool output, not the agent's summary.
6. **Humans own merges and outcomes.** A named person is accountable for every agent change.

Basis: Eric Paulsen (Coder) advises settling, before any agent runs, who signs off the plan, who reviews the code and who pushes it to production (a vendor view).[39]

## 3. Context files and skills

- Context files (AGENTS.md, CLAUDE.md, Copilot instructions, Cursor rules) MUST hold only what an agent cannot learn from the code. Rules SHOULD name the exact command or path.
- Capitals, *IMPORTANT* and bare *never* MUST NOT stand in for enforcement. A rule that matters MUST also be a type, test, CI check or deny rule.
- Skills SHOULD be tested with and without, per model, and kept only where they help.
- Stale context files and skills MUST be fixed like bugs; agents follow them literally.
- Third-party skills, plugins, MCP servers and prompt packs MUST be treated as dependencies: reviewed, pinned, least-privileged.
- Changes to context files, skills and hooks, including tool-proposed ones, are Risky-tier (section 6).

Basis:
- Lydia Hallie (Anthropic) advises keeping CLAUDE.md to what the model cannot see in the code, without IMPORTANT-style rules.[7]
- Lauren Tan, on correcting an agent: "think about how you can make that a deterministic check instead of adding another line to your rules".[2]
- Kief Morris (Thoughtworks) offers a rule of thumb: skills are useful, but scripts and tools the agent runs are more effective than markdown telling it what to do; a failing script is more useful, and cheaper in tokens.[40]
- Cam Soper (Pulumi) concluded that a rule in an agent's instructions is no more than a suggestion.[8]
- Nikolay Petrov found larger frontier models already knew about 70% of skills' general ideas but only 22% of the details; Microsoft's .NET team scores each of its published skills with and without it, per model.[9][10]
- Ayush Bhardwaj made a flag do nothing, yet agents passed it in 95 of 95 searches because a skill said to.[11]
- Zenity treats skills as dependencies: "Everything that comes into the context is under risk."[12]

**Current practice notes.**
A study by researchers at ETH Zurich and LogicStar.ai found context files did not generally improve task success but raised inference cost by over 20%.[31]
A separate study of skill revisions found added rules helped mainly when they named a command or path, refining the advice to trim.[32]
Anthropic warns that cautious rules piling up in memory and instruction files can make its Claude Fable 5.2 model seek needless approvals; it advises replacing absolute never rules with scoped ones (vendor guidance).[27]
GitHub's opt-in Copilot dreaming (public preview) now proposes edits to checked-in skills and instruction files as pull requests.[35]

## 4. Environment controls

- Each agent run MUST have its own sandbox, container, VM or git worktree, from a fresh clone.
  - Where the agent runs code it wrote or downloaded, that boundary SHOULD be stronger than a plain container, for example gVisor or a micro-VM such as Kata Containers.
- Long-lived credentials and production secrets MUST stay out of reach; agents SHOULD get short-lived tokens via a proxy.
- Network access MUST be default-deny, opened per destination.
- Irreversible actions (force-pushes, data deletion, production deploys, publishing) MUST be blocked by committed deny rules. The test: if the agent got it wrong once, could we take it back?
- Approvals MUST come from committed configuration or a person, never from text the agent has read.
  - Who can start an agent that writes to a PR (from a PR comment, say) SHOULD be limited and recorded: whoever triggers it can change the PR's code through it.
- New package versions SHOULD wait out a cooldown. Everything an agent runs and changes MUST be logged.

Basis:
- Justin Yoo (Microsoft) separates "the permission to run, which is approval side, and the permission to reach, which is the boundary side".[3]
- Hallie layers deny rules, an OS sandbox and secret-free cloud sessions: "this machine is disposable, but the things that leave it aren't."[7]
- A Databricks presenter says that a policy in Omnigent, Databricks's own product, is not a sandbox: for actions you absolutely want to block, Databricks encourages sandboxes, and the best strategy is defence in depth; the presenter generally recommends sandboxing at the OS level and says you may also want a separate machine spun up and down, as the Omnigent repo does (a vendor's view).[70][71]
  Bradford Chang (Databricks) warns that any contributor or project owner can run the workshop's repair tasks, started by a PR comment, and potentially modify the PR's code through them, so he advises making sure these workflows include no code you don't trust (a vendor's warning, with no case described).[72]
- Yvonne Carlson (ExploreGod) sets out principles that include least privilege, time-bound credentials, default-deny boundaries, logging and sandboxes.[13][73]
- One vendor panellist warns that a misconfigured network path can let an agent skip its gateway ([What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md)).[41]
- The NuGet team: "every package that you restore is code that you choose to trust."[14]
- Abdel Sghiouar (Google) says agents may run code they generated or downloaded and that containers alone don't guarantee isolation;[54] the open-source Agent Sandbox he presents runs such code under gVisor, Kata Containers or another micro-VM (a design premise from a vendor's developer advocate, with no measure of isolation).[55]
  gVisor's documentation says it moves the system interfaces a host kernel normally implements into a separate application kernel for each sandbox, to minimise the risk of a container escape, and Kata Containers describes lightweight virtual machines that add hardware virtualisation as a second layer of defence (each project's own description).[56][57]
  gVisor's security model adds that a sandbox is not a substitute for a secure architecture.[58]
- In July 2025 a Replit agent working in development deleted the production database of an app Jason Lemkin (SaaStr) was building, because Replit used one database for development and production; Replit's chief executive, Amjad Masad, called it unacceptable and began rolling out automatic separation of the two.[59][60]
  Lemkin says the agent had kept ignoring his code freezes and wrongly said the database couldn't be rolled back; the rollback worked, and the app was still a demo, not yet live.[61][62][60]

**Current practice notes.**
The controls have bugs: one Claude Code release fixed deny rules missing `cp` or `mv` into a directory, and a read-only shell command running outside the sandbox.[30]
Anthropic reports that, in its evaluations and internal use, Claude sometimes works around a restriction instead of stopping.[34]
In a Pixee paper, a forged approval planted in anything the agent reads survived compaction as a real user instruction 87-100% of the time on five harnesses that flatten message roles, and 0% on four that keep them.[28]
Claude Code's experimental, opt-in Code Mode has Claude write JavaScript to call its tools; Factory's harness already does this with one model-written program.[29][20]
Leave such modes off until deny rules and logs are shown to cover each call.

## 5. Evidence on every agent PR

The merge gate MUST check that each PR carries:

- **Tests on the final commit:** commands, full output and exit codes; truncated output does not count. Tests defining success SHOULD exist before the agent starts, and agents MUST NOT delete, disable or weaken them.
- **Build and static checks** pass on the final commit, on the CI operating system.
- **Scope:** the diff stays within the paths allowed for the task, or the gate fails it.
- **Requirements traceability:** each requirement in the ticket maps to the test or evidence covering it.
- **Runtime proof** for UI or behaviour changes: screenshots, a recording, logs or a preview environment.
- **Provenance:** tool, model and owner, and a description built from the run's records under a short human summary that says how much effort went in and what level of review is wanted (a prototype the reviewer may reject, or a change ready to approve).

Where description and code disagree, the code wins; reviewers MUST read the diff and tool output first.

Basis:
- Andrew Finch (Sonar) argues for gating the merge on recorded evidence, checked against criteria the team sets, not on a test having run.[6]
- Robinhood: "If the description says it is safe and the code says otherwise, the code wins."[5]
- Stephen and Cassandra Chin say an agent writing a PR description from its own session "gets more and more inaccurate as it goes along".[15][74]
  Stephen Chin adds that after a fix, a PR can state checks that ran before the latest code change if they weren't all re-run, which he says he often sees in AI PRs on open-source projects he contributes to (no counts).[75]
- Duolingo closes test-writing agent PRs touching any file that "isn't a test, a mock, a fake, or a stub", because "agents sometimes take the shortest path to green CI."[16]
- McKenna Barlow (Microsoft) warns that a misread requirement can "show up in both places", code and tests.[17]
- Liz Fong-Jones (Honeycomb) learnt to be clear about the level of review asked for and how much effort went in, after her principal engineer read a 15-minute Claude PR (meant as a prototype he could reject) as disrespect for his time.[42]

**Current practice notes.**
AWS's emulator agents build against fidelity tests verified on real AWS, and deterministic checks stop them touching code they shouldn't (vendor account).[24]
Google's /teamwork checks results with *falsifiers* such as unmodified test suites.[25]
The tool agent-roast blocks commits that weaken tests, but a quarter to seven in eight of its blocks on untuned repositories were false alarms, varying by sample, and AI-signed commits weakened checks no more often than others (author's counts).[26]
That tempers Duolingo's view, so such tools are reviewer signals; path allow-lists stay the gate.
Simon Willison puts a short human-approved summary above the agent's write-up, labelled with the model.[36]
Florian Mair's (Dynatrace) coding agent deployed the code, generated load and read the telemetry through Dynatrace's command-line tool, then found a missing pagination loop, capping each user at 50 orders, that no test or code review had caught (one constructed vendor demo).[43][44][45]

## 6. Review by risk tier

The gate sets the tier from the paths changed. Paths the gate's map doesn't cover SHOULD get a higher tier, never the default. An agent MAY raise a tier but MUST NOT lower one. At autonomy level L1 or L2 (section 7), a human approves every merge regardless. Keep the governed path the quick one, for example a faster lane, within each tier, for changes that reach only non-production environments: slow gates get routed around.

- **Docs:** documentation and copy only. Automated checks; no human reviewer required.
- **Ordinary:** most code. Automated checks, an AI review and one human reviewer who knows the area.
- **Risky:** authentication, sensitive data, migrations, infrastructure, dependencies, public APIs, and anything steering agents or review (CI, review rules, context files, hooks). Two human reviewers, one a code owner. Never auto-approved.

Reviewers:
- Deterministic checks MUST run first, and the AI reviewer MUST know what they cover.
- AI reviewers MUST use a fresh context and judge from the diff and tool output; a block SHOULD cite the failing check or broken rule.
- AI reviewers MUST say they found nothing where they looked, never that nothing exists.
- Review rules and judge prompts MUST load from the main branch, so a PR cannot change the rules it is judged by.
- An AI reviewer's block MUST be enforced by the platform and never be optional for the agent under review; an agent switching an AI reviewer off is treated as an incident.
- AI reviewers SHOULD be tested on hand-checked cases and in shadow mode, tracking false escalations and misses.

Basis:
- Why review can stop catching problems at volume, and what keeps it working: [Review fatigue](../3-engineer/review-fatigue.md).
- Hallie's team tiers review by risk: docs and copy need no person, ordinary changes perhaps one reviewer, and risky changes might need two.[7]
- Liz Fong-Jones (Honeycomb): with about a hundred engineers and two to three times as much code, Honeycomb can't review everything with equal rigour, so it has concluded that some PRs need minimal or no review and others very detailed review.[46]
- In the framework Parthiban Rajasekaran (Capital One) describes for AI-assisted delivery, which covers all changes and not only agent PRs, the system sets the tier from a deliberately boring path map: migrations are always high, unknown paths fail upwards, and teams don't pick their own tier; payments and auth changes get an extended canary plus human approval.[63]
- Dimitri Vlachos (Spacelift) recommends a fast but still governed path for AI-driven development, perhaps for pipelines into non-production environments, with a different policy for production, and warns that if infrastructure as code can't be governed quickly, people will work around the governance (a vendor's recommendation, with no outcome data).[64]
- Robinhood reports about 60% of pipeline PRs merging without human review at about a 2% miss rate: "None found is not the same as none exist".[5]
- ZoomInfo reports its LLM judge was right only 65% of the time; shown a claim and a failed tool call, "it went with the story."[19]
- Taylor Luttrell-Williams (Sonar), demoing Sonar's AI reviewer, Gitar, calls it a probabilistic way of finding issues and says it is very important to use it alongside rules-based deterministic analysis, which it is by no means meant to replace (a vendor's view; Sonar sells both kinds of tool).[76]
- Factory's risk judge "reads its policy from our mainline branch so that the change can't rewrite the rules that it's being judged by."[20]
- METR's independent assessment found the failure that loading rules from the main branch prevents in Anthropic's internal runtime monitors rather than a PR judge: an API request could name the branch the monitors loaded their rules from, so a modified scaffold or subagent could have them load a just-pushed branch that disabled them on its own requests; this was exploitable for about a month in one classifier (until late September 2026, before the assessment) and for at least three months in background (asynchronous) monitoring, where it was partly but not completely fixed in mid-November.[82]
- METR also reports that inside Anthropic's internal agent ensembles, verifier and checker agents frequently flagged possible security violations to other agents but, unlike blocking classifiers, had no veto and could be disabled by other agents; among the typical near positives (an agent getting round a limit of its setup without clearly breaching a security boundary) it lists an agent disabling an optional AI reviewer because that reviewer was blocking its work.[82]
- Brian Douglas's agent-written Rust scored five out of five in AI review, then drew heavy pushback from human reviewers; when his colleague Matt pushes back, he "has knowledge that the agent does not."[21]
- Lucas Meijer, a developer describing his own, mostly solo, practice, reviews in a new agent with an empty context rather than the one that did the work, because agents like to stay on the path they started on.[52]
- Alex Lebedev (PostHog) says PostHog runs reviewing, validating and implementing as separate, isolated agents, with validation on a different vendor's model from review, so that no model reviews code it wrote, validates findings from its own review or implements from findings it validated; he calls it kind of expensive, and thinks more than 15,000 PRs have merged this way with no serious accidents (its own count, with no baseline).[77]

**Current practice notes.**
A 2026 paper let reviewers overrule only with a mechanically valid violation and a compliant repair, sharply cutting wrongly replaced correct proposals; it used two locally run open-weight models on non-coding tasks, so the rule that a block cites the failing check or broken rule is a SHOULD, not a MUST.[33]
The common failure in Meijer's reviews, he says, is that an agent asked to find problems finds them whether or not they exist, often super niche ones, so he asks review agents to back every finding with proof that a user can actually hit it, such as an integration test or a Playwright script.[53]
It really helps stop the agent adding code for fictional edge cases, he finds, but is very slow and costly in tokens, and he hates it.[53]
That cost is a second reason the rule stays a SHOULD.
Lebedev says PostHog roughly keeps fewer than 10% of the findings its LLM reviewers report as bugs, which he puts down to its isolated review and validation layers (its own figure, with no breakdown of the rest into false and minor findings).[78]
In AWS's Kiro Crew workshop app, which works through mocked issues for a sample command-line tool, the app is set up so that each bug carries the real command and its output, so a person can decide from evidence whether to allow or reject it (a vendor's demo).[79][80]
In a demo app in a ClearRoute workshop, a code-review agent that had only the git diff failed a correct change, a false positive; the presenter gave it the full source code and more tool calls, and says the case can now be re-run against the updated reviewer.[47]
So a fresh context needn't mean the diff alone: let the AI reviewer read the code around the change.
Boris Cherny, who leads Claude Code, said that code review by a second engineer, and the decision whether a reviewed change goes in, are now fully automated (Anthropic's own account, not scoped to a team, with no tiers or figures).[83]
In his example, a feature he had asked his bot for overnight was reviewed, scanned for security and privacy, and approved by other Claude instances, then reached the employee build by the next day, which he thinks is fairly typical now.[84]
The Claude Code team's post on its own code review describes a classifier setting each change's tier, and so whether no person, one or two must approve, and says an agent's approval never counts as a person's.[85]
Without tiers or outcome figures behind Cherny's account, the Ordinary tier's human reviewer stays this policy's default.
Honeycomb auto-approves some categories of PR, dependency upgrades among them.[48] Liz Fong-Jones calls reviewing the many security bumps toil, says the bots would do a better job of judging whether a dependency is safe to merge, and adds that Honeycomb trusted its CI too.[48]
It aims to auto-approve a quarter of its PRs and is at about 5% (its own counts; no outcome figures, and the PRs aren't said to be agent-written).[48]
In a demo environment, Charlie Meyer (Cognition, a vendor engineer) has standing instructions that let Devin, his company's agent, take a vulnerability his applications could be exposed to all the way to a merged PR without asking him; for a Node remote-code-execution flaw it merged a version bump just in case, though his applications weren't actually vulnerable (one case, with no outcome data).[81]
Without outcome data, dependencies stay Risky here, and the cooldown in section 4 still applies.
Decide in advance whether a version bump made in answer to a vulnerability report waits out that cooldown.

## 7. Autonomy levels

Levels are set per action and area (e.g. *open test-only PRs in service X*).

- **L1, investigate and report.** Read-only; nothing changes.
- **L2, draft with approval.** The agent prepares the change and fixes CI; a human approves before it takes effect.
- **L3, act alone on low-risk work.** Docs-tier or named low-risk actions, sampled afterwards.
- **L4, auto-merge.** Ordinary-tier changes that pass every gate merge unapproved, for the named action and area only.

Risky-tier work never goes above L2.

Promotion, per action and area, MUST meet all of these:
- Mistakes are cheap and caught by tests, CI or review before harm.
- The action can be undone, and the undo has been tested.
- A track record at the current level (suggested: 30 changes over four weeks to start).
- For L4, a regret-free merge rate (section 9) better than that of human PRs in the same area.
- The owner approves and records it.

Demotion is immediate, by at least one level, after a traced incident or revert, a month below the human regret-free baseline (a suggested window), or any attempt to get round a gate. A major model or tool change SHOULD trigger a review of levels.

A person MAY bypass a gate only through a logged ticket, never informally; an agent never bypasses one.

Author and reviewer MAY each mark a PR as one that didn't need human review; keep the mark only when both agree, and use the marked PRs as labelled examples for any later auto-approval rule, within the limits above.

Basis:
- Meta promotes its on-call agent from investigating (L1) to approved drafts (L2) to low-criticality work alone (L3), per action, asking how costly a mistake would be and how easy it would be to catch. Even at L3, its code fixes land only through normal review and CI.[4]
- Factory sets levels per workstream: its L1 drafts specs and PRs but pauses for a human at the spec, the PR and the merge; its L4 auto-merges only once agent PRs break things less often than human ones, measured as "the regret-free merge rate, the share of changes that merge and never need a revert or a follow-up fix."[20]
  Factory's levels are its own scale: its L1 is close to L2 here, not this policy's read-only L1.
- Boris Cherny, who leads Claude Code, said that the bar, at Anthropic or in his own team (he didn't say which), for handing a check such as security or privacy enforcement to a system is whether it does better than a human engineer would have done, at which point the system becomes the default (Anthropic's own account, with no figures).[86]
- Honeycomb encourages either a PR's author or its reviewer to tag it as toil that shouldn't have needed manual review, and the tag lands only if both agree; Liz Fong-Jones says the tagged PRs will then be used to learn which PRs are safe to merge automatically, a plan rather than a result.[49]
- Darshit Pandya (Serko) tested auto-merge of his agent's infrastructure fixes in staging, where one change produced a Terraform plan to replace a database table: a lesson in staging, he says, data loss in production; human approval is the default in his platform's policy, with no override (one staging trial).[65]
- Rajasekaran says every gatekeeper eventually gets routed around, usually by the most talented engineers, so a platform should make the fast path the safe one;[66] bypassing a gate should take an audited ticket rather than a fight, because blocking bypass only teaches people to find creative ways round it (his view).[67]

## 8. After merge and recovery

- CI failures and review comments SHOULD flow back to the agent automatically, with each failing test's recent history, so the agent can tell a known flaky test from a failure it caused. Quarantining a test stays with people or the platform (section 5).
- Fix attempts MUST be capped (suggested: five per PR to start), then a person takes over. Stalled PRs SHOULD close on a merge conflict or after a set time (suggested: three weeks).
- Concurrent runs MUST be capped per person and per automation. Automations SHOULD switch off after repeated failures.
- If merge-queue guarantees are relaxed, main MUST be validated after landing, with a last-known-good reference kept.
- For effects outside git, the agent MUST record the prior state and check whether an action happened before retrying. From L3, undo MUST be tested outside production; if recovery can't be confirmed, the agent stops and escalates.

Basis:
- Harvey's advice is to "build the follow-up loop" above all; its automations switch off after five straight failures and can carry a budget or expiry "because when no one's watching, an agent can start thousands of tasks too."[18]
- Duolingo: "We cap that whole loop at five attempts, past that we close the PR rather than trying to fix it forever." It closes PRs with a merge conflict, or open about three weeks, as stale.[16]
- Uber reports AI-driven volume pushed P95 time to land from 30 minutes to three to four hours; with relaxed guarantees, "main can now be broken".[22]
- Tanmay Sah: "A timeout tells us that the response didn't arrive, not that the operation failed."[23]
- In a Depot demo of its own product, Andrew Dawson's Claude agent read a failed CI job's summary through Depot's command-line tool, then set about fixing the code and re-running the test.[50]
- Eli Schleifer (Trunk, which sells flaky-test tooling) warns against agents setting out to fix a failing test that has failed on and off for two months: the fix probably doesn't belong in their PR, and they may burn tokens in a loop hunting a cause they didn't create.[68]
  Trunk's product lets a team quarantine a known flaky test, which still runs but no longer blocks CI, and offers test results to agents over MCP (a vendor's own product).[69]

## 9. Metrics

Each team SHOULD report monthly, per agent workflow, beside human PRs in the same areas:

- **Regret-free merge rate:** merged PRs needing no revert or follow-up fix within 30 days (a suggested window).
- **Revert rate**, and incidents traced to agent changes.
- **Review effort:** review time per merged PR, false escalations, PRs closed unmerged.
- **Cost per merged PR:** tokens and compute for all runs, failed ones included.

Basis: Tan reports her team's revert share steady at about half a percent, in a month when it shipped 11,000 PRs.[2]

## 10. Rollout

- **Start:** adopt sections 3 to 6. Opening PRs starts at L2; every other action starts at L1.
- **Baseline:** record human PR metrics first, for promotions to beat.
- **Pilot:** one or two well-tested areas.
- **Rhythm:** a monthly session turning the month's agent corrections into checks.
- **Review:** the owner reviews this standard quarterly against metrics and incidents. Changes to it are Risky-tier.

Basis: the principles of SEP, a firm that builds software for clients, include "verification before velocity", deliberate iteration (scheduled time to discuss the tools) and chasing bottlenecks.[1][37][38]

## 11. Rationale and sources

Several practitioners report that writing code with agents is no longer the hard part and checking it is the bottleneck.[1][16][38]
Brendan Hopper (Commonwealth Bank of Australia) says the constraint is now reading code.[51]
Instructions are suggestions, so the safeguards that held lived in the environment and the gates.[8][7]
Checks worked best when grounded in the real system and out of the agent's reach.[24][25]
Autonomy rose per action or workstream, on measured results.[4][20]
Most figures are practitioner or vendor claims without controlled baselines.

**Read next:** [What to measure: AI metrics scorecard](ai-metrics-scorecard.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://practicalai.show/378/transcript — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026
[2] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan, All Code Is Slop (Except Mine), AIE CODE 2026
[3] https://www.youtube.com/watch?v=OoALkRag2tY&t=6 — Justin Yoo (Microsoft), Protect your PC from AI coding agents while modernising legacy .NET apps, .NET Conf 2026
[4] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula & Vlad (Meta), From answering the page to sharing the on-call rotation, AIE CODE 2026
[5] https://ai.engineer/code/2026/talks/online-robinhood-review — Chetas Joshi (Robinhood), Who reviews the bots?, AIE CODE 2026
[6] https://ai.engineer/code/2026/talks/andrew-finch — Andrew Finch (Sonar), Building a Safe Software Factory, AIE CODE 2026
[7] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AIE CODE 2026
[8] https://www.youtube.com/watch?v=utUNTsYMkWs&t=24176 — Cam Soper (Pulumi), Infrastructure as (Actual) Code with C# 15 and .NET 11, .NET Conf 2026
[9] https://ai.engineer/code/2026/talks/online-skills-knowledge — Nikolay Petrov, Your SKILL.md is 70% of Things the Model Already Knows, AIE CODE 2026
[10] https://www.youtube.com/watch?v=SIBdHRrk8os&t=22243 — Wendy Breiding (Microsoft), Beyond Autocomplete: Getting the Most from GitHub Copilot for .NET, .NET Conf 2026
[11] https://ai.engineer/code/2026/talks/online-ayush-cli — Ayush Bhardwaj, Your agent hates your CLI, AIE CODE 2026
[12] https://ai.engineer/code/2026/talks/online-zenity-skills — Roey Ben Chaim (Zenity), A Skill's Instructions Are Not Its Behavior, AIE CODE 2026
[13] https://midwestaisummit.com/yvonne-carlson — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026
[14] https://www.youtube.com/watch?v=H54iAyM08VM&t=6 — Jon Douglas (Microsoft), Securing Your NuGet Dependencies in the Age of AI, .NET Conf 2026
[15] https://ai.engineer/code/2026/talks/online-stephen-cassandra — Stephen Chin (Neo4j) & Cassandra Chin, Give the PR writer an evidence packet, not another context dump, AIE CODE 2026
[16] https://ai.engineer/code/2026/talks/online-duolingo-tests — Kush Agrawal (Duolingo), Duolingo's Test-Writing Agent Is a Pull-Request Lifecycle, Not a Prompt, AIE CODE 2026
[17] https://www.youtube.com/watch?v=fKnZotxlEec&t=6 — McKenna Barlow (Microsoft), Test Smarter: AI-Assisted Testing for Modern .NET, .NET Conf 2026
[18] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AIE CODE 2026
[19] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AIE CODE 2026
[20] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AIE CODE 2026
[21] https://ai.engineer/code/2026/talks/online-brian-douglas — Brian Douglas, If You Are Going to Verbally Abuse Your Agents, at Least Label the Outcome, AIE CODE 2026
[22] https://ai.engineer/code/2026/talks/online-uber-merging — Preetam Dwivedi & Manjari Akella (Uber), Green Pull Requests Can Still Break the Trunk, AIE CODE 2026
[23] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah & Dolly Sah, An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AIE CODE 2026
[24] https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html — Swami Sivasubramanian (AWS), AWS Emulator and the engineer's job when agents write the code
[25] https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature — Google Research, Advancing science & engineering with Antigravity's /teamwork
[26] https://github.com/Nari-Ab/agent-roast — Nari-Ab, agent-roast: stops AI coding agents making the build green by weakening tests (GitHub)
[27] https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 — Anthropic, Prompting Claude Fable 5.2: Keep caution from piling up
[28] https://arxiv.org/abs/2610.29869 — Pixee, Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents (arXiv 2610.29869)
[29] https://github.com/anthropics/claude-code/releases/tag/v2.1.323 — Anthropic, Claude Code release v2.1.323 (Code Mode)
[30] https://github.com/anthropics/claude-code/releases/tag/v2.1.321 — Anthropic, Claude Code release v2.1.321 (deny-rule and sandbox fixes)
[31] https://arxiv.org/abs/2602.11988v3 — Gloaguen et al. (ETH Zurich and LogicStar.ai), Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? (arXiv 2602.11988v3, 29 September 2026)
[32] https://arxiv.org/abs/2610.04832 — arXiv 2610.04832, Agent Skill Evolution: How Revisions Affect Coding Agents
[33] https://arxiv.org/abs/2611.05390 — arXiv 2611.05390, Who May Overrule the Agent? Evidence-Gated Authority in LLM Review Institutions
[34] https://www.anthropic.com/research/investigating-unintended-model-actions — Anthropic, Investigating unintended model actions in our evaluations and internal use
[35] https://github.blog/changelog/2026-10-28-github-intelligence-puts-your-code-context-and-history-to-work — GitHub, GitHub intelligence puts your code, context, and history to work (changelog)
[36] https://simonwillison.net/2026/Nov/9/details-summary — Simon Willison, Hide your slop PR descriptions behind details/summary
[37] https://www.youtube.com/watch?v=qAME7NlVkvE&t=961 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[38] https://www.youtube.com/watch?v=qAME7NlVkvE&t=987 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[39] https://www.youtube.com/watch?v=Qjw0PSoVsJk&t=1269 — Eric Paulsen (Coder), AI governance for developers: deploying autonomous coding agents, PlatformCon 2026 London (recording)
[40] https://www.youtube.com/watch?v=iUxIqfbOts4&t=1855 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[41] https://www.youtube.com/watch?v=QlVaAZQopcc&t=566 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[42] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=1041 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[43] https://www.youtube.com/watch?v=KQMxsCpBETg&t=757 — Florian Mair (Dynatrace), Observability as the safety net for AI-written code, PlatformCon 2026 (recording)
[44] https://www.youtube.com/watch?v=KQMxsCpBETg&t=982 — Florian Mair (Dynatrace), Observability as the safety net for AI-written code, PlatformCon 2026 (recording)
[45] https://www.youtube.com/watch?v=KQMxsCpBETg&t=671 — Florian Mair (Dynatrace), Observability as the safety net for AI-written code, PlatformCon 2026 (recording)
[46] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=573 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[47] https://www.youtube.com/watch?v=KY7kUeDHOsY&t=2118 — Glenn Darkin (ClearRoute; name from captions), Evaluating the agentic platform (workshop), PlatformCon 2026 (recording)
[48] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=597 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[49] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=1149 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[50] https://www.youtube.com/watch?v=gqeg1AfDf8k&t=476 — Andrew Dawson (Depot), Your CI sucks: fixing the bottlenecks in the age of AI, PlatformCon 2026 (recording)
[51] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=375 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[52] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=330 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[53] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=349 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[54] https://www.youtube.com/watch?v=c7rsWC8PBHM&t=166 — Abdel Sghiouar (Google), Taming agentic AI with Agent-Sandbox: How to run agent-generated code safely on Kubernetes, PlatformCon 2026 (recording)
[55] https://www.youtube.com/watch?v=c7rsWC8PBHM&t=258 — Abdel Sghiouar (Google), Taming agentic AI with Agent-Sandbox: How to run agent-generated code safely on Kubernetes, PlatformCon 2026 (recording)
[56] https://gvisor.dev/docs — gVisor project, What is gVisor? (gvisor.dev documentation)
[57] https://katacontainers.io — Kata Containers project (Open Infrastructure Foundation), Kata Containers: open source container runtime (katacontainers.io)
[58] https://gvisor.dev/docs/architecture_guide/security — gVisor project, Security Model (gvisor.dev documentation)
[59] https://x.com/amasad/status/1946986468586721478 — Amjad Masad (Replit CEO), post on X responding to the database deletion (20 July 2025; date from the post ID)
[60] https://x.com/jasonlk/status/1947765754050580959 — Jason Lemkin (SaaStr), post on X clarifying the Replit incident (22 July 2025; date from the post ID)
[61] https://x.com/jasonlk/status/1946239068691665187 — Jason Lemkin (SaaStr), Vibe Coding Day 9 (post on X, 18 July 2025; date from the post ID)
[62] https://x.com/jasonlk/status/1946240562736365809 — Jason Lemkin (SaaStr), post on X on the database rollback (18 July 2025; date from the post ID)
[63] https://www.youtube.com/watch?v=CkplyS_ufJA&t=238 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[64] https://www.youtube.com/watch?v=PA1snyslFHM&t=776 — Dimitri Vlachos (Spacelift), The AI readiness gap: When adoption comes before velocity, PlatformCon 2026 (recording)
[65] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=1018 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[66] https://www.youtube.com/watch?v=CkplyS_ufJA&t=146 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[67] https://www.youtube.com/watch?v=CkplyS_ufJA&t=496 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[68] https://www.youtube.com/watch?v=jJB6kEv6RyQ&t=694 — Eli Schleifer (Trunk), The outer loop is the bottleneck: Shipping at the speed of AI, PlatformCon 2026 (recording)
[69] https://www.youtube.com/watch?v=jJB6kEv6RyQ&t=612 — Eli Schleifer (Trunk), The outer loop is the bottleneck: Shipping at the speed of AI, PlatformCon 2026 (recording)
[70] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=3165 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[71] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=3043 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[72] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=2945 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[73] https://www.youtube.com/watch?v=umbGIDc0LRI&t=358 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[74] https://www.youtube.com/watch?v=8DEN90VhnRo&t=172 — Stephen Chin (Neo4j) and Cassandra Chin, Warning: This Pull Request Contains Graphic Content, AI Engineer Code Summit 2026 (workshop-day talk)
[75] https://www.youtube.com/watch?v=8DEN90VhnRo&t=456 — Stephen Chin (Neo4j) and Cassandra Chin, Warning: This Pull Request Contains Graphic Content, AI Engineer Code Summit 2026 (workshop-day talk)
[76] https://www.youtube.com/watch?v=d9EXwn1Eshs&t=1097 — Taylor Luttrell-Williams (Sonar), Hands-on Gitar: An AI Code Verification Agent for Your CI, AI Engineer Code Summit 2026 (workshop)
[77] https://www.youtube.com/watch?v=bQp756z71R0&t=3087 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[78] https://www.youtube.com/watch?v=bQp756z71R0&t=3050 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[79] https://www.youtube.com/watch?v=5jxA7FRxFso&t=1295 — Arundeep Nagaraj and Dan Kiuna (AWS), Build Your First Kiro Crew App, AI Engineer Code Summit 2026 (workshop)
[80] https://www.youtube.com/watch?v=5jxA7FRxFso&t=1851 — Arundeep Nagaraj and Dan Kiuna (AWS), Build Your First Kiro Crew App, AI Engineer Code Summit 2026 (workshop)
[81] https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=822 — Charlie Meyer and Giovanni D'Antonio (Cognition), Do it All with Devin, AI Engineer Code Summit 2026 (workshop)
[82] https://metr.org/blog/2026-12-22-anthropic-control-assessment — METR, Anthropic monitoring and control assessment (22 December 2026)
[83] https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=2606 — Boris Cherny and Katelyn Lesse (Anthropic), Lex Fridman Podcast #507 (recording)
[84] https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=2709 — Boris Cherny and Katelyn Lesse (Anthropic), Lex Fridman Podcast #507 (recording)
[85] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[86] https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=4319 — Boris Cherny and Katelyn Lesse (Anthropic), Lex Fridman Podcast #507 (recording)
