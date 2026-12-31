---
title: "Software factories"
type: concept
created: 2026-12-16
audience: "Engineers and leads running agents across a team's flow of work"
status: checked
last_checked: 2026-12-23
as_of: "December 2026"
---

# Software factories

> **In one minute**
> - A software factory, in the 2026 sense, is loop engineering run as a standing system: coding agents take work from a ticket, alert or spec, build it, check it and merge it, while people design the line and own its checks.
> - It is an extension of loop engineering, not a stage after it: the earliest use I have found of the factory term predates the earliest dated use of the loop name, and both trace back to the same loop.
> - A factory adds a trigger for each task, a separate environment to build it in, checks the agent cannot edit, merge gates scaled to risk, staged release with rollback, named owners, and findings fed back into rules, checks and skills.
> - The evidence so far shows more output without proportionally more finished work, and nobody credible runs one fully hands-off.
> - Keep people auditing risky changes: the factory runs dim, not dark.

*Reading time: about 15 minutes · Best for: engineers and leads running agents across a team's whole flow of work*

## What it is

In the sense this page covers, a software factory is a standing system in which coding agents take work from a ticket, alert or spec, build the change, check it and merge it, while people design the line and own its checks instead of writing or reviewing every change.
StrongDM's AI team, whose factory this page returns to below, defines its own as "non-interactive development where specs + scenarios drive agents that write code, run harnesses, and converge without human review".[1]
Luke Alvoeiro of Factory, a vendor of coding agents, describes what its customers build in the same terms: "a system that runs 24/7 and builds software under the company's control", a loop that "takes in signals from wherever information is already available, turns them into changes, validates them".[2]
Dex Horthy (Factory) points out that the line itself is not new: the pre-AI software factory already had a tracker, tests, CI, review and rollouts, and making it agentic is replacing "someone builds the thing" with "an agent builds the thing".[3]

The name is far older than the idea, and readers may meet older meanings of it.
R. W. Bemer proposed a "machine-controlled production environment, or software factory" in a 1968 working paper, in which "Program construction, checkout and usage are done entirely within this environment";[4] Michael Cusumano (MIT) credits him with the industry's first working definition of one.[5]
The Japanese software factories are the best-known older meaning: Cusumano reports that Hitachi, founding its Software Works in 1969, was the first company in the world to apply the term factory to an actual software facility,[5] and that factory-like approaches emphasise standard methods and tools, systematic reuse, division of labour and disciplined quality control.[5]
Microsoft's 2004 *Software Factories* meant a toolchain, not a team: "a development environment configured to support the rapid development of a specific type of application".[6]
In US defence, a software factory is a pipeline platform: the Department of Defense's reference design defines it as "a software assembly plant that contains multiple pipelines" producing deployable artefacts "with minimal human intervention",[7] and the Air Force built Kessel Run as one in 2017.[8]
This page is about the AI sense above.

## When it arrived

The AI sense has a short, dated history, and the dates matter for how it fits with loop engineering.

Luke PM's post "The Software Factory" (24 December 2024) is the earliest use of the term for AI agents that I have found: "a futuristic development environment where AI agents work together in teams to produce complex software solutions".[9]
The loop underneath is older than the loop-engineering name, which this section dates below: Geoffrey Huntley published his "Ralph Wiggum" technique in July 2025 — "Ralph is a technique. In its purest form, Ralph is a Bash loop."[10]
Steve Yegge launched Gas Town on 1 January 2026 and called it "an industrialized coding factory" that could run "20–30 at once, productively, on a sustained basis";[11] he has since said that at the time he called it an orchestrator, not a software factory.[12]
On 17 January 2026 Huntley described his Loom project as infrastructure for evolutionary software, "also known as a software factory".[13]
Dan Shapiro's ladder of five levels (23 January 2026) named its top level "dark" after the Fanuc dark factory, "a place where humans are neither needed nor welcome";[14] he described level 5 as "a black box that turns specs into software", known to him only in small teams of fewer than five people.[14]
StrongDM's team published its factory rules in February 2026: code "must not be written by humans" and "must not be reviewed by humans".[1]
The name for the loops arrived later, in June 2026: Addy Osmani's post of 7 June is the earliest dated use of "loop engineering" found.[15] [Loop engineering](loop-engineering.md) tells that arrival in full.
Gergely Orosz named "software factory" his software engineering phrase of the year in December 2026 — "a term I'd hardly ever heard until this year, but since the summer it has seemingly been getting everywhere"[17] — and wrote that the dark factory concept started gaining traction from the middle of 2026.[17]

## Loops scaled up, not a later stage

I treat the factory as loop engineering scaled up, not as a stage after it: the same loops, run as a standing system across a team's whole flow of work rather than around one agent or one task.
[Loop engineering](loop-engineering.md) designs the loops that start, check and improve an agent's runs; a factory wires them into a line that is always on.
The dates above back that ordering: the earliest use of the factory term that I have found predates the earliest dated use of the loop name,[9][15] and Lulla et al. trace the loops back to Huntley's Ralph technique.[16]
Orosz takes the factory side back there too, writing that "the idea of "AI agents building software by themselves" started with Ralph loops".[17]
In my reading, what a factory adds over loops alone is what makes it a line rather than a habit: work starts from a ticket, alert or spec instead of a person's prompt; each task runs in its own environment; the checks sit outside the agent's reach; the merge gate scales to the risk of the change; release is staged, with rollback close at hand; each workstream has a named owner; and review findings are turned into rules, checks and skills — the knowledge loop.
The rules and skills are [context engineering's](context-engineering.md) to write and version; whether to build one at all is the [decision memo's](../6-lead/should-we-build-a-software-factory.md) question, and this page answers only the what and the how.

## How one is built

Published factory designs share a set of parts, whatever their owners call the whole thing.
StrongDM's own principles page reduces its factory to "Seed → Validation harness → Feedback loop", with the loop running "until the holdout scenarios pass (and stay passing)".[18]

The diagram shows one trip along the line — the loop engineering layer of [the big picture](the-big-picture.md), the part that runs the agent, stood up as a factory: a ticket, alert or spec starts the work, the agent builds the change in its own sandbox, checks it cannot edit judge the change, a gate scaled to risk decides the merge, release is staged with rollback close at hand, and review findings feed the knowledge loop back into the rules and skills the agent works from.

```mermaid
flowchart TD
    T["A ticket, alert<br/>or spec starts<br/>the work"]
    S["Rules and skills<br/>the agent<br/>works from"]
    A["The agent builds<br/>the change in<br/>its own sandbox"]
    C["Checks the agent<br/>cannot edit<br/>judge the change"]
    G["A gate scaled<br/>to risk decides<br/>the merge"]
    R["Release is<br/>staged, with<br/>rollback close<br/>at hand"]
    F["Review findings<br/>feed the<br/>knowledge loop"]
    T --> A
    S --> A
    A --> C
    C --> G
    G --> R
    C --> F
    F --> S
```

**Start work from a trigger.** Stripe says a typical run of its minion agents "starts in a Slack message and ends in a pull request which passes CI and is ready for human review, with no interaction in between".[19]
OpenAI's Symphony turns a project board such as Linear into "a control plane for coding agents. Every open task gets an agent";[20] Cognition's automation fires "when anyone adds the Bug label to a ticket";[21] Horthy calls what starts work "forward pressure", asking whether a team can take all of its feature requests and "route them straight to our factory".[3]
Arundeep Nagaraj (AWS) says the Kiro Crew team runs its own repo's issues through labelled stages: each lands in *needs triage*, any that needs a person goes to one, and Kiro Crew works the rest autonomously (the vendor's account of its own product).[47]

**Give each task its own environment.** Stripe's minions run on devboxes "isolated from production resources and the internet, so we can run minions on devboxes without human permission checks";[19] Ramp runs each session of its background agent in "a sandboxed VM on Modal with everything an engineer would have locally";[22] Symphony's spec guarantees "that an agent is running in its own workspace" for every open task.[20]

**Put the checks outside the agent's reach.** StrongDM judges its agents' work with scenarios, "often stored outside the codebase", like a holdout set in model training, because "A test, stored in the codebase, can be lazily rewritten to match the code";[1] Spotify's verifiers are "not exposed directly to the agent";[23] Factory's risk judge "reads its policy from our mainline branch so that the change can't rewrite the rules that it's being judged by".[2]

**Scale the merge gate to the risk of the change.** Anthropic's Claude Code team: "A classifier reads the change and picks its risk tier", which sets how many people must approve, and "Some paths always need a person";[24] an agent's approval "never counts as a person's".[24]
Alex Lebedev (PostHog) says an approval agent there approves simple enough pull requests whose author has a good history in that part of the codebase; what PostHog stopped, at the prompt and sandbox level, was only the path with no person in it at all (the company's own account).[48]
Factory's workstreams pause for human review at the spec, the pull request and the merge at L1, and auto-merge everything by default at L4, with the owner setting the level;[2] the bar for L4 is that "AI written changes break things less often than human ones and you can actually measure that".[2]
AWS's fixers send their fixes "through a merge gate (build, review, security, fidelity)", without which "we wouldn't trust what our agents are building".[25]
Stripe reports that over a thousand pull requests merged each week are completely minion-produced — human-reviewed, but containing no human-written code (its own count).[19]
Eli Schleifer of Trunk, which sells a merge queue, explains why one sits between opened pull requests and main: two pull requests can each pass CI and still break main when both land, as when one renames a function the other still calls.[41]
Trunk's queue tests each pull request together with the ones ahead of it that it depends on and runs ones that don't interact in parallel lanes, and he ties the need to the volume of pull requests that agentic engineering brings (the vendor's account of its own product).[42]

**Stage the release, and keep rollback close.** The Claude Code team ships new behaviour "behind a flag to Anthropic employees first", with public releases on the `latest` channel and `stable` trailing it;[24] it admits it does not "yet have circuit breakers that tighten approval when those numbers move".[24]
Parthiban Rajasekaran (Capital One) describes the [canary](../1-understand/ai-glossary.md) gate he built for releases: traffic moves through 10, 25, 50 and 100% with a bake at each step, and a sustained breach at any stage sends it back to the stable build with no person involved.[43]
Its thresholds are relative to the stable release, passing under one and a half times its baseline and rolling back at twice it,[44] and his first version aborted a healthy release in the night because a stable release with no errors made the ratio infinite, fixed by flooring the baseline at half a percent (his account, with no before-and-after figures).[45]
He advises bringing such gates in on one journey first and running them in observe-only mode for about four weeks, recording what would have fired and tuning before anything enforces (his advice, with no results).[46]
I recommend bringing in every new gate on the line the same way, merge gates included: observe-only first, tuned on what it would have blocked, as the [agent PR policy](../5-run/agent-pr-policy.md) already asks of AI reviewers in section 6.

**Name an owner.** The Claude Code team's rule: "Whoever prompted the change is on the hook for it", with a weekly on-call rotation and incident reviews asking "which layer should have caught the issue".[24]
8090's five tests for a factory end with "someone is accountable for the finished product", and its question for every factory: "when the system breaks in production, who takes the call?"[26]
Ramp opens its agent's pull requests with the requesting user's token rather than as the app, because the app route "would allow for any user to approve their own changes".[22]

**Close the knowledge loop.** The Claude Code team: "When the automated reviewer keeps flagging the same thing, we fix it at the source: in the skill, with a lint rule, or with updates to instructional files"; when a review misses something, the fix goes "into a CLAUDE.md, a skill or a new check".[24]
OpenAI's harness engineering team captures review comments, refactoring pull requests and user-facing bugs as documentation or tooling, and "When documentation falls short, we promote the rule into code".[27]
Factory runs an agent that weekly "minds the review comments", pulls out the ones authors acted on, and turns them into review guidelines.[2]
Nima Karimipour of Sonar, in a sponsored talk in November 2026 (the vendor's own view, its figures unaudited), describes the same loop as a system: every agent run "starts fresh", with no memory of the feedback developers gave before, so the feedback has to be captured as knowledge;[28] a developer committing a fix that resolves a finding is "the strongest signal that we can get from the system that this information is still relevant", while an entry no agent finds useful "should over time decay from the system".[29][30]
Lebedev says that without memory, agents just spend too much money repeating the same errors, and that PostHog keeps its agents' memory mostly in plain markdown files in long-lived sandboxes (the company's own account).[49][50]

## What the evidence says

The measured picture is narrower than the demos.

**Output rises; finished work lags.** Fiona Chen and James Stratton of Harvard, in an independent observational study of engineering-analytics data from an analytics platform (Jellyfish) — 445 million work events for 720,542 workers at 655 firms, January 2021 to August 2026 — estimate that 12 months after adopting coding agents, firms saw "44.0% for lines of code" and "35.7% for pull requests opened", while issues resolved rose only 13.7%, a borderline-significant effect, and time from a pull request's review submission to its merge increased 56.1%.[31]
A study of a company whose CTO mandated doubling merged pull requests per engineer found the 2× target reached "only in the tenth month", with each reviewer handling about twice as many pull requests and the human review that remained "increasingly approval without comment".[32]

**Adoption is wide; factories are rare.** Jellyfish's own data, reported by the trade press in October 2026, show AI agents opened or committed code to 27.7% of pull requests at the median company in September 2026, up from about 2% in January, while factory-opened pull requests "rounded to 0.0% even at the 90th-percentile company"; the median share of merged pull requests approved on AI review alone was 0.5% (the vendor's data, reported by the press).[33]
Gartner's September 2026 report calls software factories the "North Star" delivery system for agentic software engineering; that report is paywalled, and its definition reaches this page only through a summary by a vendor named in it: "maximum safe flow from intent to validated outcome, with human judgment applied only where it adds most value".[39]

**Nobody credible runs fully hands-off.** Orosz subtitled his December piece: "The term "software factory" is getting very popular – even though nobody's building fully autonomous "factories"."[17]
"Credible" is my word, and it rules one claim out: Yegge's own project page, as of December 2026, calls Gas Town, open-sourced on 1 January 2026, "the first-ever software factory, a "Dark Factory" where agents work together autonomously in the background" — his own retrospective label.[40]
Supervision costs people: Yegge, running about 50 agents, says "the more agents I deploy, the more humans I need".[12]
METR's randomised study found experienced open-source developers took 19% longer on real issues when allowed AI tools (an independent randomised trial).[34]
A preprint from the Technical University of Liberec that instrumented a label-triggered issue-to-merge pipeline for 151 days on one small application found 67.9% of merged agent-authored requests needed no human commit, but review cost 0.94 to 1.6 times implementation once the cost of reviewing human-authored work is removed (an independent preprint, one small application).[35]

**Finch's line: dim, not dark.** Andrew Finch of Sonar, who argues for automating review, likes to say "the factory runs dim, not dark", with people auditing risky code and handling rollbacks and incidents.[36]

## Counter-view

Yegge, who says he invented them, wrote in December 2026: "My main takeaway, after inventing software factories, is that they are temporary. They are strong scaffolding for weak models."[37]
Justin McCarthy, StrongDM's co-founder and CTO, whose factory rules this page cites, opened a November 2026 talk with "the time for me to say, please stop building software factories" — tongue in cheek, he said, but serious that teams should stop "subjecting your ideas and your ambitions and your goals to a factory process".[38]

## Where it shows up in this handbook

- [Should we aim for a fully automated software factory?](../6-lead/should-we-build-a-software-factory.md): the decision memo, which answers *should we*; this page answers *what it is and how it is built*.
- [Loop engineering](loop-engineering.md): the loops a factory runs as a standing system.
- [Agent PR policy](../5-run/agent-pr-policy.md), section 6: review by risk tier — the merge gate this page describes.
- [Running AI in production](../5-run/ai-in-production-runbook.md), section 8: the verification loops around a live system, including after each release.
- [Context engineering](context-engineering.md): the rules and skills the knowledge loop turns findings into.
- [Review fatigue](review-fatigue.md): why the people auditing a factory's changes can stop catching problems as its output grows.

**Read next:** [Domain knowledge for coding agents](domain-knowledge-for-agents.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://factory.strongdm.ai — StrongDM AI team, Software Factories and the Agentic Moment
[2] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AI Engineer Code Summit 2026
[3] https://ai.engineer/code/2026/talks/dexter-horthy — Dex Horthy (Factory), A software factory needs pressure in both directions, AI Engineer Code Summit 2026
[4] http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF — R. W. Bemer, Machine-controlled production environment (working paper, NATO Software Engineering Conference report, 1968)
[5] http://gregorystrachta.com/resources/Touchstones/swp-3268-23661042.pdf — Michael Cusumano, The Software Factory: an entry for the Encyclopedia of Software Engineering (MIT Sloan working paper, draft of 29 March 1991)
[6] https://learn.microsoft.com/en-us/previous-versions/aa480032%28v=msdn.10%29 — Jack Greenfield (Microsoft), The Case for Software Factories (July 2004)
[7] https://web.archive.org/web/20260206014452/https://dodcio.defense.gov/Portals/0/Documents/DoD%20Enterprise%20DevSecOps%20Reference%20Design%20v1.0_Public%20Release.pdf — US Department of Defense, DoD Enterprise DevSecOps Reference Design v1.0 (12 August 2019)
[8] https://www.airandspaceforces.com/air-force-kessel-run-q-and-a — Air & Space Forces Magazine, Q&A: No Longer a Software Factory, What’s Next for Kessel Run?
[9] https://lukepm.com/blog/the-software-factory — Luke PM, The Software Factory (24 December 2024)
[10] https://ghuntley.com/ralph — Geoffrey Huntley, Ralph Wiggum as a ‘software engineer’ (14 July 2025)
[11] https://web.archive.org/web/20261207162841/https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04 — Steve Yegge, Welcome to Gas Town (Medium, 1 January 2026)
[12] https://ai.engineer/code/2026/talks/steve-yegge — Steve Yegge (independent), Software Factories: Escape from Trash Mountain, AI Engineer Code Summit 2026
[13] https://ghuntley.com/loop — Geoffrey Huntley, Everything is a Ralph loop (Loom, 17 January 2026)
[14] https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory — Dan Shapiro, The Five Levels: from Spicy Autocomplete to the Software Factory (23 January 2026)
[15] https://addyosmani.com/blog/loop-engineering — Addy Osmani, Loop Engineering (7 June 2026)
[16] https://arxiv.org/html/2608.21884v3 — Lulla et al., Loop Engineering: Building Blocks, Adoption, and Impact (arXiv 2608.21884v3)
[17] https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory — Gergely Orosz, What’s a ‘software factory’ anyway? (The Pragmatic Engineer, 8 December 2026)
[18] https://factory.strongdm.ai/principles — StrongDM, The Principles (StrongDM Software Factory)
[19] https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents — Stripe, Minions: Stripe’s one-shot, end-to-end coding agents
[20] https://openai.com/index/open-source-codex-orchestration-symphony — OpenAI, An open-source spec for Codex orchestration: Symphony
[21] https://cognition.com/blog/how-cognition-uses-devin-to-build-devin — Cognition, How Cognition uses Devin to build Devin
[22] https://builders.ramp.com/post/why-we-built-our-background-agent — Ramp, Why we built our own background agent (Inspect)
[23] https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3 — Spotify, Background coding agents: predictable results through strong feedback loops (Honk, part 3)
[24] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[25] https://www.aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator — Matthew Goldberg (AWS), How autonomous AI agents built the AWS Emulator
[26] https://8090.ai/blog/what-is-software-factory- — 8090, What Is a Software Factory?
[27] https://openai.com/index/harness-engineering — OpenAI, Harness engineering: leveraging Codex in an agent-first world
[28] https://www.youtube.com/watch?v=n-oer5Cg184&t=981s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[29] https://www.youtube.com/watch?v=n-oer5Cg184&t=1784s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[30] https://www.youtube.com/watch?v=n-oer5Cg184&t=1857s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[31] https://fion.ac/jellyfish.pdf — Fiona Chen & James Stratton (Harvard), Artificial Intelligence in the Firm: Bottlenecks in Software Production (current version, 19 November 2026)
[32] https://arxiv.org/html/2607.01904v4 — He et al., AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise ‘2×’ Mandate (arXiv 2607.01904v4)
[33] https://web.archive.org/web/20261030194620/https://www.rdworldonline.com/jellyfish-claude-code-bills-hit-252-a-month-per-developer-as-software-factories-automate-code-production-among-early-adopters — R&D World, Software factories: AI agents write code, people ship it (reporting Jellyfish’s AI Engineering Trends data, October 2026)
[34] https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study — METR, Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity (10 July 2025)
[35] https://arxiv.org/html/2612.01448v1 — Chumchal et al. (Technical University of Liberec), Measuring an Autonomous Issue-to-Merge Pipeline in Production: Cost, Autonomy, and What the Instrumentation Missed (arXiv 2612.01448v1)
[36] https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=12186s — Andrew Finch (Sonar), Building a Safe Software Factory (AI Engineer Code Summit 2026, Day 1 recording)
[37] https://x.com/steve_yegge/status/2127977854944288923 — Steve Yegge, post on X on software factories being temporary (2 December 2026 UTC; 1 December in US time zones)
[38] https://ai.engineer/code/2026/talks/justin-mccarthy — Justin McCarthy (Diffusion), Brownfield factories keep the promises you already made, AI Engineer Code Summit 2026
[39] https://overcut.ai/blog/gartner-innovation-insight-ai-software-factories — Overcut, Gartner’s Innovation Insight: AI Software Factories (summary by a vendor named in the report)
[40] https://yegge.ai/gastown — Steve Yegge, Gas Town project page (as of December 2026)
[41] https://www.youtube.com/watch?v=jJB6kEv6RyQ&t=748 — Eli Schleifer (Trunk), The outer loop is the bottleneck: Shipping at the speed of AI, PlatformCon 2026 (recording)
[42] https://www.youtube.com/watch?v=jJB6kEv6RyQ&t=801 — Eli Schleifer (Trunk), The outer loop is the bottleneck: Shipping at the speed of AI, PlatformCon 2026 (recording)
[43] https://www.youtube.com/watch?v=CkplyS_ufJA&t=384 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[44] https://www.youtube.com/watch?v=CkplyS_ufJA&t=339 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[45] https://www.youtube.com/watch?v=CkplyS_ufJA&t=427 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[46] https://www.youtube.com/watch?v=CkplyS_ufJA&t=630 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[47] https://www.youtube.com/watch?v=5jxA7FRxFso&t=430 — Arundeep Nagaraj and Dan Kiuna (AWS), Build Your First Kiro Crew App, AI Engineer Code Summit 2026 (workshop)
[48] https://www.youtube.com/watch?v=bQp756z71R0&t=2675 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[49] https://www.youtube.com/watch?v=bQp756z71R0&t=2592 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[50] https://www.youtube.com/watch?v=bQp756z71R0&t=3162 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
