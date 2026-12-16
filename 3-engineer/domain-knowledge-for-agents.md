---
title: "Domain knowledge for coding agents"
type: concept
created: 2026-12-16
audience: "Engineers giving coding agents the knowledge a codebase doesn't hold"
status: checked
last_checked: 2026-12-16
as_of: "December 2026"
---

# Domain knowledge for coding agents

> **In one minute**
> - Let the code say what the system does, and write down for agents only what the code can't say: what business terms mean, why decisions were made, and facts that live outside the repository.
> - Before writing a fact down, make it a check if it must always hold, and leave it out if an agent could find it in a few tool calls.
> - Point agents at code rather than paraphrasing it, and check those pointers on each merge: prose about code goes stale, agents follow it anyway, and a pointer is easier to check than a summary.
> - Give everything you do write an owner, a source and a date it was last checked, and retire it when the code it depends on changes.
> - Keep the knowledge somewhere your team can export it, whichever tools read it.

*Reading time: about 10 minutes · Best for: engineers giving coding agents knowledge the code doesn't hold*

## What a domain-knowledge layer is

On this page I use "domain-knowledge layer" for what a team writes down about its business so that software can use it: the things the business deals in, how they relate, which rules apply, and why.
The clearest descriptions I have found come from data-platform vendors, and they describe ontologies for enterprise data, not for code.

Palantir's documentation describes its Ontology as containing "both the semantic elements (objects, properties, links) and kinetic elements (actions, functions, dynamic security)",[1] and says it is designed to represent an enterprise's decisions, "not simply the data" (vendor documentation).[2]
Microsoft's documentation for Fabric IQ, whose ontology feature is in preview, says "An entity type represents business meaning independently of any single source table", and defines a rule as "a natural-language statement of business logic linked to ontology concepts" (vendor documentation).[3]
DataHub's Lakshay Nasa draws the line between a glossary and an ontology: "A business glossary defines terms. An ontology defines terms, relationships, constraints, and inheritance hierarchies in a format machines can reason over." (a vendor blog).[4]

The one measurement here is a vendor's own.
Snowflake reports that on its own 22-question biomedical benchmark, which it says "is intended to show directional evidence", agents' success at answering its questions rose from 50.0% with a standard semantic view to 78.2% with GraphRAG and hand-curated term mappings, with the agents tuned using Snowflake's own tool (vendor claims).[5]
It credits roughly 80% of the gain to fixing the data layer, with no static mappings, and says the hand-curated layer "should stay thin".[5]

Two writers on software design bring the idea closer to code.
Eric Evans, writing about Domain Navigator, his own tool that uses an LLM to classify code, says a breakthrough was adopting the NAICS categories "instead of a home grown or automatically generated taxonomy of domains", because NAICS "represents a mature, battle-tested model of business domains".[6]
He calls NAICS a published language, and says Domain Navigator conforms to it, with some of its code even "refactored to use NAICS language".[6]
Fabian Nonnenmacher (Thoughtworks) calls putting business rules into the system prompt, an agent.md file or a prompt-based skill the industry's "default band-aid", and warns that in autonomous, production-grade workflows "your prompt has become your anti-corruption layer".[7]
He allows that this "might work for a local coding assistant", where a developer is watching every output.[7]

Two accounts come closer still.
Andrej Karpathy's case for an "LLM wiki" starts from retrieval over uploaded documents: "This works, but the LLM is rediscovering knowledge from scratch on every question. There's no accumulation."[8]
Aristidis Vasilopoulos's Codified Context preprint describes what one developer built alongside a 108,000-line C# distributed system: a "hot-memory constitution" of conventions, 19 specialised domain-expert agents, and a "cold-memory knowledge base of 34 on-demand specification documents", used across 283 development sessions.[9]
In one of its case studies, a specification written from an earlier feature's lessons meant the next similar feature "correctly applied the dual delivery pattern on the first implementation attempt" (the author's claim).[10]
The author says it was built by a single developer on a single project, and evaluated through observational case studies, "not controlled experiments".[10]

The step from enterprise data to coding agents is my reading, not the vendors' claim.
An agent can read what the code does, but not what the team's business terms mean, which rules come from outside the code, or why the design is the way it is, and that is what I think a domain-knowledge layer for coding agents should hold.
For ontologies and semantic layers behind agents that query business data, see [Do we need a knowledge graph?](../1-understand/ai-questions-answered.md#q-do-we-need-a-knowledge-graph) and pattern 7 of the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#7-governed-query-access-to-structured-data-graph-evidence-contested).

## What code should and shouldn't carry

This section is my reading, not a finding; the evidence it rests on is in the other sections.

**Code owns behaviour; the knowledge layer owns meaning.**
I'd keep in the layer only what the code can't say: what terms mean, why a decision was made, facts about the running system, and anything outside the repository.
It should point into the code by path or symbol, and never restate it.

**Sort each candidate fact.**
Before anyone writes a fact down for agents, I'd ask four questions about it, in this order, and stop at the first yes:
- **Must it always hold?** Enforce it in a deterministic check, and point at the check.
- **Is it derivable but misleading?** Write a one-line warning.
- **Can an agent find it in a few tool calls?** Don't write it.
- **Is it derivable only at a cost**, such as across repositories or along a call graph? Generate it on each merge, stamped with the commit it came from.
- **If every answer is no**, it isn't derivable: curate it, with its source and a last-checked date.

The diagram shows that sorting test, a small part of the context engineering layer of [the big picture](the-big-picture.md): a candidate fact for agents goes down the four questions, and the first yes decides where it ends up.

```mermaid
flowchart TD
    F["A candidate<br/>fact for agents"]
    Q1["Must it<br/>always hold?"]
    E["Enforce it<br/>in a<br/>deterministic<br/>check"]
    Q2["Is it<br/>derivable but<br/>misleading?"]
    D["Write a<br/>one-line<br/>warning"]
    Q3["Can an agent<br/>find it in a<br/>few tool calls?"]
    A["Don't<br/>write it"]
    Q4["Is it<br/>derivable only<br/>at a cost?"]
    B["Generate it<br/>on each<br/>merge"]
    C["Curate it,<br/>with its<br/>source and a<br/>last-checked<br/>date"]
    F --> Q1
    Q1 -->|"no"| Q2
    Q2 -->|"no"| Q3
    Q3 -->|"no"| Q4
    Q4 -->|"no"| C
    Q1 -->|"yes"| E
    Q2 -->|"yes"| D
    Q3 -->|"yes"| A
    Q4 -->|"yes"| B
    E ~~~ D ~~~ A ~~~ B
```

**Keep two layers.**
I'd keep a curated layer of concepts, relationships, decisions and invariants, which changes slowly, has owners and lives in git, beside a learned layer of lessons from reviews and incidents, which changes fast, is ranked by outcome, decays, and lives in a database with its usage history.
The curated layer gives the learned one the words to scope its entries, and I'd promote a learned fact that proves itself into the curated layer or into a check.
In either layer, I'd retire an entry when the code it depends on changes, rather than leave it describing code that is no longer there.

**Admit by risk.**
I'd let learned facts enter automatically at a low rank, and give definitions and security rules a named owner.

**Push, then let agents pull.**
An agent can't search for a warning it doesn't know exists, so I'd match entries to the diff or the plan and push them in, and leave the rest to search.

The question on AGENTS.md files in [AI questions answered](../1-understand/ai-questions-answered.md#q-what-should-go-in-agentsmd-and-similar-instruction-files) gives the short form of this for instruction files, and pattern 18 of the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#18-memory-as-proposals-consolidated-offline) covers agent memory as proposals, scored and consolidated offline.

## How coding agents come to understand a codebase

I'd group the evidence into three approaches, with product features alongside: searching the code as the agent works, consulting an index or map built in advance, and walking a graph of the code.

**Searching as they work.**
Boris Cherny (Anthropic) said early versions of Claude Code used RAG with a local vector database, "but we found pretty quickly that agentic search generally works better", and that it is simpler, without the same issues around "security, privacy, staleness, and reliability" (the team's own experience).[11]
Anthropic describes Claude Code loading CLAUDE.md files up front, while glob and grep "retrieve files just-in-time, effectively bypassing the issues of stale indexing and complex syntax trees".[12]

**Indexes and maps.**
Cursor reports that semantic search gave its agent 12.5% higher accuracy on average in answering questions, 6.5% to 23.5% depending on the model, measured on its own evaluation set, and that grep and semantic search together lead to "the best outcomes" (vendor claims).[13]
Aider's repo map "only includes the most important identifiers, the ones which are most often referenced by other portions of the code".[14]

**Graphs of the code.**
Chen et al.'s LocAgent parses a codebase into a graph of files, classes and functions, linked by their imports, invocations and inheritance.[15]
Ouyang et al.'s RepoGraph (2024) reports an "average relative improvement of 32.8%" when its graph is plugged into existing methods on SWE-bench Lite.[16]
For two of those methods, RAG and Agentless, the absolute gains were 2.66 and 2.34 points of resolve rate: 99.63% and 8.56% in relative terms (the authors' figures).[16]
Vogel et al.'s Codebase-Memory preprint, a Tree-sitter knowledge graph served over MCP, reports 83% answer quality against 92% for an agent exploring the files, at ten times fewer tokens, across 31 repositories (the authors' claim).[17]

**The interface itself.**
Yang et al.'s SWE-agent paper studied how the design of the agent-computer interface affects agents' behaviour and performance.[18]

**Product features.**
Claude Code's code intelligence plugins connect it to a language server through LSP, so that it "finds definitions and references by symbol instead of by text search".[19]
Google says its Code Wiki, launched in public preview for public repositories, "regenerates the documentation after each change".[20]
Devin's documentation says a `.devin/wiki.json` file steers DeepWiki's generated wiki, which matters most for large repositories.[21]
These are product documentation and announcements: they show that each feature exists, not that it makes agents better.

Nothing in this section tests work that spans several repositories, which is where, in my reading, a domain-knowledge layer should matter most.
My reading of the rest: search over the live code is the default to beat, and an index, map or graph earns its place where it saves tokens or finds structure that search misses.

## Prose about code goes stale

Christoph Treude and Sebastian Baltes ran an existing documentation-consistency checker over the AI configuration files of a representative sample of 356 repositories, and found stale references to code in 23.0% of the repositories.[22]
Per reference, only 1.0% to 1.4% were stale, and the median affected repository had one (a research-roadmap paper with a preliminary study).[23]

Mehtiyev et al.'s preprint ran 22 maintenance tasks under three versions of each of three real stale instructions (left stale, corrected and removed), and analysed 732 trajectories from two models.[24]
They found that agents "follow stale guidance when it is relevant to their tasks, sometimes even when correct information is available elsewhere", and that although the agents generally recovered from the immediate failures, "none repaired the underlying instruction file".[24]
The only cost they could measure was on the stale test command, about two extra tool calls per run for one model; in the other cases they "could not detect a difference".[24]

Codified Context names specification staleness as its primary failure mode: when a subsystem changes and its specification doesn't, "the AI will generate code based on stale information".[10]
Duncan Davidson says decision records help coding agents "understand the intent behind the code rather than having to infer it".[25]
But in his own work, "an agent preserved an outdated storage abstraction across a new feature because an ADR still described it as mandatory", adding a layer instead of flagging the mismatch (one practitioner's experience).[25]
StrongDM says it often stores its end-to-end test scenarios outside the codebase, like a holdout set in model training, because a test stored in the codebase can be rewritten to match the code;[26] [Software factories](software-factories.md#how-one-is-built) quotes StrongDM's own words.

The AGENTS.md study cited in [Working with coding agents](../4-build/working-with-coding-agents.md#4-context-agentsmd-and-skills), section 4, finds that developer-written context files give "a marginal performance gain" and LLM-generated ones "a marginal negative effect"; since its second version (23 June 2026) it adds that the two effects are "neither statistically significant".[27]
Its authors advise that the files "should only contain specific additional instructions beyond what is already available in the codebase".[27]
The [pre-mortem](../2-decide/ai-failure-modes-premortem.md)'s *Stale data, confident answers* has more on stale documents misleading models, and the [agent PR policy](../5-run/agent-pr-policy.md) treats stale context files as bugs.

My reading: these studies show that references into code go stale and that agents follow stale instructions, more clearly than they show what either costs, since the stale shares and the measured costs are small.
None of them compares pointing at code with summarising it, and what Treude and Baltes counted were stale pointers: references to code.
My reasoning for pointing at code anyway is that a stale reference to code can be caught, as the checker they reused shows, while a stale summary of what the code does reads as true until someone compares it with the code.
So I'd point at code, check or regenerate the pointers on each merge, and give whatever else you write an owner and a date.

## The knowledge loop

[Software factories](software-factories.md#how-one-is-built) covers the knowledge loop, which turns review findings into rules, checks and skills, including Nima Karimipour's (Sonar) account of ranking each knowledge entry by whether developers act on it, and letting entries no agent finds useful decay (the vendor's own view, from a sponsored talk).[28][29]
His talk also gives two rules that page leaves out: when two instructions contradict each other and the evidence doesn't show which supersedes the other, the system should ask the owner of that knowledge;[30] and when a pull request renames code an entry depends on, the entry should be retired and reprocessed.[31]
Sonar's own figures, unaudited: one learned convention applied to 504 pull requests, 35 of which violated it, and 24 of those were fixed.[32]
Karimipour said the impact is "very hard to isolate".[33]
The speakers also said the feature was only two or three months old, and, later in the questions, that its entries are stored in Sonar's database and "not exportable right now".[34]

## Where to keep the knowledge when agents run distributed

When agents run in many places at once, on laptops, in cloud sandboxes and as review bots, I'd want them all reading one store.
The options below come from product and project documentation, a design record, a protocol specification and vendor blogs: each shows that a feature exists, not that it works as a shared knowledge layer for coding agents.

- **Files beside the code.** Backstage's software catalog keeps itself up to date from "little descriptor files" that developers keep in version control beside their code (a 2020 design record for a software catalogue, not for agents).[35]
- **A database with branches.** DoltHub's Eric Richardson argues that agents need isolated environments: "A branch gives the agent a private workspace." (a vendor blog).[36]
  TerminusDB describes itself as an open-source knowledge graph database with git-like version control: "Branch, merge, diff and hybrid search any commit." (vendor documentation).[37]
- **Postgres.** Apache AGE is a graph extension for PostgreSQL that parses Cypher queries, implementing the openCypher grammar.[38]
  Neon's guide runs BM25 keyword search and pgvector semantic search on one table, merged in one SQL query, though its BM25 index needs Neon's own extension (a vendor guide).[39]
- **One server for many agents.** In the Model Context Protocol's Streamable HTTP transport, the server is an independent process "that can handle multiple client connections".[40]
- **Precise code navigation.** Sourcegraph, announcing its SCIP index format, says precise code navigation is "compiler-accurate" and works "across repositories", unlike search-based navigation (a vendor blog; the navigation it describes was then built on LSIF, which SCIP was created to replace).[41]

Pattern 16 of the [AI pattern catalogue](../4-build/ai-pattern-catalogue.md#16-branchable-infrastructure-for-agents) covers branchable state for agents more generally.
My view is to own the store: keep the canonical knowledge in a form the team controls and can export, and let vendor tools read it rather than hold it.

## Where it shows up in this handbook

- [Context engineering](context-engineering.md): the principle *point at code; don't paraphrase it*, and the techniques for deciding what the model sees.
- [Working with coding agents](../4-build/working-with-coding-agents.md), section 4: what to put in AGENTS.md files and skills, and how they go stale; section 7: turning corrections into checks.
- [Software factories](software-factories.md): the knowledge loop, run as part of a standing system.
- [AI questions answered](../1-understand/ai-questions-answered.md): what should go in AGENTS.md files, and whether we need a knowledge graph.
- [AI glossary](../1-understand/ai-glossary.md): *Agentic search*, *Knowledge graph*, *Knowledge loop* and *Ontology*.

**Read next:** [Eval engineering](eval-engineering.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://www.palantir.com/docs/foundry/ontology/overview — Palantir, Ontology overview (Foundry documentation, as of December 2026)
[2] https://www.palantir.com/docs/foundry/architecture-center/ontology-system — Palantir, The Ontology system (Foundry architecture documentation, as of December 2026)
[3] https://learn.microsoft.com/fabric/iq/ontology/overview — Microsoft, What Is Ontology (Preview)? (Fabric IQ documentation, 16 October 2026)
[4] https://datahub.com/blog/ontology-vs-semantic-layer — Lakshay Nasa (DataHub), Ontology vs. Semantic Layer: What's Missing (30 April 2026)
[5] https://www.snowflake.com/en/blog/engineering/ontology-grounded-cortex-agents — Snowflake, Ontology in Snowflake: Building Cortex Agents (25 May 2026)
[6] https://www.domainlanguage.com/articles/context-mapping-an-ai-based-component — Eric Evans, Context Mapping with an AI-based Component (domainlanguage.com, 6 January 2026)
[7] https://www.thoughtworks.com/insights/blog/generative-ai/your-agent-skill-not-anti-corruption-layer — Fabian Nonnenmacher (Thoughtworks), Your agent skill is not an anti-corruption layer (12 June 2026)
[8] https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f — Andrej Karpathy, llm-wiki (GitHub gist, created 4 April 2026)
[9] https://arxiv.org/abs/2602.20478 — Aristidis Vasilopoulos, Codified Context: Infrastructure for AI Agents in a Complex Codebase (arXiv 2602.20478)
[10] https://arxiv.org/html/2602.20478v1 — Aristidis Vasilopoulos, Codified Context: Infrastructure for AI Agents in a Complex Codebase (arXiv 2602.20478v1, full text)
[11] https://x.com/bcherny/status/2017824286489383315 — Boris Cherny (Anthropic), post on X on agentic search in Claude Code (1 February 2026 UTC; 31 January in US time zones)
[12] https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents — Anthropic, Effective context engineering for AI agents
[13] https://cursor.com/blog/semsearch — Cursor, Improving agent with semantic search (6 November 2025)
[14] https://aider.chat/docs/repomap.html — Aider, Repository map (documentation, as of December 2026)
[15] https://arxiv.org/abs/2503.09089 — Chen et al., LocAgent: Graph-Guided LLM Agents for Code Localization (arXiv 2503.09089)
[16] https://arxiv.org/html/2410.14684v2 — Ouyang et al., RepoGraph: Enhancing AI Software Engineering with Repository-level Code Graph (arXiv 2410.14684v2)
[17] https://arxiv.org/abs/2603.27277 — Vogel et al., Codebase-Memory: Tree-Sitter-Based Knowledge Graphs for LLM Code Exploration via MCP (arXiv 2603.27277)
[18] https://arxiv.org/abs/2405.15793v3 — Yang et al., SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering (arXiv 2405.15793v3)
[19] https://code.claude.com/docs/en/plugins/code-intelligence — Anthropic, Code intelligence plugins (Claude Code documentation, as of December 2026)
[20] https://developers.googleblog.com/en/introducing-code-wiki-accelerating-your-code-understanding — Google, Introducing Code Wiki: Accelerating your code understanding (Google Developers Blog, 13 November 2025)
[21] https://docs.devin.ai/work-with-devin/deepwiki — Devin documentation, DeepWiki Repository Wikis (as of December 2026)
[22] https://arxiv.org/abs/2606.09090 — Christoph Treude & Sebastian Baltes, Context Rot in AI-Assisted Software Development: Repurposing Documentation Consistency for AI Configuration Artifacts (arXiv 2606.09090)
[23] https://arxiv.org/html/2606.09090v1 — Christoph Treude & Sebastian Baltes, Context Rot in AI-Assisted Software Development (arXiv 2606.09090v1, full text)
[24] https://arxiv.org/abs/2611.09802 — Mehtiyev et al., When Instruction Files Go Stale: Documentation Debt and Hidden Cost in Coding Agents (arXiv 2611.09802)
[25] https://www.oreilly.com/radar/coding-agents-love-decision-records — Duncan Davidson, Coding Agents Love Decision Records (O'Reilly Radar, 2 October 2026)
[26] https://factory.strongdm.ai — StrongDM AI team, Software Factories and the Agentic Moment
[27] https://arxiv.org/html/2602.11988v3 — Gloaguen et al. (ETH Zurich and LogicStar.ai), Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? (arXiv 2602.11988v3, full text, 29 September 2026)
[28] https://www.youtube.com/watch?v=n-oer5Cg184&t=1784s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[29] https://www.youtube.com/watch?v=n-oer5Cg184&t=1857s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[30] https://www.youtube.com/watch?v=n-oer5Cg184&t=1896s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[31] https://www.youtube.com/watch?v=n-oer5Cg184&t=1939s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[32] https://www.youtube.com/watch?v=n-oer5Cg184&t=2105s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording)
[33] https://www.youtube.com/watch?v=n-oer5Cg184&t=2830s — Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording, questions)
[34] https://www.youtube.com/watch?v=n-oer5Cg184&t=2411s — Andrew Finch & Nima Karimipour (Sonar), Building a Safe Software Factory (sponsored session, November 2026 recording, questions)
[35] https://backstage.io/docs/architecture-decisions/adrs-adr002 — Backstage, ADR002: Default Software Catalog File Format (architecture decision record, 2020)
[36] https://www.dolthub.com/blog/2025-10-31-agentic-systems-need-version-control — Eric Richardson (DoltHub), Agentic Systems Need Version Control: An Example (31 October 2025)
[37] https://terminusdb.com/docs/terminusdb-explanation — TerminusDB, What is TerminusDB? How It Works and Who It Is For (documentation, as of December 2026)
[38] https://age.apache.org/overview — Apache AGE, Overview (as of December 2026)
[39] https://neon.com/guides/hybrid-search-postgres-bm25-vector-rrf — Neon, Hybrid search in Postgres: combine BM25 and vector search with RRF (13 November 2026)
[40] https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http — Model Context Protocol, Specification revision 2026-07-28: Streamable HTTP transport
[41] https://sourcegraph.com/blog/announcing-scip — Olafur Pall Geirsson (Sourcegraph), SCIP - a better code indexing format than LSIF (8 June 2022)
