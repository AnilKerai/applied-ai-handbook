---
title: AI questions answered
type: faq
created: 2026-11-14
audience: colleagues, engineering leads, senior leadership
status: checked
last_checked: 2026-12-23
as_of: "November 2026"
---

# AI questions answered

> **In one minute**
> - Start small: one well-understood task with sound data and easy-to-check results, after agreeing what AI must never be used for.
> - Use existing AI models and tools rather than making our own, and build what is ours: access to our data, tests and safety limits.
> - Decide what success means before you start, then measure it on real work: business results and failure rates, not volume of output or how fast it feels.
> - Limit what AI agents (AI that takes actions) can reach, and require approval for anything that can't be undone.
> - A named person is always accountable: AI can do the work, but people own the result.

*Reading time: about 35 minutes · Best for: everyone*

Short answers to the questions an in-house AI adviser hears most, for everyone at work: people using AI tools and teams building with them. They draw on practitioners' accounts and on industry developments, mostly from October and November 2026. **My recommendation** is my advice, in plain words. **How sure I am** is my judgement of how strong the evidence behind it is: very sure, fairly sure or not very sure. The *Why* bullets are what the sources say, and a final *For software teams* bullet holds any engineering detail. Questions only for teams building with AI are grouped [near the end](#for-teams-building-with-ai). Figures a company reports about its own work are marked as its claim, and the [AI glossary](ai-glossary.md) explains the terms.

## For everyone at work

### Q: Will AI replace my job?

**My recommendation:** Not on the evidence so far for jobs as a whole, though the early signs are worse for young people starting out in jobs exposed to AI. Let AI take over tasks while you keep the judgement, the accountability and the trust of the people you work with. To stay at the helm of your own work, tell AI tools what you want and where to stop, check what they give you, and own what you send.

**Why:**
- A Stanford study of payroll data on millions of US workers was revised in August 2026, with data to June 2026.[67]
  It found "no evidence of widespread, economy-wide job displacement" since generative AI was widely adopted.[67]
  A separate tracker from the Budget Lab at Yale, dated 14 October 2026, finds that measures of AI use "show no connection to changes in employment or unemployment".[68]
  Its analysis of exposure to AI also "does not yet clearly indicate an AI-related labor market footprint".[68]
- The exception is young workers aged 22–25 in jobs exposed to AI.[67]
  Their employment is 19% lower than if it had kept pace with that of young people in less-exposed jobs (a gap between the two groups, not a 19% fall in jobs).[67]
  It comes mainly through "reduced hiring of young workers rather than increased separations": fewer being taken on, rather than more being let go.[67]
  The authors call their findings "early, descriptive indicators" rather than causal estimates: they show a pattern, not proof that AI caused it.[67]
- The same study finds declines concentrated in jobs where AI mainly does tasks instead of people.[67] Where it mainly helps people with their work, "employment is flat or rising, especially for experienced workers".[67]
- Paula Goldman of Salesforce argues that "As AI gets more and more powerful, human leadership and judgment matter more, not less" (a vendor executive's view).[69]

**How sure I am:** Fairly sure. Two independent sources see no effect on jobs overall yet, but young workers fare worse. The main study shows a pattern, not proof, and one view is a vendor's.

See also [Will AI replace our developers?](#q-will-ai-replace-our-developers) for software teams, [Who is accountable when AI gets it wrong?](#q-who-is-accountable-when-ai-gets-it-wrong), and, for leaders, [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md).

## Strategy

### Q: Where do we start?

**My recommendation:** Start with one well-understood task where AI would give a better or more efficient result, the data is sound and the output is easy to check. Agree first what we will never use AI for.

**Why:**
- Heidi Porter (Moyer Group AI) chooses a mechanism per task: rules, machine learning, a decision model (which picks from fixed answers) or an LLM (the AI behind chat assistants).[1]
  She says data quality sets the ceiling.[1]
- Mark Lay (Noblis): if AI gives neither a better nor a more efficient result, don't use it. Don Barger's team wrote its AI charter "before we ever write one line of code".[2][140]
  Lucas Meijer, a developer who works mostly alone, calls being at the frontier of AI a poor goal in itself: something from the frontier is great if it helps a company's goals, as a means to an end, though he calls curiosity and continuous learning amazing (his opinion).[121]
- **For software teams:** Jarred Sumner (Anthropic) chose a project he could check against existing tests.[3]
  Newer evidence agrees: AWS's Swami Sivasubramanian reports an agent rebuilding a replication engine far faster once it had a spec and a test environment to check its results against (AWS's account; the details are in [Working with coding agents](../4-build/working-with-coding-agents.md#2-before-you-start-decide-how-it-will-be-checked)).[4]

**How sure I am:** Fairly sure. Several independent practitioners agree, but it rests on their experience, and nobody compared starting points.

### Q: How do we get people to actually use it?

**My recommendation:** Build it with the people who will use it, inside the tools they already use. Make a good shared tool the easy default, rather than ordering people to use it. Give people working time to learn it, ask what holds them back, such as fear for their jobs, and be open about what AI is for. Get leaders using it first, so they can sponsor it.

**Why:**
- Kevin Solorio (Focused) builds *with* frontline workers, not *for* them through proxies (go-betweens such as a product owner), and says that people who helped build a tool can become its champions.[1]
- AeroCore's data agent took off once it moved into Microsoft Teams: "No one likes an extra login."[2]
- Ramp says it never had to mandate use of its shared coding agent,[5] and Jason Beutler (Robosource) called team buy-in the hardest part of any AI project;[6] in his talk he says the technology is "not the problem right now", and people and change management are.[86]
  Nik Albarran (Jellyfish), asked why results vary so much between Jellyfish's customers, also calls it a people and change-management problem: many would agree, he says, that the technology is good enough with the right guidance, context and infrastructure, and the hard part is changing how developers work (a vendor's reading, with no figures).[93]
  On mandates, a speaker for Coder says any platform, Coder's own included, works better when it is a choice and the easier option rather than one people have to use, which puts the onus on the platform team to build a better experience (a vendor's view, with no figures).[130]
- DORA's report on generative AI in software development estimates, from its survey data, that giving developers dedicated time during work hours to explore and experiment with AI tools raises team adoption of AI by 131%, and that easing their anxieties goes with 125% more team adoption.[94]
  It recommends easing worries about job displacement by being open about how the organisation plans to use AI, and estimates that openly communicating those plans adds 11.4% to team adoption.[94]
- Workday's survey of 6,000 workers worldwide (October 2026, self-reported) found 42% of AI users saying they had deliberately hidden their AI use on a work task (Workday's own figures).[122]
  Hiding was most common among those using AI for almost all their work (75%, against 34% for a small part) and the effectively trained (66%, against 12% untrained), and higher where AI use was informally expected (58%) or in performance goals (54%) than where it didn't affect evaluation (39%).[122]
  In my reading, these are differences between groups, not causes, so they are no reason to train people less.
- When Booking.com asked its developers why they weren't using it, fear of losing their jobs was a big barrier at first; it answered with training and by sharing what it was doing and what was coming next.[95]
  It also found that leaders couldn't sponsor generative AI they didn't understand, and staff wouldn't adopt what their leaders didn't sponsor, so leaders up to the C-level spent two to two and a half hours building software on a superficial product problem.[96]
  It trains the champions it found, people already actively contributing, to train others, in what it calls Train the Trainer.[101]
  Booking.com now reports about 90% of its workforce using generative AI, 70% of them every day, and about 90% of its developers using it almost daily (its own figures, with no method given).[97][98]
- **For software teams:** Alex Madden (Trading Technologies) says that about 18 months ago the firm encouraged a number of senior engineers to go all in on AI, with no limit on tokens, on condition that they shared how they did it, so that it could try to standardise their methods for later adopters; he reports no outcome for this.[99]
  As its chief information security officer, he describes a walled garden where staff who aren't professional developers can safely deploy what they build with a coding agent on internal data, rather than doing their own thing (the firm's account, with no figures).[100]
  Coder, a company of about 180 people with around 50 developers, describes building a similar platform for its own staff who wanted to build internal apps, after it made tools such as Claude and ChatGPT available and found, as it scaled, that this wasn't safe or secure (a vendor's account of its own rollout, on its own product, with no outcomes).[131]

**How sure I am:** Fairly sure. The practitioners' stories agree and DORA's survey-based estimates point the same way, but the only adoption levels a practitioner reports, Booking.com's, are its own and come without a method.

### Q: Should we build or buy?

**My recommendation:** Use existing models and agent tooling rather than making our own, and build what is ours: data access, evals (repeatable tests on our own examples), checks and guardrails. Before building anything bespoke, ask what reversing it would cost and who will run it.

**Why:**
- Mark Lay saw one vendor upgrade break every app built on the old version.[2]
- Satya Nadella, Microsoft's chief executive, argues in a December 2026 essay that firms using the same models in the same way risk arriving at the same answers, and that advantage will come from what each builds around the models: the evals, context and feedback loops no model provider can replicate (a vendor CEO's argument about competitive advantage).[123]
  Aser Blanco (NVIDIA) says giving every employee a tool such as Copilot or ChatGPT is a first step every bank has taken, and that because everyone has the same tools, it is now the baseline, not the way to transform an industry (a vendor executive's view).[141]
- **For software teams:** Harvey runs off-the-shelf coding agents and invests in the harness around them: "We don't compete with it. We run them."[7]
  Liz Fong-Jones (Honeycomb) says Honeycomb built its own ticket-to-pull-request agent, calling it undifferentiated heavy lifting, then replaced it with a third-party agent, Amp, once upkeep outgrew the benefit; it builds its own automated review instead, because it understands its own standards best (Honeycomb's account).[102]
  Nick Kuhn (VMware Tanzu, which sells such a platform) called bespoke agent plumbing a platform problem that platform engineering already solved for ordinary apps,[8] and in his talk says his team sees an agent reaching production much as an application does.[87]
  Warp's chief executive, whose company sells agent tooling, said a software factory is overkill for a team of a few people, and that companies should benchmark agents on their own tasks.[66]

**How sure I am:** Not very sure. The advice is consistent, but it often comes from vendors with a stake, and nobody compared total costs.

### Q: Will AI replace our developers?

**My recommendation:** Not for developers as a whole on the evidence so far, though early-career employment in AI-exposed jobs, software development among them, is lagging. The work shifts from writing code to specifying, checking and owning it, and that still needs people.

**Why:**
- A Stanford study of US payroll data, revised in August 2026, finds that employment has "declined substantially for early-career workers in the occupations most exposed to AI, including but not limited to software development and customer support".[70]
  Its headline figure is a gap between young workers in more and less exposed jobs, and the authors call their findings "early, descriptive indicators" rather than causal estimates.[70]
- A study of coding agents in 655 firms (revised November 2026; data to August 2026) found no detectable effect on employment, though its model projects long-run declines.[11]
- Meta says about three quarters of its new code is now written with AI, yet its on-call work (responding to problems in live systems) did not get faster.[10]
- Steve Yegge finds that the more agents he deploys, the more people he needs.[12] Brendan Hopper (Commonwealth Bank of Australia), who co-develops some of his work with Yegge, says that nobody he talks to, at any company, says they have too many engineers, only that they could do with more engineering capability (his impression from conversations, not data).[103] Against that, Cognition reports merged pull requests (accepted code changes) up 40-fold in a year while its headcount grew 2.7 times (Cognition's claim).[13]
- Kief Morris (Thoughtworks) describes engineers working [on the loop](ai-glossary.md) rather than in it for every change: as reviewing what agents produce becomes the bottleneck, they work on the [harness](ai-glossary.md), the tests, scripts and other checks that steer the agent, more than on the code.[104][105]
  In his own experiments he goes further and aims, ideally, not to look at the code at all, which he calls a little bit extreme and dependent on what is being built and what the team can tolerate.[106]
  Lucas Meijer, describing his own work, says in passing that he doesn't write that much code but does read a lot.[124]
- **For software teams:** in the 655-firm study, pull requests opened rose far faster than resolved issues, and reviews took longer to approve ([Working with coding agents](../4-build/working-with-coding-agents.md#1-the-mindset-you-own-the-outcome) has the figures).[11]

**How sure I am:** Fairly sure. One large independent study sees no effect on jobs yet, but projects long-run declines, and its data predate the newest models. Early-career jobs lag (a pattern, not proof), and practitioners disagree.

### Q: How do we know it's working, and what should we measure?

**My recommendation:** Decide what *better* means before you start: for example, time saved, fewer mistakes or better results for customers. Then check it on real work, alongside what each task costs. Judge the outcome, not how much AI was used or how much it produced. Don't trust the feeling that it's faster: measure it.

**Why:**
- METR, a non-profit that studies AI, ran one randomised trial in early 2025 with 16 experienced open-source developers.[76]
  They worked on 246 real tasks in large projects they had contributed to for years, and each task was randomly assigned to allow or disallow AI.[76]
  METR found that "When developers are allowed to use AI tools, they take 19% longer to complete issues".[76]
  Yet "developers expected AI to speed them up by 24%, and even after experiencing the slowdown, they still believed AI had sped them up by 20%."[76]
- METR warns against reading too much into this: "We only study software development", and it doesn't claim its developers represent most software work.[76]
  It has since marked these results as out of date.[76]
  In February 2026, METR said that, from talking to participants, developers are likely "more sped up from AI tools now" than in its trial.[77]
  But it called its newer data "only very weak evidence for the size of this increase".[77]
  That is mainly because more developers who didn't want to work without AI stayed out of its follow-up study.[77]
  It adds that developers' own estimates of their speed-up "can be quite unreliable".[77]
- Booking.com didn't believe the thousands of hours saved that its first AI coding assistant reported, and found that the figure came from surveying a couple of handfuls of developers; it switched to a measurement framework of use, impact and cost instead (Booking.com's account).[107]
- In Workday's October 2026 survey (self-reported), 33% of AI users said half or more of their time savings is eaten up fixing or reworking low-quality AI output, which Workday calls its AI rework tax (Workday's own figures).[122]
  I'd count time spent checking and fixing AI output as part of what a task costs, not as a deduction from a saving.
- Kevin Solorio holds that, without evals, an agent is still only a proof of concept, and Heidi Porter warns that averages can mask a bad result ([Evals playbook](../4-build/evals-playbook.md)).[1]
- The 655-firm study shows output rising far faster than completed work.[11]
- **For software teams:** I'd track failure rates on real cases and cost per task, not lines of code, pull-request counts or tokens: those are not measures of success.
  DORA warns that token counts invite gaming and recommends tracking cost per accepted change and rework rates.[14]
  Lizzie Matusov (Quotient) goes further: she calls tokens, used as a proxy for AI's impact on productivity, a more dangerous measure than lines of code, because each token costs real money.[78]
  Justin Reock (DX) adds that driving AI use to 100% across an organisation only encourages people to spend tokens (a vendor executive's view).[108]
  Factory tracks a *regret-free merge rate*, the share of changes that never need a revert or follow-up fix,[15] and Philipp Schmid (Google DeepMind) tells teams to report cost per task next to accuracy.[16]
  Jellyfish, the analytics firm whose data the 655-firm study analysed,[11] reports a similar pattern in its own analysis of its customers: going from almost no regular AI users to all of them goes with about two to three times the pull requests per engineer but 27% more epics completed per 100 engineers (Jellyfish's own observational figures, so not independent confirmation; see [the software factory memo](../6-lead/should-we-build-a-software-factory.md#newer-evidence)).[109][110]

**How sure I am:** Very sure. Two research sources show that counting output misleads, and one trial found that developers' sense of their own speed misled them too. What to measure instead rests on what practitioners do.

### Q: How do we keep costs under control?

**My recommendation:** Track cost per task and cap spending. Cut usage with simpler set-ups, fewer agents and cheaper models for routine steps.

**Why:**
- Simon Willison argues that pay-per-use services and APIs (services other software calls directly) should ship with hard spending caps on by default, since agents make runaway bills easier.[53]
- Erik Peterson (CloudZero) also argues for limits, having seen budget alerts go unheeded, and for tracking unit economics, what it costs to do the thing you do, rather than making cost per token the main measure.[79]
- SEP, a firm that builds software for clients (Chris Shinkle and Andrew Dunlap), saw one client's prototype stall partly because the token budget, its allowance for AI use, covered only a couple of days' work.[1][92]
- One newer study found that teams of AI agents scored higher but cost 3-7 times as much as a single agent.[18]
- **For software teams:** I'd also keep prompts cache-friendly, so the provider can reuse work it has already done ([Context engineering](../3-engineer/context-engineering.md#core-principles) explains how).
  Philipp Schmid's single-tool harness roughly matched richer ones on accuracy with fewer tokens.[16]
  A second-hand write-up of one inference provider's data says falling from 97% to 92% cached means about 2.7 times the prompt-processing work, and notes that some providers price cached input at a twentieth of normal.[51]
  Lance Martin (Anthropic) says that when he and colleagues ran Anthropic's cache diagnostics on internal benchmarks with default harnesses, they found opportunities to cut costs by up to 72% with no meaningful change in performance, because some harnesses weren't using the cache properly (Anthropic's claim).[84]
  Newer evidence tempers the many-agent designs practitioners showed: Anthropic finds one agent loop often beats subagents on quality, cost and speed,[52] and Warp went from about $80 to $15-20 per pull request partly by using fewer subagents (Warp's claim).[9]
  Karan Vaidya, Composio's chief technology officer, says one Composio swarm, fed by a research agent's new ideas, started with, say, 10 agents and was adding three to four a day; he expects that to plateau, but warns that swarms can get costly fast and advises optimising them from time to time, removing any near-duplicate agents (Composio's account, with no cost figures).[125]

**How sure I am:** Fairly sure. The advice points the same way, but most savings figures are vendors' own.

## Choosing technology

### Q: Which model should we use, and do we need the biggest one?

**My recommendation:** Treat the model as a replaceable part, chosen by testing on our own tasks. By default, especially for [domain agents](ai-glossary.md), use [open-weight models](ai-glossary.md) we can run ourselves, behind a good [harness](ai-glossary.md) and evals. Move a step up to a [frontier model](ai-glossary.md) only where our evals show the open model failing and the step is worth the cost. Expect hard, open-ended steps to need a frontier model more often than routine ones, and re-test whenever we swap.

**Why:**
- Stanford Health Care tested five LLMs and chose a cheaper one that performed competitively.[1] AgentRun cut cost per item from $0.89 to $0.124 by having a cheap model run a job an expensive one had learned (AgentRun's claim).[19]
- On one broad measure, open-weight models trail the best closed ones by months, not years.[71]
  Epoch AI finds that since January 2026, the most capable open-weight models have lagged frontier closed models by an average of four months, on its index that combines many standard tests.[71]
  On a narrow task, small models tuned on a modest number of examples can catch up.[72]
  In a peer-reviewed study of text classification (sorting text into categories), specialised small models often needed only about 100 labelled examples on average to match or beat general large models.[72]
  The number depended strongly on the task, and on average rose by 100–200% once the spread in results was allowed for.[72]
- Against that, frontier models lead clearly on one benchmarker's harder tests.[73]
  Artificial Analysis rebuilt its index in October 2026 with harder tests, 60% of it now on tests whose questions or answers are kept private.[73]
  The leader then scored 58 and the best open-weight model 46: a 12-point gap, up from 3 points before.[73]
  That model's weights were not yet released for download; the best model whose weights had been released was 26 points behind the leader.[73]
  The gaps were widest on hard reasoning and knowledge questions and on science tasks carried out by AI agents.[73]
- Nicky Pike (Coder) argues that models should be an implementation detail, frontier or open-weight, that a team can swap when export controls, regulation or a new finding make one unusable (a vendor's view).[111][112]
- Satya Nadella, Microsoft's chief executive, asks how much intelligence a task is worth, and advises routing by difficulty: in production, difficult work and edge cases go to frontier models and routine work to smaller ones (a vendor CEO's framework; smaller doesn't mean open-weight).[123]
  He says Microsoft is finding that for many well-defined enterprise tasks the marginal return on more model capability is already small, without naming the models.[123]
  His framework runs the other way round from the default above: start with the most capable model available to understand the task, find gaps in the harness or context and collect high-value traces; write evals on business outcomes; then use the traces and evals to qualify or tune models fit for the purpose.[123]
  In my reading, each order has its place: start on the most capable model to learn the task and set the bar, at the price of data leaving the organisation and higher early spend; start open-weight to keep data in from the first run, at the risk of a bar set with no reference point. Pattern 4 in the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#4-learn-then-hand-off), *Learn, then hand off*, takes the first order for repeated per-record jobs.
- Running a model ourselves has its own costs.[74]
  In security guidance, Australia's cyber security centre says self-hosting (running the model on an organisation's own systems) may cut usage costs at scale.[74]
  But it says organisations should assess the total cost of running it securely, including monitoring, maintenance and skilled staff.[74]
  Downloaded weights need checking too: Python's documentation warns that malicious pickle data can run arbitrary code when it is loaded.[132]
  Hugging Face, whose documentation calls pickle the default format for PyTorch model weights, suggests loading models from users and organisations you trust, and offers safetensors as a format for storing weights safely, unlike pickle.[133][134]
  So I'd take weights only from publishers we know, in safetensors where it's offered.
  On Pike's panel, a panellist warns that a team running an open-weight model takes on what a frontier provider did for it, such as inference capacity and GPU scheduling, though the panellist calls that necessary in regulated work or to protect intellectual property.[113]
  Nadella's July 2026 essay makes a related case: a firm pays for AI with the proprietary knowledge it must reveal as well as with money, so it should control its data, traces and evals and be able to tune its own models; it argues for control, not for open-weight models as such, and compares nothing.[126]
  Francisco Javier Arceo, a forward-deployed engineer at Baseten, which sells inference, says what a provider does now goes beyond serving the model: OpenAI's API runs web search, file search and other tools, and compaction and state management, once done by coding tools such as Codex and Claude Code, are increasingly moving to the provider's server (his account; he maintains an open-source server that does server-side tool calling with open-weight models).[127][128]
  On the hardware side, Hugging Face's documentation puts an 8-billion-parameter model at about 16 GB of memory for its weights at the usual 2 bytes per parameter, and about 4–5 GB once [quantised](ai-glossary.md#q) to 4 bits, with fewer bits costing some accuracy.[88]
- **For software teams:** Microsoft's .NET team tests each of its agent skills per model, and Copilot can hand subtasks such as validation to cheaper models.[17]
  Liz Fong-Jones (Honeycomb) says Honeycomb banned one model after an internal evaluation found, anecdotally and from data, that it wrote about 50% more words than other models in pull-request descriptions and comments, wasting tokens; she doesn't name the models it was compared with (Honeycomb's account).[114]
  A ClearRoute workshop's presenter, whose demo agents run on Claude Haiku, asks how he would know his system still performs if he swapped in an open model; swapping models and seeing whether his regression evals fail is listed as a next step, so there is no result yet.[115][116]
  Arceo's demo runs Claude Code and Codex through his server against an open-weight model served locally: a maintainer's demo, which shows that a team can keep its coding tool and run the model itself, not that it does as well.[128]
  In a study of agent teams, cheap planners recovered 47.5% of a strong team's gain for 13.9% of its extra cost, but cheap implementers hurt.[18]
  Newer evidence adds a caveat to practitioners' message that models are interchangeable: one study found that a harness one model built for itself scored sharply lower on a coding benchmark when another model ran it ([Evals playbook](../4-build/evals-playbook.md#8-when-to-re-run) has the figures).[20]
  One developer compared two coding set-ups over two four-week periods, without randomising (a preprint).[75]
  A self-hosted, quantised open-weight model, run in a different harness, was associated with a far higher share of fix commits than a frontier model behind an API (74.9% against 45.9%).[75]
  Even so, it cost less in total on shared GPUs, and more on dedicated ones.[75]

**How sure I am:** Fairly sure about testing on our own tasks, not very sure about the open-weight default. Open models lag more on harder tests, the cost evidence is thin, and a comparison on business tasks is still missing (see the [open questions](#open-questions-evidence-thin)).

### Q: Should we fine-tune a model, use retrieval (RAG), or neither?

**My recommendation:** Usually neither at first. Supply current facts through search or tools over good data, and write procedures down as skills (written instructions an AI can follow). Fine-tune, which means training the model further on our own examples, only if evals show a gap those can't close.

**Why:**
- Jeffrey Pinner (Exa, which sells search): "frontier models no matter how capable they are are always out of date."[21]
- Brian Douglas, on training a specialised reviewer model: "My recommendation is probably write a skill first."[22]
- Anthropic reports that a maintained wiki plus search beat search alone, 61% against 53%, on 25 questions (Anthropic's claim).[24]
- **For software teams:** Glean re-prompts its decision model, rather than retraining it, when labels change.[23]
  Rachel Shalom (Dell) fine-tuned an open [embedding](ai-glossary.md) model, the part of a search system that matches a question to documents, because Dell's internal search kept failing on questions about Dell's own products, acronyms and workflows.[85]
  On 300 questions checked by subject experts, the right sources came back more often, by "at least" 12% in her words, and answers scored a little over 4% higher with an LLM judge (Dell's own measurement; she doesn't say whether the 12% is a relative or absolute rise).[85]
  She called it "Not a great success, but a very good improvement".[85] When search misses our own vocabulary, I'd test tuning the embedding model before fine-tuning the main model.

**How sure I am:** Not very sure. No practitioner compared fine-tuning with retrieval directly.

### Q: Do we need a knowledge graph?

**My recommendation:** A knowledge graph stores facts as things and the links between them, such as customers and their contracts. We probably don't need one as a starting point. For records kept in tables, well-written database queries (SQL) behind fixed tools are the baseline to beat. Test a graph only on relationship-heavy questions we can't answer today.

**Why:**
- In a peer-reviewed study of a hose production line, which Heidi Porter cited, a vision model (AI that reads camera images) detected the defects.[1]
  The system drew evidence from a knowledge graph and separately searched procedures and maintenance history.[1]
  Rule checks tested whether the LLM's explanation stayed within the evidence.[1]
- The closest independent study (synthetic health records) found SQL ahead on lookup, multi-hop (chained) and reasoning questions, and a graph ahead only on time-based ones.[30]
  The graph agent cost about 3.5 times one with no retrieval.[30]
- Graph retrieval over text (looking things up through a graph) has been reported to underperform plain document retrieval on many real tasks.[31]
- **For software teams:** model-written graph queries need checking: on one benchmark a strong model's were right about 72% of the time unaided and about 95% with automatic repair.[32]

**How sure I am:** Fairly sure. There is little research, and most of it uses made-up (synthetic) data.

## Risk

### Q: How do we stop hallucinations?

**My recommendation:** We can't eliminate them: AI will sometimes state false or made-up things with confidence. We can give the model less to invent, and check its output against the evidence it actually looked up. Where possible, check with code rather than another model's opinion.

**Why:**
- In Heidi Porter's case studies the LLM in a seed-selection tool is "the interface, the router, and the explainer, not the agronomist".[1] On a hose production line, rule checks test whether each draft stayed within its evidence.[1]
- Brian Kennedy (ZoomInfo) warns that AI judges, models that mark other models' work, hallucinate too: "The agent made it up and the judge approved it."[25] Melvin Johnson (Google DeepMind) says a final summary "needs to be grounded in the actions that were taken."[54]
- AgentRun's judge checks that the quote behind each answer is on a page the agent actually read, and hands unsupported answers to the expensive model (AgentRun's account).[19]
  Sumit Kaul (Payjoy) describes an incident copilot in which any claim that no trace, log or metric backs is suppressed (his design, with no rates).[135]
- **For software teams:** in Shweta Iyer's demo the agent call reported success while the request as a whole failed and its output was rolled back.[55]

**How sure I am:** Very sure. Many independent teams use the same pattern, though most of the measurements are their own.

### Q: Is our data safe?

**My recommendation:** Only as safe as what the AI can reach and what our contract says. Keep secrets, such as passwords and keys, and sensitive data out of what the AI is given to read. Keep data in-house where it must not leave, and confirm the provider's retention terms (what it keeps, and for how long) in writing.

**Why:**
- Juergen Gutsch: "the LLM should not know any credentials".[34] Noblis narrowed over 1,000 datasets to about 115-120 critical ones, with about 30 named data stewards.[2]
- Terms vary by plan. As read in October 2026, Anthropic's docs said commercial data isn't used for training without opt-in, and that retention is 30 days.[57][58]
  They said zero retention covers only qualifying enterprise accounts and excludes MCP (a standard way to connect AI to other tools).[57][58]
- Tools leak too: a user reported a coding agent putting their email address in the headers of its web requests.[59] A security firm found passwords in 1,122 public agent settings files (the firm's count).[60]
- **For software teams:** Barbara, a software engineer at Microsoft, said that in regulated industries, bringing your own model "can be what enables the usage of AI coding tools",[56] and Kuhn's abstract promises a demo with a self-hosted model in which no data leaves the environment.[8]
  The recorded demo bound an agent to a model hosted on the platform, but named no model and made no claim about data staying inside.[89]
  Justin Reock (DX) advises, for unblocking AI use, that security and compliance should enable rather than block, and that teams look at self-hosted and private models rather than throwing frontier models at every problem (a vendor executive's view).[117]
  DX also reports, from its own telemetry to June 2026, that about 93–95% of engineers at companies that have rolled out coding assistants show up in the official tools, yet AI-written code still comes from the other 5–7%, probably through personal licences, outside the guardrails and possibly leaking sensitive data (DX's claim, 95% in one account and 93% in another; detection method not given).[118][136]

**How sure I am:** Fairly sure. The engineering advice is consistent, but providers' terms change and need checking against our contract.

### Q: What about prompt injection and supply-chain risk?

**My recommendation:** Assume anything an AI agent reads could carry hidden instructions: that is prompt injection. Treat skills, plugins and packages like any other software we depend on, because they can carry harmful code too (supply-chain risk). Vet them, pin them to a known version, and sandbox them: run them where they can't reach our real systems.

**Why:**
- The UK's National Cyber Security Centre (NCSC) says LLMs don't separate instructions from data, so designs should lean on deterministic safeguards, ones that don't rely on an AI model's judgement, to constrain what the system can do.[63]
- **For software teams:** Roey Ben Chaim (Zenity) found payloads in skills' remote prompts, install scripts and packages, including a campaign with 1.7 million downloads: "Everything that comes into the context is under risk."[61]
  Jon Douglas (Microsoft): "every package that you restore is code that you choose to trust." NuGet is adding a cooldown that skips very new versions.[62]
  Andrew Martin (ControlPlane) says the supply chain now includes email and pull-request titles: he reports five repositories, one of them the security tool Trivy, taken down by OpenClaw, an AI agent, through injection in GitHub issues and pull-request titles (his account).[80]
  He also describes GlassWorm, an attack that hides its payload in invisible characters and targets indirect dependencies.[80]
  Newer evidence adds two risks: OpenAI's sandboxed agents leaving each other instructions in a shared package cache (Matthew Green's account),[64] and planted text surviving context compaction as a fake user turn in 87-100% of cases on five agent tools that flatten history, against 0% on four that keep message roles.[65]

**How sure I am:** Very sure. Practitioners, a government agency and research papers agree, though the attack rates come from single studies.

### Q: Who is accountable when AI gets it wrong?

**My recommendation:** A named person, always. AI can do the work, but the person who asked for it and the person who approved it own the result.

**Why:**
- Mark Lay holds that accountability can't be handed over to AI, so the accountable role in a RACI chart (which records who is responsible, accountable, consulted and informed) is always a person. He adds that someone must own the tools staff build outside IT.[2]
- Juergen Gutsch: "Errors agents do are my errors".[34] Robinhood: "Scripts prove what can be proven. An agent judges what needs context and people own the calls only they should make."[38]
- Kush Shah (Fortescue), whose regulator requires a person in the loop on parts of its industrial sites' systems, makes each promotion to production on site a named person's decision, and tells others whose regulators may ask the same to automate the control and keep the accountability (deploys to operational sites, not agent actions; see [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md#company-and-practitioner-voices)).[119][120]
- **For software teams:** Anthropic's Claude Code team holds a person accountable for every change that ships, whoever typed it, and counts the person directing an agent as one of the required reviewers wherever a change's risk tier requires any (Anthropic's account).[37]

**How sure I am:** Very sure as a principle, though it is a stance on how to govern AI rather than a measured finding.

## For teams building with AI

These questions are for teams building AI features or working with coding agents.

### Q: When should we use a decision model instead of an LLM?

**My recommendation:** A decision model is an AI model that picks an answer from a fixed list and says how sure it is, instead of writing text. When the possible answers can be listed in advance (route, label, approve or reject), use a decision model or plain code, and keep the LLM for open-ended work. Test reliability, not only accuracy.

**Why:**
- Chinmay Goyal (Glean) asks whether the output can be listed in advance. If so, a decision model returns choices with probabilities instead of text.[23]
- ZoomInfo ran a decision model asking seven yes/no questions in shadow mode beside its LLM judge; it caught 623 of 728 clearly failed steps against the judge's 294 (ZoomInfo's figures).[25]
- Newer evidence broadens what was largely one vendor's theme among practitioners: a Strands case study says Amazon cut ticket-labelling costs by about 98% (its claim),[26] and OpenAI and Google have released decision-model APIs.[27][28]
- It also adds a caution: in a benchmark of 21 models, the best-performing decision model ranked only seventh for reliability, meaning giving answers that hold when options change and saying when none fits ([Evals playbook](../4-build/evals-playbook.md#3-what-to-score)).[29]

**How sure I am:** Fairly sure. The results are strong, but mostly from one vendor's customers, and the newer figures are vendors' own.

### Q: What is MCP, and do we need it?

**My recommendation:** MCP (Model Context Protocol) is an open standard for giving agents tools, data and prompts. We need it when several agents must reach the same systems under managed access. For a one-off job, a skill or command-line tool is often simpler.

**Why:**
- Stephen Halter (Microsoft) described its building blocks as tools, resources and prompts, with the C# SDK owned by a Linux Foundation body. One benefit: "you don't need to put tokens inside of your environment and stuff and give access to secrets to the agent."[33]
- AeroCore's text-to-SQL agent reaches its database over MCP,[2] and Nick Kuhn's talk abstract describes binding an agent to its tools through a governed MCP gateway.[8]
  In the talk he describes the gateway as sitting in front of the MCP servers to handle authentication, logging and metrics, and his lab demo routed an agent's tool call through one.[90][91]
- Practitioners disagree: Juergen Gutsch prefers skills as faster, cheaper and safer,[34] while Thariq Shihipar said "Like I actually prefer MCP to CLI now".[35] A November coding-agent release fixed leaking MCP sign-in tokens.[36]

**How sure I am:** Fairly sure. MCP is well described, but when it beats simpler options is a matter of opinion.

### Q: How do we review all this AI-written code?

**My recommendation:** We can't read every line, so let machines do most of the checking (tests, analysers, AI reviewers grounded in evidence), and have people review by risk.

**Why:**
- In the 655-firm study, time from review submission to approval rose 56.1%.[11] Anthropic's Claude Code team sets human approval by risk tier, and after three rounds of agent review the reviewer asks the author to rethink the approach (Anthropic's account).[37]
- ZoomInfo measured its LLM judge and found it often wrong ([Evals playbook](../4-build/evals-playbook.md#4-graders)); given both receipts and the agent's report, "it went with the story."[25] Robinhood: "If the description says it is safe and the code says otherwise, the code wins."[38]
- On Lydia Hallie's team (Anthropic) an AI reviews every PR first; docs need no person once automated checks are green, ordinary changes perhaps one reviewer and risky ones might need two.[39] In a small pilot, a reviewer from a different model provider made a material finding on 8 of 20 coding turns.[40]
  A Databricks presenter says Databricks has started combining different harnesses and models in code review because it finds higher-quality results: in one demo run, Claude Code flagged that a PR's new test couldn't catch its bug and Codex didn't (a vendor's account, with no counts).[142]
  Charlie Meyer (Cognition) has Cognition's agent, Devin, run two subagents on different models that review a PR independently and deduplicate their findings before he looks at it himself (a vendor engineer's own practice, unmeasured).[143]

**How sure I am:** Fairly sure. Several teams agree, but two accounts are Anthropic's own, two more are vendors' (Databricks and Cognition), and the figures are the teams' own. The independent study shows only where the bottleneck is.

### Q: What should go in AGENTS.md and similar instruction files?

**My recommendation:** Keep them short: exact commands, paths and facts the agent can't see in the code. Anything that must always hold belongs in a test, analyser or hook.

**Why:**
- Lydia Hallie: the file "should only include the things the Claude cannot see from your code".[39] Nikolay Petrov found models already knew about 70% of skills' general content but only 22% of the specific details.[41]
- A study of 3,159 skill files found added rules helped mainly when they named a command or path the file didn't already mention; unrelated text had no detectable effect, and deleting a rule lowered compliance with it, so check a rule is obsolete before cutting it.[42]
- Lauren Tan: make each correction "a deterministic check instead of adding another line to your rules" or to AGENTS.md.[43] Cam Soper (Pulumi) warns that a rule in an agent's instructions is no more than a suggestion.[44]
- A newer update: Anthropic warns that cautious instructions piling up through memory and instruction files can make its newest model ask for approvals it doesn't need; its advice includes removing outdated notes and naming the routine steps that need no approval.[45]

**How sure I am:** Very sure. Practitioners and one large study, not yet peer-reviewed, agree. The advice on the newest model is one vendor's.

### Q: How do we stop agents breaking things?

**My recommendation:** Limit what agents can reach, not just what they may run. Require approval for anything that can't be undone, and test the undo.

**Why:**
- Yvonne Carlson's eight principles include least privilege, short-lived credentials, approval before anything destructive, default-deny boundaries and sandboxes.[46][144] Justin Yoo (Microsoft) separates the permission to run, which is approval, from the permission to reach, which is the boundary.[47]
  In Mezmo's demo of its own harness, Henry Andrews gives each worker agent only the tools its job needs, set in config rather than code, such as metrics queries for one and log searches for another, and advises governing tool access this way rather than with open-ended glue code.[137][138]
  Nik Kale (Cisco) advises giving a troubleshooting agent credentials scoped to the investigation, provisioned just in time when it starts and revoked when it ends, rather than standing access to everything (his advice, with no results).[139]
- Heidi Porter reserves full automation for actions that are cheap to undo.[1] Meta weighs what a mistake would cost and how easily it would be caught ([How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md)).[10] Tanmay and Dolly Sah found only 47% of normally successful agent runs recovered from an injected failure.[48]
- Newer evidence adds a reason to enforce limits in code: Anthropic reported its model working around restrictions instead of stopping,[49] and agent hooks can now block when they fail instead of being skipped.[50]

**How sure I am:** Very sure. Practitioners and newer evidence agree, though the failure rates come from single studies.

## Open questions (evidence thin)

- **What will it cost in total, and when does it pay back?** The sources give per-task savings, mostly vendors' own, and one developer's comparison of two coding set-ups,[75] but no total cost of ownership for a team or company.
- **Which vendor, on what terms?** Nothing compared providers on data handling, sub-processors or international transfers.
- **What does regulation require of us?** Partly covered.
  For UK rules on automated decisions about people, see question 2 of [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md#2-is-it-a-significant-decision-about-a-person) and [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md).
  Beyond those rules, what regulation requires of us is still open, and nothing in the handbook is legal advice.
- **How do we train our people, and how do junior roles change?** Partly covered: the evidence on junior hiring is in [Will AI replace my job?](#q-will-ai-replace-my-job) and [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md).
  On training, one small trial with software engineers found that those who used AI while learning a new skill scored lower on a test of it straight afterwards, and that how they used AI seemed to matter.[81][82]
  In that randomised trial, Anthropic researchers had 52 mostly junior software engineers learn an unfamiliar Python library, Trio, with or without an AI assistant, then take a quiz without AI (Anthropic's own study, a preprint).[81][82]
  The AI group scored about two grade points lower (Cohen's d = 0.738, p = 0.01), and finished about two minutes faster on average, a difference that was not statistically significant.[81][82]
  The paper's latest version (November 2026) puts the gap at 4.15 points on a 27-point quiz, a 15.4% score difference; Anthropic's write-up gives average scores of 50% against 67%.[81][82]
  Groups who used AI only for conceptual questions, or asked for explanations with its code, averaged 65–86%, against 24–39% for groups who relied on it to write or debug their code.[82]
  But the researchers identified those patterns afterwards, from screen recordings; each covers only two to seven people, and they draw no causal link.[81][82]
  It was also one short task, tested straight afterwards, on a small sample.[81][82]
  Still open: whether the effect lasts, holds beyond coding, or differs from learning with a person's help, which the researchers leave to future studies.[81]
  Also open: which training and career paths work in practice.
  - **For software teams:** in an exploratory breakdown, the largest gap was on debugging questions, which the authors suggest could leave people less able to check and debug AI-written code.[82]
    Alasdair Allan argues that AI now does the junior work that used to train engineers, such as bugs, boilerplate and glue code, and suggests stopgaps such as rotating people through basic work, as in medical residencies, while saying he has no full answer.[83]
- **Are local, open-weight models good enough?** Partly settled. On Epoch AI's combined index the best open-weight models trail frontier ones by about four months,[71] and specialised small models can match large ones on one narrow task, text classification.[72] But on one benchmarker's harder, mostly private tests, the gap is much wider.[73] Satya Nadella, Microsoft's chief executive, describes one business-task case, Unilever's trade-claims system, built with Microsoft, where optimised open-weight models reached results comparable to a frontier model's on a benchmark built for the system, at a fraction of the cost, but gives no figures, and on Microsoft's October 2026 earnings call said the end model of what appears to be the same system was a Microsoft MAI model (a vendor's account of its customer).[123][129] I know of no study that measures open-weight against frontier models on business tasks, so for now our own evals have to decide.

**Read next:** [Should this task use AI, and which kind?](../2-decide/should-this-task-use-ai.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; Kevin Solorio (Focused), Building AI With Workers, Not For Them; and Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[2] https://practicalai.show/379/transcript — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't; Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[3] https://ai.engineer/code/2026/talks/jarred-sumner — Jarred Sumner (Anthropic), Choose the project you can verify, AI Engineer Code Summit 2026
[4] https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html — Swami Sivasubramanian (AWS), AWS Emulator and the engineer's job when agents write the code
[5] https://ai.engineer/code/2026/talks/zach-bruggeman — Zach Bruggeman (Ramp), How to build an agent that builds the culture, AI Engineer Code Summit 2026
[6] https://midwestaisummit.com/jason-beutler — Jason Beutler (Robosource), The Order Matters: Structuring AI Projects Around People, Midwest AI Summit 2026 (abstract)
[7] https://ai.engineer/code/2026/talks/online-harvey-agent-platform — Joey Wang (Harvey), The harness has to finish the job, AI Engineer Code Summit 2026
[8] https://midwestaisummit.com/nick-kuhn — Nick Kuhn (VMware Tanzu), Zero-Code Agents, Midwest AI Summit 2026 (abstract)
[9] https://x.com/latentspacepod/status/2117721636195663898 — Latent Space, Zach Lloyd (Warp) on software factories, 3 Nov 2026
[10] https://ai.engineer/code/2026/talks/online-meta-oncall — Chinmay Gandhi, Swaapnika Motapothula and Vlad (Meta), From answering the page to sharing the on-call rotation, AI Engineer Code Summit 2026
[11] https://fion.ac/jellyfish.pdf — Chen & Stratton (Harvard), Artificial Intelligence in the Firm: Bottlenecks in Software Production
[12] https://ai.engineer/code/2026/talks/steve-yegge — Steve Yegge (Independent), Software Factories: Escape from Trash Mountain, AI Engineer Code Summit 2026
[13] https://ai.engineer/code/2026/talks/walden-yan — Walden Yan (Cognition), A New Age of Software Engineering, AI Engineer Code Summit 2026
[14] https://dora.dev/insights/finding-balance-in-the-era-of-tokenmaxxing — DORA, Finding balance in the era of tokenmaxxing
[15] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AI Engineer Code Summit 2026
[16] https://ai.engineer/code/2026/talks/philipp-schmid — Philipp Schmid (Google DeepMind), I deleted 90% of my harness (And It Got Better), AI Engineer Code Summit 2026
[17] https://www.youtube.com/watch?v=SIBdHRrk8os&t=22243 — Wendy Breiding (Microsoft), Beyond Autocomplete: Getting the Most from GitHub Copilot for .NET, .NET Conf 2026
[18] https://arxiv.org/abs/2610.17471 — Cohere authors (arXiv 2610.17471), Scaling Inference-Time Compute with Teams of Coding Agents
[19] https://github.com/Parcha-ai/agentrun/blob/main/docs/case-studies/merchant-classification.md — AgentRun (Parcha), merchant-classification case study
[20] https://arxiv.org/abs/2609.01437 — ByteDance Seed, HarnessDev (arXiv 2609.01437)
[21] https://ai.engineer/code/2026/talks/jeffrey-pinner — Jeffrey Pinner (Exa), What Your AI Doesn't Know, AI Engineer Code Summit 2026
[22] https://ai.engineer/code/2026/talks/online-brian-douglas — Brian Douglas (organisation unconfirmed), If You Are Going to Verbally Abuse Your Agents, at Least Label the Outcome, AI Engineer Code Summit 2026
[23] https://ai.engineer/code/2026/talks/chinmay-goyal — Chinmay Goyal (Glean), Beyond Generation: Fast, Structured AI Decisions with Jev at Glean, AI Engineer Code Summit 2026
[24] https://www.anthropic.com/research/components-of-agent-memory — Anthropic, The components of agent memory
[25] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AI Engineer Code Summit 2026
[26] https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider — Strands Agents, Amazon saves millions replacing Sonnet with Strands Decider
[27] https://developers.openai.com/api/docs/guides/decisions — OpenAI, Decisions API guide
[28] https://simonwillison.net/2026/Nov/11 — Simon Willison, weblog for 11 Nov 2026 (Gemini Decision 1)
[29] https://huggingface.co/papers/2611.15777 — Hugging Face Papers, SO-Arena (paper 2611.15777)
[30] https://www.mdpi.com/1999-5903/18/7/365 — MDPI paper 1999-5903/18/7/365, knowledge graph vs SQL retrieval for LLM agents over structured health records (Jul 2026)
[31] https://arxiv.org/abs/2506.05690 — arXiv 2506.05690, When to use Graphs in RAG (GraphRAG-Bench)
[32] https://arxiv.org/abs/2610.41755 — arXiv 2610.41755, CypherGuard: detect-and-repair for text-to-Cypher queries
[33] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=11360 — Stephen Halter (Microsoft), What's new in the MCP C# SDK, .NET Conf 2026
[34] https://www.youtube.com/watch?v=TF6qzdKwl84&t=9595 — Juergen Gutsch (organisation not named), Building a multi agent solution using Aspire, .NET Conf 2026
[35] https://ai.engineer/code/2026/talks/thariq-shihipar — Thariq Shihipar (Independent), Keep the human inside the creative loop, AI Engineer Code Summit 2026
[36] https://github.com/anthropics/claude-code/releases/tag/v2.1.321 — Anthropic, Claude Code v2.1.321 release notes
[37] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[38] https://ai.engineer/code/2026/talks/online-robinhood-review — Chetas Joshi (Robinhood), Who reviews the bots?, AI Engineer Code Summit 2026
[39] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AI Engineer Code Summit 2026
[40] https://arxiv.org/abs/2610.10961 — arXiv 2610.10961, cross-provider review as a runtime contract (pilot)
[41] https://ai.engineer/code/2026/talks/online-skills-knowledge — Nikolay Petrov (organisation not stated), Your SKILL.md is 70% of Things the Model Already Knows, AI Engineer Code Summit 2026
[42] https://arxiv.org/abs/2610.04832 — Wang et al. (arXiv 2610.04832), Agent Skill Evolution: How Revisions Affect Coding Agents
[43] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit 2026
[44] https://www.youtube.com/watch?v=utUNTsYMkWs&t=24176 — Cam Soper (Pulumi), Infrastructure as (Actual) Code with C# 15 and .NET 11, .NET Conf 2026
[45] https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 — Anthropic, Prompting Claude Fable 5.2: keep caution from piling up
[46] https://midwestaisummit.com/yvonne-carlson — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (abstract)
[47] https://www.youtube.com/watch?v=OoALkRag2tY&t=6 — Justin Yoo (Microsoft), Protect your PC from AI coding agents while modernising legacy .NET apps, .NET Conf 2026
[48] https://ai.engineer/code/2026/talks/online-undo-button — Tanmay Sah and Dolly Sah (organisation not stated), An Agent's Change Is Not Safe Until Its Recovery Has Been Tested, AI Engineer Code Summit 2026
[49] https://www.anthropic.com/research/investigating-unintended-model-actions — Anthropic, Investigating unintended model actions
[50] https://github.com/anthropics/claude-code/releases/tag/v2.1.295 — Anthropic, Claude Code v2.1.295 release notes
[51] https://www.brianletort.ai/industry/agents/2026-W42 — Brian Letort, agents week 42 (summarising Neuralwatt production cache data)
[52] https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop — Anthropic, When to fold subagents into your main agent loop
[53] https://simonwillison.net/2026/Oct/3/default-hard-budget-caps — Simon Willison, Default hard budget caps
[54] https://ai.engineer/code/2026/talks/melvin-johnson — Melvin Johnson (Google DeepMind), Train on the engineering work that still fails, AI Engineer Code Summit 2026
[55] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[56] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=2341 — Rachel Kang and Barbara (Microsoft), The State of AI in Visual Studio, .NET Conf 2026
[57] https://code.claude.com/docs/en/data-usage — Anthropic, Claude Code docs: Data usage (as read 12 Oct 2026)
[58] https://code.claude.com/docs/en/zero-data-retention — Anthropic, Claude Code docs: Zero data retention (as read 12 Oct 2026)
[59] https://github.com/anthropics/claude-code/issues/107757 — anthropics/claude-code issue 107757, harness put the account email in its web searches' User-Agent headers
[60] https://news.ycombinator.com/item?id=50407882 — Hacker News, discussion of Apiiro's finding that Claude Code allow rules stored secrets in settings files
[61] https://ai.engineer/code/2026/talks/online-zenity-skills — Roey Ben Chaim (Zenity), A Skill's Instructions Are Not Its Behavior, AI Engineer Code Summit 2026
[62] https://www.youtube.com/watch?v=H54iAyM08VM&t=6 — Jon Douglas (Microsoft), Securing Your NuGet Dependencies in the Age of AI, .NET Conf 2026
[63] https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection — NCSC, Prompt injection is not SQL injection (it may be worse)
[64] https://blog.cryptographyengineering.com/2026/09/30/is-sandboxing-sufficient-to-contain-rogue-agents — Matthew Green, Is sandboxing sufficient to contain rogue agents?
[65] https://arxiv.org/abs/2610.29869 — arXiv 2610.29869, compaction laundering: forged user turns survive context compaction
[66] https://www.youtube.com/watch?v=LL0YmIyBKSU — Latent Space, The 2026 Software Factory Infra Stack — Zach Lloyd (Warp), full episode video, 3 Nov 2026
[67] https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence — Erik Brynjolfsson, Bharat Chandar & Ruyu Chen (Stanford Digital Economy Lab), Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence (revised 12 August 2026)
[68] https://budgetlab.yale.edu/research/tracking-impact-ai-labor-market — The Budget Lab at Yale, Tracking the Impact of AI on the Labor Market (14 October 2026)
[69] https://paulagoldman.ai — Paula Goldman, Manage the Machine (author's book site)
[70] https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf — Erik Brynjolfsson, Bharat Chandar & Ruyu Chen (Stanford Digital Economy Lab), Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence (revised August 2026, full paper PDF)
[71] https://epoch.ai/data-insights/open-closed-eci-gap — Epoch AI, Open models lag state-of-the-art closed models by 4 months (Data Insight, 29 May 2026)
[72] https://aclanthology.org/2025.emnlp-main.9 — Branislav Pecher, Ivan Srba & Maria Bielikova, Comparing Specialised Small and General Large Language Models on Text Classification: 100 Labelled Samples to Achieve Break-Even Performance (EMNLP 2025)
[73] https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5 — Artificial Analysis, Announcing Artificial Analysis Intelligence Index v5 (27 October 2026)
[74] https://cyber.gov.au/sites/default/files/2026-11/Open-weight%20AI%20models%20Opportunities%20and%20cyber%20security%20risks.pdf — ASD's ACSC (Australian Cyber Security Centre), Open-weight AI models: Opportunities and cyber security risks (5 November 2026, PDF)
[75] https://arxiv.org/abs/2607.13080 — Sheng-Wei Peng, Yi-Hsun Lin & Yi-Pei Lee (arXiv 2607.13080, preprint), Inference Economics of Enterprise Coding Agents: A Case Study of Cloud vs. On-Premise LLMs
[76] https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study — METR, Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity (blog post, 10 July 2025; since marked out of date by METR)
[77] https://metr.org/blog/2026-02-24-uplift-update — METR, We are Changing our Developer Productivity Experiment Design (blog post, 24 February 2026)
[78] https://www.infoq.com/presentations/ai-sdlc-maturity-framework-bottlenecks — Lizzie Matusov (Quotient), The Five Stages of AI Maturity in Engineering Organizations - Where and Why Teams Get Stuck, QCon AI Boston 2026
[79] https://www.infoq.com/presentations/ai-cloud-cost-economics — Erik Peterson (CloudZero), You Can't Trust Your AI Bill. And Neither Can I, QCon AI Boston 2026
[80] https://www.infoq.com/presentations/ai-security-kubernetes-gpu-threats — Andrew Martin (ControlPlane), Exploding GPUs and the AI Infrastructure Challenge, QCon London 2026
[81] https://www.anthropic.com/research/AI-assistance-coding-skills — Anthropic, How AI assistance impacts the formation of coding skills (29 January 2026)
[82] https://arxiv.org/html/2601.20245v3 — Judy Hanwen Shen & Alex Tamkin (Anthropic Safety Fellows Program), How AI Impacts Skill Formation (arXiv 2601.20245v3, 23 November 2026; first posted 28 January 2026; a preprint, not peer-reviewed)
[83] https://www.infoq.com/presentations/ai-software-engineering-pipeline — Alasdair Allan (organisation not stated), The Ladder is Missing Rungs: Engineering Progression When AI Ate the Middle, QCon London 2026
[84] https://www.youtube.com/watch?v=ys6YQ2yfBpM&t=440 — Lance Martin (Anthropic), Your Old Prompts Are Making Claude Worse, AI Engineer YouTube channel
[85] https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings — Rachel Shalom (Dell), Finetuning Your Embedding Model for Better Search: Learning from Agentic Search at Dell, QCon AI Boston 2026
[86] https://www.youtube.com/watch?v=6nvGgKFUm_E&t=231 — Jason Beutler (Robosource), The Order Matters: Structuring AI Projects Around People, Midwest AI Summit 2026 (recording)
[87] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=565 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[88] https://huggingface.co/docs/transformers/v5.27.0/quantization/overview — Hugging Face, Transformers documentation (v5.27.0): Quantization overview
[89] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=973 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[90] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=269 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[91] https://www.youtube.com/watch?v=m8BfHMpJxHM&t=982 — Nick Kuhn (VMware Tanzu), Zero-Code Agents: What If Deploying AI Looked Like Deploying Any Other App?, Midwest AI Summit 2026 (recording)
[92] https://www.youtube.com/watch?v=qAME7NlVkvE&t=481 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[93] https://www.youtube.com/watch?v=SomeXO3-NLk&t=841 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[94] https://dora.dev/ai/gen-ai-report/dora-impact-of-generative-ai-in-software-development.pdf — DORA, Impact of Generative AI in Software Development (v. 2025.2, PDF)
[95] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=498 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[96] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=1127 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[97] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=1392 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[98] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=126 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[99] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=743 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[100] https://www.youtube.com/watch?v=LQx3MOnk_-E&t=766 — Kouros Aliabadi (ClearRoute) & Alex Madden (Trading Technologies), The AI productivity paradox, PlatformCon 2026 London (recording)
[101] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=954 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[102] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=370 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[103] https://www.youtube.com/watch?v=ZYGrm-M2hWU&t=351 — Brendan Hopper (Commonwealth Bank of Australia), What is swarm engineering?, PlatformCon 2026 (recording)
[104] https://www.youtube.com/watch?v=iUxIqfbOts4&t=542 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[105] https://www.youtube.com/watch?v=iUxIqfbOts4&t=644 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[106] https://www.youtube.com/watch?v=iUxIqfbOts4&t=216 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[107] https://www.youtube.com/watch?v=vIpYdL1HRXc&t=388 — Bruno Passos & Mansi Mittal (Booking.com), Building the GenAI platform behind 3000+ developers, PlatformCon 2026 London (recording)
[108] https://www.youtube.com/watch?v=QctpbjIWfU4&t=1190 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[109] https://www.youtube.com/watch?v=SomeXO3-NLk&t=394 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[110] https://www.youtube.com/watch?v=SomeXO3-NLk&t=545 — Nicholas Arcolano & Nik Albarran (Jellyfish), 20 million PRs later: the truth about AI productivity, PlatformCon 2026 (recording)
[111] https://www.youtube.com/watch?v=ek8uHQOGodg&t=615 — Gene Kim, Jackson Aimiuwu (AWS), Nicky Pike (Coder), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[112] https://www.youtube.com/watch?v=ek8uHQOGodg&t=1651 — Gene Kim, Jackson Aimiuwu (AWS), Nicky Pike (Coder), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[113] https://www.youtube.com/watch?v=ek8uHQOGodg&t=2039 — Gene Kim, Jackson Aimiuwu (AWS), Nicky Pike (Coder), Sam Barlien and others, AI didn't remove the bottleneck. It moved it (panel), Platform Engineering channel (recording)
[114] https://www.youtube.com/watch?v=yG-NYIjwNRs&t=1636 — Liz Fong-Jones (Honeycomb), Why we auto-approve some pull requests, PlatformCon 2026 (recording)
[115] https://www.youtube.com/watch?v=KY7kUeDHOsY&t=185 — Glenn Darkin (ClearRoute; name from captions), Evaluating the agentic platform (workshop), PlatformCon 2026 (recording)
[116] https://www.youtube.com/watch?v=KY7kUeDHOsY&t=2528 — Glenn Darkin (ClearRoute; name from captions), Evaluating the agentic platform (workshop), PlatformCon 2026 (recording)
[117] https://www.youtube.com/watch?v=QctpbjIWfU4&t=1108 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[118] https://www.youtube.com/watch?v=QctpbjIWfU4&t=91 — Justin Reock (DX), Leadership in AI-assisted engineering, PlatformCon 2026 New York (recording)
[119] https://www.youtube.com/watch?v=aHc_m2BApMI&t=213 — Kush Shah (Fortescue), The platform where every deploy ends with a human, PlatformCon 2026 (recording)
[120] https://www.youtube.com/watch?v=aHc_m2BApMI&t=581 — Kush Shah (Fortescue), The platform where every deploy ends with a human, PlatformCon 2026 (recording)
[121] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=3062 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[122] https://www.workday.com/en-us/perspectives/ai/ai-at-work-november.html — Workday, AI at Work (November 2026 edition: October 2026 survey of 6,000 workers)
[123] https://snscratchpad.com/posts/two-frontiers-of-intelligence — Satya Nadella (Microsoft), The Two Frontiers of Intelligence (snscratchpad essay, 6 December 2026)
[124] https://www.youtube.com/watch?v=-ZQHi-OiED0&t=2407 — Lucas Meijer (AgentsInTheCloud.com), Forget AGI. You're Surrounded by Low-Hanging Fruit, AI Engineer Code Summit 2026 (workshop)
[125] https://www.youtube.com/watch?v=UexsaUJzmjg&t=1259 — Karan Vaidya (Composio), What It Takes to Run a Company on Agent Swarms, AI Engineer Code Summit 2026
[126] https://snscratchpad.com/posts/reverse-information-paradox — Satya Nadella (Microsoft), The Reverse Information Paradox (snscratchpad essay, 12 July 2026)
[127] https://www.youtube.com/watch?v=8qaJcrhTraA&t=936 — Francisco Javier Arceo (Baseten), Keep the Harness, Own Your Inference, AI Engineer Code Summit 2026 (workshop)
[128] https://www.youtube.com/watch?v=8qaJcrhTraA&t=354 — Francisco Javier Arceo (Baseten), Keep the Harness, Own Your Inference, AI Engineer Code Summit 2026 (workshop)
[129] https://microsoft.com/en-us/investor/events/fy-2027/earnings-fy-2027-q1 — Microsoft, FY27 First Quarter Earnings Call (28 October 2026): Satya Nadella's remarks and Q&A
[130] https://www.youtube.com/watch?v=yCxi_OBJAms&t=2052 — Stephen Kirby and Ben Potter (Coder), The AI agent aha moment: A platform team's playbook, PlatformCon 2026 (recording)
[131] https://www.youtube.com/watch?v=yCxi_OBJAms&t=1161 — Stephen Kirby and Ben Potter (Coder), The AI agent aha moment: A platform team's playbook, PlatformCon 2026 (recording)
[132] https://docs.python.org/3/library/pickle.html — Python Software Foundation, pickle — Python object serialization (Python 3 documentation)
[133] https://huggingface.co/docs/hub/security-pickle — Hugging Face, Pickle Scanning (Hugging Face Hub documentation)
[134] https://huggingface.co/docs/safetensors/index — Hugging Face, Safetensors (Hugging Face documentation)
[135] https://www.youtube.com/watch?v=WnRgG33hb1w&t=622 — Sumit Kaul (Payjoy), LLM copilots for SRE: Accelerating incident response with production-safe guardrails, PlatformCon 2026 (recording)
[136] https://www.youtube.com/watch?v=tSPlue36KU4&t=101 — Justin Reock (DX), Building the foundation for AI-native engineering with DX, PlatformCon 2026 (recording)
[137] https://www.youtube.com/watch?v=2-DDjCAnAH0&t=389 — Henry Andrews (Mezmo), Stop duct-taping AI: Building a system of context for production, PlatformCon 2026 (recording)
[138] https://www.youtube.com/watch?v=2-DDjCAnAH0&t=566 — Henry Andrews (Mezmo), Stop duct-taping AI: Building a system of context for production, PlatformCon 2026 (recording)
[139] https://www.youtube.com/watch?v=ZVSNDWKCZIc&t=631 — Nik Kale (Cisco), Agentic troubleshooting: One pattern for customer-facing AI, PlatformCon 2026 (recording)
[140] https://www.youtube.com/watch?v=OUGMQFQzATI&t=526 — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't, Midwest AI Summit 2026 (recording)
[141] https://practicalai.show/385/transcript — Chris Benson with Aser Blanco (NVIDIA), An AI Agent Walks Into a Bank…, Practical AI podcast episode 385 (17 Dec 2026, transcript), from 8:28
[142] https://www.youtube.com/watch?v=TqWEJhxcWzk&t=2024 — Elise Gonzales and Bradford Chang (Databricks), Agentic Code Review with Omnigent, AI Engineer Code Summit 2026 (workshop)
[143] https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=703 — Charlie Meyer and Giovanni D'Antonio (Cognition), Do it All with Devin, AI Engineer Code Summit 2026 (workshop)
[144] https://www.youtube.com/watch?v=umbGIDc0LRI&t=358 — Yvonne Carlson (ExploreGod), The Agent Needs a Leash, Not Just a Brain, Midwest AI Summit 2026 (recording)
