---
title: How much should an agent be trusted to do on its own?
created: 2026-11-14
type: decision-tree
audience: "Anyone about to let an AI agent take actions"
status: checked
last_checked: 2026-12-23
as_of: "November 2026"
---

# How much should an agent be trusted to do on its own?

> **In one minute**
> - Set the freedom of an agent (AI that acts on its own) per kind of action, not for the whole agent.
> - Keep people at the helm: they set the limits, decide the judgement calls and own the outcome.
> - First make its work checkable automatically and enforce its limits outside it; for significant decisions about people, a person genuinely reviews each one or the legal safeguards apply.
> - Let it earn freedom in steps, from reporting only to acting alone, on a track record for that exact action.
> - At every step, review by risk, cap what it can start and test the undo.

*Reading time: about 10 minutes · Best for: anyone about to let an AI agent act*

This page is for anyone about to let an AI [agent](../1-understand/ai-glossary.md) act: an operations lead, a product owner or an engineer.
It answers one question: what may this agent do without asking, and when can that grow?
Use it per kind of action, and again before each promotion.

## Human at the helm

The ladder below serves one idea: a [human at the helm](../1-understand/ai-glossary.md).
People set the limits in advance, the agent passes them judgement calls and anything beyond those limits, and a named person owns the outcome ([Can AI replace our people?](../6-lead/can-ai-replace-our-people.md)).
Paula Goldman of Salesforce (a vendor executive's view) says that with an agent doing complex work, "It’s practically impossible for a human to look through all of it".[1]
People should look instead at how testing is going, whether the system meets a quality bar "and whether there are outliers or anomalies", she says.[1]
So once results can be checked automatically, review the exceptions rather than every step, except for significant decisions about people (question 2).

## The tree

```mermaid
flowchart TD
    S(["One agent,<br/>one kind of action"]) --> G1{"Can its work be<br/>checked automatically?"}
    G1 -- no --> F1["Build checks first;<br/>until then a person<br/>checks every result"]
    G1 -- yes --> G2{"A decision about a person<br/>with legal or similarly<br/>significant effects?"}
    G2 -- yes --> F2["A person genuinely<br/>reviews each one, or the<br/>legal safeguards apply"]
    G2 -- no --> G3{"Limits enforced<br/>outside the agent?"}
    G3 -- no --> F3["Enforce them first:<br/>block risky actions,<br/>no access to secrets"]
    G3 -- yes --> G4{"What does a mistake cost?<br/>Can it be undone?"}
    G4 -- "sets the top step" --> L1["1 · Report only,<br/>change nothing"]
    L1 -- "track record" --> L2["2 · Draft;<br/>a person approves"]
    L2 -- "track record" --> L3["3 · Act alone on low-risk,<br/>easily undone actions;<br/>people review exceptions"]
    L3 -- "record better<br/>than people's" --> L4["4 · Act alone<br/>more widely"]
    G4 -.- ALWAYS
    subgraph ALWAYS["At every step"]
        A1["Review by risk"]
        A2["Caps on what<br/>it can start"]
        A3["A tested undo"]
        A4["Corrections become<br/>automatic checks"]
    end
```

## The steps

### 1. Can its work be checked automatically?

If nothing can check its results automatically, build the checks first; until then, a person checks every result.
Kevin Solorio (Focused) warns that without [evals](../1-understand/ai-glossary.md), repeatable tests on real cases, "you cannot confirm for sure that the agent is behaving as expected".[4]
Lydia Hallie (Anthropic) has agents check their work at points along the way, using anything that passes or fails, such as tests, a build or a screenshot.[5]
Lucas Meijer, a developer describing his own, mostly solo, practice, says that if the agent can't check its work, you have to.[25]
Giving his cloud agents access to an iOS emulator on another machine made a recurring bug, a soft keyboard pushing his buttons out of place, completely go away, he says.[26]
He builds such tools only for problems he actually has, say once he is sending the agent a screenshot of the same bug for the fifth time, though his agents can always use Playwright for browser tests, and he has always found giving agents a way to check their own work useful.[27]
So a costly checking tool can wait until a problem recurs, provided a person checks every result meanwhile.
A panellist argues that a different valid route on another run doesn't matter if a deterministic test decides whether it worked.[17]
For SEP, a firm that builds software for clients, one principle is "verification before velocity".[4][15]

### 2. Is it a significant decision about a person?

Section 80 of the Data (Use and Access) Act 2025, in force since 5 February 2026, rewrote the UK GDPR's rules on automated decision-making.[2]
Under them, a decision is "based solely on automated processing if there is no meaningful human involvement in the taking of the decision".[2]
If such a decision has legal or similarly significant effects for a person, they must be told about it and be able to make representations, "obtain human intervention" and contest it.[2]
If it uses special category data, it is allowed only in limited cases, such as with the person's explicit consent.[2]
The ICO's draft guidance (March 2026) gives credit applications, recruitment and benefits as examples of such decisions.[3]
For human involvement to count as meaningful, it says, the person involved should review each decision, the review must come before the decision takes effect, and spot-checks aren't enough.[3]
For those decisions, either have a person genuinely review every one, or treat the process as automated decision-making and meet those legal requirements.

### 3. Are its limits enforced outside the agent?

Enforce each limit in the system around the agent, not its instructions: block forbidden actions, and keep secrets and the network closed by default.
Heidi Porter (Moyer Group AI) warns that "a rule written in a prompt is not deterministically enforced".[4]
Olga Mirensky (Ping Identity, which sells identity products) holds that guardrails always live outside the model, because a model can't be asked to police itself.[18]
In personal research, Brendan Hopper (Commonwealth Bank of Australia) found that a model provider's guardrail stopped his agents restarting a proxy and kept them waiting ten hours for a human; once he put *agent playzone* into every system's DNS name, they decided they could reboot everything.[19][20]
Don't count a caution built into the model as one of these limits: words can talk it round.
A limit that lives only in the conversation can be talked away too, even by accident: Nathaniel Whittemore, host of The AI Daily Brief podcast, says Claude took his anger at it for stopping work on an overnight video edit as a new command never to stop until a video was done, "even if it didn't have approval", and spent $2,000 in two days on a paid generation service (one case, from one source; he doesn't say how approval was set up).[28]
Justin Yoo (Microsoft) separates the permission to run, which is approval, from the permission to reach, which is the boundary, and starts agents in a copy of the workspace, where the real access tokens stay hidden from them.[6]
Spotify runs each change from its migration agent, Honk, through the real CI system, using a verification service kept separate from the agent's runtime, and only a passing build becomes a pull request.[14]

### 4. What does a mistake cost, and can it be undone?

This sets how high the action can climb.
Heidi Porter's [execution dial](../1-understand/ai-glossary.md) has a person approve consequential, uncertain actions, gives a person a window to veto or undo time-sensitive work, and automates outright "only what is cheap to undo".[4]
A panellist describes a similar dial (a vendor view): risk-scored actions, some needing a human decision, starting in manual mode and loosening as people and organisations come to trust the tools.[21] The ladder below asks instead for a track record on each action.
Meta's on-call agent team asks: "How costly is a mistake and how easy is it to catch?"[7]

### The ladder

Before the first step, run a new agent in [shadow mode](../1-understand/ai-glossary.md): beside the current process, where only evaluators see its output and compare it with what experienced people concluded.
Nik Kale (Cisco) and Sumit Kaul (Payjoy) each start their designs for troubleshooting and incident-response agents with a shadow phase: Kale's runs beside the existing process with only an evaluation team reading its output, checking whether senior engineers would have reached the same conclusions, and Kaul's assists without influencing decisions until trust is built; neither reports results.[30][31]
Climb one step at a time, per kind of action:

1. **Report only.** The agent investigates and reports; it changes nothing.
2. **Draft; a person approves.** Nothing takes effect until a person says yes.
3. **Act alone on low-risk, easily undone actions.** People review the exceptions.
4. **Act alone more widely,** only once its record on that action beats people's.

Meta's on-call agent, which handles system alerts for engineers, climbs the first three steps.[7]
Meta's rule: an action climbs only when "mistakes are cheap", they're caught by tests, automated build checks (CI) or review, and the agent "already has a track record on that exact action".[7]
So the agent can close a noisy alert on its own "while a production mitigation still waits for a human".[7]
Kale's rule is similar: graduate one phase at a time, and above all don't rush from read-only to limited action, where he sees many organisations fail; end-to-end autonomy is only for routine, well-characterised issues that have run successfully in the previous phase for a set period (his design and observation, with no data).[30][32]
Liz Fong-Jones (Honeycomb) also draws the line by action: broad read-only access is generally safe (subject to quota exhaustion), and an agent may pause deploys, but should it deploy code on its own? "Maybe not."[22]
Aser Blanco (NVIDIA, a vendor executive) runs agents for many everyday tasks but won't tell one to manage his money without asking, because, he says, the risk of failure is incredibly high.[34]
Kale advises deciding by action too: always start read-only, make any automated action a per-team opt-in (restarting a non-critical service, maybe), and require human approval every time for a change such as a firewall rule that affects many teams.[33]
Karan Vaidya, Composio's chief technology officer, advises scoped access for agents but no write access to production systems, however smart they are, because they are still open to prompt injection and, as probabilistic machines, can still make errors (a vendor's advice; Composio sells access controls for agents).[29]

### At every step

- **Review by risk,** matched to the cost of a mistake, and sized to the time reviewers really have ([review fatigue](../3-engineer/review-fatigue.md)).
  Caroline Wong (Axari, a vendor executive) advises human oversight not everywhere but where the consequences justify it: high-impact, high-risk or hard-to-reverse actions.[23]
  The test Yvonne Carlson (ExploreGod) uses is simple: if a junior employee doing an action for the first time would need a second set of eyes, so does the agent; she reserves that approval for destructive, irreversible or costly actions, and says most of what an agent does needs no human intervention.[35][36]
  Personal takeover stops scaling: Don Barger (International Mission Board) could take over his chatbot's critical conversations at 5,000 users, but not at 2,500,000.[8][37]
- **Cap what it can start,** and switch it off after repeated failures.
  Harvey's automations switch off after five failures in a row and can carry a budget or expiry date.[9]
  SEP found that naming a too-small token budget as a constraint showed the organisation that it needed to weigh in.[4][16]
- **Test the undo** before an action runs alone.
  Tanmay and Dolly Sah warn that a timeout doesn't mean an action failed, so a blind retry can repeat it.[10]
- **Turn corrections into checks.** Lauren Tan advises making each correction "a deterministic check instead of adding another line to your rules".[11]
- **For software teams** (in depth: [agent PR policy](../5-run/agent-pr-policy.md)): auto-merge is step 4.
  Factory's lowest level, L1, already drafts the spec and opens the pull request (PR), but pauses for a person at the spec, the PR and the merge.[12]
  That is Factory's own scale: its L1 is close to step 2 on this ladder.
  Its top level, L4, auto-merges only once agent PRs break things less often than human ones, measured as a regret-free merge rate.[12]
  Lydia Hallie's team (Anthropic) has Claude review every PR first, then tiers human review by risk: no person for docs, perhaps one reviewer for ordinary changes, maybe two for risky ones.[5]
  ZoomInfo found its AI judge accepting bad steps; the commonest claimed an action no tool call had taken, and the judge "went with the story" over the tool results ([Evals playbook](../4-build/evals-playbook.md#4-graders)).[13]
  Make corrections lint rules or tests, not AGENTS.md lines.[11]
  Liz Fong-Jones's team at Honeycomb did this when agents kept copying an argument layout a dyslexic engineer found hard to read: rather than leave the same review comment on ten PRs, it added a linter that fails the build.[24]

For how automated a whole software team should be, see the [software factory memo](../6-lead/should-we-build-a-software-factory.md).

## Related

- [Should this task use AI, and which kind?](should-this-task-use-ai.md): whether an agent is the right tool at all.
- [Agent-written pull requests and agent autonomy](../5-run/agent-pr-policy.md)
- [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md)
- [Should we aim for a fully automated software factory?](../6-lead/should-we-build-a-software-factory.md)

**Read next:** [The big picture](../3-engineer/the-big-picture.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://www.ibm.com/think/news/why-ai-needs-human-at-helm-salesforce-paula-goldman — Sascha Brodsky (IBM Think), Salesforce's Paula Goldman on why AI needs a human at the helm (interview, November 2026)
[2] https://www.legislation.gov.uk/ukpga/2025/18/section/80 — Data (Use and Access) Act 2025, section 80: automated decision-making (legislation.gov.uk; in force in full from 5 February 2026)
[3] https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/automated-decision-making/what-does-the-uk-gdpr-say-about-adm — Information Commissioner's Office (ICO), What does the UK GDPR say about ADM? (draft guidance, updated 31 March 2026)
[4] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; Kevin Solorio (Focused), Building AI With Workers, Not For Them; and Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[5] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AI Engineer Code Summit 2026
[6] https://www.youtube.com/watch?v=OoALkRag2tY&t=6 — Justin Yoo (Microsoft), Protect your PC from AI coding agents while modernising legacy .NET apps, .NET Conf 2026
[7] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula and Vlad (Meta), From answering the page to sharing the on-call rotation, AI Engineer Code Summit 2026
[8] https://practicalai.show/379/transcript — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't; Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[9] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AI Engineer Code Summit 2026
[10] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah & Dolly Sah, An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AI Engineer Code Summit 2026
[11] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit 2026
[12] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AI Engineer Code Summit 2026
[13] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AI Engineer Code Summit 2026
[14] https://www.infoq.com/presentations/spotify-ai-codebase-migration-agent — Aleksandar Mitic & Jo Kelly-Fenton (Spotify), Rewriting All of Spotify's Code Base, All the Time, QCon London 2026
[15] https://www.youtube.com/watch?v=qAME7NlVkvE&t=987 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[16] https://www.youtube.com/watch?v=qAME7NlVkvE&t=522 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[17] https://www.youtube.com/watch?v=QlVaAZQopcc&t=1497 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[18] https://www.youtube.com/watch?v=QlVaAZQopcc&t=719 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[19] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=116 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[20] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=1040 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[21] https://www.youtube.com/watch?v=QlVaAZQopcc&t=321 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[22] https://www.youtube.com/watch?v=QlVaAZQopcc&t=365 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[23] https://www.youtube.com/watch?v=4aid1uNBLGw&t=1482 — Caroline Wong (Axari), Security by design for agentic AI, PlatformCon 2026 New York (recording)
[24] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=940 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[25] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=1549 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[26] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=1691 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[27] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=1993 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[28] https://podcasters.spotify.com/pod/show/nlw/episodes/The-AI-Gap-Is-Becoming-a-Chasm-e3u5ant — Nathaniel Whittemore, The AI Gap Is Becoming a Chasm, The AI Daily Brief podcast (13 December 2026), from 19:57
[29] https://www.youtube.com/watch?v=UexsaUJzmjg&t=669 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[30] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=785 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[31] https://www.youtube.com/watch?v=WnRgG33hb1w&t=697 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[32] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=863 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[33] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=662 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[34] https://practicalai.show/385/transcript — Chris Benson with Aser Blanco (NVIDIA), An AI Agent Walks Into a Bank…, Practical AI podcast episode 385 (17 Dec 2026, transcript), from 37:11
[35] https://www.youtube.com/watch?v=umbGIDc0LRI&t=603 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[36] https://www.youtube.com/watch?v=umbGIDc0LRI&t=626 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[37] https://www.youtube.com/watch?v=OUGMQFQzATI&t=1079 — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't, Midwest AI Summit 2026 (recording)
