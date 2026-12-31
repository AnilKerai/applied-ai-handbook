---
title: "What to measure: AI metrics scorecard"
type: scorecard
created: 2026-11-14
audience: "Engineering leads and senior leadership"
status: checked
last_checked: 2026-12-31
as_of: "November 2026"
---

# What to measure: AI metrics scorecard

> **In one minute**
> - Compare against a baseline, such as human work or the pre-AI process, and pair every speed measure with a quality one. Report per team or workflow, never per person.
> - For coding agents (AI that writes code), measure whether changes hold up without being undone, and whether real work finishes sooner.
> - For business AI, measure task success on real cases, how bad the worst errors are, cost, and the business outcome.
> - Treat tokens (units of AI billing), lines of code and usage counts as cost or context, never as targets.
> - Steer week to week on early signals, but give AI more freedom only on longer-term results, such as bugs and incidents.

*Reading time: about 15 minutes · Best for: engineering leads and leadership*

*A starting scorecard: adapt it to your team.* How to tell whether AI is working: (A) coding agents in engineering, (B) AI features and agents in the business. The formulas and the template are recommendations; Evidence lines report sources, and company figures are their own, mostly unbaselined, claims.

This scorecard expands section 9 of [Agent-written pull requests and agent autonomy](agent-pr-policy.md) and the measurement answer in [AI questions answered](../1-understand/ai-questions-answered.md); evals are in [Evals playbook: how to build and run evals for an AI feature or agent](../4-build/evals-playbook.md).

## Ground rules

- Compare with a baseline: human PRs in the same areas, or the process before AI. Heidi Porter (Moyer Group AI): "measure quality against your own baselines".[10]
  Booking.com aimed from the start to set baselines on its own metrics, and didn't believe one coding assistant's claim of thousands of hours saved, taken from a survey of a handful of developers (its own account).[28][29]
- Report monthly per workflow or feature; pair every speed metric with a quality one.
  Jovana Dunisijevic (Atlassian, which agreed to buy the measurement vendor DX) shows why: a target of ten pull requests a week can be met by editing a README ten times, so, following the SPACE framework's authors, she favours several metrics in tension with one another.[30][31]
  A panellist, probably Dunisijevic again, advises never making decisions on one metric alone.[32]
- Never report per person, and keep AI metrics out of performance reviews.
  Dunisijevic argues that looking at productivity metrics per individual makes measurement psychologically unsafe, as engineers start asking whether it will go into their performance review (a vendor's view).[33]
  DORA, writing about token use, calls individual scores harmful and suggests measuring by team, application or use case.[6]
- Treat comparisons of heavy and light AI users as observational, because heavy users differ in more than their AI use; prefer before-and-after on the same teams, or the agent-vs-human comparisons below.
  DX's reports compare such cohorts, and its own documentation warns that the differences can have causes unrelated to AI use.[34]

## A. AI in engineering (coding agents)

**1. Regret-free merge rate vs human PRs**
- *Tells you:* whether agent changes hold up as well as human ones; the policy's auto-merge bar.
- *Formula:* merged agent PRs with no revert or follow-up fix within 30 days ÷ merged agent PRs, beside the human figure.
- *Watch out for:* untraced follow-up fixes; an easy work mix flatters it.
  Jellyfish, which sees no dramatic quality problems in its customers' data, only a small but present rise in revert rate among AI users compared with non-users (no figures),[52] suggests that one reason is that AI is pointed at safer work, such as bug backlogs and prototypes, until people are comfortable (its own explanation).[35]
- *Evidence:* Factory auto-merges only once agent PRs beat human ones on this measure, tracing reverts and errors to their PRs.[1] Duolingo warns "agents sometimes take the shortest path to green CI."[3]

**2. Revert and rework rate**
- *Tells you:* how much work had to be undone or redone.
- *Formula:* reverted PRs ÷ merged PRs; rework is change-request rounds and commits after first review, per merged PR.
- *Watch out for:* fixes landed as new PRs rather than reverts; count both.
  Jellyfish reports a single-digit percentage rise in fixing forward rather than rolling back (its own data; no base rate given).[36]
- *Evidence:* Lauren Tan reports reverts of about half a percent in a month of 11,000 PRs.[2] Anthropic's Claude Code team reports merged PRs more than doubling from June to September while the reverted share fell over 40% (its claim).[4]

**3. Review time and review load**
- *Tells you:* whether review, usually the bottleneck, copes.
- *Formula:* median and 95th-percentile (p95) time from PR opened to merged; human approvals, comments and waiting time per merged PR.
- *Watch out for:* faster can mean rubber-stamping; Jeffrey Palermo (Clear Measure) called a hundred PRs at 45 seconds each no review.[8]
- *Evidence:* Across 655 firms, time from review submission to approval rose 56.1% with coding agents (observational, to August 2026).[5] Uber reports AI-driven volume pushed p95 time to land from 30 minutes to three to four hours; relaxing its merge guarantees brought it back to 30 minutes.[7]

**4. Cost per accepted change**
- *Tells you:* what a kept change really costs.
- *Formula:* spend on all runs, failed ones included, plus review time ÷ merged changes not reverted within 30 days (extends the policy's cost per merged PR).
- *Watch out for:* dropping failed runs or review time; an average that hides a long tail, so report the median and top percentiles of spend too.
- *Evidence:* DORA recommends pairing outcome metrics with "cost per accepted change and code rework rates".[6] Steve Yegge's factory burns about 5 billion tokens a day, yet he finds that the more agents he deploys, the more people he needs.[9]
  Jellyfish puts its customers' median developer at about $50 to $100 a month in token spend, the 90th percentile at about $1,000 and the 95th to 99th at $5,000 or more (its own figures; no sample or tool mix given).[37]
  Rob Whiteley (Coder) says 1% of Coder's engineers drive 40% of its token cost and 5% drive 80%, and that those heavy users are arguably creating a lot of value, without giving a measure (Coder's own figures; no period given).[38]

**5. Lead time for real outcomes**
- *Tells you:* whether requested work finishes sooner, not whether more code moves.
- *Formula:* median time from issue or alert to fix live in production; resolved issues per month.
- *Watch out for:* issue-splitting (track issues per epic over time); the bottleneck moving elsewhere, as SEP, a firm that builds software for clients, warns.[10][26]
  In a contest project of his own, Gene Kim found that once software development wasn't the bottleneck, it moved to merging, integration and deployment, then upstream to writing good feature requests; he left 72 branches unmerged.[39]
  Olga Mirensky (Ping Identity) says that, with more and more PRs landing on the main branch, the rest of the delivery cycle is becoming the more prominent bottleneck, and that her team's end-to-end testing, slow and sequential, can't be sped up (her account, with no figures).[57]
  Justin Reock (DX) argues that measured time savings from AI are eclipsed by meetings, context switching, toil and other bottlenecks, many unrelated to AI, and, paraphrasing Eliyahu Goldratt, that an hour saved on something that isn't the bottleneck is worthless (a vendor executive's view).[40]
- *Evidence:* In the Harvard study, agents raised PRs by 35.7% but resolved issues by only 13.7%, a borderline-significant rise.[5] Meta says about three quarters of its new code is now written with AI, yet on-call did not speed up.[20]
  Jellyfish reports, from another version of its own customer study, epic throughput up about 25% with no change in the number of issues per epic (its own data; no figures shown for the distribution).[41]
  Kouros Aliabadi (ClearRoute, a consultancy) says change frequency has to be measured all the way through to the end customer.[42]

**6. Escaped defects and change fail rate**
- *Tells you:* what got past every gate.
- *Formula:* incidents and bugs traced to agent PRs ÷ merged agent PRs, by severity, beside the human figure; DORA's [change fail rate](../1-understand/ai-glossary.md) (deployments needing immediate intervention ÷ deployments),[43] agent vs human.
- *Watch out for:* without provenance on each PR, the agent column reads zero.
  Claude Code's attribution text in pull request descriptions is a setting that can be replaced or turned off.[60]
  Record the agent as metadata when the PR is opened, such as a bot account or a label, not from the PR's text.
- *Evidence:* Andrew Finch (Sonar) describes post-deploy checks (still early) and scheduled scans that catch slow drift, quoting Sonar's CEO: "code is abundant, confidence is not."[11] Robinhood reports about a 2% miss rate for its review agent, mostly rule gaps (its claim).[12]
  Justin Reock (DX) reports some organisations' change failure rate rising by as much as 2% in one presentation[53] and by 2% or even more in another a few days later, against an industry benchmark of about 4%, potentially 50% more defects; he says this can't purely be laid at AI's feet, though he sees slop starting to show in quality metrics (a vendor's observation; no sample given).[44]
  Jellyfish, by contrast, finds no dramatic difference in its customers' revert rates across levels of AI adoption, and no strong signal that quality in the wild is affected (its own data).[45]
  Comparing AI users with non-users instead, Krishna Kannan (Jellyfish) reports a small but present rise in revert rate among users, not a huge difference (its own data; no figures).[52]

**7. Human override and pushback rate**
- *Tells you:* where people know more than the agent, and whether they still check.
- *Formula:* agent PRs with changes requested or closed unmerged ÷ agent PRs; AI review comments marked wrong ÷ all; false escalations ÷ escalations.
- *Watch out for:* near-zero pushback may be fatigue: Anthropic said in March 2026 that users accept 93% of permission prompts,[14] and in August 2026 that they approve 97%;[59] in an Anthropic study Lydia Hallie cited, only about 14% caught a clearly dangerous command.[15]
  Separate pushback from duplicate attempts and abandoned fixes among the PRs closed unmerged.
- *Evidence:* Brian Douglas reads an expert colleague's pushback as a sign "he has knowledge that the agent does not."[13] Anthropic sorts each AI review comment by response: fixed, wrong, intentional or not mattering.[4]
  Jellyfish reports about 80-85% of human-opened PRs getting merged and agent PRs going unmerged about twice as often as human ones; among possible reasons it lists several versions of one change and proactive fixes nobody prioritised (its own data; no sample given).[46]

**8. Agent PR share by risk tier**
- *Tells you:* where agents work, and whether light review stays on low-risk work.
- *Formula:* agent PRs ÷ all PRs, and the share merged without human review, per tier (docs, ordinary, risky).
- *Watch out for:* share is context, not a target; tiers come from paths changed, not the agent.
- *Evidence:* Anthropic's classifier sets the tier from the change, not the author.[4] Robinhood reports about 60% of pipeline PRs merging without human review (its claim).[12]

## B. AI features and agents in the business

**1. Task success, offline and online**
- *Tells you:* whether it does the job on real cases, before and after launch.
- *Formula:* on an eval set of real cases, the share passing all of at least three runs (pass^k), with a confidence interval, as in the evals playbook; successes ÷ sampled live tasks, checked against the business record.
- *Watch out for:* unchecked LLM judges; an agent reporting success is not success.
- *Evidence:* Kevin Solorio (Focused) counts any agent without evals as a proof of concept, and he scores live traces too.[10] ZoomInfo's LLM judge proved right only 65% of the time against hand-checked labels.[16] Shweta Iyer (Microsoft) showed an agent call succeed while the business request failed.[17]

**2. Worst-case error severity**
- *Tells you:* how bad the bad results are.
- *Formula:* errors per 1,000 tasks by severity, the worst class (such as a missed case) reported alone; the worst ten reviewed monthly.
- *Watch out for:* severity classes not agreed with the business owner up front.
- *Evidence:* Porter: "averages can hide a bad result".[10] In her Stanford case, a small sample of missed patients showed more process errors than LLM errors.[10]

**3. Escalation and hand-back rate**
- *Tells you:* how often AI hands work to people, and whether they can absorb it.
- *Formula:* tasks escalated or handed back ÷ tasks; escalations per reviewer per day against capacity.
- *Watch out for:* too low may be overconfidence; too high saves no time.
- *Evidence:* Robinhood: "A gate that escalates everything is not actually saving anyone any time."[12] Don Barger (International Mission Board) could take over critical chatbot conversations at 5,000 users: "It is not possible when you have 2,500,000 users."[18][58]

**4. Human override rate and time to dismiss a flag**
- *Tells you:* whether suggestions are useful, and quick to dismiss when wrong.
- *Formula:* recommendations overridden or declined ÷ recommendations reviewed; median time from flag raised to resolved.
- *Watch out for:* near-zero overrides can mean what Porter calls "rubber stamping fatigue".[10]
- *Evidence:* Stanford's navigator over-flags by design: physicians agreed with 97% of its negative answers and declined about four in ten flagged patients.[10] AeroCore's flags were set and tracked while it built a resolution system.[18]

**5. Adoption and active use**
- *Tells you:* whether intended users choose it.
- *Formula:* weekly active ÷ intended users; share of the task done in the tool, not workarounds.
- *Watch out for:* mandates inflate it; DORA notes adoption does not guarantee impact.[6]
- *Evidence:* AeroCore's data agent took off once it moved into Microsoft Teams: "No one likes an extra login."[18]

**6. Cost per task and latency**
- *Tells you:* whether it is affordable and fast enough.
- *Formula:* spend plus human review time ÷ completed tasks; median and p95 time per task.
- *Watch out for:* cost reported apart from success rate; a falling prompt-cache hit rate, which raises cost when the work hasn't changed.
- *Evidence:* Philipp Schmid (Google DeepMind) measures efficiency, not just scores: harnesses scoring about the same differed almost twofold in cost.[19]
  Erik Peterson (CloudZero) puts unit economics, what it costs to do the thing you do, ahead of cost per token as the primary measure.[22]
  Sandeep Bharadwaj Mannapur (ServiceNow) would gate cost on unit economics rather than absolute dollars, with thresholds scaled to each team's budget: $5,000 a month more is fine for a feature serving a $50,000-a-month revenue line and catastrophic for a free-tier one (his blueprint).[54][55]
  Anthropic advises analysing cache hit rates regularly, and Lance Martin (Anthropic) says Anthropic tracks Claude Code's hit rate closely because it matters to the economics of the application.[24][25]

**7. Outcome metrics**
- *Tells you:* whether the business is better off, on a measure agreed before building.
- *Formula:* that measure (hours, errors, meetings, cycle time) before and after, over equal periods.
- *Watch out for:* no controlled baseline, which an outside review notes AeroCore's results lack;[21] saved hours count only if reused.
  Count time spent fixing AI output against the time saved.
  In Workday's October 2026 survey of 6,000 workers, 33% of AI users said half or more of their time savings went on fixing or reworking low-quality AI output (self-reported, so a signal rather than a measurement).[51]
- *Evidence:* Mark Lay (Noblis): if AI gives neither a better nor a more efficient result, don't use it.[18] AeroCore cancelled that month's reconciliation meeting, usually five to six person-hours: "There were no incorrect work orders."[18]

**8. Incident count**
- *Tells you:* harm AI caused in production.
- *Formula:* incidents traced to AI per month, by severity, with time to detect and near misses.
- *Watch out for:* untraced incidents go uncounted.
- *Evidence:* Lay counts it a human duty to "monitor the behavior of the agents".[18] Iyer stores the trace ID with business records, so failures can be followed end to end.[17]

## Vanity metrics to avoid

- **Tokens.** DORA calls token counts an easily gamed input metric; the biggest spenders often gain little throughput at ten times the cost.[6]
  Jellyfish calls it diminishing returns: in its customer data, the top tenth of token spenders used about ten times the median's tokens for about twice the merged code, a ratio it published in April 2026.[48][47]
  DORA's ten-times figure probably traces to Jellyfish's, so don't count the two as separate sources.
  Lizzie Matusov (Quotient) argues that using tokens as a proxy for AI's impact on productivity is a much more dangerous measure than lines of code.[23]
  Kelsey Hightower argues that a team that treats burning tokens as the objective will probably lose by default, because it isn't thinking about outcomes.[49]
- **Lines of code and PR counts.** In the Harvard study pull requests rose 35.7% against 13.7% for resolved issues, and lines of code rose 44.0%, though the paper puts that estimate just short of statistical significance.[5] DORA lists lines of code and commit counts among past vanity metrics.[6]
  Booking.com says it created vanity metrics to measure generative AI before deciding that software is still being written and should be measured as before (its own account).[50]
- **Usage for its own sake.** Among the complaints SEP says teams may hear: "We should be using more AI. Well, I don't know what more is".[10][27]
- Show these as cost or context, never as targets.

## Leading and lagging indicators

- **Leading** (weekly): eval pass^k, judge agreement with hand labels (kappa), review load, pushback, override and escalation rates, cost per task, active use.
- **Lagging** (monthly or quarterly): regret-free merge rate, escaped defects, change fail rate, incidents, lead time, outcome metrics.
- **Gate health** (monthly): the release gate's rollback frequency and detection time, reported apart from change fail rate. Read both a spike in rollbacks and none at all as warning signs.
  Parthiban Rajasekaran (Capital One) advises leaders to report four numbers in two buckets and keep them apart: DORA's change failure rate and time to restore, benchmarked externally, and the gate's own rollback frequency and detection time; a rollback spike, he says, means the thresholds are too tight for people, and silence is worse, because it means people have found a way around the gate (advice; no figures).[56]
- Steer on leading indicators and promote autonomy only on lagging ones, as the policy does.

## Monthly scorecard template

```text
AI scorecard: <team or feature>, <month>. Owner: <name>

A. Engineering (agent vs human)
- Regret-free merge rate (30 days): __% vs __%
- Revert rate __% vs __% | escaped defects __ vs __ | change fail rate __% vs __%
- Review time p50/p95: __ / __ hours
- Cost per accepted change: £__
- Issue to production p50: __ days
- Pushback on agent PRs: __%
- Agent PR share: docs __% | ordinary __% | risky __%

B. Business
- Task success: eval set pass^3 __% (±__) | live __%
- Worst-severity errors per 1,000 tasks: __
- Escalation __% | override __% | time to dismiss a flag __
- Weekly active users: __ of __
- Cost per task £__ | latency p50/p95 __ / __ s | prompt-cache hit rate __%
- Outcome vs baseline: <measure> __ -> __
- Incidents: __ (worst severity __)

Autonomy changes, evals added, decisions needed: <lines>
```

Related: [Running AI in production](ai-in-production-runbook.md) · [AI maturity model and roadmap](../6-lead/ai-maturity-model.md) · [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md)

**Read next:** [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AIE CODE 2026
[2] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan, All Code Is Slop (Except Mine), AIE CODE 2026
[3] https://ai.engineer/code/2026/talks/online-duolingo-tests — Kush Agrawal (Duolingo), Duolingo's Test-Writing Agent Is a Pull-Request Lifecycle, Not a Prompt, AIE CODE 2026
[4] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[5] https://fion.ac/jellyfish.pdf — Chen & Stratton (Harvard), Artificial Intelligence in the Firm: Bottlenecks in Software Production
[6] https://dora.dev/insights/finding-balance-in-the-era-of-tokenmaxxing — DORA (Evan Conaway), Finding balance in the era of tokenmaxxing
[7] https://ai.engineer/code/2026/talks/online-uber-merging — Preetam Dwivedi & Manjari Akella (Uber), Green Pull Requests Can Still Break the Trunk, AIE CODE 2026
[8] https://www.youtube.com/watch?v=TF6qzdKwl84&t=26062 — Jeffrey Palermo (Clear Measure), .NET AI Architecture and DevOps, .NET Conf 2026
[9] https://ai.engineer/code/2026/talks/steve-yegge — Steve Yegge (Independent), Software Factories: Escape from Trash Mountain, AIE CODE 2026
[10] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; Kevin Solorio (Focused), Building AI With Workers, Not For Them; and Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[11] https://ai.engineer/code/2026/talks/andrew-finch — Andrew Finch (Sonar), Building a Safe Software Factory, AIE CODE 2026
[12] https://ai.engineer/code/2026/talks/online-robinhood-review — Chetas Joshi (Robinhood), Who reviews the bots?, AIE CODE 2026
[13] https://ai.engineer/code/2026/talks/online-brian-douglas — Brian Douglas (organisation unconfirmed), If You Are Going to Verbally Abuse Your Agents, at Least Label the Outcome, AIE CODE 2026
[14] https://www.anthropic.com/engineering/claude-code-auto-mode — Anthropic, How we built Claude Code auto mode
[15] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AIE CODE 2026
[16] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AIE CODE 2026
[17] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[18] https://practicalai.show/379/transcript — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't; Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[19] https://ai.engineer/code/2026/talks/philipp-schmid — Philipp Schmid (Google DeepMind), I deleted 90% of my harness (And It Got Better), AIE CODE 2026
[20] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula & Vlad (Meta), From answering the page to sharing the on-call rotation, AIE CODE 2026
[21] https://intelligentartifact.com/posts/practical-ai-midwest-summit-boundaries-and-accountability — Intelligent Artifact, review of Practical AI's Midwest AI Summit Part 2
[22] https://www.infoq.com/presentations/ai-cloud-cost-economics — Erik Peterson (CloudZero), You Can't Trust Your AI Bill. And Neither Can I, QCon AI Boston 2026
[23] https://www.infoq.com/presentations/ai-sdlc-maturity-framework-bottlenecks — Lizzie Matusov (Quotient), The Five Stages of AI Maturity in Engineering Organizations - Where and Why Teams Get Stuck, QCon AI Boston 2026
[24] https://platform.claude.com/docs/en/build-with-claude/prompt-caching — Anthropic, Prompt caching (Claude API documentation)
[25] https://www.youtube.com/watch?v=ys6YQ2yfBpM&t=340 — Lance Martin (Anthropic), Your Old Prompts Are Making Claude Worse, AI Engineer YouTube channel
[26] https://www.youtube.com/watch?v=qAME7NlVkvE&t=1009 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[27] https://www.youtube.com/watch?v=qAME7NlVkvE&t=270 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[28] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=186 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[29] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=388 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[30] https://www.youtube.com/watch?v=l0aK6s02t6s&t=1433 — Jovana Dunisijevic (Atlassian/DX), AI made some teams ship 50% more defects, Platform Engineering channel (recording)
[31] https://www.atlassian.com/blog/announcements/atlassian-acquires-dx — Atlassian, Atlassian + DX (announcement of the agreement to acquire DX)
[32] https://www.youtube.com/watch?v=U54TrYaeeys&t=1305 — Jovana Dunisijevic (Atlassian), Sarndeep Nijjar (ClearRoute), Brad McCoy (Cuscal) and others, The future of platform engineering, PlatformCon 2026 Sydney panel (recording)
[33] https://www.youtube.com/watch?v=l0aK6s02t6s&t=1672 — Jovana Dunisijevic (Atlassian/DX), AI made some teams ship 50% more defects, Platform Engineering channel (recording)
[34] https://docs.getdx.com/reports/ai-impact — DX, AI impact (DX reports documentation)
[35] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1941 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[36] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1728 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[37] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1505 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[38] https://www.youtube.com/watch?v=ek8uHQOGodg&t=343 — Rob Whiteley (Coder; host), Gene Kim, Jackson Aimiuwu (AWS), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[39] https://www.youtube.com/watch?v=ek8uHQOGodg&t=2270 — Gene Kim, Jackson Aimiuwu (AWS), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[40] https://www.youtube.com/watch?v=QctpbjIWfU4&t=1433 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[41] https://www.youtube.com/watch?v=SomeXO3-NLk&t=2499 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[42] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=1267 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[43] https://dora.dev/guides/dora-metrics — DORA, DORA's software delivery performance metrics (guide)
[44] https://www.youtube.com/watch?v=QctpbjIWfU4&t=304 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[45] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1670 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[46] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1972 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[47] https://jellyfish.co/blog/is-tokenmaxxing-cost-effective-new-data-from-jellyfish-explains — Jellyfish, Is tokenmaxxing cost effective? New data from Jellyfish explains (15 April 2026)
[48] https://www.youtube.com/watch?v=SomeXO3-NLk&t=1397 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[49] https://www.youtube.com/watch?v=FkINzbnGyyM&t=290 — Kelsey Hightower, Most platforms are terrible (interview), The Agentic Enterprise (recording)
[50] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=1358 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[51] https://www.workday.com/en-us/perspectives/ai/ai-at-work-november.html — Workday, AI at Work (November 2026 edition)
[52] https://www.youtube.com/watch?v=x-Nyd-XplfU&t=255 — Krishna Kannan (Jellyfish), Beyond the hype: Bridging the "AI productivity paradox" with platform engineering, PlatformCon 2026 (recording)
[53] https://www.youtube.com/watch?v=tSPlue36KU4&t=381 — Justin Reock (DX), Building the foundation for AI-native engineering with DX, PlatformCon 2026 (recording)
[54] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=369 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[55] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=660 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[56] https://www.youtube.com/watch?v=CkplyS_ufJA&t=685 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[57] https://www.youtube.com/watch?v=-nKvm1kA8nU&t=398 — Olga Mirensky (Ping Identity), How to build diagnostic AI agents you can trust, Platform Engineering channel (recording)
[58] https://www.youtube.com/watch?v=OUGMQFQzATI&t=1079 — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't, Midwest AI Summit 2026 (recording)
[59] https://claude.com/resources/articles/auto-mode-default-in-claude-code — Anthropic (Claude), Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans (7 August 2026)
[60] https://code.claude.com/docs/en/settings-reference — Anthropic, Claude Code settings reference: attribution
