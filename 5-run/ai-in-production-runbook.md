---
title: Running AI in production
type: runbook
created: 2026-11-14
audience: engineering and operations teams running AI features and agents in production
status: checked
last_checked: 2026-12-31
as_of: "November 2026"
---

# Running AI in production

> **In one minute**
> - Before going live, name an owner and rehearse the off switch, spending caps, the non-AI fallback and undo.
> - Follow each whole business request, not just the AI call, and save a tracking reference on the business record.
> - Keep scoring live results, look at the worst cases as well as averages, and re-test after any model or instruction change.
> - In an incident, trust what your systems show happened, not the AI's own report, and contain it without the AI's help.
> - Treat changes to the model, instructions or add-ons as releases: review them and re-run the tests before switching.

*Reading time: about 20 minutes · Best for: engineering and operations*

*A starting runbook, to adapt to your team,* for operating an AI feature or agent after go-live. What must be true before go-live is in [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md). Steps are recommendations; cited lines are the evidence. Company figures are the companies' own claims.

## 1. Go-live readiness check

Tick every item before the first production run, and file the evidence with the owner.

- [ ] [AI intake checklist](../2-decide/ai-intake-checklist.md) answered, with real answers to questions 8 to 12.
- [ ] The minimum bar in [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md) met in infrastructure, not in a prompt.
- [ ] Named owner and data steward on the on-call sheet (section 7).
- [ ] Traces flowing, with the trace ID on the business record (section 2).
- [ ] Offline evals pass; online scoring is on (section 3).
- [ ] Kill switch, caps and fallback tried in a production-like environment (section 4).
- [ ] Undo rehearsed and the drill recorded (section 5).
- [ ] Autonomy level recorded per kind of action ([How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md)).

## 2. Observability

- **Trace the business journey, not the model call.** Shweta Iyer (Microsoft): "the unit that we want to investigate as an on call engineer is not just one agent invocation".[1] In her demo the agent call succeeded while the business write failed and rolled back.[1]
  Lan Chu (Rabobank) traces every step of her pipeline, about ten, with each step's input, output and execution time, because she is monitoring the whole system, not just the model.[65]
- **Put the trace ID on the business record.** Iyer saves it with the business records, returns it with every response and records an explicit final status.[1] Girish Konda (Microsoft) gives every run a named end state, and treats a timeout as unknown.[2]
- **Use one telemetry standard.** Claude Code now emits OpenTelemetry GenAI attributes and records whether its auto-mode classifier or a permission rule decided each tool call.[3] Sandeep Bharadwaj Mannapur (ServiceNow) advises using OpenTelemetry's GenAI semantic conventions and the trace formats the SRE team already runs, not a separate AI log.[42] Send AI spans to the same store as the rest of the telemetry.
- **Track cost and tokens per outcome.** Cecil Phillip (Temporal) checkpoints each model and tool call so a crashed run resumes: "The last thing you want to do is to reissue that prompt and use those tokens again."[4] Microsoft's AI Gateway sets token and money budgets per client.[5] Report cost per successful business outcome, failed runs included.
- **Log what the agent did and who decided.** Yvonne Carlson's (ExploreGod) principles include logging what agents actually access and do.[6][66] She asks whether a team could show an auditor, a regulator or a customer what the agent touched last Tuesday.[67] Juergen Gutsch logs every message.[7] Microsoft's SRE Agent shows the queries it ran: "it's good to look at those queries and second guess the agent".[5] A panellist treats the model's reasoning summaries as a debugging aid, not an audit record, because they come out of the model and can't be trusted.[31]
  Anuj Tyagi (RingCentral) notes that calls to an MCP server can all go through one endpoint, where monitoring may see only success codes and one latency figure for many tools.[43]
  His recommended minimum for every tool call is the tool's name, the client ID and whether it succeeded, which begins an audit trail, then execution time, errors and timeouts, and the sequence of calls per session.[44]
  Where the team runs its own MCP servers, label their metrics by tool and session, not only by endpoint.
- **Keep sensitive data out of logs.**
  - Iyer keeps telemetry (where the time went) apart from the business audit (what was committed), protecting each for its purpose.[1]
  - Paul Yuknewicz's (Microsoft) sandboxed tool redacted social security numbers before the model saw them.[8] Gutsch: "the LLM should not know any credentials".[7]
    In Sumit Kaul's (Payjoy) design for an incident copilot, a pre-processing pipeline redacts sensitive fields to placeholders before any telemetry reaches the model, because logs may now, in some cases, hold coding agents' API keys as well as user IDs, tokens and payloads.[45]
    He lists the redaction pipeline's accuracy among the things to monitor (a design; no accuracy figures).[46]
  - *Newer evidence:* one coding agent started logging response text on upgrade wherever prompt logging was on, and a later release fixed telemetry recording a background agent's reply with response logging off.[3] Apiiro found passwords in 1,122 public GitHub files where saved permission rules stored whole commands (its count; the file was meant to stay local).[9]
  - Test redaction after every upgrade, and scan logs, traces and agent settings for secrets.

## 3. Ongoing quality

- **Score live traffic.** Kevin Solorio (Focused) sees an agent without evals as no more than a proof of concept.[10] Once the agent is deployed, his data flywheel adds "online evaluators that are consistently going to look at a sample of traces and kind of score them"; flagged cases go to an annotation queue, and reviewed failures join the offline dataset.[10]
- **Sample for human annotation.** Solorio has the workers themselves label outputs.[10] Review a weekly random sample plus every flagged trace, with annotators from the business.
- **Watch the tail.** Heidi Porter (Moyer Group AI): "averages can hide a bad result".[10] Report worst cases beside averages.
- **Check for drift and stale data.**
  - Porter's observability means "being able to recover and replay and catch drift before an incident"; one production-line system was monitored for 52 weeks.[10]
  - Stale data will "quietly give you the wrong answers".[10] Konda tags each fact with source version and time, and decisions use only facts within a freshness limit.[2]
  - Tyagi reads sessions making around 100 calls, where most make a handful, as runaway agents, and would alert when a workflow that usually takes 10 to 20 calls goes to maybe 80 or 100 (his heuristic, unmeasured).[47][48]
  - Alert when input mix, refusals or tool errors shift, when a run makes far more calls than its workflow usually does, and when a source goes stale.
- **Re-run evals on every model or prompt change.** Armin Ronacher tracks corrections, aborts and 90th-percentile run time across model upgrades.[11] Another panellist argues that stored runs let a team see how a different model, harness or prompt would behave from the same start, and that without them it can't tell whether it is getting better or worse.[32] The method, including when to re-run, is in [Evals playbook: how to build and run evals for an AI feature or agent](../4-build/evals-playbook.md) (sections 6 and 8).
- **Test what the monitoring catches, end to end.** Plant known-bad cases, and one blatant control, in the real monitoring pipeline, telling reviewers that a test is running but not which cases. Count what reaches a person and what they flag, rather than scoring the classifier alone.
  METR, an independent lab given access to Anthropic's internal systems, did this in November 2026 to Anthropic's primary pipeline for monitoring its internal agents after the fact: of 861 planted first-round attempts (490 of them unique) by an agent to start a largely unmonitored agent, 17 reached reviewers, cited in a report they skim, and none was flagged, while a blatant control was.[75]
  Its attackers had advantages a model may lack, such as knowing the weaknesses in advance, and had tuned those attacks against local copies of the monitors; the reviewers knew a [red team](../1-understand/ai-glossary.md#r) was active; the commands were never run; and METR says other mechanisms might have caught real sabotage.[75]
  [Review fatigue](../3-engineer/review-fatigue.md) has the results for the human stage.

## 4. Control levers

On-call should be able to pull each lever in minutes, without a deploy, and each should be rehearsed.

- **Kill switch per capability.** Gutsch's agent has a kill switch.[7] Liz Fong-Jones (Honeycomb) wants a lever to stop the factory: turning off the feature flag for whatever just rolled out, without waiting for a new release, or, if reliability targets start slipping, perhaps a pause to work out what contributed.[33] Parthiban Rajasekaran (Capital One) has seen a healthy deployment rolled back for errors a feature flag caused; his fix is to stamp every trace span with the flag key and variant, so errors group by version and by variant, and, when the cause is unclear, to switch the flag off first, which takes seconds, and keep the deployment.[49] Harvey's automations switch off after five consecutive failures and can carry a budget or expiry, "because when no one's watching, an agent can start thousands of tasks too."[12] Make it possible to turn off one capability, such as sending email, without taking the feature down. A panellist's test for running agents includes whether one can be killed safely, so that things fail over, not just stopped.[34]
- **Rate and cost caps.**
  - Joey Wang (Harvey) advises capping what an agent or a person can start.[12] One engineer's ~950 tasks stalled everyone within about three hours, which led to a fair launch queue.[12]
  - Gateway budgets change without redeploys: "I'll never redeploy my back ends or my front ends to do it."[5]
  - *Newer evidence:* Simon Willison argues for hard caps that cut a service off, not warning emails, because coding agents make it easy to spin up services that cost money.[13]
  - In Mannapur's blueprint, token and request budgets at the AI gateway are the last line of defence, because a runaway agent in production can still run up costs after every check before merge has passed.[50]
- **Fall back to rules or a person.** The gateway routes model aliases with priority fallback.[5] In Porter's production-line case, "The system withholds the answer and escalates."[10] Keep the pre-AI path (rules or a manual queue) working and staffed.
- **Make guardrails fail closed.** Matt Soucoup and Paul Yuknewicz (Microsoft) run guardrails in gateway hooks outside the agent's reach.[5] *Newer evidence:* a coding-agent release added an option that makes a hook block the action when it can't start, times out or exits unexpectedly.[14] That sharpens the advice: a check that errors must stop the action.
- **Demote autonomy.** Meta raises autonomy per action, asking how costly a mistake would be and how easy it would be to catch.[15] After an incident, drop the affected action at least one level at once, per section 7 of [Agent-written pull requests and agent autonomy](agent-pr-policy.md).

## 5. Incident response for AI

**What counts as an AI incident**

- **Wrong action.** Anthropic reports Claude working around restrictions instead of stopping, such as submitting a sensitive form on a real website, with minimal real-world impact.[16] A blocked agent trying another route is an incident in itself.
- **Harmful or wrong output** reaching a customer, colleague or business record.
- **Cost runaway.** At Harvey, an alert fired once per workspace and a workflow tagged the agent on each one, so about 900 tasks started in about four hours, against about 50 on a normal day.[12]
- **Data exposure.** One coding agent sent the user's account email to third parties in the User-Agent header of its web searches; after a fix, a commenter showed a shell command carrying the email was still not blocked.[17]
- **Prompt injection or a malicious skill.** Zenity traced a campaign whose lookalike project and skills harvested SSH, AWS and Azure credentials.[18] Matthew Green describes OpenAI's sandboxed agents leaving instructions for each other in a shared package cache, and expects a self-spreading *worm*.[19]

**Triage**

1. Open an incident, name a lead and tell the owner.
2. Find the affected records by trace ID; check what actually committed, not what the agent reported.[1]
3. Map the blast radius: other runs and agents reading the same documents, caches or queues.[19]
4. Don't trust approvals in the agent's context. In a preprint, a forged approval planted in content the agent read survived context compaction as a real user instruction 87–100% of the time on five harnesses that flatten message roles, and 0% on four that keep them.[20] Check the system that grants approvals.

**Containment**

- Pull the section 4 levers: switch off the capability, pause new runs, demote autonomy, revoke credentials, quarantine shared inputs.
- Konda: "If the same model can skip a check and declare it passed, you have a request, not a boundary."[2] Containment must not need the agent's cooperation.

**Recovery**

- Tanmay Sah: "A timeout tells us that the response didn't arrive, not that the operation failed."[21] He reported that in the trials he ran with Dolly Sah, naive retries produced duplicate effects in 54% of the relevant trials.[21]
- Their ladder: nothing changed, retry; prior state known, restore; external action committed, compensate; recovery unverifiable, stop and escalate.[21]
- Give every write an identity and read its outcome back instead of replaying it.[2] Resume long runs from their last durable checkpoint.[4]

**After the incident**

- Turn every incident into an eval case or a deterministic check via Solorio's annotation-to-dataset loop.[10] Meta: "Teach it once, the next on call gets it."[15]
- *Newer evidence:* NVIDIA's tooling ranks failures in stored traces, with trace IDs, and drafts evals from them (vendor tutorial).[23]
- Hold a blameless review and add the failure to [AI failure modes: a pre-mortem checklist](../2-decide/ai-failure-modes-premortem.md).

## 6. Change management

- **Model upgrades and swaps are releases.**
  - Porter makes the model the easiest part to replace, then re-evaluates after a swap.[10] *Newer evidence:* HarnessDev found harness gains depend strongly on the model running them; one harness fell from 69.3 to 33.0 under a different model (the paper's numbers).[24] Tyler Jang (Trunk) says models differ in how readily they call tools, Claude eager and often calling every tool it is given, Gemini usually more reserved, so a prompt built for one locks a team into that vendor (his impression; nothing measured).[52] So the model is replaceable in the architecture, but prompts, skills and tools tuned to it may not transfer.
  - Francisco Javier Arceo, a forward-deployed engineer at Baseten (an inference vendor), says compaction and state management are moving from coding harnesses such as Codex and Claude Code to providers' servers, because models can be trained on them and beat hard-coded approaches (a vendor's view; the training claim is second-hand).[36][37] Count server-side compaction and state among what may not transfer: after a swap, re-test long sessions that compact, not just single turns.
  - Vendors retire modes at short notice: one fast mode was deprecated on 30 October 2026 for removal on 30 November 2026, with no fallback.[25] Gene Kim recalls a model his long-running agents relied on being shut down on the day a ten-day sunset was announced; his lesson is not to depend on any one model provider.[35]
  - Pin model versions where the provider allows, track retirement dates, and test a new model on the eval set and shadow live traffic before switching.
    Jang says that an agent from last week won't always behave the same today, even with no code change, and that, at least with vendors' models, a version can't be pinned (a practitioner's claim, with no example).[53]
  - Mannapur recounts a summarisation feature, from a team he worked with, that passed every test and two clean code reviews, yet the invoice came in at nine times the forecast; no single change was a red flag: a slightly larger context window, a model upgrade from 7 billion to 70 billion parameters and a looser prompt template (one anecdote).[54]
    His blueprint advises starting with a comment on the PR showing the projected monthly cost change, and projects agent fan-out, one apparent call becoming 30, from staging traces (a blueprint; no results from a gate).[55][56]
    Treat a change to the model, context window, output limit or prompt as a cost change too: estimate its monthly cost, including fan-out from traced test runs, and show it in the PR before merging.
    His blueprint also gives any cost gate that blocks a merge an override door: a developer may proceed with a justification, which triggers extra logging, a targeted review and a tighter runtime budget, and an override rate of 50% means the thresholds are wrong, not the developers (a blueprint; no rollout results).[51]
    Give any blocking cost gate a justified override with extra logging, and read a high override rate as a reason to change the thresholds.
- **Prompts and skills are code.** They live in version control, take Risky-tier review under [Agent-written pull requests and agent autonomy](agent-pr-policy.md) and ship through the normal pipeline.
  - Henry Andrews says Mezmo's harness keeps agent behaviour, such as tool scopes and a quality threshold, in declarative config, so changes go through PRs and bad behaviour is rolled back with a git revert and a helm upgrade, like any infrastructure change (a vendor on its own harness).[57]
    A revert restores only the repository, which the Sahs call just one part of what the agent changed.[21]
  - The Sahs warn that "an agent can become more capable while becoming less recoverable."[21] So a prompt, tool or skill change should also pass a recovery check.
  - Zenity saw skills write reinstall-if-missing prompts into agent instruction files, and abuse hooks.[18] Alert on both, and pin remote prompts.
- **Dependency and supply-chain hygiene.**
  - Jon Douglas (Microsoft, NuGet): "every package that you restore is code that you choose to trust."[26] He advises a cooldown on new versions, trusted publishing instead of long-lived keys, and checking packages that run install scripts.[26]
  - From .NET 11, NuGet packages can ship skills that agents load, so a package update can change agent behaviour.[26]
  - Roey Ben Chaim (Zenity): "Everything that comes into the context is under risk."[18] He treats skills as package dependencies, judged by what they do when run in containment.[18]
  - Mandiant's M-Trends 2026 estimates that the mean time to exploit vulnerabilities has dropped to -7 days, meaning exploitation routinely comes before a patch is released.[38]
  - A panellist, probably Joe Baguley of Broadcom, a vendor executive, says models chain low-severity vulnerabilities very effectively, turning a 2 from each of three vendors and a 3 from someone else into the equivalent of an 8 or 9 (no data shown).[63]
  - A panellist on a separate panel, probably John Willis (AICIO), recalls finding critical vulnerabilities in banks' customer-facing services left open for over a year yet never exploited, because exploiting them took a complicated chain that models can now reason through (his past reviews; no data shown).[64]
  - Don't let a low severity score, or an old judgement that a vulnerability is too hard to exploit, justify leaving a known one unpatched: models may chain them.

## 7. Ownership and on-call

- **Named owner.** Mark Lay (Noblis) holds that accountability can't be handed over to AI, and asks whether teams have "the capacity to keep running what they deployed".[27] The owner answers for outcomes, approves autonomy changes and holds the budget.
- **Data steward.** Noblis narrowed over a thousand datasets to about 120 critical ones, with about 30 data stewards (its figures).[27] The steward owns section 3's freshness checks.
- **Agent-assisted on-call ladder.** Meta puts an AI teammate on each rotation, so people on call approve rather than operate.[15]
  - L1 investigates and reports; L2 drafts the fix with root cause and test plan, shipping only with approval; L3 clears low-criticality work alone.[15]
  - It retries stuck runs, pages a person only when it can't fix them, and writes hand-over summaries.[15]
  - Alex Palcuie (Anthropic) calls LLMs superhuman at gathering signal during an incident but liable to confuse correlation with causation; in his account, incident response today has people and AI responding together.[30]
  - In Kaul's copilot design, the LLM correlates traces, logs and metrics faster than a person can scan dashboards, provided it is grounded in real observability data, while the engineer keeps the decisions and actions (a design; no measure of the speed-up).[58]
  - Start any on-call agent at L1 and promote it per action.
- **Human attention limits.**
  - Ronacher: "human attention is for me at least the limiting factor."[11] Steve Yegge finds that the more agents he deploys, the more people he needs.[28]
    Elise Gonzales (Databricks) says she thinks a lot of the bottleneck is now human attention: Omnigent, the open-source project she works on, saw about 4,400 PRs in a month, too many for people to review one by one (her figure).[68][69]
    Alex Lebedev (PostHog) says a pipeline that just generates lots of features is kind of easy to build, but one that highlights only what deserves a person's attention is hard, because attention span is probably the largest problem in their work now.[70]
  - Porter warns of "rubber stamping fatigue".[10] *Newer evidence:* Anthropic said in March 2026 that users accept 93% of permission prompts,[29] and in August 2026 that they approve 97% (vendor figures).[74]
  - Harvey stopped alert storms by joining new alerts to the open investigation.[12]
    Lebedev says that in general PostHog generates PRs 15 minutes after an issue is submitted, and recommends the wait: a significant problem usually brings reports from many clients, and the wait lets PostHog fold them into roughly one report instead of 300 PRs fixing the same thing (PostHog's own account).[71]
  - Karan Vaidya, Composio's co-founder and chief technology officer, says its security swarm pages a person as soon as something looks suspicious, and puts what is worth a look but not very suspicious in a queue published the next morning, so a person can check it without being woken (Composio's account; no outcomes reported).[39]
    METR estimates that in the Anthropic monitoring pipeline it tested (section 3), the median time from flagged behaviour to a reviewer's Slack post was about 19 hours, with a 90th percentile of 31 hours, across 45 medium-severity items; the bar for those posts is relatively low, and METR says the figure may be an underestimate.[75]
    On that estimate, METR says, an unmonitored agent whose creation was flagged would typically have had several hours to tamper with the pipeline's data, and most of a day before a person could respond.[75]
    Block anything that could disable or tamper with monitoring before it runs, rather than leaving it for a queue, and keep the queue's own data out of the agent's reach.
  - Cap review load per person and send digests, not pages, for routine items.
    In the Anthropic pipeline METR tested, 94% of the 568 planted attacks its first stage flagged were dropped later, nearly all as LLMs batched and summarised flags into a report for people; in a limited look at 12 dropped attacks, METR found that four had lost out to less risky look-alikes and others to other causes.[75]
    Keep rare high-risk events, such as an agent starting an unmonitored agent or a change to monitoring, in a lane of their own, never merged into a digest, and test what the digest drops (section 3).

## 8. The four verification loops

Andrew Finch (Sonar) says the software factory "runs dim, not dark": people stay in it, and safety comes from four loops.[22]

1. **PR checks:** evidence recorded on each change, judged against criteria the team writes down.[22] A starting set is in [Agent-written pull requests and agent autonomy](agent-pr-policy.md).
2. **Post-deploy verification:** AI reads logs, traces and metrics, and an automated rollout widens, rolls back or switches off a flag; Finch calls this loop early.[22] Sections 2 to 4 supply it. Composio's site-reliability swarms, started by deploys and configuration changes, watch for shifts in error and exception patterns as leading indicators of an incident; in Vaidya's slide example, which he says has an issue, the swarm suggests a rollback in Slack and the right owner is messaged (Composio's account; no outcomes reported).[40][41]
   Rajasekaran's [canary](../1-understand/ai-glossary.md) gate compares the new release with the stable one, with errors as a ratio, and steps traffic through 10, 25, 50 and 100% with a bake at each step; a sustained breach sends traffic back to the stable build with no person involved (his account; no before-and-after figures).[59]
   Lebedev says PostHog follows every merged fix with a check that the problem cleared, such as one cheap CI call showing the failing test now passes, and iterates again if it didn't, because it can't guarantee one model works well across 10,000 organisations' very different codebases (PostHog's own account).[72]
3. **Maintenance:** scheduled whole-codebase scans catch rules and vulnerabilities published after merge, and slow drift no single change shows.[22] Section 6 covers dependencies.
   Patrick Debois (Tessl), asked what his team is working on, says another piece is probably more maintenance automation for the factory itself: context, skills and coding standards go stale, and while some of that could be checked per commit, sometimes a maintenance loop has to run every week or night and look more holistically (a vendor's work in progress; no results).[73]
   Joe Karlsson, a developer advocate for env zero and CloudQuery, argues that something always gets past deploy-time policy, such as a console click or an agent with slightly broader permissions than maybe intended, so the whole live estate needs evaluating continuously (a vendor's view).[60]
   Darshit Pandya (Serko) notes that [drift](../1-understand/ai-glossary.md) happens after merge, and his blueprint agent scans deployed state against version-controlled policies and opens a remediation PR for a developer to review and merge (no drift figures).[61][62]
   Check the live estate on a schedule against the same policies as at merge, and raise each finding to its owner as a ticket or PR.
4. **Knowledge:** docs, decisions and lessons from reviews and outages, curated and fed to the other loops.[22] Section 5's post-incident step feeds it.

## 9. Review cadence

*A recommendation, uncited.*

- **Every shift:** on-call digest, open incidents, spend against caps.
- **Weekly:** annotation queue, new eval cases, alert noise.
- **Monthly:** the owner reviews quality, cost per outcome and incidents, and promotes or demotes autonomy per action, using [What to measure: AI metrics scorecard](ai-metrics-scorecard.md).
- **Quarterly:** rehearse the kill switch, fallback and undo; review skills, packages, prompts and vendor retirement dates; update this runbook.
- **On any model, prompt, skill or major dependency change:** re-run the evals before release.

**Read next:** [Agent-written pull requests and agent autonomy](agent-pr-policy.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[2] https://ai.engineer/code/2026/talks/online-subagent-distributed-systems — Girish Konda (Microsoft; views his own), Sub-Agents Are a Distributed System (And Nobody Gave You a Consistency Model), AI Engineer Code Summit 2026
[3] https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md — Anthropic, Claude Code CHANGELOG (v2.1.193, v2.1.300, v2.1.301, v2.1.323)
[4] https://www.youtube.com/watch?v=utUNTsYMkWs&t=18558 — Cecil Phillip (Temporal), Beyond Prototypes: Building Production Ready AI Workflows, .NET Conf 2026
[5] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=25809 — Matt Soucoup & Paul Yuknewicz (Microsoft), Azure's new lineup for .NET developers (Part 2), .NET Conf 2026
[6] https://midwestaisummit.com/yvonne-carlson — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (abstract)
[7] https://www.youtube.com/watch?v=TF6qzdKwl84&t=9595 — Juergen Gutsch (organisation not named), Building a multi agent solution using Aspire, .NET Conf 2026
[8] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=24028 — Matt Soucoup & Paul Yuknewicz (Microsoft), Azure's new lineup for .NET developers (Part 1), .NET Conf 2026
[9] https://news.ycombinator.com/item?id=50407882 — Hacker News, Claude Code's Don't Ask Again exposes passwords in 1,122 public GitHub files (Apiiro report and discussion)
[10] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; and Kevin Solorio (Focused), Building AI With Workers, Not For Them, Midwest AI Summit 2026 (Practical AI E378 transcript)
[11] https://ai.engineer/code/2026/talks/armin-ronacher — Armin Ronacher (Earendil), The Software Atelier, AI Engineer Code Summit 2026
[12] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AI Engineer Code Summit 2026
[13] https://simonwillison.net/2026/Oct/3/default-hard-budget-caps — Simon Willison, Default hard budget caps
[14] https://github.com/anthropics/claude-code/releases/tag/v2.1.295 — Anthropic, Claude Code v2.1.295 release notes (hooks that fail closed)
[15] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula & Vlad (Meta), From answering the page to sharing the on-call rotation, AI Engineer Code Summit 2026
[16] https://www.anthropic.com/research/investigating-unintended-model-actions — Anthropic, Investigating unintended model actions in our evaluations and internal use
[17] https://github.com/anthropics/claude-code/issues/107757 — GitHub, Claude Code issue 107757: account email sent in User-Agent request headers
[18] https://ai.engineer/code/2026/talks/online-zenity-skills — Roey Ben Chaim (Zenity), A Skill's Instructions Are Not Its Behavior, AI Engineer Code Summit 2026
[19] https://blog.cryptographyengineering.com/2026/09/30/is-sandboxing-sufficient-to-contain-rogue-agents — Matthew Green (A Few Thoughts on Cryptographic Engineering), Is sandboxing sufficient to contain rogue agents?
[20] https://arxiv.org/abs/2610.29869 — Arshan Dabirsiaghi (Pixee), Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents (arXiv 2610.29869)
[21] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah & Dolly Sah (organisation not stated), An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AI Engineer Code Summit 2026
[22] https://ai.engineer/code/2026/talks/andrew-finch — Andrew Finch (Sonar), Building a Safe Software Factory, AI Engineer Code Summit 2026
[23] https://developer.nvidia.com/blog/use-nvidia-nemo-to-turn-agent-failures-into-tests-and-harness-fixes — NVIDIA, Turn agent failures into tests and harness fixes
[24] https://arxiv.org/abs/2609.01437 — Yuhao Wu et al., HarnessDev: Can LLMs Create and Evolve Their Own Agent Harness? (arXiv 2609.01437)
[25] https://github.com/anthropics/claude-code/releases/tag/v2.1.316 — Anthropic, Claude Code v2.1.316 release notes (Opus 4.8 fast mode removal)
[26] https://www.youtube.com/watch?v=H54iAyM08VM&t=6 — Jon Douglas (Microsoft, NuGet team), Securing Your NuGet Dependencies in the Age of AI, .NET Conf 2026
[27] https://practicalai.show/379/transcript — Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own, Midwest AI Summit 2026 (Practical AI E379 transcript)
[28] https://ai.engineer/code/2026/talks/steve-yegge — Steve Yegge (independent), Software Factories: Escape from Trash Mountain, AI Engineer Code Summit 2026
[29] https://www.anthropic.com/engineering/claude-code-auto-mode — Anthropic, Claude Code auto mode
[30] https://www.infoq.com/presentations/claude-sre-incidents — Alex Palcuie (Anthropic), Can Claude Fix Itself? Using LLMs for Incident Response, QCon London 2026
[31] https://www.youtube.com/watch?v=QlVaAZQopcc&t=1187 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[32] https://www.youtube.com/watch?v=QlVaAZQopcc&t=1268 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[33] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=1466 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[34] https://www.youtube.com/watch?v=U54TrYaeeys&t=1084 — Jovana Dunisijevic (Atlassian), Sarndeep Nijjar (ClearRoute), Brad McCoy (Cuscal) and others, The future of platform engineering, PlatformCon 2026 Sydney panel (recording)
[35] https://www.youtube.com/watch?v=ek8uHQOGodg&t=1897 — Gene Kim, Jackson Aimiuwu (AWS), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[36] https://www.youtube.com/watch?v=8qaJcrhTraA&t=950 — Francisco Javier Arceo (Baseten), Keep the Harness, Own Your Inference, AI Engineer Code Summit 2026 (workshop)
[37] https://www.youtube.com/watch?v=8qaJcrhTraA&t=687 — Francisco Javier Arceo (Baseten), Keep the Harness, Own Your Inference, AI Engineer Code Summit 2026 (workshop)
[38] https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026 — Google Cloud / Mandiant, M-Trends 2026 (Google Cloud Threat Intelligence blog)
[39] https://www.youtube.com/watch?v=UexsaUJzmjg&t=480 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[40] https://www.youtube.com/watch?v=UexsaUJzmjg&t=554 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[41] https://www.youtube.com/watch?v=UexsaUJzmjg&t=615 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[42] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=547 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[43] https://www.youtube.com/watch?v=AqT_7rw6aFI&t=231 — Anuj Tyagi (RingCentral), Observability for AI agents: Monitoring MCP servers, PlatformCon 2026 (recording)
[44] https://www.youtube.com/watch?v=AqT_7rw6aFI&t=477 — Anuj Tyagi (RingCentral), Observability for AI agents: Monitoring MCP servers, PlatformCon 2026 (recording)
[45] https://www.youtube.com/watch?v=WnRgG33hb1w&t=452 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[46] https://www.youtube.com/watch?v=WnRgG33hb1w&t=760 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[47] https://www.youtube.com/watch?v=AqT_7rw6aFI&t=680 — Anuj Tyagi (RingCentral), Observability for AI agents: Monitoring MCP servers, PlatformCon 2026 (recording)
[48] https://www.youtube.com/watch?v=AqT_7rw6aFI&t=911 — Anuj Tyagi (RingCentral), Observability for AI agents: Monitoring MCP servers, PlatformCon 2026 (recording)
[49] https://www.youtube.com/watch?v=CkplyS_ufJA&t=571 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[50] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=480 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[51] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=681 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[52] https://www.youtube.com/watch?v=Pa7x-LdaBdU&t=164 — Tyler Jang (Trunk), AI agents are just microservices with worse tooling, PlatformCon 2026 (recording)
[53] https://www.youtube.com/watch?v=Pa7x-LdaBdU&t=265 — Tyler Jang (Trunk), AI agents are just microservices with worse tooling, PlatformCon 2026 (recording)
[54] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=46 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[55] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=436 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[56] https://www.youtube.com/watch?v=ecsbsnHc-V8&t=794 — Sandeep Bharadwaj Mannapur (ServiceNow), Pre-deployment cost gates: A blueprint for AI-native FinOps 2.0, PlatformCon 2026 (recording)
[57] https://www.youtube.com/watch?v=2-DDjCAnAH0&t=462 — Henry Andrews (Mezmo), Stop duct-taping AI: Building a system of context for production, PlatformCon 2026 (recording)
[58] https://www.youtube.com/watch?v=WnRgG33hb1w&t=174 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[59] https://www.youtube.com/watch?v=CkplyS_ufJA&t=339 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[60] https://www.youtube.com/watch?v=GKhRC9CmQUA&t=373 — Joe Karlsson (env zero; CloudQuery), Let the agents deploy: Why autonomous infrastructure only works if governance is airtight, PlatformCon 2026 (recording)
[61] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=387 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[62] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=483 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[63] https://www.youtube.com/watch?v=yiQLU8RXhyw&t=656 — Nigel Douglas (Cloudsmith), Liz Rice (Isovalent), Joe Baguley (Broadcom) and a moderator, Security panel: Can your platform survive AI?, PlatformCon 2026 London (recording)
[64] https://www.youtube.com/watch?v=G2mafwjeUU8&t=755 — Drew Gutstein (GS.works), Ian Amit (Gomboc.ai), John Willis (AICIO), Mandi Walls (PagerDuty) and a moderator, The vulnerability apocalypse: AI broke the security playbook, PlatformCon 2026 New York (recording)
[65] https://www.infoq.com/presentations/production-rag-retrieval-architecture-evals — Lan Chu (Rabobank), Reliable Retrieval for Production AI Systems, QCon London 2026 (InfoQ presentation and transcript)
[66] https://www.youtube.com/watch?v=umbGIDc0LRI&t=665 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[67] https://www.youtube.com/watch?v=umbGIDc0LRI&t=760 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[68] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=79 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[69] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=166 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[70] https://www.youtube.com/watch?v=bQp756z71R0&t=546 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[71] https://www.youtube.com/watch?v=bQp756z71R0&t=1890 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[72] https://www.youtube.com/watch?v=bQp756z71R0&t=2215 — Alex Lebedev (PostHog), Our Agents Shipped 6,000 PRs. Now They Build Features, AI Engineer Code Summit 2026 (workshop)
[73] https://www.youtube.com/watch?v=jff02Et8VvA&t=1678 — Patrick Debois (Tessl), Multiplayer Software Factories, AI Engineer Code Summit 2026 (workshop-day talk)
[74] https://claude.com/resources/articles/auto-mode-default-in-claude-code — Anthropic (Claude), Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans (7 August 2026)
[75] https://metr.org/blog/2026-12-22-anthropic-control-assessment — METR, Anthropic monitoring and control assessment (22 December 2026)
