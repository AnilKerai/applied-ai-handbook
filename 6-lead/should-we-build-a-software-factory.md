---
title: "Should we aim for a fully automated software factory?"
type: memo
created: 2026-11-14
audience: senior leadership and engineering leads
status: checked
last_checked: 2026-12-23
as_of: "November 2026"
---

# Should we aim for a fully automated software factory?

> **In one minute**
> - A fully automated software factory (AI agents building and shipping code with nobody involved) should not be a goal in itself.
> - Choose how much to automate team by team, according to each team's constraints, not one target for everyone.
> - Make every change checkable by machine, and fix checking and review before giving agents more freedom.
> - Let agents earn freedom one kind of action at a time, based on a measured track record.
> - Point early automation at existing products, such as small bug fixes, and keep new-product discovery led by people.

*Reading time: about 10 minutes · Best for: leaders*

## Question

Demos of *dark factories*, where agents write, review, test and ship code with nobody involved, raise an obvious question for leadership.[1][20] Should that be our goal, and how fast should we move towards it?
What a factory is, and how one is built, is the [Engineer section's subject](../3-engineer/software-factories.md); this memo stays on the should-we.

## Short answer

No: a fully automated factory should not be a goal in itself. The evidence says to match agent autonomy to our constraints, and to let each kind of action earn more autonomy from a measured track record.[1][21][3]
Even Andrew Finch (Sonar), who argues for automating review, keeps people auditing risky code, reviewing architecture and engineering the factory itself: the factory "runs dim, not dark".[4]

## Recommendation

1. **Choose a mode per team, not one target for the whole organisation.** A mode is how a team works with agents, from each developer working with their own agent up to a fully automated factory.
   Score each team against the six constraints below; regulated or safety-critical work will stay closer to individual, human-checked use.
2. **Fix verification and review before adding autonomy.** Make every change checkable by machine, with tests that predate the work and that agents can't edit. Turn repeated agent corrections into lint rules or tests, and gate merges on recorded evidence.
3. **Grant autonomy per kind of action, on a ladder.** Agents investigate and report (L1), then draft changes for approval (L2), then act alone on low-risk work (L3), and only then auto-merge (L4). Promote an action when its mistakes are cheap and caught early, and a track record backs it; allow auto-merge only once its regret-free merge rate (changes that never need a revert or follow-up fix) beats our engineers'.
4. **Point early factory-style automation at brownfield work.** Good first targets are flaky tests and small bug fixes on products we already run. Agents can draft dependency updates too, but the [agent PR policy](../5-run/agent-pr-policy.md) makes those Risky-tier: two human reviewers, and never beyond drafting for a person to approve (L2). Keep new-product discovery human-led.
5. **Budget for people and tokens, not just licences.** Name an owner for each automated workstream, keep humans on architecture and high-risk review, and review token spend monthly.

## Options considered

- **Aim for a dark factory now.** In my view, this has the highest potential throughput. But it needs a generous token budget, written-down domain knowledge and automated verification; without them AI amplifies whatever is weak today.[1][22][23]
- **Keep agents as individual assistants, with humans reading every line.** Lowest risk and least disruption, but Doug Clauson reports that Amazon teams bolting AI onto an unchanged process saw 10–20% gains, and a person acting as the agent's feedback loop becomes the bottleneck.[6]
- **Match autonomy to constraints and earn it per action (my recommendation).** Slower headline gains and up-front investment in measurement and verification, but gains are kept and risk stays in proportion to the work.

## What the evidence says

- **Fit beats maximum autonomy.** SEP, a firm that builds software for clients, commonly finds its teams working in four modes, spread along a scale of agent autonomy from individual agentic coding to a dark factory, and allows that there may be more or fewer (Chris Shinkle and Andrew Dunlap).[1][24]
  Shinkle sums up three recent studies as "AI is not gonna fix your team. It amplifies what's already there."[1][23]
  Nathen Harvey (DORA) summarises DORA's 2025 report as AI acting mainly as an amplifier: without a strong organisational foundation, its local productivity gains are often lost downstream.[19]
  DORA's earlier estimate, in a report building on its 2024 research, was that each 25% rise in AI adoption went with a small but likely negative effect on delivery throughput (an estimated 1.5% fall) and a larger one on delivery stability (an estimated 7.2% fall), contrary to its own expectations; these are model estimates from survey data.[29]
  Google Cloud's DORA 2025 report, from a global survey of 4,867 respondents run from 13 June to 21 July 2025, finds that "AI's relationship with software delivery throughput has turned from negative to positive", while AI adoption still goes with more delivery instability; it calls these results comparisons rather than effects, and gives no size in percent.[42]
  Six constraints set a team's mode: token budget, organisational readiness, goal definition, domain knowledge, verifiability and code oversight.[1][25]
  A two-day prototype stalled on the way to production because tokens ran out, knowledge sat in people's heads, and with millions of input parameters there was no good way to verify every output at scale.[1][26]
  Dunlap's own building-components team chose to stop part-way ("Buildings don't fall down"), while a team rebuilding a credit union's mobile banking app, with no token limit, reported a "six x reduction of effort".[1][27][28]
- **Practitioners credit the foundations too.** Liz Fong-Jones (Honeycomb) also says AI amplifies existing practices, and credits the feature flags, high-quality observability and very fast CI already in place at Honeycomb and Intercom for letting them adopt it safely (Honeycomb sells observability).[30][31] Kouros Aliabadi (ClearRoute, a platform-engineering consultancy) calls AI an amplifier, not an accelerator: with self-service and a safe pipeline teams push more through, while a brittle, manual route to production just compounds the issue.[32][33] He calls platform-engineering maturity a great marker for the potential success of coding agents, not necessarily the maturity of the applications or the team's skill.[33] Darshit Pandya (Serko) says agents don't replace an organisation's socio-technical foundations but depend on them: without identity, policy, context, ownership and trusted signals, they only automate ambiguity faster (his view, with no case behind it).[46] Alex Madden (Trading Technologies) says embedding more testing, security and compliance in its pipelines, with test and deployment automation, let the firm go faster with greater uptime and improved security (its own account, without figures).[34]
- **Autonomy is earned per action.** Meta's on-call agent climbs from investigating and reporting, to drafting fixes that ship only with approval, to clearing low-criticality work alone. Promotion turns on what a mistake would cost and how easily it would be caught ([How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md)).[3] Factory's workstreams run from L1, which pauses for a human at the spec, the PR and the merge, to L4 auto-merge, reached only when agent PRs break things less often than human ones, measured as "the regret-free merge rate".[2]
  These are Factory's own levels: in my reading, its L1 is close to L2 on the ladder in recommendation 3, since it already drafts work for a person to approve.
  Darshit Pandya (Serko) tested auto-merge of his agent's infrastructure fixes in staging, where one change produced a plan to replace a database table, so he makes human approval the default in his platform's policy, with no override (one staging trial).[43]
- **Review moves; it doesn't vanish.** Andrew Finch argues that once coding is automated the bottleneck moves to review, so the merge gate should judge recorded evidence against criteria the team writes down, letting low-risk PRs be auto-approved.[4] Lydia Hallie says her Anthropic team tiers human review by risk: no person for docs or copy, perhaps one reviewer for ordinary changes, and maybe two for risky ones.[5] Patrick Debois (Tessl, a vendor) advises understanding each change's risk, not only reducing the chance it goes wrong: risk can be easy to read from the path touched (a docs folder against authentication) and the code owners, though he says a developer may sometimes find the business risk hard to judge; canary releases and rollback limit the impact; and a high-risk change still needs a person (his advice, not a report of Tessl's own gates).[47] Kiro's team uses six specialised agent reviewers and says "we've stopped reviewing code a long time ago", but people own the review record and fix the process.[6]
- **Unattended automation multiplies slop.** Dexter Horthy describes a factory as the existing delivery pipeline with an agent doing the build, plus forward pressure (what starts work) and back pressure (agent review and testing, CI, linters) that improves quality without humans.[7] Lauren Tan: "if your inner coding loop produces slop, then automating that loop just produces more slop".[8] Jarred Sumner picked work he could check against test suites that predate it, and warns that once a project means rewriting its tests, you can no longer trust them.[9]
- **Start with brownfield.** Justin McCarthy advises against pushing uncertain greenfield ideas through a factory. Point it at existing products instead, and write their *promises* (features, performance, cost, security) as loops that agents keep continuously.[10]
  Derry Bradley (CircleCI) calls finding and fixing flaky tests the most useful job he has seen so far for CircleCI's agent: in his demo it works through test history and failure logs on a schedule, runs pipelines to check a fix several times and opens a pull request,[44] which a person reviews and merges (a vendor's demo on its own demo app).[45]
  Alex Lebedev (PostHog) describes an agent that checks PostHog's own CI: it found a test failing every couple of days because a date-time wasn't frozen, froze it and opened a pull request (the company's own anecdote; he doesn't say who reviewed or merged it).[48]
- **One team rebuilt around its agent.** Cognition runs its lifecycle on its own agent by default, escalating to people for judgement, after rebuilding its infrastructure and team shape. It reports merged PRs up 40x in about a year while headcount grew 2.7x.[11]
- **People remain the limit.** Steve Yegge, running about 50 agents, found the more agents he deployed, the more humans he needed, and that after he yelled at his factory, its agents piled on so many rules that "nothing ever happened"; the [Software factories](../3-engineer/software-factories.md) page quotes his line in full.[12] Brendan Hopper, in an agent colony he runs as personal research,[35] saw agents stop the whole colony whenever one found an API key and reported a security incident; they added a rule making them state, for any reported incident, the risk of not acting as well as of acting, and he doesn't say whether it helped.[36] Armin Ronacher: "human attention is for me at least the limiting factor".[13]

### Newer evidence

- **Independent data tempers the throughput claims.** A Harvard study, an independent analysis of Jellyfish's customer data from 655 firms (revised November 2026), found coding agents raised output (44.0% more lines of code, an estimate the paper calls marginally insignificant, and 35.7% more pull requests) but resolved issues by only 13.7%, a borderline-significant rise, while time from review submission to merge rose 56.1%.[14] In my reading, this supports SEP and Finch on review as the bottleneck, and contradicts any claim that Cognition's or Kiro's figures are typical: on average, the extra code has not turned into proportional gains in shipped software. The data is observational and ends in August 2026.[14]
- **Vendors' and one company's own counts.** Jellyfish's own analysis of its customers' telemetry, the same vendor's data and so no independent confirmation of the study above, associates going from almost no frequent AI users to all engineers using AI regularly with between two and three times the pull requests per engineer, but only 27% more epics completed per 100 engineers.[37][38] DX reports a median rise of about 7.76% (mean 13.1%) in its weighted measure of PR throughput over the 16 months to February 2026, with the best organisation in its study at 70% and nobody near 5x or 10x (a vendor figure; the talk describes no comparison group).[39] Liz Fong-Jones reports the code changes Honeycomb ships up about two to three times, not tenfold, which she doesn't think organisations can realistically expect (its own counts, with no controlled baseline).[40] In my reading, these also argue against treating Cognition's or Kiro's figures as typical, though none measures shipped value.
- **Risk-tiered review is now documented practice.** Anthropic's Claude Code team moves most reading to machines and uses a risk classifier to set how many people must approve (none, one or two). It reports merged PRs more than doubling from June to September while the revert share fell by over 40%, but admits it has no automatic brake yet that tightens approval when reverts rise.[15] These are vendor figures, from a team with unusual tooling.
- **Autonomous agents lean on checks they can't edit.** AWS's agents build its emulator against fidelity tests first corrected until real AWS passes them, behind security-agent merge gates and deterministic checks that stop agents touching code they shouldn't. Swami Sivasubramanian reports a Kiro agent rebuilding a replication engine far faster once it had a spec and a test environment to check its results against (AWS's account; the details are in [Working with coding agents](../4-build/working-with-coding-agents.md#2-before-you-start-decide-how-it-will-be-checked)).[16] DeepMind had Lean check every agent proof about Signal's protocol code, while the agents flagged about 1% of the codebase for human review, and Google's /teamwork filters parallel attempts through falsifiers such as unmodified test suites (both their own claims).[17][18]
  In my reading, all three cases, AWS's, DeepMind's and Google's, support Sumner and Tan.

## Risks and what would change this advice

- **Moving too slowly.** Rivals with fewer constraints may gain speed, so we should revisit each team's mode quarterly; budget and sponsorship are ours to change. A presenter from one vendor, Jellyfish, says he has seen some companies go from about 10% to 80% auto-merged PRs in under two months by rebuilding their processes around AI, naming no companies and giving no quality outcomes.[41]
- **False confidence.** Most figures above are the companies' own claims, without controlled baselines. Our own revert, incident and regret-free merge data should outweigh them.
- **What would change it.** If a team's agent changes break things less often than human ones on our own metrics for a sustained period, with verification automated end to end, its low-risk work can get wider autonomy. Rising reverts or incidents should move an action back down a rung.

**Read next:** [Can AI replace our people?](can-ai-replace-our-people.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://practicalai.show/378/transcript — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[2] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AI Engineer Code Summit 2026
[3] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula and Vlad (Meta), From answering the page to sharing the on-call rotation, AI Engineer Code Summit 2026
[4] https://ai.engineer/code/2026/talks/andrew-finch — Andrew Finch (Sonar), Building a Safe Software Factory, AI Engineer Code Summit 2026
[5] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AI Engineer Code Summit 2026
[6] https://ai.engineer/code/2026/talks/doug-clauson — Doug Clauson (AWS, Kiro), Ship More as a Team of One with Kiro Crew, AI Engineer Code Summit 2026
[7] https://ai.engineer/code/2026/talks/dexter-horthy — Dexter Horthy (Factory), A software factory needs pressure in both directions, AI Engineer Code Summit 2026
[8] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit 2026
[9] https://ai.engineer/code/2026/talks/jarred-sumner — Jarred Sumner (Anthropic), Choose the project you can verify, AI Engineer Code Summit 2026
[10] https://ai.engineer/code/2026/talks/justin-mccarthy — Justin McCarthy (Diffusion), Brownfield factories keep the promises you already made, AI Engineer Code Summit 2026
[11] https://ai.engineer/code/2026/talks/walden-yan — Walden Yan (Cognition), A New Age of Software Engineering, AI Engineer Code Summit 2026
[12] https://ai.engineer/code/2026/talks/steve-yegge — Steve Yegge (independent), Software Factories: Escape from Trash Mountain, AI Engineer Code Summit 2026
[13] https://ai.engineer/code/2026/talks/armin-ronacher — Armin Ronacher (Earendil), The Software Atelier, AI Engineer Code Summit 2026
[14] https://fion.ac/jellyfish.pdf — Fiona Chen & James Stratton (Harvard), Artificial Intelligence in the Firm: Bottlenecks in Software Production
[15] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[16] https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html — Swami Sivasubramanian (AWS, All Things Distributed), AWS Emulator and the engineer's job when agents write the code
[17] https://deepmind.google/blog/introducing-alphaproof-code — Google DeepMind, Introducing AlphaProof Code: a breakthrough in verifying complex software at depth
[18] https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature — Google Research, Advancing science & engineering with Antigravity's /teamwork
[19] https://www.infoq.com/presentations/dora-ai-adoption-engineering-performance — Nathen Harvey (DORA), AI is an Amplifier: Scale High Performance, Not Dysfunction, QCon London 2026
[20] https://www.youtube.com/watch?v=qAME7NlVkvE&t=113 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[21] https://www.youtube.com/watch?v=qAME7NlVkvE&t=787 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[22] https://www.youtube.com/watch?v=qAME7NlVkvE&t=1161 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[23] https://www.youtube.com/watch?v=qAME7NlVkvE&t=206 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[24] https://www.youtube.com/watch?v=qAME7NlVkvE&t=561 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[25] https://www.youtube.com/watch?v=qAME7NlVkvE&t=407 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[26] https://www.youtube.com/watch?v=qAME7NlVkvE&t=481 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[27] https://www.youtube.com/watch?v=qAME7NlVkvE&t=695 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[28] https://www.youtube.com/watch?v=qAME7NlVkvE&t=713 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[29] https://dora.dev/ai/gen-ai-report/dora-impact-of-generative-ai-in-software-development.pdf — DORA (Google Cloud), Impact of Generative AI in Software Development (report, v. 2025.2)
[30] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=655 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[31] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=193 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[32] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=1297 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[33] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=521 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[34] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=769 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[35] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=105 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[36] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=1153 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[37] https://www.youtube.com/watch?v=SomeXO3-NLk&t=396 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[38] https://www.youtube.com/watch?v=SomeXO3-NLk&t=545 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[39] https://www.youtube.com/watch?v=QctpbjIWfU4&t=674 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[40] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=290 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[41] https://www.youtube.com/watch?v=SomeXO3-NLk&t=905 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[42] https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf — DORA (Google Cloud), State of AI-assisted Software Development 2025 (report, v. 2025.2)
[43] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=1018 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[44] https://www.youtube.com/watch?v=f2iX9_ShVeM&t=446 — Derry Bradley (CircleCI), Your AI is writing code faster than you can ship it, PlatformCon 2026 (recording)
[45] https://www.youtube.com/watch?v=f2iX9_ShVeM&t=526 — Derry Bradley (CircleCI), Your AI is writing code faster than you can ship it, PlatformCon 2026 (recording)
[46] https://www.youtube.com/watch?v=wJuAJO0eQQE&t=1315 — Darshit Pandya (Serko), Agents just automate ambiguity faster, Platform Engineering channel (recording)
[47] https://www.youtube.com/watch?v=jff02Et8VvA&t=1176 — Patrick Debois (Tessl), Multiplayer Software Factories, AI Engineer Code Summit 2026 (workshop-day talk)
[48] https://www.youtube.com/watch?v=bQp756z71R0&t=1496 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
