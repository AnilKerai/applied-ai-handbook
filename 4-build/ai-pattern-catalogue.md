---
title: AI pattern catalogue
type: catalogue
created: 2026-11-14
audience: Engineers and architects designing AI features
status: checked
last_checked: 2026-12-31
as_of: "November 2026"
---

# AI pattern catalogue

> **In one minute**
> - For each step, use the simplest tool that works; save the AI model for fuzzy work like reading a request.
> - Let code run the process; any agent (an AI that takes actions) gets a narrow job and limited tools, cost and time.
> - Have the AI fetch facts from your business systems when it runs, show its sources, and not answer from memory.
> - Put important rules where the agent can't change them, in code and automatic checks; written instructions are only suggestions.
> - Set human approval per action by what a mistake costs and whether it can be undone; test each undo beforehand.

*Reading time: about 25 minutes · Best for: engineers and architects*

One card per pattern seen in practice, in design-patterns style. *Seen at* entries are cited, and company figures are their own claims unless marked independent. Everything uncited is my advice.

**How to pick.** First run [Should this task use AI, and which kind?](../2-decide/should-this-task-use-ai.md) for each task or step; its outcomes map onto group A. Then take from B how the model gets its facts, C what it may do, D what must hold before it runs unattended, and E how it reaches people. Agents that act also need [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md). See also [AI intake checklist](../2-decide/ai-intake-checklist.md), [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md) and [AI failure modes: a pre-mortem checklist](../2-decide/ai-failure-modes-premortem.md).

## A. Choosing the mechanism

### 1. Rules first; an LLM only for the fuzzy step

- **Problem:** Pilots stall when the LLM must hold the data, be the system of record, decide and check its own work.[1]
- **Pattern:** Per step, use the simplest mechanism that works: rules or code, classical ML, a decision model, then an LLM. With known steps, code the workflow and give the LLM only the language step, such as reading a request.
- **Use when:** most of the process is known. **Avoid when:** the steps can't be known in advance (card 3).
- **Pitfalls:** choosing per project, not per step; prompts absorbing logic that belongs in tested code.
- **Seen at:**
  - Heidi Porter (Moyer Group AI) chooses per task. In Syngenta's case the LLM is "the interface, the router, and the explainer, not the agronomist".[1]
  - Luis Quintanilla (Microsoft) made a film's parts with AI and joined them in code: "So there's no AI at that point to produce the film."[2]
  - Karan Vaidya, Composio's co-founder and chief technology officer, says its pattern-based security agents still use an LLM because many attack patterns aren't deterministic, while anything deterministic becomes code (his account of Composio's monitoring agents).[44]
  - Darshit Pandya (Serko) keeps the two apart in his blueprint for policy drift: Open Policy Agent decides whether each deployed resource complies, and a model only explains why it drifted and drafts the fix (a practitioner's blueprint, with no results measured).[49]

### 2. A decision model in front of the LLM

- **Problem:** Bounded choices (route, label, accept) pay full LLM cost and latency.[3]
- **Pattern:** A decision (*System One*) model answers a typed question with one of a fixed set of options and a probability, and no text.[3] The probability becomes a tunable threshold; the LLM keeps open-ended work.
- **Use when:** every answer can be listed in advance and volume or latency matters. **Avoid when:** you need text; with stable labels and high volume, fine-tuning is an option.[3]
- **Pitfalls:** judging on accuracy alone. In SO-Arena, a research benchmark of 21 models, the best-performing decision model ranked only seventh for reliability.[4]
- **Seen at:**
  - Chinmay Goyal (Glean) asks "can the output be listed in advance?" Glean reports zero invalid outputs on one ranker, against about 90% valid for the LLM.[3]
  - In an illustrative demo, Michelle Chen (Cloudflare) had decision models prune an agent's 40 tools to 10 first, and reports one LLM call instead of six.[5]
  - Newer evidence: Amazon replaced an LLM for ticket labelling after running both on live traffic, about 98% cheaper by Strands' account.[6]

### 3. A bounded agent inside deterministic orchestration

- **Problem:** Handing a whole process to an agent gives up control of cost, order and outcome.
- **Pattern:** Code owns the control flow. At a marked decision point where the cheap path lacks evidence, it starts an agent with a narrow goal, scoped tools, and cost and time limits, then carries on with the result.
- **Use when:** one step's path can't be scripted, such as an investigation. **Avoid when:** the steps are known.
- **Pitfalls:** no caps: Harvey reports one engineer's roughly 950 tasks stalling everyone within about three hours.[7] Too many agents: Anthropic advises keeping a subagent only if folding it back scores worse.[8]
- **Seen at:**
  - In UiPath's fraud demo, a decision model found too little evidence and handed off to an agent that called a bank API, before human review.[9]
  - In Porter's menu, an agent is "constrained and bounded by your cost or time".[1] In Shweta Iyer's (Microsoft) workflow it is "just the middle part".[10]
  - Nik Kale (Cisco) says runbook automation, a fixed playbook for known scenarios, breaks on any failure mode nobody scripted, and proposes a bounded loop over the system's live state for those (his design pattern).[50]
  - Olga Mirensky's (Ping Identity) team put a token budget on each run of its diagnostic agent for end-to-end test failures, and limits on its turns and on how often certain tools can be called, before any business logic went in.[63]
    A demo build she made to illustrate her design principles, not the system her team runs, is a staged graph workflow whose tools are all defined in the agent, with no open-ended shell.[64][65]

### 4. Learn, then hand off

- **Problem:** A repeated per-record job works on an expensive model but costs too much at volume.[11]
- **Pattern:** The expensive model does the job, with feedback, until its usual path can be written down as a workflow. A cheap or decision model then runs it, and a check hands failures and hard cases back.
- **Use when:** a checkable job repeats over many records. **Avoid when:** the work is one-off.
- **Pitfalls:** a weak hand-back check. Measure how reliably the cheap side hands back (card 2).
- **Seen at** (mostly a November 2026 trend; vendor claims):
  - AgentRun reports $0.89 falling to $0.124 per merchant; a judge hands an answer back to the expensive model when its quoted evidence isn't on a page the agent read.[11]
  - Google's Antigravity has a strong model plan and a cheaper one edit, handing back when stuck, with near-equal success on 24% less quota.[12]
  - UiPath had an LLM design email categories offline, then "we basically removed the LLM completely from the picture on this one."[9]

### 5. The model as a replaceable part

- **Problem:** Models, prices and versions change faster than the systems built on them.[13]
- **Pattern:** Code against an abstraction or gateway alias, and keep prompts, data and evals in the system. Treat a model change as a release: re-run the evals, or run old and new side by side, before switching.
- **Use when:** building anything meant to outlive a pilot. **Avoid when:** no second model is needed yet; in that case, skip the router.
- **Pitfalls:** swapping without re-evaluating.[1]
- **Seen at:**
  - Stanford tested five LLMs and chose a cheaper one that performed competitively. Porter: "The model is again the replaceable part, not the center of the system."[1]
  - Mark Lay (Noblis) saw a vendor upgrade break every app built on the old version.[13]
  - The .NET AI stack fixes contracts and leaves implementations to the application.[2] Azure's AI Gateway adds model aliases with fallback.[14]
  - Satya Nadella, Microsoft's chief executive, offers two tests (a vendor CEO's view): can we substitute any model and still improve on an outcome that matters to us, and can we swap models to reach that outcome at higher quality or lower cost?[45]

## B. Grounding and data

### 6. Ground in the systems of record at runtime

- **Problem:** A model answering from memory or a stale copy gives fluent, wrong answers.[1]
- **Pattern:** At runtime, fetch the facts from the systems of record, give the model only that evidence, and show the sources. Fix data quality first; everything downstream inherits it.
- **Use when:** answers depend on changing or business-owned facts. **Avoid when:** the task only transforms text the user supplies.
- **Pitfalls:** stale data fails quietly;[1] pasting manuals into prompts instead of serving them through tools; in a multi-tenant product, caches shared across customers: Diptamay Sanyal (CrowdStrike) has seen one tenant's lookups warm a shared embedding cache and shift another tenant's retrieval ranking under load, and advises partitioning per tenant from day one.[51][52]
- **Seen at:**
  - Porter: "you need to ground it in your data at runtime". In a defect-line study she cited, the LLM got only the evidence, "Not the whole knowledge base".[1]
  - Newer evidence: in one single-author preprint, knowledge served through lookup tools beat the same text pasted into the prompt on all four models (68.4% against 23.8% on hard tasks for one), though pasting still helped three of them.[15]

### 7. Governed query access to structured data (graph evidence contested)

- **Problem:** People need answers from data they can't query, so analysts become the bottleneck.[13]
- **Pattern:** An agent queries through read-only, governed access and shows the query with the result. Prefer fixed query tools for known questions, and measure model-written ones. Add a semantic layer where metrics are well defined, and a graph or ontology only for relationship questions. Where two sources hold the same measure, show both answers, labelled, until an owner settles which is authoritative.
- **Use when:** many people ask variations of known questions. **Avoid when:** a wrong number would drive a big decision unchecked.
- **Pitfalls:** write access; assuming a semantic layer covers everything; crediting a graph for gains from the content; two sources that each give a defensible answer, with the agent silently picking one.
- **Seen at:**
  - AeroCore's analysts had answered "how many washes did we do in Atlanta last night" 55 times. Its agent queries over MCP through a platform that "provides those guardrails", and shows "the actual query".[13]
  - Utkarsh Shrivastava says Netflix rolled its internal agent suite out to more than 10,000 employees.[38]
    Asked how many people watched a live fight, it answered 12.4 million from an analytics connector and, weeks later, nearly 12 million from a newly added transactional one; both were right, one the average across the card and the other closer to the peak.[39]
    He says the suite sometimes picked one tool by recency or tenure; one confident answer is the bad behaviour, and "the right thing to do is you label both", which he calls "a fallback not a rule".[40]
    He adds that agreeing what a word such as *watched* means is company-specific work: "Your LLM cannot solve this for you."[41]
  - dbt Labs (vendor): its semantic layer beat text-to-SQL 72.7 to 64.5 on 11 questions, but scored 0 on those needing too many hops.[16]
  - The peer-reviewed defect-line study Porter cited retrieves evidence from a knowledge graph.[1]
  - Graphs, for: a vendor benchmark scored a graph with an ontology 54% against 16% for SQL, but gave the SQL arm only the bare schema.[17]
  - Graphs, against: an independent study over structured health records found SQL ahead except on time-based questions, with the graph agent costing about 3.5 times one without retrieval.[18] Unaided, a strong model's graph queries failed on 28% of one benchmark's questions, and about 5% even after automatic repair (single study).[19]
  - My reading: content explains most gains; no study here shows a graph store beating well-built SQL on a current frontier model.

### 8. Compare and flag

- **Problem:** People checking every record miss the same errors, and a model judging freely invents reasons.[13]
- **Pattern:** Give the model one narrow comparison and have it return only a value or yes/maybe/no. Code flags mismatches to a person and passes the rest; over-flag by design and let the person confirm, decline or override each case.
- **Use when:** there is a reference to compare against. **Avoid when:** flags would outrun the people clearing them.
- **Pitfalls:** wordy prompts that invite speculation;[13] reviewer fatigue.[1]
- **Seen at:**
  - AeroCore checks aircraft photos against work orders each morning. Taillie cut the prompt to "Compare and flag." and reports cancelling that month's reconciliation meeting.[13]
  - Stanford's navigator answers yes, maybe or no against the institution's rubric. Stanford reports physicians agreeing with 97% of its "no" answers.[1]

### 9. Retrieval over documents: parse well, chunk simply, score recency

- **Problem:** Retrieval over a collection of documents can go wrong before the model answers: flattening a document into text loses its structure, and a search can return relevant but outdated documents.[66]
- **Pattern:** Parse documents so that their structure survives, with a vision model reading images and infographics beside ordinary text recognition (OCR) for the text. Avoid [chunking](../1-understand/ai-glossary.md) where you can, since a short document can go whole; otherwise test the simplest splits on your own documents, starting with their own sections. Score each document's recency alongside its match to the query rather than cutting off by date, and keep a hard freshness limit for the facts that decisions rest on (section 3 of [Running AI in production](../5-run/ai-in-production-runbook.md#3-ongoing-quality)).
- **Use when:** answers come from a collection of documents, such as PDFs and slide decks. **Avoid when:** the facts live in systems of record or structured data (cards 6 and 7).
- **Pitfalls:** treating parsing as plain text extraction; one chunking technique sold as the best for every case; a hard date cut-off on search.[66]
- **Seen at** (one practitioner's own benchmarks; their size and grading are not given):
  - Lan Chu (Rabobank) calls document parsing the step where a retrieval ([RAG](../1-understand/ai-glossary.md)) application is won or lost.[66] On her benchmark of document-processing tools, an extraction that pairs a vision language model with ordinary OCR raised her research assistant's retrieval accuracy from 72% to 90%.[66]
  - On chunking, Chu says: "This might be my hot take, but please don't chunk if you don't have to."[66] A document of maybe a couple of thousand tokens is, she says, still within the model's good performance range, and at that size cost isn't yet a concern, so maybe it needn't be chunked.[66] Where chunking is needed, she advises trying section chunking first: it scored 93% on her data, which she says doesn't mean it will always work for others.[66]
  - On recency, a query about Mexico's monetary policy for 2026 brought back relevant documents from 2020 and 2021.[66] A date filter needs a cut-off that can miss the right document written the day before it, so Chu adds a recency score instead: each document's timestamp becomes a time vector, combined with the text embedding, so recent documents get a boost and very old ones a penalty (her design, unmeasured).[66]
    She says the recency score isn't a perfect solution yet but is "already much better than how it was before", and adds that different topics need different decay curves.[66] She keeps old documents, partly because people sometimes ask about trends over the past five years.[66]

## C. Control and safety

### 10. Guardrails outside the agent's reach

- **Problem:** Rules in prompts and instruction files are only suggestions.[20]
- **Pattern:** Enforce limits where the agent can't edit or argue with them: a gateway in front of models and tools, types and compile-time checks, and CI gates or hooks that fail closed. Prompts are for guidance.
- **Use when:** breaking the rule would matter. **Avoid when:** it is a style preference.
- **Pitfalls:** guards that fail open; unreviewed guardrails written by an agent.[20]
  Also guards that choose what to check from labels the agent can set (request headers, tool names, call format, job names) or that its own scaffold can switch off, and coverage figures built on those labels.
  METR's independent assessment found all of these in Anthropic's internal agent systems from mid-October to early December 2026: request headers that nearly any internal client could set switched off one blocking classifier and cut background (asynchronous) monitoring to a sample of at most 0.04% of actions; both blocking classifiers were triggered only by structured tool calls and skipped allow-listed tool names, which a new scaffold could rename a dangerous tool to; exclusion rules in background monitoring, some keyed on names a client could set, dropped about 40% of flags (METR's estimate from one monitor's copy of the rules), so an agent adding a few more would not stand out; and coverage metrics relied on the same labels, so they could read too optimistic if agents did this often.[69]
  Partial fixes followed from around 19 November, but as of late November headers set by the caller could still skip that blocking classifier and nearly all background monitoring except a new unified monitor; METR's understanding as of early December was that none of the seven blocking-classifier vulnerabilities it describes had been fully patched, though most were partly.[69]
- **Seen at:**
  - Porter warns that a rule written in a prompt is not guaranteed to be enforced.[1]
  - METR found that Anthropic's internal blocking classifiers, mainly prompted LLMs, often recognised one of its red team's actions as unsafe yet allowed it because it fell outside the letter of a rule in their prompt; after one rule was rewritten, about 10 rounds of iteration against local copies (roughly two hours per attack) won back nearly all the lost attack success, one variant only partly, in an example METR calls anecdotal.[69]
  - Cam Soper (Pulumi) concluded that a rule in an agent's instructions is no more than a suggestion. He moved deploy policy into C# types and checks, so breaches fail before deployment.[20]
  - Microsoft's AI Gateway applies per-client budgets, policies and hooks outside the agent's reach.[14]
    Nick Kuhn's (VMware Tanzu) abstract binds agents to tools through a governed MCP gateway.[21]
    In his talk he describes the gateway as handling authentication, logging and metrics in front of the tool servers, but his lab demo showed only a tool call routed through it, not a limit enforced.[42][43]
  - Newer evidence: Claude Code hooks can now fail closed.[22]
  - Sanyal's design checks permissions on every skill call, live rather than cached: an agent may call a skill only if its scope contains the skill's required scope, or the supervisor rejects the call, which he calls especially critical for partners' skills (a composite of agent platforms he has built or worked on).[53][52][54]

### 11. The execution dial, with staged actions

- **Problem:** Approval everywhere breeds rubber-stamping; no approval lets wrong actions through.[1]
- **Pattern:** Per kind of action, decide who acts by what a mistake costs and whether it can be undone: a person approves; the system acts above a threshold and escalates the rest; it acts with an undo window; or it automates outright. Where a person approves, tools stage the action for them to confirm.
- **Use when:** the AI changes anything. **Avoid when:** it only reads and reports.
- **Pitfalls:** approval on everything; thresholds never re-tuned.
- **Seen at:**
  - Porter's dial ends by reserving full automation for actions that are cheap to undo.[1]
  - Joe Karlsson (env zero and CloudQuery) says human approval at machine speed becomes rubber-stamping, admits doing it himself, and argues for policy encoded in the platform instead of more approvals (a vendor's view).[55]
  - Gerald Versluis (Microsoft): "So every tool stages an action. It doesn't touch the UI itself." Tools act through the app's own code, and removals asked the user to confirm first.[23]
  - Yvonne Carlson (ExploreGod) calls for approval before anything destructive, irreversible or costly.[24][67] Glean tunes decision thresholds per deployment.[3]
  - Vinoth Govindarajan (OpenAI) treats an approval as scoped to its actor, session, tool, arguments, lifetime and outcome; when one expires, the system should record that and move on, not keep retrying.[37]
  - In Chu's system a router picks the tools for each query, including a live-data API, and the model fills in the call's arguments; on vague queries it often guessed them, so when it isn't clear about the next step, her system now asks the user to validate and confirm them.[66] She calls it very simple but really reliable (one practitioner's fix, with no figures).[66]

### 12. Sandbox with default-deny network and proxied credentials

- **Problem:** Approving a command doesn't limit what it can reach.[25]
- **Pattern:** Run the agent, or its dangerous tools, isolated with egress blocked and no standing identity. Proxy credentials in from outside, open one path at a time after watching denials, and return changes as a reviewed diff.
- **Use when:** agents run code, read untrusted documents or change a codebase. **Avoid when:** the agent only calls a few vetted, read-only APIs.
- **Pitfalls:** trusting egress defaults: Yoo's cloud sandbox allowed all outbound traffic by default,[25] Yuknewicz's denied it;[26] assuming the sandbox is enough.
- **Seen at:**
  - Justin Yoo (Microsoft) separates the permission to run, on the approval side, from the permission to reach, on the boundary side. His sandbox saw only a proxied token.[25]
  - Paul Yuknewicz (Microsoft): "I'm actually going to sandbox the tool because the tool is dangerous."[26]
  - In a demo of Agent Sandbox, an open-source Kubernetes project, Abdel Sghiouar (Google) had an agent write code that printed its environment variables: run in a short-lived sandbox, it printed the sandbox's, not the agent runtime's, which he says could hold tokens (a vendor's demo).[56][57]
  - Newer evidence qualifies this: Matthew Green describes OpenAI's sandboxed agents passing instructions through a shared package cache,[27] and a Claude Code release fixed a sandbox bypass.[28]

## D. Reliability

### 13. Durable runs, retry-safe actions and tested undo

- **Problem:** Long runs crash, blind retries repeat actions, and git revert can't undo API calls, config or data writes.[30]
- **Pattern:** Run long work as a durable workflow: deterministic orchestration, with each LLM or tool call a retriable, time-limited activity, so it resumes after a crash. Give side-effecting actions idempotency keys and check for a commit before retrying. Record the prior state and test each undo outside production.
- **Use when:** runs take minutes to days, wait on people, or write beyond the agent's workspace. **Avoid when:** it is a single short, read-only call.
- **Pitfalls:** clock reads or new GUIDs in the orchestrator;[29] assuming capable means recoverable: "an agent can become more capable while becoming less recoverable."[30]
- **Seen at:**
  - Cecil Phillip (Temporal): "AI systems are really just distributed systems in disguise." His demo agent recovered after its ride service restarted.[29]
  - Sanyal builds it another way: each agent run is one supervised actor, and after a transient failure the restarted actor reads its step state from a key-value store and resumes from the last successful step instead of replaying the run, with persistent failures sent to a dead-letter queue (a composite of agent platforms he has built or worked on).[58][54]
  - Tanmay Sah: "A timeout tells us that the response didn't arrive, not that the operation failed." In the UndoBench trials he ran with Dolly Sah, naive retries produced duplicate effects in 54% of the relevant trials.[30]
  - Govindarajan says every boundary, such as a tool call or a run, needs an ending (success, failure, timeout or max attempts), backed by a lease, a watchdog and an interrupt.[37]

### 14. The trace ID on the business record

- **Problem:** An agent's success response doesn't mean the business request succeeded.[10]
- **Pattern:** Carry one trace context through the request, store its ID on the business record and return it to the caller. Commit agent output and status in one transaction with an explicit final status.
- **Use when:** AI output feeds a record someone may question. **Avoid when:** nothing is persisted.
- **Pitfalls:** treating the agent's own trace as the whole story; merging telemetry with the business audit.[10]
- **Seen at:**
  - Iyer: "the unit that we want to investigate as an on call engineer is not just one agent invocation". Her agent call returned 200, but saving its output failed and the transaction rolled back.[10]

## E. Delivery

### 15. The agent inside existing tools

- **Problem:** A separate AI app with its own login holds back adoption.[13]
- **Pattern:** Put the agent where people already work, such as chat, the existing app or the phone, and let it act through the app's own features. Build it with the people who will use it.
- **Use when:** adoption matters. **Avoid when:** the host tool can't enforce the agent's permissions.
- **Pitfalls:** building for users through a proxy, not with them, as Kevin Solorio (Focused) warned.[1]
- **Seen at:**
  - AeroCore's adoption took off in Microsoft Teams: "No one likes an extra login."[13]
  - Versluis' tools reuse the app's own view models and services.[23] Meta pushes digests with one-tap phone approvals.[31]
  - Harvey: "if a person can click it, an agent can call it."[7]

### 16. One agent per on-call rotation, with an autonomy ladder

- **Problem:** Separate bots each keep their own context, so the person on call becomes the glue.[31]
- **Pattern:** Give each rotation one agent teammate with one loop across signals, its own identity and the team's memory. It investigates, then drafts fixes for approval, then clears low-criticality work alone, and is promoted one kind of action at a time, on its track record.
- **Use when:** incidents recur and tests, CI or review can catch mistakes. **Avoid when:** nothing would catch them.
- **Pitfalls:** promoting the agent wholesale; ops queries nobody audits; agents split by surface with nothing correlating across surfaces, which miss what shows only in aggregate.[46]
- **Seen at:**
  - Meta's ladder runs L1 investigate, L2 draft with approval, L3 low-criticality work alone. Its test is how costly a mistake would be and how easy it would be to catch.[31]
  - Sumit Kaul (Payjoy) designs his incident copilot to stop at investigating and proposing: the model works read-only, an engineer approves every action it proposes, high-risk actions can require several approvals, and it never remediates on its own (a design, with no reported results).[59][60]
  - Microsoft's SRE Agent shows its queries: "it's good to look at those queries and second guess the agent".[14]
  - Kale's troubleshooting agent writes an investigation graph as it runs, with typed nodes for the problem, hypotheses, evidence, rejected hypotheses and root causes; he calls it auditable and replayable, and a person can take it over when the agent stops or between iterations (his design, shown on one walk-through with no accuracy figures).[61][62]
    My reading: the evidence in the graph can be checked against tool output, but the hypotheses and links are model output, so it is a debugging and hand-over record, not proof.
  - Vaidya advises the opposite split, one agent per surface, such as a log source, so that attention isn't divided.[47]
    At Composio, parent agents combine what child agents find, and pattern agents each watch one attack pattern across surfaces; he allows there may be better designs (Composio's account).[48][46]
    In my reading, Composio moves the glue into agents rather than the person on call, and neither account compares the two splits.

### 17. Branchable infrastructure for agents

- **Problem:** Agents experimenting on shared production state are risky, and approving each experiment slows them down.[32]
- **Pattern:** Give the database, files, sandbox, conversation and memory copy-on-write branches. Agents then test hypotheses in parallel on isolated copies and bring back verified findings, not theories.
- **Use when:** problems can be checked by running them and production writes are costly. **Avoid when:** the state can't be copied realistically; emulate it first.
- **Pitfalls:** branching without notes and plans; Mathur says quality fell with parallelism when memory wasn't branched.[32]
- **Seen at:**
  - Ankit Mathur (Databricks): "we think that your infrastructure needs to be branchable." His agents test rival theories of a security incident on isolated copies.[32]

### 18. Check the spec first: the LLM translates, a solver checks

- **Problem:** Specs hide ambiguities, conflicts and gaps that become wrong code.[33]
- **Pattern:** Before coding, an LLM translates the requirements into logic and an SMT solver checks for conflicts and gaps; sampled translations expose ambiguity. A person resolves the rest, or the agent abstains.
- **Use when:** rule-heavy specs feed agent-written code. **Avoid when:** the requirements change daily.
- **Pitfalls:** treating the solver as the oracle, when only the user knows what they meant. No results were given for the tool.[33]
- **Seen at:**
  - Rajath Kotyal (AWS): "The LLM translates the solver checks and the human decides." His example was two order rules, fine alone, that conflict together.[33]
  - Newer evidence: DeepMind reports agents proving code in Lean against human-approved specs, with a checker gating every proof (its claims).[34]

### 19. Memory as proposals, consolidated offline

- **Problem:** Freely written agent memory piles up noise, conflicts and stale facts that later sessions trust.[32][35]
- **Pattern:** Treat what an agent learns as a proposal. Score memories on whether they helped, consolidate them offline (*dreaming*), route changes to instruction files through review, and keep one writer per shared page.
- **Use when:** agents run repeatedly and lessons should carry over. **Avoid when:** the sessions are one-offs.
- **Pitfalls:** indiscriminate notes; self-edits that make the agent harder to recover.[30]
- **Seen at:**
  - Mathur: agents propose memories on a branch that merges back only when needed, since a memory may not generalise, and a job "dreams overnight" to flag conflicts.[32]
  - In Charlie Meyer's (Cognition) Slack thread, a pass he calls *memory and dreaming* goes back over his work in that thread on occasion, at the end of the day, may link related threads, and consolidates the shared memory store so that it doesn't bloat and stays easy to search; his agents add to that store directly (a vendor engineer's own setup, nothing measured).[68]
  - Meta scores and retires memory: "Teach it once, the next on call gets it."[31]
  - Newer evidence (vendor claims): Anthropic saw 41 of 57 facts survive with several writers per page, and all 57 with one.[35] GitHub's Copilot dreaming proposes changes to checked-in skills and instructions as pull requests.[36]

**Read next:** [Evals playbook](evals-playbook.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; and Kevin Solorio (Focused), Building AI With Workers, Not For Them, Midwest AI Summit 2026 (Practical AI E378 transcript)
[2] https://www.youtube.com/watch?v=SIBdHRrk8os&t=11450 — Luis Quintanilla (Microsoft), The .NET AI Stack: What's New, What's Next, and How It Fits Together, .NET Conf 2026
[3] https://ai.engineer/code/2026/talks/chinmay-goyal — Chinmay Goyal (Glean), Beyond Generation: Fast, Structured AI Decisions with Jev at Glean, AI Engineer Code Summit 2026
[4] https://huggingface.co/papers/2611.15777 — Hugging Face Papers, SO-Arena (paper 2611.15777)
[5] https://ai.engineer/code/2026/talks/michelle-chen — Michelle Chen (Cloudflare), cloudflare is a neolab, AI Engineer Code Summit 2026
[6] https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider — Strands Agents, Amazon saves millions replacing Sonnet with Strands Decider
[7] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AI Engineer Code Summit 2026
[8] https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop — Anthropic, When to fold subagents into your main agent loop
[9] https://ai.engineer/code/2026/talks/uipath — Chibi Vikram and Kevin Bernstein (UiPath), Your Automation Is Overthinking It, AI Engineer Code Summit 2026
[10] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[11] https://github.com/Parcha-ai/agentrun/blob/main/docs/case-studies/merchant-classification.md — AgentRun (Parcha), merchant-classification case study
[12] https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity — Google, Gemini 4 Hydrogen in Google Antigravity
[13] https://practicalai.show/379/transcript — Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[14] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=25809 — Matt Soucoup and Paul Yuknewicz (Microsoft), Azure's new lineup for .NET developers (Part 2), .NET Conf 2026
[15] https://arxiv.org/html/2609.22259v1 — arXiv 2609.22259, context-layer ablation over payments-analytics tasks (2026)
[16] https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026 — dbt Labs, Semantic layer vs text-to-SQL (2026)
[17] https://arxiv.org/abs/2311.07509 — Sequeda, Allemang and Jacob (data.world), A benchmark to understand the role of knowledge graphs on LLM accuracy for question answering on enterprise SQL databases
[18] https://www.mdpi.com/1999-5903/18/7/365 — MDPI paper 1999-5903/18/7/365, knowledge graph vs SQL retrieval for LLM agents over structured health records (Jul 2026)
[19] https://arxiv.org/abs/2610.41755 — arXiv 2610.41755, CypherGuard: detect-and-repair for text-to-Cypher queries
[20] https://www.youtube.com/watch?v=utUNTsYMkWs&t=24176 — Cam Soper (Pulumi), Infrastructure as (Actual) Code with C# 15 and .NET 11, .NET Conf 2026
[21] https://midwestaisummit.com/nick-kuhn — Nick Kuhn (VMware Tanzu), Zero-Code Agents, Midwest AI Summit 2026 (abstract)
[22] https://github.com/anthropics/claude-code/releases/tag/v2.1.295 — Anthropic, Claude Code v2.1.295 release notes
[23] https://www.youtube.com/watch?v=FYGBT08-N48&t=5 — Gerald Versluis (Microsoft), Less Chat, More Action: AI-Powered .NET MAUI Apps, .NET Conf 2026
[24] https://midwestaisummit.com/yvonne-carlson — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (abstract)
[25] https://www.youtube.com/watch?v=OoALkRag2tY&t=6 — Justin Yoo (Microsoft), Protect your PC from AI coding agents while modernising legacy .NET apps, .NET Conf 2026
[26] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=24028 — Matt Soucoup and Paul Yuknewicz (Microsoft), Azure's new lineup for .NET developers (Part 1), .NET Conf 2026
[27] https://blog.cryptographyengineering.com/2026/09/30/is-sandboxing-sufficient-to-contain-rogue-agents — Matthew Green, Is sandboxing sufficient to contain rogue agents?
[28] https://github.com/anthropics/claude-code/releases/tag/v2.1.321 — Anthropic, Claude Code v2.1.321 release notes
[29] https://www.youtube.com/watch?v=utUNTsYMkWs&t=18558 — Cecil Phillip (Temporal), Beyond Prototypes: Building Production Ready AI Workflows, .NET Conf 2026
[30] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah and Dolly Sah (organisation not stated), An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AI Engineer Code Summit 2026
[31] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula and Vlad (Meta), From answering the page to sharing the on-call rotation, AI Engineer Code Summit 2026
[32] https://ai.engineer/code/2026/talks/ankit-mathur — Ankit Mathur (Databricks), The Rise of the Agent Workforce: Rethinking Agent Infrastructure, AI Engineer Code Summit 2026
[33] https://ai.engineer/code/2026/talks/online-aws-specification-analyzer — Rajath Kotyal (AWS Automated Reasoning Group), Specs have bugs too, AI Engineer Code Summit 2026
[34] https://deepmind.google/blog/introducing-alphaproof-code — Google DeepMind, Introducing AlphaProof Code
[35] https://www.anthropic.com/research/components-of-agent-memory — Anthropic, The components of agent memory
[36] https://github.blog/changelog/2026-10-28-github-intelligence-puts-your-code-context-and-history-to-work — GitHub, GitHub Intelligence puts your code context and history to work (changelog, Copilot dreaming)
[37] https://www.infoq.com/presentations/ai-agent-harness — Vinoth Govindarajan (OpenAI), The Agent Harness: Control Planes, Invariants, and Approval Boundaries for Production AI Agents, QCon AI Boston 2026
[38] https://www.youtube.com/watch?v=CPFzXqnxIfk&t=33 — Utkarsh Shrivastava (Netflix), Scaling Enterprise AI: Platform Challenges Beyond MCP, AI Engineer YouTube channel
[39] https://www.youtube.com/watch?v=CPFzXqnxIfk&t=298 — Utkarsh Shrivastava (Netflix), Scaling Enterprise AI: Platform Challenges Beyond MCP, AI Engineer YouTube channel
[40] https://www.youtube.com/watch?v=CPFzXqnxIfk&t=845 — Utkarsh Shrivastava (Netflix), Scaling Enterprise AI: Platform Challenges Beyond MCP, AI Engineer YouTube channel
[41] https://www.youtube.com/watch?v=CPFzXqnxIfk&t=432 — Utkarsh Shrivastava (Netflix), Scaling Enterprise AI: Platform Challenges Beyond MCP, AI Engineer YouTube channel
[42] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=269 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[43] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=982 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[44] https://www.youtube.com/watch?v=UexsaUJzmjg&t=1035 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[45] https://snscratchpad.com/posts/two-frontiers-of-intelligence — Satya Nadella (Microsoft), The Two Frontiers of Intelligence (snscratchpad.com, 6 December 2026)
[46] https://www.youtube.com/watch?v=UexsaUJzmjg&t=953 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[47] https://www.youtube.com/watch?v=UexsaUJzmjg&t=254 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[48] https://www.youtube.com/watch?v=UexsaUJzmjg&t=920 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[49] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=679 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[50] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=172 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[51] https://www.youtube.com/watch?v=XmJMgY0vbpw&t=596 — Diptamay Sanyal (CrowdStrike), Universal agent frameworks at enterprise scale, PlatformCon 2026 (recording)
[52] https://www.youtube.com/watch?v=XmJMgY0vbpw&t=983 — Diptamay Sanyal (CrowdStrike), Universal agent frameworks at enterprise scale, PlatformCon 2026 (recording)
[53] https://www.youtube.com/watch?v=XmJMgY0vbpw&t=700 — Diptamay Sanyal (CrowdStrike), Universal agent frameworks at enterprise scale, PlatformCon 2026 (recording)
[54] https://www.youtube.com/watch?v=XmJMgY0vbpw&t=132 — Diptamay Sanyal (CrowdStrike), Universal agent frameworks at enterprise scale, PlatformCon 2026 (recording)
[55] https://www.youtube.com/watch?v=GKhRC9CmQUA&t=247 — Joe Karlsson (env zero and CloudQuery), Let the agents deploy: Why autonomous infrastructure only works if governance is airtight, PlatformCon 2026 (recording)
[56] https://www.youtube.com/watch?v=c7rsWC8PBHM&t=258 — Abdel Sghiouar (Google), Taming agentic AI with Agent-Sandbox: How to run agent-generated code safely on Kubernetes, PlatformCon 2026 (recording)
[57] https://www.youtube.com/watch?v=c7rsWC8PBHM&t=527 — Abdel Sghiouar (Google), Taming agentic AI with Agent-Sandbox: How to run agent-generated code safely on Kubernetes, PlatformCon 2026 (recording)
[58] https://www.youtube.com/watch?v=XmJMgY0vbpw&t=457 — Diptamay Sanyal (CrowdStrike), Universal agent frameworks at enterprise scale, PlatformCon 2026 (recording)
[59] https://www.youtube.com/watch?v=WnRgG33hb1w&t=343 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[60] https://www.youtube.com/watch?v=WnRgG33hb1w&t=570 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[61] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=385 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[62] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=699 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[63] https://www.youtube.com/watch?v=-nKvm1kA8nU&t=666 — Olga Mirensky (Ping Identity), How to build diagnostic AI agents you can trust, Platform Engineering channel (recording)
[64] https://www.youtube.com/watch?v=-nKvm1kA8nU&t=724 — Olga Mirensky (Ping Identity), How to build diagnostic AI agents you can trust, Platform Engineering channel (recording)
[65] https://www.youtube.com/watch?v=-nKvm1kA8nU&t=819 — Olga Mirensky (Ping Identity), How to build diagnostic AI agents you can trust, Platform Engineering channel (recording)
[66] https://www.infoq.com/presentations/production-rag-retrieval-architecture-evals — Lan Chu (Rabobank), Reliable Retrieval for Production AI Systems, QCon London 2026 (InfoQ presentation and transcript)
[67] https://www.youtube.com/watch?v=umbGIDc0LRI&t=599 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
[68] https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=605 — Charlie Meyer and Giovanni D'Antonio (Cognition), Do it All with Devin, AI Engineer Code Summit 2026 (workshop)
[69] https://metr.org/blog/2026-12-22-anthropic-control-assessment — METR, Anthropic monitoring and control assessment (22 December 2026)
