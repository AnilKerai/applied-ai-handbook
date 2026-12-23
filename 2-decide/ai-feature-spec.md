---
title: AI feature spec template
type: template
created: 2026-11-14
audience: Product owners and engineers proposing an AI feature
status: checked
last_checked: 2026-12-23
as_of: "November 2026"
---

# AI feature spec template

> **In one minute**
> - Use this template for any feature where AI drafts, decides or acts.
> - Fill it in after the intake checklist and before any code, with the people who will use the feature.
> - It turns the checklist answers into commitments the team builds and tests against.
> - It covers a named owner, data, tests, human checks, safety rules in code, costs, rollout and reversing it.
> - Keep it short, especially for a small feature, and list unknowns as open questions rather than guessing.

*Reading time: about 10 minutes · Best for: product owners and engineers*

Run the [AI intake checklist](ai-intake-checklist.md) first.
A line or two per section suits a small feature, and unknowns go under Open questions (section 16).

## The template

*Copy everything from here to the end of section 16 into a new document.*

- **Feature:**
- **Proposer and date:**
- **Status:** draft / agreed / in pilot / live / retired
- **Intake checklist answers:** link

### 1. Problem and user

*Who does this job today, what goes wrong, and how do we know? Name the users who helped write this spec. Describe the problem without mentioning AI.*

### 2. Why AI (better or more efficient)

*Today's baseline for quality, cost and time, and the result we expect instead. If AI makes the result neither better nor more efficient, stop here.*

### 3. Charter check ('never' list)

*Confirm the feature touches nothing on our 'never' list. Note anything it comes close to, and how we stay clear of it.*

### 4. Accountable owner and data steward

*One named person accountable for every output, and the named steward of each dataset the feature uses. A committee or a department is not an owner.*

### 5. Data sources and freshness

*Each system of record the feature reads, who owns it, and how current it must be. Say how facts are fetched at the moment of use, rather than taken from the model's memory.*

### 6. Mechanism chosen and why (rules / ML / decision model / workflow + LLM / bounded agent)

*The mechanism for each step, and why each simpler option was not enough. A bounded agent needs its tools, limits and stopping rules listed.*

### 7. Acceptance criteria and eval plan

*Testable criteria, written before the build. The eval set: real cases labelled with users, worst cases included. How cases are graded (code checks, people, or an AI judge we have measured), the pass bar, and the worst single result we accept.*

### 8. Execution dial and human role

*For each action: a person approves first, the system acts above a confidence threshold and escalates the rest, it acts with an undo window, or it acts alone. Who reviews what, at what volume, and how we stop reviews becoming a rubber stamp.*

### 9. Guardrails in code (where enforced)

*Each rule the feature must never break, and the gate, check, limit or permission that enforces it. A rule that lives only in a prompt does not count.*

### 10. Security and data handling

*What the AI can reach, with which credentials and for how long. If it acts for a person, how that person's identity and consent are checked, and whether the records name both the AI and the person. What data leaves our environment and under which contract terms. Confirm that no session combines private data, untrusted input and a way to send data out.*

### 11. Observability (trace ID on the business record)

*What we record on each run, and how the trace ID is stored with the business record it changed, so we can tell a reply from an outcome that actually succeeded.*

### 12. Failure handling and undo

*What happens on a timeout, a wrong answer or a partial failure. How each action is undone, and when that undo was last tested.*

### 13. Cost budget and caps

*Expected cost per task and per month. Hard caps on spend, runs and retries, and who is alerted when a cap trips.*

### 14. Rollout and adoption (in existing tools, with users)

*Where users will meet the feature (inside a tool they already use), the pilot group, any shadow or limited launch, and how users report problems.*

### 15. Maintenance and reversibility

*Who runs it after launch. When the evals re-run (at least on every model, prompt or data change). What switching it off or reversing it would cost.*

### 16. Open questions

*Decisions not yet made, each with an owner and a date. Record decisions taken, and options rejected, here too, so the spec stays the one record of the design.*

## Why each section is here

A written spec matters more when AI does the building or the deciding. Michael Washington (Microsoft MVP) lets AI write all of an app's code but none of its design, because "if you don't decide, the AI will."[1] Doug Clauson (AWS) finds that with agents "quality really becomes a testing problem."[2] McKenna Barlow (Microsoft) generates tests from the written requirements, rather than "asking the code whether it agrees with itself".[3]

1. **Problem and user:** Kevin Solorio (Focused) builds *with* frontline workers, not *for* them through a proxy such as a product owner who interprets what users said.[4]
2. **Why AI:** Mark Lay (Noblis) wants a better or more efficient result, "and if you don't get either of those, you really shouldn't put it in AI."[5]
3. **Charter check:** Don Barger (International Mission Board) says his team wrote its AI charter "Before we ever write one line of code", and still uses it to decide what it will never do.[5][27]
4. **Owner and steward:** Lay's premise is that accountability can't be handed over to AI; Noblis named about 30 data stewards for its critical datasets.[5]
5. **Data:** Heidi Porter (Moyer Group AI) warns that stale data will "quietly give you the wrong answers", and that "Grounding is only as good as the data behind it."[4]
6. **Mechanism:** Porter chooses rules, classic machine learning, a decision model or an LLM per task,[4] and Chinmay Goyal (Glean) asks whether the output can be listed in advance.[6]
7. **Acceptance and evals:** Solorio holds that, without evals, an agent is still only a proof of concept, and Porter that averages can mask a bad result.[4] Barlow warns that a misread requirement can put "that same misunderstanding" in code and tests alike, so criteria come from the spec.[3] Brian Kennedy (ZoomInfo): "We had trusted our judge until we measured it."[7]
8. **Execution dial:** Porter sets autonomy like a dial and reserves full automation for actions that are cheap to undo; people reviewing thousands of items can fall into "rubber stamping fatigue".[4]
9. **Guardrails:** Porter warns that a rule written in a prompt is not guaranteed to be enforced.[4] Cam Soper (Pulumi) concluded that a rule in an agent's instructions is no more than a suggestion.[8]
10. **Security:** Yvonne Carlson (ExploreGod) calls for least privilege, time-bound credentials, default-deny boundaries and sandboxes.[9][28] She also wants secrets and personal data kept out of an agent's reach unless the task truly requires them.[29] Simon Willison's *lethal trifecta* is private data, untrusted content and a way to send data out in one agent.[10]
    Advait Patel (Broadcom) argues that each agent is a new identity that needs its own short-lived, scoped tokens, that its limits belong at the tool layer rather than the prompt, and that a structured trace of every action should serve as audit evidence.[17]
    Caroline Wong (Axari, a vendor executive) says one of the commonest mistakes she sees is agents running on shared credentials, such as a shared service account, a reused API key or a person's own login; she advises giving each agent its own identity and, wherever possible, short-lived credentials.[24]
    Charlie Meyer (Cognition, a vendor engineer) runs his own agent as himself, through what he calls a service user or personal access token, by choice: he calls the setup governable, since the agent can't look at threads he shouldn't be in, and says it gets significantly smarter the more access it has; he reports no incident either way.[30][31]
    Eric Paulsen (Coder, a vendor view) advises tying the developer's identity to the agent from sign-in, and logging the agent's own identity beside it.[25]
    Kim Maida (Keycard) shows why the person behind the agent matters too, in a vendor demo: an agent asked to file an expense on her behalf named her in the memo, but she hadn't signed in, so the system recorded the agent as the filer.[19]
    In her fix, the person signs in and consents to delegate a subset of their permissions to the agent,[20] and each tool call gets a token scoped to that call.[21]
    Sriharsha Rayasa (ClearRoute, a consultancy) demonstrates a similar delegation, without a consent step: the orchestrator exchanges the user's token for an on-behalf-of token that names the orchestrator as the actor; he explains that it asks only for the scope the prompt needs, a subset of the user's.[26]
    The OAuth 2.0 Token Exchange standard describes delegation as the actor keeping "its own identity separate from" the person it acts for ([delegation](../1-understand/ai-glossary.md)).[22]
11. **Observability:** Shweta Iyer (Microsoft) showed an agent call succeeding while the business write rolled back; her API returns a trace ID with each business request ID, she persists the trace ID in her database as a durable correlation value, and she says to "make any completions explicit".[11]
12. **Failure and undo:** Tanmay Sah: "A timeout tells us that the response didn't arrive, not that the operation failed."[12]
13. **Cost:** SEP, a firm that builds software for clients, saw a client's prototype stall partly because the token budget covered only a couple of days' work.[4][23]
    Harvey lets automations carry a budget or expiry date "because when no one's watching, an agent can start thousands of tasks too."[13] Willison argues pay-per-use services should ship with hard budget caps switched on.[14]
    Erik Peterson (CloudZero) says the companies CloudZero looked at had budget alerts that nobody paid attention to, and warns that there is no per-call or per-user limit on AI spend.[18]
14. **Rollout:** Darren Taillie's data agent at AeroCore took off once it moved into Microsoft Teams: "No one likes an extra login."[5] Solorio says that people who helped build a tool can become its champions.[4]
15. **Maintenance:** Lay asks "do they have the capacity to keep running what they deployed?"[5]
    Porter advises designing systems so that the model is the easiest part to replace, and re-evaluating after a swap.[4]
    That re-evaluation matters: ByteDance Seed's HarnessDev study found one model-built harness fell sharply when a different model ran it, though others improved ([Evals playbook](../4-build/evals-playbook.md#8-when-to-re-run)).[15]
16. **Open questions:** Washington keeps accepted and rejected decisions in his master plan, and when something breaks he fixes the spec files and regenerates.[1] Rajath Kotyal (AWS): "Check the spec always before you pass it down to the agent."[16]

## Related

- Start with [AI intake checklist](ai-intake-checklist.md); [Should this task use AI, and which kind?](should-this-task-use-ai.md) and [How much should an agent be trusted to do on its own?](how-much-autonomy-for-an-agent.md) help with sections 6 and 8.
- [Evals playbook: how to build and run evals for an AI feature or agent](../4-build/evals-playbook.md) helps with section 7 and [Running AI in production](../5-run/ai-in-production-runbook.md) with sections 11 to 13; use [AI failure modes: a pre-mortem checklist](ai-failure-modes-premortem.md) to test a finished spec.
- [Agent-written pull requests and agent autonomy](../5-run/agent-pr-policy.md) if coding agents will build it; [AI glossary](../1-understand/ai-glossary.md) for terms.

**Read next:** [AI failure modes: a pre-mortem checklist](ai-failure-modes-premortem.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://www.youtube.com/watch?v=TF6qzdKwl84&t=29691 — Michael Washington (Microsoft MVP, BlazorHelpWebsite.com), What NOT to AI: Hand-Crafting Your App's Core Foundation, .NET Conf 2026
[2] https://ai.engineer/code/2026/talks/doug-clauson — Doug Clauson (AWS), Ship More as a Team of One with Kiro Crew, AI Engineer Code Summit 2026
[3] https://www.youtube.com/watch?v=fKnZotxlEec&t=6 — McKenna Barlow (Microsoft), Test Smarter: AI-Assisted Testing for Modern .NET, .NET Conf 2026
[4] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; Kevin Solorio (Focused), Building AI With Workers, Not For Them; and Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[5] https://practicalai.show/379/transcript — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't; Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[6] https://ai.engineer/code/2026/talks/chinmay-goyal — Chinmay Goyal (Glean), Beyond Generation: Fast, Structured AI Decisions with Jev at Glean, AI Engineer Code Summit 2026
[7] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AI Engineer Code Summit 2026
[8] https://www.youtube.com/watch?v=utUNTsYMkWs&t=24176 — Cam Soper (Pulumi), Infrastructure as (Actual) Code with C# 15 and .NET 11, .NET Conf 2026
[9] https://midwestaisummit.com/yvonne-carlson — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (abstract)
[10] https://simonwillison.net/2025/Jun/16/the-lethal-trifecta — Simon Willison, The lethal trifecta for AI agents
[11] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[12] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah and Dolly Sah (organisation not stated), An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AI Engineer Code Summit 2026
[13] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AI Engineer Code Summit 2026
[14] https://simonwillison.net/2026/Oct/3/default-hard-budget-caps — Simon Willison, Default hard budget caps
[15] https://arxiv.org/abs/2609.01437 — ByteDance Seed, HarnessDev (arXiv 2609.01437)
[16] https://ai.engineer/code/2026/talks/online-aws-specification-analyzer — Rajath Kotyal (AWS), Specs have bugs too, AI Engineer Code Summit 2026
[17] https://www.infoq.com/presentations/zero-trust-ai-agents-production-security — Advait Patel (Broadcom), Zero Trust Agent Systems that Pass Audits and Still Ship, QCon AI Boston 2026
[18] https://www.infoq.com/presentations/ai-cloud-cost-economics — Erik Peterson (CloudZero), You Can't Trust Your AI Bill. And Neither Can I, QCon AI Boston 2026
[19] https://www.youtube.com/watch?v=YqJ4asgj1R8&t=1602 — Kim Maida (Keycard) and Mason Egger (Temporal), Stop Giving Your AI Agents API Keys (workshop), AI Engineer YouTube channel
[20] https://www.youtube.com/watch?v=YqJ4asgj1R8&t=136 — Kim Maida (Keycard) and Mason Egger (Temporal), Stop Giving Your AI Agents API Keys (workshop), AI Engineer YouTube channel
[21] https://www.youtube.com/watch?v=YqJ4asgj1R8&t=1424 — Kim Maida (Keycard) and Mason Egger (Temporal), Stop Giving Your AI Agents API Keys (workshop), AI Engineer YouTube channel
[22] https://www.rfc-editor.org/rfc/rfc8693 — IETF (M. Jones, A. Nadalin, B. Campbell, J. Bradley and C. Mortimore), RFC 8693: OAuth 2.0 Token Exchange
[23] https://www.youtube.com/watch?v=qAME7NlVkvE&t=481 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[24] https://www.youtube.com/watch?v=4aid1uNBLGw&t=1026 — Caroline Wong (Axari), Security by design for agentic AI, PlatformCon 2026 New York (recording)
[25] https://www.youtube.com/watch?v=Qjw0PSoVsJk&t=1089 — Eric Paulsen (Coder), AI governance for developers: deploying autonomous coding agents, PlatformCon 2026 London (recording)
[26] https://www.youtube.com/watch?v=7ZtXRUkg7pA&t=2209 — Sriharsha Rayasa (ClearRoute), Who is that agent? Identity and authentication for agentic workloads, PlatformCon 2026 workshop (recording)
[27] https://www.youtube.com/watch?v=OUGMQFQzATI&t=579 — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't, Midwest AI Summit 2026 (recording)
[28] https://www.youtube.com/watch?v=umbGIDc0LRI&t=358 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[29] https://www.youtube.com/watch?v=umbGIDc0LRI&t=886 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[30] https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=1261 — Charlie Meyer and Giovanni D'Antonio (Cognition), Do it All with Devin, AI Engineer Code Summit 2026 (workshop)
[31] https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=599 — Charlie Meyer and Giovanni D'Antonio (Cognition), Do it All with Devin, AI Engineer Code Summit 2026 (workshop)
