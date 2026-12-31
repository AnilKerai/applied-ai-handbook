---
title: AI glossary
type: glossary
created: 2026-11-14
audience: anyone at work, technical or not
status: checked
last_checked: 2026-12-31
as_of: "November 2026"
---

# AI glossary

> **In one minute**
> - This glossary gives plain-English meanings of AI terms that come up in proposals, supplier pitches and engineering discussions.
> - Look up terms as you meet them; each entry explains the term, then says why it matters to us.
> - New to AI? Start with *Agent*, *Harness*, *Eval* and *Human at the helm*: most of the handbook builds on them.

*Reading time: about 35 minutes · Best for: everyone*

Each term comes with a practitioner or industry source that uses it. *Why it matters* lines are my advice unless they cite a source; company figures are the company's own claims. See also the [AI intake checklist](../2-decide/ai-intake-checklist.md) and the [AI feature spec template](../2-decide/ai-feature-spec.md).

## A

**Agent**
- AI software that is given a goal and works towards it by choosing its own next steps and using tools, such as searching, editing files or updating records. Mark Lay (Noblis) likens it to delegation, "turning over to technology an objective".[1]
- *Why it matters:* it acts rather than just answers, so it needs the limits, oversight and named owner we would give a new colleague. Vivek Trivedy (LangChain) sums up an agent as model plus harness.[47] My shorthand adds evals: model + harness + evals = an agent you can trust in production. For Kevin Solorio's warning about agents without evals, see **Eval (eval set)**, below.

**Agent worm**
- Hidden instructions that take over one AI agent and then copy themselves to other agents through things they share, such as documents, email, chat or a shared package cache.[2]
- *Why it matters:* isolating each agent is not enough; we should also control what agents pick up from shared places.

**Agentic search**
- An AI coding agent finding what it needs by searching the code with tools as it works, such as glob and grep, which list and search files, rather than looking it up in an index built in advance; Anthropic describes Claude Code retrieving files this way "just-in-time".[7] Boris Cherny (Anthropic) said early versions of Claude Code used RAG with a local vector database, "but we found pretty quickly that agentic search generally works better" (the team's own experience).[83]
- *Why it matters:* Anthropic says it is "effectively bypassing the issues of stale indexing",[7] so I'd point agents at the code rather than at summaries of it; Cursor reports its agent does best combining grep with semantic search (its own claim).[84] See [Domain knowledge for coding agents](../3-engineer/domain-knowledge-for-agents.md).

**Agentic verification**
- Giving an AI agent its own ways to check its work, such as running the tests or using the real product, and making it show the results, so most checking happens before a person looks.[3]
- *Why it matters:* people move from reading every line to building better checks, so review can keep pace with AI output.[3]

**AGENTS.md (context file)**
- A short file kept with a software project that tells AI coding tools what they cannot see in the code, such as which commands to run. Lydia Hallie (Anthropic) says Claude Code's version, CLAUDE.md, should now hold only the things Claude "cannot see from your code".[4]
- *Why it matters:* we should keep these files short and current, and turn rules that really matter into automated checks.

**Autonomy level**
- How much an AI agent may do without a person signing off, set separately for each kind of work or action. At Factory each workstream has its own level: at the lowest the agent pauses for a person at the spec, the pull request and the merge; at the highest it merges the work alone.[5] Factory's levels are its own scale: its lowest already drafts the spec and opens the pull request,[5] so in my reading it is close to step 2, *Draft; a person approves*, on the ladder linked below.
- *Why it matters:* autonomy should be earned per action on a measured record; Factory's Luke Alvoeiro says "the confidence to raise it comes from watching the work."[5] See [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md).

## C

**Canary release**
- Releasing a new version of software to a small subset of users first, and rolling it out to everyone only as confidence in it grows, to reduce the risk of introducing it in production; Danilo Sato describes the technique on Martin Fowler's site.[90]
- *Why it matters:* Parthiban Rajasekaran (Capital One) says AI made his teams quicker, and their delivery systems were not ready for what that did.[91] His canary gate moves traffic through 10, 25, 50 and 100% with a bake at each step, and a sustained breach at any stage sends it back to the stable build with no person involved (his account, with no before-and-after figures).[92] Its first version aborted a healthy release in the middle of the night, because a stable release with no errors made the error ratio infinite; he fixed it by flooring the baseline at half a percent.[93] Where agents raise the number of changes, I'd add a canary with automatic rollback between merge and full release. See [Software factories](../3-engineer/software-factories.md#how-one-is-built).

**Change fail rate (change failure rate)**
- DORA's measure of how often deployments go wrong: "The ratio of deployments that require immediate intervention following a deployment", typically a rollback or a hotfix.[63] It is one of DORA's two measures of instability, which it sets beside its measures of throughput.[63]
- *Why it matters:* DORA finds that speed and stability are not trade-offs: for most teams its measures are correlated.[63] I'd track it for agent-written changes beside human ones, so that faster delivery can't hide more failures. See the [AI metrics scorecard](../5-run/ai-metrics-scorecard.md).

**Chunking**
- Splitting documents into smaller pieces, called chunks, that a retrieval system (see **RAG (retrieval)**, below) indexes and returns piece by piece.[110] Microsoft's documentation for Azure AI Search says that "Partitioning large documents into smaller chunks can help you stay under the maximum token input limits of chat completion and embedding models", and describes splitting by a fixed size, by a document's own structure such as its sections, or into units of meaning.[110]
- *Why it matters:* Lan Chu (Rabobank) calls chunking very easy to implement but very difficult to get right.[111] Her hot take is not to chunk if you don't have to: a document of maybe a couple of thousand tokens may not need it while cost isn't yet a concern; otherwise she advises trying section chunking first, which did best of the simple splits she tested on her own data, though she says that doesn't mean it will always work for others.[111] See pattern 9 in the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#9-retrieval-over-documents-parse-well-chunk-simply-score-recency).

**Cognitive surrender**
- Steven Shaw and Gideon Nave's (Wharton) term for "adopting AI outputs with minimal scrutiny, overriding intuition (System 1) and deliberation (System 2)", which their theory predicts.[64] In their three preregistered experiments, with 1,372 participants, accuracy rose when the AI they consulted was right and fell when it was wrong (an SSRN working paper).[64]
- *Why it matters:* Liz Fong-Jones (Honeycomb) and Kief Morris (Thoughtworks) use the term for the risk that engineers can no longer understand or reverse what agents decided.[65][66] Morris's example is reading an agent's plan, not understanding it, and telling it to go ahead anyway.[66] In my view, approving AI work you don't understand is the warning sign: being at the helm means people can still explain and undo what the AI did. See [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md).

**Compaction**
- When an AI conversation grows too long for the model to keep track of, the tool replaces the earlier part with a summary and carries on from that.[6]
- *Why it matters:* a summary can lose where an instruction came from; in one study, a fake user approval planted in content the agent read survived compaction as a genuine instruction 87–100% of the time on five open-source coding tools, but never on four that keep each message labelled by role.[6]

**Configuration drift**
- When the infrastructure actually running no longer matches the configuration defined for it, because changes were made outside the usual process; HashiCorp's example is a teammate changing a storage bucket's settings directly in the cloud provider's console.[94]
- *Why it matters:* Darshit Pandya (Serko) says CI linting catches violations before merge, but drift happens after it, through config changes, manual edits and dependency updates that bypass CI.[95] In his blueprint an agent scans the deployed state through AWS's APIs, evaluates it against version-controlled Open Policy Agent policies, and opens a pull request for a developer to review and merge (a blueprint, with no drift figures).[96] Joe Karlsson (env zero and CloudQuery) says something always gets past deploy-time checks, such as a console click or an agent with slightly broader permissions than maybe intended (a vendor's view).[97] I'd check the live estate against the same rules as the code, on a schedule, since an agent with access to cloud settings can change them without a pull request. See loop 3 in [Running AI in production](../5-run/ai-in-production-runbook.md#8-the-four-verification-loops).

**Context development lifecycle**
- Patrick Debois's (Tessl) term for treating the context given to AI agents like code, with its own loop: generating it, evaluating whether it is good, distributing it to people and agents, and observing whether it works (a vendor's framing).[67][68]
- *Why it matters:* in my view, context files and skills need the same care as code: test each change, share them deliberately and check that they still help. See [Context engineering](../3-engineer/context-engineering.md), and the tests with and without context in the [Evals playbook](../4-build/evals-playbook.md).

**Context engineering**
- Deciding what information an AI model is given at each step (instructions, facts it has looked up, results from tools, the conversation so far) and what is left out, rather than polishing one perfect instruction.[7]
- *Why it matters:* we should ask how a proposal gets the right information to the model, not only which model it uses. See [Context engineering](../3-engineer/context-engineering.md).

**Context window**
- The text an AI model can see at once: its instructions, descriptions of the tools it may use, any documents it has been given, the conversation so far and the results of its actions.[7] It has a limit, counted in tokens (see **Token**, below), so what goes into it has to be chosen.[7]
- *Why it matters:* more is not better; Anthropic, citing benchmark studies, says that the more tokens a window holds, the less accurately a model recalls what is in it, and its advice is to aim for the smallest set of useful information.[7] For work too long to fit, Anthropic describes ways round the limit, such as summarising the conversation so far (see **Compaction**, above), keeping notes outside the window and handing parts of the job to helper agents.[7] See [Context engineering](../3-engineer/context-engineering.md).

## D

**Dark factory**
- A way of building software in which AI agents write, review, test and ship the code with no person involved, so the lights could be off.[8][59]
- *Why it matters:* SEP, a firm that builds software for clients (Chris Shinkle and Andrew Dunlap), argues that not every team needs one; the right level depends on constraints such as budget, domain knowledge and how easily output can be checked.[8][60][61] See [Should we aim for a fully automated software factory?](../6-lead/should-we-build-a-software-factory.md) for whether to build one, and [Software factories](../3-engineer/software-factories.md) for what a factory is and how one is built.

**Data flywheel**
- A loop that keeps an AI feature improving: a sample of real use is scored, people review the failures, and those cases join the test set that the next version is measured against.[8]
- *Why it matters:* it turns live mistakes into lasting tests, so the feature gets better with use instead of drifting unnoticed.

**Decision model (System One model)**
- An AI model that does not write text: it picks one answer from a fixed list, such as yes or no or one of several routes, and says how sure it is.[9] UiPath calls these quick calls *system one*; in its fraud demo they hand over to slower *system two* agents only when evidence is missing.[10]
- *Why it matters:* we should use one, or plain code, wherever the possible answers can be listed in advance.

**Delegation (acting on someone's behalf; on-behalf-of token)**
- Giving an AI agent part of a person's access so that it can act for them while keeping its own identity, so records show the agent acting for that person, not as them. In the OAuth 2.0 Token Exchange standard's terms, an actor with delegation "still has its own identity separate from" the person it represents, while one that impersonates them is treated as that person.[51] One way is an on-behalf-of (OBO) token: in Sriharsha Rayasa's (ClearRoute) demo, an orchestrating agent exchanges the person's token for one limited to the part of their access the request needs, and he explains that each further agent in a chain fetches its own, so every call can be traced back to the person (a consultancy's reference design).[69][70]
- *Why it matters:* without it, an agent's claim to act for someone is only text. In a vendor demo, Kim Maida (Keycard) asked an agent to file an expense on her behalf; its memo named her, but she hadn't signed in, so the system recorded the agent as the filer.[52] We should tie an agent's limits to the identity the system has checked, and log both the agent and the person it acts for.

**Deterministic check**
- A check made by ordinary software that gives the same answer every time, such as a test, a type check or a rule in the build, rather than an AI model's opinion. Lauren Tan advises turning each correction to an agent into a deterministic check rather than another line in its rules.[11]
- *Why it matters:* an instruction can be ignored, but a failing check blocks the change. See [Working with coding agents](../4-build/working-with-coding-agents.md#7-turning-corrections-into-checks), section 7.

**Domain agent**
- As used here: an agent built for one area of an organisation's work, such as answering one kind of customer request or checking one kind of document, rather than a general-purpose assistant.
- *Why it matters:* its job is narrow enough to test on our own real cases, so evals can show whether a smaller or open-weight model is good enough. See [Which model should we use?](ai-questions-answered.md#q-which-model-should-we-use-and-do-we-need-the-biggest-one).

**Durable execution**
- Running a long, multi-step job so that its progress is saved after every step, and it resumes from where it stopped after a crash or restart instead of starting again.[12]
- *Why it matters:* AI jobs often fail part-way; as Cecil Phillip (Temporal) put it, "The last thing you want to do is to reissue that prompt and use those tokens again."[12]

## E

**Embedding**
- A list of numbers that stands for a piece of text, so software can find related text by comparing the numbers. OpenAI: "An embedding is a vector (list) of floating point numbers. The distance between two vectors measures their relatedness." It lists search, with results ranked by relevance to a query, among the common uses.[53]
- *Why it matters:* retrieval (RAG) often finds documents this way, and a general embedding model can miss an organisation's own words.[54] Rachel Shalom (Dell) fine-tuned one because Dell's internal search kept failing on questions about Dell's own products, acronyms and workflows (see [AI questions answered](ai-questions-answered.md#q-should-we-fine-tune-a-model-use-retrieval-rag-or-neither)).[54]

**Eval (eval set)**
- A repeatable test of an AI feature: a set of real example cases with agreed right answers, scored every time anything changes. Kevin Solorio (Focused): "an agent without evals is a proof of concept".[8]
- *Why it matters:* without evals nobody can show that a change made things better, or that a new model is safe to switch to. See [Evals playbook: how to build and run evals for an AI feature or agent](../4-build/evals-playbook.md).

**Eval engineering**
- Building the evals that test an AI feature, and refining them as its failures show what else to check. The earliest use of the term found is in the ell library's documentation of December 2024: "Updating and refining the eval in response to these insights is what we call eval engineering."[33]
- *Why it matters:* when an agent is tested, Anthropic says, "we’re evaluating the harness and the model working together", so the evals should be re-run whenever either changes.[34] See [Eval engineering](../3-engineer/eval-engineering.md).

**Execution dial**
- Heidi Porter's (Moyer Group AI) four settings for who acts: a person approves first; the system acts when confident and passes the rest to a person; it acts but gives a person time to undo; or it acts alone.[8]
- *Why it matters:* the setting should follow the cost of a mistake; Porter automates outright "only what is cheap to undo".[8]

## F

**Feature flag**
- A switch that turns a feature on or off while the software is running, for everyone or only for some users, without deploying new code. OpenFeature, an open specification for feature flagging that works across vendors' tools, likens the basic case to an if/else statement controlled at runtime.[98]
- *Why it matters:* Parthiban Rajasekaran (Capital One) warns that with a canary on 10% of traffic and a flag on for 10% of users, an error spike could come from either; he has seen a healthy deployment rolled back for a fault the flag caused, and an hour of incident time lost.[99] His fix has an OpenFeature hook stamp every trace span with the flag's key and variant, so errors group by both, and when the cause is unclear he switches the flag off first, which takes seconds (his own practice).[99] I'd put agent-built features behind flags, so they can be switched off without a new release, and record which variant each request saw. See the kill switch in section 4 of [Running AI in production](../5-run/ai-in-production-runbook.md#4-control-levers).

**Fine-tuning**
- Training an existing AI model further on our own examples so that it gets better at one narrow job.[13]
- *Why it matters:* cheaper options usually come first; on training a specialist reviewer model, Brian Douglas says "My recommendation is probably write a skill first."[13]

**Frontier model**
- As used here: one of the most capable AI models available at the time. Epoch AI reports that since January 2026 the most capable open-weight models "have lagged frontier closed models by an average of four months" on its measure of capability.[46]
- *Why it matters:* the most capable model isn't always needed. I recommend stepping up to one only where our evals show an open-weight model failing and the step is worth the cost.

**Frontmatter (front matter)**
- A short block of settings at the very top of a text file, for software to read rather than people, written in a plain-text format called YAML with one setting per line, such as `title: AI glossary`. Jekyll's documentation says it "must be the first thing in the file and must take the form of valid YAML set between triple-dashed lines".[48]
- *Why it matters:* AI tools read it. A skill's main file (see **Skill**, below) must start with frontmatter giving its `name` and `description`, and Anthropic says that "At startup, the agent pre-loads the `name` and `description` of every installed skill into its system prompt", which is how the agent knows when to use each skill.[49] Patrick Debois (Tessl) says it is usually better to state in a skill's header the problem it solves than to describe what the team does, because that is what lets it be triggered when a user has that problem.[71] So I'd write a skill's description as carefully as its instructions. Every page in this handbook starts with frontmatter too; it holds the page's `last_checked` date.

## G

**Grounding**
- Making an AI model answer from facts fetched from our own systems at the time of the question, with their sources shown, rather than from what it remembers.[8]
- *Why it matters:* answers can only be as good as our data; in Heidi Porter's words, "Grounding is only as good as the data behind it."[8]

**Guardrail**
- A limit that stops an AI system doing something it should not, such as an approval step, an automatic check, a permission or a spending cap.[8]
- *Why it matters:* only limits built into the system reliably hold; Porter warns that a rule written in a prompt is not guaranteed to be enforced.[8] See pattern 10 in the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#10-guardrails-outside-the-agents-reach).

## H

**Hallucination**
- When an AI model confidently states something false or made up, such as a fact, a source, or a step it never actually took.[15]
- *Why it matters:* it cannot be fully prevented, so we narrow the job and check the output; in Porter's hospital example the model's only job is to apply the hospital's rubric and say yes, maybe or no, which she says means it "can't hallucinate anything"; every case still reaches the physician, flagged or not.[8]

**Harness**
- All the software around an AI model that turns it into a working tool: its instructions, the tools it may use, its permissions, and the checks on its work.[14]
- *Why it matters:* we usually use an existing model rather than making our own; the harness is where our controls live and where our own effort should go. An analogy I use: the model is the brain and the harness is the body, with tools handed to the body to use; the body's reflexes, the checks in code, can stop it whatever the brain decides. It's only an analogy: this brain predicts; it doesn't understand. See [Harness engineering](../3-engineer/harness-engineering.md).

**Harness engineering**
- Designing and improving the harness around an AI model so that an agent does its work more reliably.[14][47] Birgitta Böckeler (Thoughtworks), writing for users of coding agents, describes two kinds of control: guides, which steer the agent before it acts, and sensors, which check its work afterwards and help it correct itself.[14]
- *Why it matters:* Böckeler argues that either kind alone fails: with only sensors an agent keeps repeating the same mistakes, and with only guides it never finds out whether its rules worked.[14] She sees the person's job as steering: whenever a problem happens more than once, the guides and sensors should be improved to make it less likely, or to prevent it.[14] See [Harness engineering](../3-engineer/harness-engineering.md).

**Human at the helm**
- As used here: a way of working with AI in which people set its limits in advance and the system passes them anything that needs judgement or goes beyond those limits. For an agent doing many steps, the aim is that people review the exceptions rather than approve every step, and that the AI extends their judgement. Paula Goldman of Salesforce gives one definition in three parts (a vendor executive's view): people "should be able to set parameters in advance"; "the system should escalate something when it requires judgment or goes outside those parameters"; and it should be "extending your agency, creativity and judgment".[42] The phrase is older than this definition: Cosmos magazine quoted Cécile Paris of CSIRO in January 2022 saying "I want the human at the helm",[43] and Holly Prouty used it in a Salesforce research blog in December 2023.[44]
- *Why it matters:* I recommend it as the way to work with AI: let AI take over tasks, keep the accountability, judgement and trust with people, and name the person who owns each outcome. It is not a reason to check less. Check what an AI tool gives you; until an agent's work can be checked automatically, a person checks each result; and for significant decisions about a person, either review each one genuinely or meet the legal requirements for automated decisions (see [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md)). Mark Lay (Noblis) argues that accountability cannot be handed over to AI.[1] See [Can AI replace our people?](../6-lead/can-ai-replace-our-people.md).

**Human in the loop**
- A design in which a person checks or approves the AI's work before it takes effect.[8]
- *Why it matters:* it only works at volumes people can handle with care; Porter warns that reviewers facing thousands of items can tire and start waving them through.[8] Paula Goldman of Salesforce also warns that "simply having a human in the loop can create false confidence" (a vendor executive's view).[42] For agents doing many steps, see **Human at the helm**, above.

**Human on the loop**
- A way of working in which people oversee the loop an AI agent works in, rather than taking part in every step: Kief Morris (Thoughtworks) uses the phrase for people who are not "in the loop for every kind of change as it's happening in every line of code".[72]
  Mallory Haigh (platformengineering.org) uses the phrase for the second of four levels in her organisation's framework for agentic development, in which the person is the validator: agents open pull requests in parallel, and people verify the behaviour instead of reading diffs, validating the outcome rather than the code (a framework, with no data).[100][101]
- *Why it matters:* the person's work moves to the checks around the agent; Morris describes engineers working on the harness more than on the code.[73] In my view it keeps people at the helm only while they still understand what is being built (see **Cognitive surrender** and **Human at the helm**, above). Haigh's level 2 goes further than the [agent PR policy](../5-run/agent-pr-policy.md#5-evidence-on-every-agent-pr), whose reviewers read the diff and tool output first.

## J

**Judge (LLM-as-judge)**
- Using one AI model to mark another's work, for example to decide whether an answer is right or a step succeeded.[15]
- *Why it matters:* judges make mistakes too; ZoomInfo reports its judge was right only 65% of the time, so we should test any judge against cases a person has checked.[15]

## K

**Knowledge graph**
- A store of business facts held as things and the links between them, such as customers, contracts and who signed them. In a factory case Heidi Porter described, the system drew evidence from a knowledge graph, alongside procedures and maintenance history, before the AI drafted a diagnosis.[8]
- *Why it matters:* it suits questions about relationships, but for most structured records we should first check whether ordinary database queries are enough.

**Knowledge loop**
- What Andrew Finch (Sonar) calls the knowledge loop, the fourth of the loops he describes for a software factory: one that collects and curates what a team has "learned from prior code reviews or incidents", among other knowledge, and serves it "to all these other loops" (a vendor's framing, from a sponsored talk).[89] The Claude Code team: "When the automated reviewer keeps flagging the same thing, we fix it at the source: in the skill, with a lint rule, or with updates to instructional files".[85] Nima Karimipour (Sonar) describes ranking each knowledge entry by whether developers act on it, and letting entries no agent finds useful decay (a vendor's own view, from a sponsored talk).[86][87]
- *Why it matters:* Karimipour says that every agent run "starts fresh";[88] in my reading, a lesson nobody captures has to be learned again, so I'd turn what must always hold into a check and give the rest an owner and a date. See [Software factories](../3-engineer/software-factories.md#how-one-is-built) and [Domain knowledge for coding agents](../3-engineer/domain-knowledge-for-agents.md).

## L

**Learn-then-hand-off**
- A pattern AgentRun teaches as "Teach an expensive agent, run a cheap one": an expensive AI model does a repeated job until it can write down the steps, a cheaper model then follows them, and hard or failed cases go back to the expensive one.[16]
- *Why it matters:* it can cut the cost of high-volume work; AgentRun reports cost per record falling from $0.89 to $0.124 (its own claim).[17]

**Lethal trifecta**
- Simon Willison's name for an AI set-up with three things at once: access to private data, exposure to content from outsiders, and a way to send data out. Together they let an attacker trick it into leaking data.[18]
- *Why it matters:* we should never give one agent session all three; removing any one of them closes the gap.

**LLM (large language model)**
- The kind of AI model behind chat assistants and coding tools, trained on vast amounts of text to read and write language. Heidi Porter treats it as one option alongside rules, classic machine learning and decision models.[8]
- *Why it matters:* we should give it the narrowest job we can; in Porter's Syngenta example it talks to users, routes their requests and explains the results, but is not the crop expert.[8] See pattern 1 in the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#1-rules-first-an-llm-only-for-the-fuzzy-step).

**Loop engineering**
- Designing the system that sets an AI coding agent to work again and again, on a schedule or when something happens, with an automatic check that ends each run, instead of a person prompting every run.[36] Addy Osmani's post of 7 June 2026 is the earliest dated use of the term found: "Loop engineering is replacing yourself as the person who prompts the agent."[35]
- *Why it matters:* a loop repeats its mistakes with nobody watching, so each one needs a stop rule and checks on its results; Lulla et al.'s review of practitioners' writing on loop engineering found that these sources "provide no systematic evidence of the claimed benefits".[36] See [Loop engineering](../3-engineer/loop-engineering.md).

## M

**MCP (Model Context Protocol)**
- An open standard for connecting AI tools to other systems, such as databases, documents and business applications, in one consistent way. Stephen Halter (Microsoft) describes its building blocks as tools, resources and prompts.[19]
- *Why it matters:* each connection is still a door into our systems and needs the same access control as any other integration.

**Model swap**
- Replacing the AI model inside a product with a newer, cheaper or different supplier's model, without rebuilding the rest. Syngenta built its system to survive a model change, though "you have to reevaluate afterwards".[8]
- *Why it matters:* newer evidence sharpens this; in ByteDance Seed's HarnessDev study, one agent harness fell from 69.3 to 33.0 when a different model ran it (the paper's figures).[20]

**Mutation testing**
- Testing the tests: a tool makes many small, deliberate changes to the code and checks whether the test suite fails for each. Birgitta Böckeler (Thoughtworks) says it "can find missing assertions, by introducing small code mutations and checking whether the test suite catches them".[74]
- *Why it matters:* when AI writes the tests, a suite can pass while checking little. Böckeler notes that it has become normal to let AI generate lots of tests without much review, and calls mutation testing crucial once most of the testing is left to AI, though it is resource-intensive to run.[74] In my reading, it is the automated form of breaking something on purpose to see whether the tests notice (see [Working with coding agents](../4-build/working-with-coding-agents.md#2-before-you-start-decide-how-it-will-be-checked)).

## O

**Ontology**
- A precise, agreed description of the kinds of thing in our business, how they relate and which rules follow, for example that a policy is sold by a sales agent, which lets software catch an AI query that links them the wrong way round.[21]
  Prasanna Vijayanathan and Renzo Sanchez-Silva (Netflix) describe the operational ontology they are building, a typed knowledge graph of Netflix's infrastructure and incidents, which their AI tool for site reliability, AutoSRE, draws on.[50]
- *Why it matters:* we should write our business terms and rules down precisely before buying any product sold as an ontology. In my reading the same idea serves coding agents as a written record of what the code can't say, such as what business terms mean and why decisions were made. See [Domain knowledge for coding agents](../3-engineer/domain-knowledge-for-agents.md).

**Open-weight model**
- An AI model whose "underlying parameters, or ‘weights’, are publicly released", so organisations can download, change and run it on their own infrastructure, as Australia's cyber security centre (ASD's ACSC) puts it.[45]
- *Why it matters:* ASD's ACSC says it gives organisations "greater control over model deployment, operation and lifecycle", but also more responsibility for "security, safeguards, monitoring, updates and potential incident response".[45] See [Which model should we use?](ai-questions-answered.md#q-which-model-should-we-use-and-do-we-need-the-biggest-one).

**Orchestration**
- Connecting several AI agents, or fixed steps, so that they work on one job together. In what Anthropic calls the orchestrator-workers workflow, "a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results".[37] A newer name for designing how they connect is graph engineering, first seen in July 2026.[38][39]
- *Why it matters:* more agents cost more and are harder to keep in step; in Anthropic's data, multi-agent systems use about 15 times the tokens of a chat (its own figure).[40] We should start with one agent and add more only when a test shows the split does better. See [Multi-agent orchestration](../3-engineer/multi-agent-orchestration.md).

## P

**Package hallucination**
- When an AI model writes code that recommends or uses a software package that doesn't exist. In a peer-reviewed 2025 study, Joseph Spracklen and colleagues generated 576,000 code samples in Python and JavaScript with 16 code-writing models of 2023–24: on average at least 5.2% of the packages from three commercial GPT models (GPT-3.5 Turbo, GPT-4 and GPT-4 Turbo) did not exist, and 21.7% of those from the open-source models.[102] Many recur: when the same request was repeated ten times, 43% of the invented names came back every time (39% never did), so an attacker could publish a harmful package under a name models keep inventing.[102] The authors note that the study includes fewer commercial models, so the findings may not fully represent the latest commercial ones.[102]
- *Why it matters:* Parthiban Rajasekaran (Capital One) runs dependency scanning on AI-assisted code because, he says, assistants do sometimes hallucinate package names, which he calls a genuine route into the supply chain.[103] I'd treat a dependency nobody on the team recognises as a warning sign, and check that it exists and is the one intended before it is installed. See **Supply-chain risk**, below, and mode 13 of the [pre-mortem](../2-decide/ai-failure-modes-premortem.md#13-the-untrusted-supply-chain).

**Policy as code**
- Writing an organisation's rules, such as which roles may reach a resource or which registries container images may come from, in a language that software checks automatically, instead of in documents people must remember. Open Policy Agent, an open-source policy engine, lets teams specify policy as code and enforce it in places such as Kubernetes, CI/CD pipelines and API gateways.[104]
- *Why it matters:* Joe Karlsson (env zero and CloudQuery) calls policy a deployment interface: encoded rules run on every plan, whether a person's pull request or an agent's Terraform plan, and the agent needn't understand the rules, only have them run on what it produces (a vendor's view, quoted in [prompt engineering](../3-engineer/prompt-engineering.md)).[105] Darshit Pandya (Serko) keeps the policy engine and the model apart: in his blueprint, Open Policy Agent decides whether each deployed resource complies, pass or fail, and a model handles the reasoning, such as why it drifted.[106] In my view it is the checks-over-prompts rule applied to infrastructure: what must always hold goes into a check that runs on every change, whoever or whatever made it. See **Deterministic check** and **Guardrail**, above, and **Configuration drift**.

**Prompt caching**
- A provider reusing the work it has already done on the start of a prompt when the next request begins with exactly the same text, so that part costs less and comes back faster. OpenAI describes it as reusing work "when requests share the same prompt prefix".[55] At Anthropic, cache hits cost between a fortieth and a tenth of the normal input price, depending on the model.[56]
- *Why it matters:* agents resend much of the same context on every step, and a change near the start, even of a single byte, stops the rest from being reused.[57][56] We should keep the parts that don't change first and track how often the cache is hit. See [Context engineering](../3-engineer/context-engineering.md#core-principles).

**Prompt engineering**
- Writing the text an AI model is given, such as its instructions, worked examples and the task itself, so that it does the job well. Anthropic describes the main focus of prompt engineering as "how to write effective prompts, particularly system prompts", the standing instructions behind every request.[7] The term was in academic use by 2021, but no source found shows who coined it.[41]
- *Why it matters:* a good prompt still matters, but an agent working over many steps depends more on everything else it is given; Anthropic calls context engineering "the natural progression of prompt engineering".[7] See [Prompt engineering](../3-engineer/prompt-engineering.md).

**Prompt injection**
- Hidden instructions placed in something an AI reads, such as a web page, email or document, that trick it into doing what its user did not ask for. The UK's National Cyber Security Centre warns that these models do not separate instructions from data.[22]
- *Why it matters:* we cannot fix it by asking the model to be careful; defences must be built in ordinary software, such as limits on what the AI can reach.

## Q

**Quantisation**
- Storing a model's weights, and sometimes its activations, in fewer bits so that the model needs less memory.[58] Hugging Face's documentation gives the scale: at the usual 2 bytes per parameter, an 8-billion-parameter model needs about 16 GB for its weights, about 8 GB at 8 bits and about 4–5 GB at 4 bits.[58]
- *Why it matters:* a quantised build needs less memory, so an open-weight model may fit on hardware that couldn't hold its full-size version, but fewer bits cost some accuracy, and each method trades memory, speed and accuracy differently.[58] We should run our evals on the exact build we deploy, not on the full-size model it came from. See [Which model should we use?](ai-questions-answered.md#q-which-model-should-we-use-and-do-we-need-the-biggest-one).

## R

**RAG (retrieval)**
- Short for retrieval-augmented generation: looking up relevant documents or records at the moment a question is asked and giving them to the AI model to answer from.[23]
- *Why it matters:* models lack our private and recent information; Jeffrey Pinner (Exa, which sells search) notes that "frontier models no matter how capable they are are always out of date."[23]

**Red-teaming**
- As used here: testing a system by attacking it the way an adversary would, to find what gets through. The security glossary of the US National Institute of Standards and Technology (NIST) defines a red team as "A group of people authorized and organized to emulate a potential adversary's attack or exploitation capabilities against an enterprise's security posture".[114]
- *Why it matters:* a guardrail or monitor tested only on ordinary cases says little about what it would miss when someone, or an agent, is working to get past it, so test an AI system's guardrails and monitoring this way too. See section 3 of [Running AI in production](../5-run/ai-in-production-runbook.md#3-ongoing-quality).

**Regret-free merge rate**
- Factory's measure of AI-written code changes: "the share of changes that merge and never need a revert or a follow-up fix."[5]
- *Why it matters:* it lets us compare AI and human work on quality rather than volume before giving AI more autonomy.

**Review fatigue**
- As used here: what happens when people are asked to check more AI output than they have time for, so that approvals become habit and problems pass with a person's sign-off. Anthropic, writing about its coding agent's approval prompts, calls one form approval fatigue, "where people stop paying close attention to what they're approving".[112] A review by Heleen van der Sijs and colleagues, citing an earlier paper, describes a clinical relative, alert fatigue, as the state that results from "too many alerts consuming time and mental energy".[113]
- *Why it matters:* a person named as the check on an agent is only a check if they have the time to do it. I recommend sizing review to the time people really have, tiering it by risk and letting machines take the first pass, rather than simply adding reviewers. See [Review fatigue](../3-engineer/review-fatigue.md), and **Human in the loop**, above.

## S

**Sandbox**
- A sealed-off space, such as a cloned copy of the code, where an AI agent can work without reaching our real systems, files or passwords, so that its mistakes stay contained; outbound network access has to be limited separately.[24]
  For code an agent wrote or downloaded, a plain container is a weaker seal than gVisor, which moves the system interfaces normally provided by the host's kernel into a separate application kernel for each sandbox,[107] or Kata Containers, which runs containers in lightweight virtual machines, using hardware virtualisation as a second layer of defence,[108] though gVisor's documentation adds that a sandbox is not a substitute for a secure architecture.[109]
- *Why it matters:* approving what an agent may run does not limit what it can reach; Justin Yoo (Microsoft) treats these as separate permissions, one an approval and the other a boundary.[24] See pattern 12 in the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#12-sandbox-with-default-deny-network-and-proxied-credentials).

**Semantic layer**
- A shared set of agreed business definitions, such as what counts as revenue or an active customer, which turns questions into correct database queries.[25]
- *Why it matters:* in dbt Labs' own test it was highly accurate on questions it covered and gave no answer on the rest, so it helps only where the questions are known.[25]

**Shadow mode**
- Running a new AI component alongside the current process on real work, recording what it would have done without letting it act, and comparing the results.[15]
- *Why it matters:* it proves a replacement before we switch over; ZoomInfo shadow-ran a new judge on 37,000 decisions.[15]

**Skill**
- A packaged set of written instructions, sometimes with scripts, that an AI agent loads only when a task needs it. Sam Basu (Uno Platform): "Skills are like recipe cards."[26]
- *Why it matters:* skills from outside can hide harmful instructions, so Zenity treats them like any software package we install.[27]

**Software factory**
- In the 2026 sense, a standing system in which coding agents take work from a ticket, alert or spec, build the change, check it and merge it, while people design the line and own its checks instead of writing or reviewing every change. The earliest use of the term for AI agents found is Luke PM's post "The Software Factory" (24 December 2024): "a futuristic development environment where AI agents work together in teams to produce complex software solutions".[79]
- The name is far older, and has meant other things: R. W. Bemer's 1968 "machine-controlled production environment, or software factory",[80] Microsoft's 2004 Software Factories, a development environment for one type of application rather than a team,[81] and, in US defence, a pipeline platform for continuously delivering software.[82]
- *Why it matters:* in my reading the 2026 sense is loop engineering's loops run as a standing system across a team's whole flow of work, and the measured evidence on it is still early; see [Software factories](../3-engineer/software-factories.md), and [Should we aim for a fully automated software factory?](../6-lead/should-we-build-a-software-factory.md) for whether to build one at all.

**Spec-driven development**
- Writing down what a feature must do and how it should be designed before AI writes any code, then having AI build to that written spec.[28]
- *Why it matters:* people make the key decisions on purpose; Michael Washington (Microsoft MVP) warns "if you don't decide, the AI will."[28]

**Supply-chain risk**
- The risk that something we bring in from outside, such as a software package, plug-in or AI skill, carries harmful code or instructions. Jon Douglas (Microsoft) points out that every package a project pulls in is code its team has chosen to trust.[29]
- *Why it matters:* agents install packages too, so their choices need vetting, pinning and a wait before brand-new versions, which NuGet is adding.[29] See [Building AI features in .NET](../4-build/dotnet-ai-engineering-guide.md#supply-chain-cooldown-audit-skills-as-dependencies).

## T

**Token**
- The small chunks of text, often parts of words, that AI models read and write and suppliers charge by. SEP saw one prototype stall partly because the team's token budget covered only a couple of days' work.[8][62]
- *Why it matters:* tokens are a cost, not a measure of output; DORA warns that counting them invites gaming and recommends tracking cost per accepted change.[30]

**Trace**
- A step-by-step record of what an AI system did on one run: what it was asked, what it looked up, which tools it used and what came back.[31]
- *Why it matters:* Shweta Iyer (Microsoft) showed an agent reporting success while the business update failed, so she stores the trace ID with the business record.[31]

## W

**Workload identity**
- An identity given to a piece of software rather than a person, so that it can prove who it is to other systems. Microsoft's documentation, noting that the terminology is inconsistent across the industry, describes one as "an identity you assign to a software workload (such as an application, service, script, or container) to authenticate and access other services and resources".[75]
- *Why it matters:* Sriharsha Rayasa (ClearRoute) argues for giving each agent a cryptographic identity when it starts, rather than a shared service account, a long-lived token or an API key, partly because with thousands of agents nobody wants to create and rotate thousands of service accounts (a consultancy's view).[76] I'd give each agent its own short-lived identity, so its actions can be told apart and its access withdrawn on its own. See **Delegation**, above.

**Workslop**
- BetterUp Labs and the Stanford Social Media Lab's term for "AI generated work content that masquerades as good work, but lacks the substance to meaningfully advance a given task".[77] In their ongoing, self-reported survey of 1,150 US full-time employees (September 2025; BetterUp's research), 40% reported having received workslop in the last month.[77][78] They reported spending an average of one hour and 56 minutes dealing with each instance, which the researchers, from respondents' own estimates of time and salary, put at $186 a month for each employee affected.[77][78]
- *Why it matters:* the researchers say it shifts the work downstream to whoever receives it, who has to interpret, correct or redo it.[77] I'd check AI output before passing it on: owning what you send includes not leaving the checking to a colleague (see *Own it* in [What modern AI is](what-modern-ai-is.md#three-habits)).

**Worktree**
- A separate working copy of a code project, so several AI agents or people can work on different changes at once. Visual Studio now fully supports them, and Mads Kristensen (Microsoft) said "we can have multiple agents work in the same code base without stepping on each other's toes".[32]
- *Why it matters:* it keeps parallel AI work apart cheaply, but each run still needs its own sandbox.

## Related

[AI questions answered](ai-questions-answered.md) · [Agent-written pull requests and agent autonomy](../5-run/agent-pr-policy.md) · [AI pattern catalogue](../4-build/ai-pattern-catalogue.md)

**Read next:** [AI questions answered](ai-questions-answered.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://practicalai.show/379/transcript — Don Barger (International Mission Board), Building AI Trust: What We Said Yes To, and What We Didn't; Mark Lay (Noblis), AI Moves Fast: Four Decisions You Own; and Darren Taillie (AeroCore Technologies), From Photos to Queries: Practical AI Agents for Real Workflows, Midwest AI Summit 2026 (Practical AI E379 transcript)
[2] https://blog.cryptographyengineering.com/2026/09/30/is-sandboxing-sufficient-to-contain-rogue-agents — Matthew Green, Is sandboxing sufficient to contain rogue agents?
[3] https://addyo.substack.com/p/agentic-verification — Addy Osmani, Agentic Verification
[4] https://ai.engineer/code/2026/talks/lydia-hallie — Lydia Hallie (Anthropic), Rethinking Claude Code Best Practices, AI Engineer Code Summit 2026
[5] https://ai.engineer/code/2026/talks/luke-alvoeiro — Luke Alvoeiro (Factory), Earning Autonomy: From Missions to Workstreams, AI Engineer Code Summit 2026
[6] https://arxiv.org/abs/2610.29869 — Pixee, Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents (arXiv 2610.29869)
[7] https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents — Anthropic, Effective context engineering for AI agents
[8] https://practicalai.show/378/transcript — Heidi Porter (Moyer Group AI), Rules, Machine Learning, or LLMs: Building Durable AI-Augmented Workflows; Kevin Solorio (Focused), Building AI With Workers, Not For Them; and Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (Practical AI E378 transcript)
[9] https://ai.engineer/code/2026/talks/chinmay-goyal — Chinmay Goyal (Glean), Beyond Generation: Fast, Structured AI Decisions with Jev at Glean, AI Engineer Code Summit 2026
[10] https://ai.engineer/code/2026/talks/uipath — Chibi Vikram and Kevin Bernstein (UiPath), Your Automation Is Overthinking It, AI Engineer Code Summit 2026
[11] https://ai.engineer/code/2026/talks/lauren-tan — Lauren Tan (organisation unconfirmed), All Code Is Slop (Except Mine), AI Engineer Code Summit 2026
[12] https://www.youtube.com/watch?v=utUNTsYMkWs&t=18558 — Cecil Phillip (Temporal), Beyond Prototypes: Building Production Ready AI Workflows, .NET Conf 2026
[13] https://ai.engineer/code/2026/talks/online-brian-douglas — Brian Douglas (organisation unconfirmed), If You Are Going to Verbally Abuse Your Agents, at Least Label the Outcome, AI Engineer Code Summit 2026
[14] https://martinfowler.com/articles/harness-engineering.html — Birgitta Böckeler (Thoughtworks), Harness engineering, martinfowler.com
[15] https://ai.engineer/code/2026/talks/brian-kennedy — Brian Kennedy (ZoomInfo), Your Judge Is Hallucinating Too, AI Engineer Code Summit 2026
[16] https://github.com/Parcha-ai/agentrun/blob/main/docs/tutorials/learn-then-hand-off.md — AgentRun (Parcha), Learn-then-hand-off tutorial
[17] https://github.com/Parcha-ai/agentrun/blob/main/docs/case-studies/merchant-classification.md — AgentRun (Parcha), merchant-classification case study
[18] https://simonwillison.net/2025/Jun/16/the-lethal-trifecta — Simon Willison, The lethal trifecta for AI agents
[19] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=11360 — Stephen Halter (Microsoft), What's new in the MCP C# SDK, .NET Conf 2026
[20] https://arxiv.org/abs/2609.01437 — ByteDance Seed, HarnessDev (arXiv 2609.01437)
[21] https://arxiv.org/abs/2405.11706 — Allemang and Sequeda, Increasing the LLM accuracy for question answering: ontologies to the rescue! (arXiv 2405.11706)
[22] https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection — NCSC, Prompt injection is not SQL injection (it may be worse)
[23] https://ai.engineer/code/2026/talks/jeffrey-pinner — Jeffrey Pinner (Exa), What Your AI Doesn't Know, AI Engineer Code Summit 2026
[24] https://www.youtube.com/watch?v=OoALkRag2tY&t=6 — Justin Yoo (Microsoft), Protect your PC from AI coding agents while modernising legacy .NET apps, .NET Conf 2026
[25] https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026 — dbt Labs, Semantic layer vs text-to-SQL (2026)
[26] https://www.youtube.com/watch?v=TF6qzdKwl84&t=20440 — Sam Basu (Uno Platform), Developer Workflows in AI Age - Local or Cloud, .NET Conf 2026
[27] https://ai.engineer/code/2026/talks/online-zenity-skills — Roey Ben Chaim (Zenity), A Skill's Instructions Are Not Its Behavior, AI Engineer Code Summit 2026
[28] https://www.youtube.com/watch?v=TF6qzdKwl84&t=29691 — Michael Washington (Microsoft MVP, BlazorHelpWebsite.com), What NOT to AI: Hand-Crafting Your App's Core Foundation, .NET Conf 2026
[29] https://www.youtube.com/watch?v=H54iAyM08VM&t=6 — Jon Douglas (Microsoft), Securing Your NuGet Dependencies in the Age of AI, .NET Conf 2026
[30] https://dora.dev/insights/finding-balance-in-the-era-of-tokenmaxxing — DORA, Finding balance in the era of tokenmaxxing
[31] https://www.youtube.com/watch?v=TF6qzdKwl84&t=639 — Shweta Iyer (Microsoft), Beyond the Agent Trace: Operating Foundry Agents with Aspire, .NET Conf 2026
[32] https://www.youtube.com/watch?v=2UpjQ01cBGE&t=552 — Mads Kristensen (Microsoft), Keynote (day 2), .NET Conf 2026
[33] https://github.com/MadcowD/ell/blob/0e2759ca95ddb07ae0d0f360e739a5e8500a68c0/docs/src/core_concepts/evaluations.rst — ell, Evaluations documentation, commit of 16 December 2024 (GitHub)
[34] https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents — Anthropic, Demystifying evals for AI agents
[35] https://addyosmani.com/blog/loop-engineering — Addy Osmani, Loop Engineering
[36] https://arxiv.org/html/2608.21884v3 — Lulla et al., Loop Engineering: Building Blocks, Adoption, and Impact (arXiv 2608.21884v3)
[37] https://www.anthropic.com/engineering/building-effective-agents — Anthropic, Building effective agents
[38] https://x.com/HamelHusain/article/2078346425621237935 — Hamel Husain, Loop Engineering Is Dead. Enter Graph Engineering (article on X)
[39] https://dzone.com/articles/understanding-graph-engineering — DZone, Graph Engineering: The Layer After Loop Engineering
[40] https://www.anthropic.com/engineering/multi-agent-research-system — Anthropic, How we built our multi-agent research system
[41] https://arxiv.org/pdf/2107.13586v1 — Pengfei Liu et al., Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in Natural Language Processing (arXiv 2107.13586v1)
[42] https://www.ibm.com/think/news/why-ai-needs-human-at-helm-salesforce-paula-goldman — Sascha Brodsky (IBM Think), Salesforce's Paula Goldman on why AI needs a human at the helm (interview, November 2026)
[43] https://web.archive.org/web/20220114032036/https://cosmosmagazine.com/technology/ai/ai-in-the-workplace — Deborah Devis (Cosmos), Could AI in the workplace be good for humanity? (14 January 2022; Wayback Machine copy of that day)
[44] https://www.salesforce.com/blog/ai-and-human-touch — Holly Prouty (Salesforce), Building Trust in AI Needs a Human Touch (Salesforce research blog, 13 December 2023)
[45] https://cyber.gov.au/sites/default/files/2026-11/Open-weight%20AI%20models%20Opportunities%20and%20cyber%20security%20risks.pdf — ASD's ACSC (Australian Cyber Security Centre), Open-weight AI models: Opportunities and cyber security risks (5 November 2026, PDF)
[46] https://epoch.ai/data-insights/open-closed-eci-gap — Epoch AI, Open models lag state-of-the-art closed models by 4 months (Data Insight, 29 May 2026)
[47] https://blog.langchain.com/the-anatomy-of-an-agent-harness — Vivek Trivedy (LangChain), The Anatomy of an Agent Harness
[48] https://jekyllrb.com/docs/front-matter — Jekyll, Front Matter (Jekyll documentation)
[49] https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills — Anthropic, Equipping agents for the real world with Agent Skills
[50] https://www.infoq.com/presentations/netflix-observability-aiops-ontology-scale — Prasanna Vijayanathan & Renzo Sanchez-Silva (Netflix), Ontology-Driven Observability: Building the E2E Knowledge Graph at Netflix Scale, QCon London 2026
[51] https://www.rfc-editor.org/rfc/rfc8693 — IETF (M. Jones, A. Nadalin, B. Campbell, J. Bradley and C. Mortimore), RFC 8693: OAuth 2.0 Token Exchange
[52] https://www.youtube.com/watch?v=YqJ4asgj1R8&t=1602 — Kim Maida (Keycard) and Mason Egger (Temporal), Stop Giving Your AI Agents API Keys (workshop), AI Engineer YouTube channel
[53] https://developers.openai.com/api/docs/guides/embeddings — OpenAI, Vector embeddings (API guide)
[54] https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings — Rachel Shalom (Dell), Finetuning Your Embedding Model for Better Search: Learning from Agentic Search at Dell, QCon AI Boston 2026
[55] https://developers.openai.com/api/docs/guides/prompt-caching — OpenAI, Prompt caching (API guide)
[56] https://platform.claude.com/docs/en/build-with-claude/prompt-caching — Anthropic, Prompt caching (Claude API documentation)
[57] https://www.youtube.com/watch?v=ys6YQ2yfBpM&t=340 — Lance Martin (Anthropic), Your Old Prompts Are Making Claude Worse, AI Engineer YouTube channel
[58] https://huggingface.co/docs/transformers/v5.27.0/quantization/overview — Hugging Face, Transformers documentation (v5.27.0): Quantization overview
[59] https://www.youtube.com/watch?v=qAME7NlVkvE&t=95 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[60] https://www.youtube.com/watch?v=qAME7NlVkvE&t=1220 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[61] https://www.youtube.com/watch?v=qAME7NlVkvE&t=407 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[62] https://www.youtube.com/watch?v=qAME7NlVkvE&t=481 — Chris Shinkle & Andrew Dunlap (SEP), Not Every Team Needs a Dark Factory, Midwest AI Summit 2026 (recording)
[63] https://dora.dev/guides/dora-metrics — DORA (Nathen Harvey), DORA's software delivery performance metrics (guide)
[64] https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6097646 — Steven D. Shaw & Gideon Nave (Wharton), Thinking—Fast, Slow, and Artificial: How AI is Reshaping Human Reasoning and the Rise of Cognitive Surrender (SSRN working paper, January 2026)
[65] https://www.youtube.com/watch?v=QlVaAZQopcc&t=590 — Liz Fong-Jones (Honeycomb), Olga Mirensky (Ping Identity) & Sean Huntley (Broadcom), Who's watching the agents?, PlatformCon 2026 Sydney panel (recording)
[66] https://www.youtube.com/watch?v=iUxIqfbOts4&t=282 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[67] https://www.infoq.com/presentations/context-as-code-devops-agents — Patrick Debois (Tessl), Context is the New Code, QCon London 2026
[68] https://www.youtube.com/watch?v=OWQaYeJePrU&t=91 — Patrick Debois (Tessl), Context is the new code: the context development lifecycle, PlatformCon 2026 London (recording)
[69] https://www.youtube.com/watch?v=7ZtXRUkg7pA&t=2244 — Sriharsha Rayasa (ClearRoute), Who is that agent? Identity and authentication for agentic workloads, PlatformCon 2026 workshop (recording)
[70] https://www.youtube.com/watch?v=7ZtXRUkg7pA&t=1327 — Sriharsha Rayasa (ClearRoute), Who is that agent? Identity and authentication for agentic workloads, PlatformCon 2026 workshop (recording)
[71] https://www.youtube.com/watch?v=OWQaYeJePrU&t=433 — Patrick Debois (Tessl), Context is the new code: the context development lifecycle, PlatformCon 2026 London (recording)
[72] https://www.youtube.com/watch?v=iUxIqfbOts4&t=542 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[73] https://www.youtube.com/watch?v=iUxIqfbOts4&t=644 — Kief Morris (Thoughtworks), Humans on the loop, not in it, PlatformCon 2026 London (recording)
[74] https://martinfowler.com/articles/sensors-for-coding-agents.html — Birgitta Böckeler, Maintainability sensors for coding agents (martinfowler.com)
[75] https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview — Microsoft, Workload identities (Microsoft Entra Workload ID documentation)
[76] https://www.youtube.com/watch?v=7ZtXRUkg7pA&t=2690 — Sriharsha Rayasa (ClearRoute), Who is that agent? Identity and authentication for agentic workloads, PlatformCon 2026 workshop (recording)
[77] https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity — BetterUp Labs with Stanford Social Media Lab, AI-Generated "Workslop" Is Destroying Productivity, Harvard Business Review (September 2025)
[78] https://www.betterup.com/workslop — BetterUp, Workslop (research page; survey with the Stanford Social Media Lab, September 2025)
[79] https://lukepm.com/blog/the-software-factory — Luke PM, The Software Factory (24 December 2024)
[80] http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF — R. W. Bemer, Machine-controlled production environment (working paper, NATO Software Engineering Conference report, 1968)
[81] https://learn.microsoft.com/en-us/previous-versions/aa480032%28v=msdn.10%29 — Jack Greenfield (Microsoft), The Case for Software Factories (July 2004)
[82] https://web.archive.org/web/20260206014452/https://dodcio.defense.gov/Portals/0/Documents/DoD%20Enterprise%20DevSecOps%20Reference%20Design%20v1.0_Public%20Release.pdf — US Department of Defense, DoD Enterprise DevSecOps Reference Design v1.0 (12 August 2019)
[83] https://x.com/bcherny/status/2017824286489383315 — Boris Cherny (Anthropic), post on X on agentic search in Claude Code (1 February 2026 UTC; 31 January in US time zones)
[84] https://cursor.com/blog/semsearch — Cursor, Improving agent with semantic search (6 November 2025)
[85] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[86] https://www.youtube.com/watch?v=n-oer5Cg184&t=1784s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[87] https://www.youtube.com/watch?v=n-oer5Cg184&t=1857s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[88] https://www.youtube.com/watch?v=n-oer5Cg184&t=981s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[89] https://www.youtube.com/watch?v=n-oer5Cg184&t=728s — Andrew Finch (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[90] https://martinfowler.com/bliki/CanaryRelease.html — Danilo Sato, Canary Release (bliki, martinfowler.com, 25 June 2014)
[91] https://www.youtube.com/watch?v=CkplyS_ufJA&t=17 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[92] https://www.youtube.com/watch?v=CkplyS_ufJA&t=384 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[93] https://www.youtube.com/watch?v=CkplyS_ufJA&t=427 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[94] https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health — HashiCorp, Health assessments in HCP Terraform: drift detection (Terraform documentation)
[95] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=387 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[96] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=479 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[97] https://www.youtube.com/watch?v=GKhRC9CmQUA&t=373 — Joe Karlsson (env zero and CloudQuery), Let the agents deploy: Why autonomous infrastructure only works if governance is airtight, PlatformCon 2026 (recording)
[98] https://openfeature.dev/docs/reference/intro — OpenFeature, Introduction (OpenFeature documentation)
[99] https://www.youtube.com/watch?v=CkplyS_ufJA&t=571 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[100] https://www.youtube.com/watch?v=BHKPYncP8xE&t=370 — Mallory Haigh (platformengineering.org), The four levels of agentic development, PlatformCon 2026 (recording)
[101] https://www.youtube.com/watch?v=BHKPYncP8xE&t=451 — Mallory Haigh (platformengineering.org), The four levels of agentic development, PlatformCon 2026 (recording)
[102] https://www.usenix.org/system/files/usenixsecurity25-spracklen.pdf — Joseph Spracklen, Raveen Wijewickrama, A H M Nazmus Sakib, Anindya Maiti, Bimal Viswanath & Murtuza Jadliwala, We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs (34th USENIX Security Symposium, 2025, PDF)
[103] https://www.youtube.com/watch?v=CkplyS_ufJA&t=223 — Parthiban Rajasekaran (Capital One), From Copilot to canary: Platform guardrails for AI-accelerated delivery, PlatformCon 2026 (recording)
[104] https://www.openpolicyagent.org/docs — Open Policy Agent, Open Policy Agent (OPA) documentation: introduction
[105] https://www.youtube.com/watch?v=GKhRC9CmQUA&t=294 — Joe Karlsson (env zero and CloudQuery), Let the agents deploy: Why autonomous infrastructure only works if governance is airtight, PlatformCon 2026 (recording)
[106] https://www.youtube.com/watch?v=eVid6YJtUPQ&t=679 — Darshit Pandya (Serko), Agent-in-the-loop: How platform teams scale guardrail enforcement, PlatformCon 2026 (recording)
[107] https://gvisor.dev/docs — gVisor, What is gVisor? (gVisor documentation)
[108] https://katacontainers.io — Kata Containers, About Kata Containers (katacontainers.io)
[109] https://gvisor.dev/docs/architecture_guide/security — gVisor, Security Model (gVisor documentation)
[110] https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents — Microsoft, Chunk large documents for RAG and vector search in Foundry IQ (Azure AI Search) (Microsoft Learn documentation)
[111] https://www.infoq.com/presentations/production-rag-retrieval-architecture-evals — Lan Chu (Rabobank), Reliable Retrieval for Production AI Systems, QCon London 2026 (InfoQ presentation and transcript)
[112] https://www.anthropic.com/engineering/claude-code-auto-mode — Anthropic, How we built Claude Code auto mode
[113] https://pmc.ncbi.nlm.nih.gov/articles/PMC1447540 — Heleen van der Sijs et al., Overriding of Drug Safety Alerts in Computerized Physician Order Entry (JAMIA 13(2), 2006)
[114] https://csrc.nist.gov/glossary/term/red_team — NIST Computer Security Resource Center, Glossary: red team (definition from CNSSI 4009-2022)
