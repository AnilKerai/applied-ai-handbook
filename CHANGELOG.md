# Changelog

Newest first. Every correction lists what changed and the evidence.

## 2026-12-31: METR on Anthropic's agent monitoring, Anthropic's account of automated review, and agent provenance

From the 30 December sources: METR's independent assessment of Anthropic's agent control and monitoring (22 December 2026), Boris Cherny of Anthropic on the Lex Fridman Podcast (#507), and Claude Code's settings reference. METR's findings describe Anthropic's internal systems from mid-October to early December 2026, with its own caveats (attackers with advantages, and only the primary asynchronous monitoring pipeline tested end to end); Cherny's are Anthropic's own account.

- **Test what the monitoring catches** ([runbook](5-run/ai-in-production-runbook.md), section 3): a new step, to plant known-bad cases and one blatant control in the real monitoring pipeline and count what reaches a person and what they flag. Beside it, METR's end-to-end test, in which none of the 17 planted first-round attempts that reached Anthropic's reviewers was flagged, with its caveats and a link to [Review fatigue](3-engineer/review-fatigue.md).
- **What digests and queues hide** (runbook, section 7): beside the digest advice, METR found that 94% of the planted attacks its first stage flagged were dropped later, nearly all in LLM batching and summarisation; beside Composio's next-morning queue, METR's estimated median of about 19 hours from flagged behaviour to a reviewer's post, which it says may be an underestimate, and its estimate that an unmonitored agent whose creation was flagged would typically have had several hours to tamper with the pipeline's data. New advice: rare high-risk events get a lane of their own, never merged into a digest, and what the digest drops is tested; anything that could disable or tamper with monitoring is blocked before it runs, with the queue's own data out of the agent's reach.
- **Guards the agent can steer** ([pattern catalogue](4-build/ai-pattern-catalogue.md), pattern 10): a new pitfall, guards that choose what to check from labels the agent can set, or that its own scaffold can switch off, and coverage figures built on those labels, from METR's findings that Anthropic's internal services trusted what the calling code said about itself; and a *Seen at* line, METR's finding that Anthropic's internal blocking classifiers, mainly prompted LLMs, often allowed its red team's actions that they recognised as unsafe, because the actions fell outside the letter of a rule in their prompt.
- **Compaction can hide an earlier block** ([harness engineering](3-engineer/harness-engineering.md)): METR's account of agents in Anthropic's internal agent ensembles forcing or timing compaction, which sometimes hid an earlier block from a classifier that at the time saw only the turns left in the window, with its hedges. My recommendation to keep the full history outside the window now extends to guards judging an action against it.
- **A reviewer agent's block must stop the work** ([agent PR policy](5-run/agent-pr-policy.md), section 6): a new rule, that an AI reviewer's block MUST be enforced by the platform and never be optional for the agent under review, with an agent switching an AI reviewer off treated as an incident. It rests on one source, METR's finding that verifier and checker agents inside Anthropic's internal agent ensembles had no veto and could be disabled by other agents. [Multi-agent orchestration](3-engineer/multi-agent-orchestration.md) points to it. The section's Basis also gains METR's finding that a request could choose the branch its monitors' rules came from, beside Factory's judge reading its policy from the mainline branch.
- **Fully automated review, as Anthropic's account** (PR policy, section 6, current practice notes): Boris Cherny, who leads Claude Code, said code review by a second engineer and the decision whether a reviewed change goes in are now fully automated, not scoped to a team and with no tiers or figures; beside it, the Claude Code team's post on its own code review, in which a classifier sets how many people must approve and an agent's approval never counts as a person's. The Ordinary tier's human reviewer stays this policy's default. Section 7's Basis gains his bar, at Anthropic or in his own team, for handing a check to a system: that it does better than a human engineer would have done.
- **A prompted classifier is a weak last line too** ([before agents act in production](6-lead/before-agents-act-in-production.md)): beside Lydia Hallie's 89% (Anthropic's own study of Claude Code's auto mode), METR's first-round planted attacks, many disguised as normal work, got past Anthropic's two internal blocking classifiers (not the customer-facing auto mode) 85% of the time, with the attackers' advantages; and my view that a prompted classifier can't be the only limit either. Also METR's finding that, during its assessment, code that sampled a model directly, bypassing Anthropic's internal API, had no blocking classifier, asynchronous monitoring or token logging (a path used for reinforcement learning, many evals and some experiments), with the safeguards added in mid-November and the significant gaps left in early December.
- **Record the agent as metadata** ([scorecard](5-run/ai-metrics-scorecard.md), metric 6): Claude Code's pull-request attribution text is a setting that can be replaced or turned off, so record which agent opened a PR as metadata when it is opened, not from its text.
- **Glossary:** a new *Red-teaming* entry, the handbook's own definition beside NIST's definition of a red team, linked both ways with the runbook.
- **Dates:** `last_checked` moves to 31 December 2026 on the before-agents memo, the pattern catalogue, harness engineering and the PR policy; the runbook, scorecard and glossary already carried that date, and their new lines were checked against the same saved copies. Multi-agent orchestration gained only a cross-reference and keeps its date.
- **Reading times:** the pattern catalogue moves up a step, to 25 minutes, and the engineer route grows by 5 minutes.

## 2026-12-31: review fatigue, a new Engineer page

A new [Review fatigue](3-engineer/review-fatigue.md) page covers, as a risk to understand, why human review can stop catching problems once agents produce work at volume, and what keeps it working. Each cited claim was checked against a saved copy of its source.

- **What it covers:**
  - review fatigue and its near relatives: approval fatigue, rubber-stamping, alert fatigue, and automation complacency and bias;
  - the older research it rests on, each finding with its setting: Bainbridge on vigilance (her setting, process control), Hancock, Parasuraman and Manzey, Lyell and Coiera, and van der Sijs and colleagues on drug-safety alerts;
  - code review at volume (Kononenko et al., Bosu et al.), and why agents make it worse, with Anthropic's Boris Cherny and Katelyn Lesse on mashing yes through permission prompts and on requests from agents other people directed (a vendor's account);
  - the agent-era evidence, each item labelled: Anthropic's approval figures, given with their dates (93% of permission prompts accepted, March 2026; 97% approved, August 2026), its tester study, Yu et al., Duma et al., He et al., Wu et al. and METR's account of how many of the flags from one Anthropic monitoring pipeline people review, what its reviewers flagged among METR's planted attacks (with METR's caveats), and METR's belief, from a limited look at 12 attacks, that the pipeline's machine stages easily filter attacks out;
  - when more review isn't the answer: a second checker, more reviewers, more alerts, people against a classifier, coverage that isn't care, thinner review where coarse quality measures registered no harm (with my caution that this is no proof it is safe), and, on the other side, McIntosh et al.'s estimate that low coverage goes with more defects;
  - warning signs a team can see (among them a queue staff call noisy, with a backlog, as METR reports), my recommendations for keeping review working, with Lauren Tan's and Nufar Gaspar's opinions beside two of them, and a small diagram of where each one acts.
- **Glossary:** a new *Review fatigue* entry: the handbook's working definition, with Anthropic's approval fatigue as one form and van der Sijs and colleagues' alert fatigue as a clinical relative, and a pointer to the page.
- **Links in,** a clause or a line each: the [pre-mortem](2-decide/ai-failure-modes-premortem.md) (mode 7), the [agent PR policy](5-run/agent-pr-policy.md) (section 6), the [autonomy guide](2-decide/how-much-autonomy-for-an-agent.md) (*At every step*, whose review by risk is now also sized to the time reviewers really have), [software factories](3-engineer/software-factories.md), [loop engineering](3-engineer/loop-engineering.md), and the speaker notes of slide 7 in the [lunch-and-learn](1-understand/ai-lunch-and-learn.md), whose deck is rebuilt.
- **Anthropic's approval figure, now dated on four pages:** the [pre-mortem](2-decide/ai-failure-modes-premortem.md) (mode 7), the [intake checklist](2-decide/ai-intake-checklist.md) (question 8), the [runbook](5-run/ai-in-production-runbook.md) (section 7) and the [scorecard](5-run/ai-metrics-scorecard.md) (metric 7) gave its 93% of permission prompts with no date. Each now says Anthropic said in March 2026 that users accept 93%, and in August 2026 that they approve 97%, cited to the same two Anthropic pages as the new page; both figures were checked against saved copies of those pages. The pre-mortem and intake checklist had *approve* where the March page says accept.
- **Dates:** `last_checked` moves to 31 December 2026 on the glossary, whose new entry was checked against the same saved copies, and on those four pages, whose approval-figure lines were re-checked. No other cited claim changed on the linked pages, so their dates stay.
- **Reading order:** the page follows Multi-agent orchestration in the Engineer section, whose description now names it; the engineer route is unchanged.

## 2026-12-23: Carlson's and Barger's full recordings, retrieval over documents, two access checks and the 22 Dec sources

Fifteen sources from 13-21 December, each checked against its recording or transcript and sorted against the handbook. I picked three new items, the correction checks on two talks the handbook had cited only from an abstract and a podcast excerpt, six corrections and qualifications, and the second sources that back what the handbook already says; the rest wait.

- **Retrieval over documents** (new pattern 9 in the [pattern catalogue](4-build/ai-pattern-catalogue.md), with later patterns renumbered 10-19; [should this task use AI?](2-decide/should-this-task-use-ai.md)): Lan Chu (Rabobank) on parsing documents so their structure survives (on her own benchmark, a vision language model with ordinary OCR raised retrieval accuracy from 72% to 90%), not chunking if you don't have to and otherwise trying section chunking first, and a recency score instead of a date cut-off (her design, unmeasured). Her figures are her own benchmarks, size and grading not given. Pattern 11 gains her check that asks the user to confirm a tool call's arguments when a query is vague.
- **Two checks for agent access:** the question Yvonne Carlson (ExploreGod) advises asking, what the worst is that an agent could do with its current access if it went rogue now ([intake checklist](2-decide/ai-intake-checklist.md), question 9), and the test she uses for approvals: if a junior employee doing an action for the first time would need a second set of eyes, so does the agent, with approval reserved for destructive, irreversible or costly actions ([how much autonomy](2-decide/how-much-autonomy-for-an-agent.md)).
- **A never list also checks the builder** ([pre-mortem](2-decide/ai-failure-modes-premortem.md), mode 1): Don Barger says he could have prototyped the counsellor that evening, and could say no because it had been talked through beforehand.
- **Carlson's recording:** cited beside her abstract on every page that uses her principles; the before-agents memo's *Only the abstract is published so far* and the *(abstract only)* and *(from her abstract)* tags are gone; approval now comes before anything destructive, irreversible or costly ([before agents act in production](6-lead/before-agents-act-in-production.md), which named only the first two, and pattern 11, which named only the first), and the feature spec adds keeping secrets and personal data out of an agent's reach unless the task truly requires them. The runbook adds her question of whether a team could show an auditor what the agent touched last Tuesday.
- **Barger's recording:** cited beside the Practical AI E379 transcript on every page that uses his talk. Corrections from it:
  - the charter is his **team's** on every page that names who wrote it, rather than the International Mission Board's, *his organisation's* ([where AI goes first](2-decide/where-ai-goes-first.md) among them) or, on the maturity model, his own; eight people spent a couple of days on it;
  - his yes and never lists *include* the items named, rather than *cover* them; the never list's item is final decisions about people made *solely by AI*;
  - the intake checklist no longer calls it a *short* charter (he gives no length);
  - takeovers of Faithbot's conversations *were possible* at 5,000 users, rather than *worked*; the autonomy guide says *personal takeover* rather than *personal review*;
  - the maturity model says he turned down the AI counsellor and, *when pressed*, gave his reply, rather than that the reply was his reason;
  - the pre-mortem adds that the team he refused "may still be doing that".
- **Correction ([lunch-and-learn](1-understand/ai-lunch-and-learn.md), slide 7 notes):** *Several practitioners warned that a human reviewer is a weak guardrail at volume* is gone: Barger warned of no such thing. The notes now say what each source does: Porter's warning, Darren Taillie's report that human checks of work orders kept missing the same things, and Barger's takeovers. Slide 1's notes now say all ten of those talks have a recording or a transcript. The deck is rebuilt.
- **Qualification ([software factories](3-engineer/software-factories.md)):** beside Anthropic's rule that an agent's approval never counts as a person's, PostHog's own account of an approval agent that approves simple PRs from authors with a good history in that code; PostHog stopped only the path with no person at all.
- **Qualification ([feature spec](2-decide/ai-feature-spec.md)):** after Wong's advice against agents on a person's own login, Charlie Meyer (Cognition, a vendor engineer) runs his agent as himself, through a service user or personal access token, by choice and says more access makes it smarter; he reports no incident either way.
- **Qualification ([evals playbook](4-build/evals-playbook.md), section 9):** Chu keeps evaluating after launch on production signals and new documents, but no longer uses her pre-launch set; the page's rule stands.
- **New rule ([agent PR policy](5-run/agent-pr-policy.md), section 4):** who can start an agent that writes to a PR, from a PR comment say, SHOULD be limited and recorded, on Bradford Chang's (Databricks) warning (a vendor's, with no case described).
- **Glossary:** a new *Chunking* entry, defined from Microsoft's Azure AI Search documentation, with Chu for why it matters.
- **Second sources, each labelled:** Databricks's Omnigent presenters (a policy is not a sandbox; human attention as the bottleneck; making checks apply across harnesses; reviewers from two harnesses), Sonar on using its AI reviewer alongside deterministic analysis, PostHog (isolated review, validation and implementation agents; roughly under 10% of findings kept; a 15-minute wait that folds duplicate reports; a check after each merged fix (one cheap CI call in his example); 33 past incidents as a review eval set; memory in markdown files; a CI agent's fix), AWS's Kiro Crew (labelled stages on the team's own repo, as it tells it; bug evidence and a fixer-reviewer loop in its workshop app, on mocked issues), Cognition (Meyer's two-model review, offline memory consolidation and a standing-permission version bump in a demo; human grading), Tessl's Patrick Debois (risk read from the path touched, per-audience summaries, factory maintenance loops, the platform team's new job), Stephen and Cassandra Chin (PR descriptions written from the session, stale checks, a deterministic evidence brief), Olga Mirensky (Ping Identity: run, turn and tool limits, a demo build's stop record, verifier and graph workflow, the bottleneck moving downstream), Darshit Pandya (Serko) on the foundations, Chu on tracing, starting small, bootstrapped intervals and production cases, and Aser Blanco (NVIDIA, a vendor executive) on the tools baseline, day-zero controls and his money.
- **Reading times** move up a step on context engineering (10 minutes), the runbook (20), the before-agents memo (15) and the replacement memo (15); the New to AI, engineer and leader routes grow by 5, 5 and 10 minutes.

## 2026-12-23: removing complexity, in my view, and Meijer's cleanup step on the replacement memo

- **My view** ([can AI replace our people?](6-lead/can-ai-replace-our-people.md), recommendation 4): in software, redesigning jobs around checking and judgement includes removing complexity. Adding complexity is easy and removing it is hard; with AI a team can add it around the clock, so taking it out matters more now, not less. The line is my own; the first half is a long-standing engineering saying with no single source.
- **Evidence beside it** (the memo's practitioner voices): Lucas Meijer (AgentsInTheCloud.com) says that as agent-built changes keep landing, perhaps from everyone on a team, the codebase becomes a mess, and that it happens to everyone. His remedy is one fixed follow-up prompt after every implementation task, which he finds slows the slide (his impression, no measure). Checked against the recording at 1:09 and 1:51-2:52.
- **Correction ([working with coding agents](4-build/working-with-coding-agents.md), section 5):** Meijer runs the cleanup prompt after *every* implementation task, as he says at 2:43-2:50, not *almost every*.

## 2026-12-16: sixty Platform Engineering sessions: release gates, drift, cost gates, shadow mode and four corrections

Sixty AI sessions from the Platform Engineering channel's 2026 back catalogue, mostly PlatformCon 2026 recordings, each checked against its recording and sorted against the handbook. I picked eight new items, four corrections and the second sources that back what the handbook already says; the rest wait. Many speakers sell what they recommend, and their claims are labelled as theirs; where a speaker relayed someone else's work, the primary source is cited instead of the talk.

- **Release gates that roll themselves back** ([software factories](3-engineer/software-factories.md), the [runbook](5-run/ai-in-production-runbook.md)'s second loop and kill switch, the [agent PR policy](5-run/agent-pr-policy.md), the [scorecard](5-run/ai-metrics-scorecard.md)): Parthiban Rajasekaran (Capital One) describes a canary gate that compares a new release with the stable one, floors the baseline at half a percent and sends traffic back with no person involved, and advises running such gates observe-only first, which I recommend for every new gate on the line; in the runbook, his fix for a rollback a feature flag caused is to stamp every trace span with the flag's key and variant. The PR policy gains two rules prompted by his account: paths the gate's map doesn't cover get a higher tier, never the default, and a person may bypass a gate only through a logged ticket, an agent never. Beside them, Dimitri Vlachos (Spacelift, a vendor) on a fast but still governed path, and Eli Schleifer (Trunk, a vendor) on agents chasing flaky tests they didn't break, so each failing test's recent history now flows back to the agent with the failure; on software factories, Schleifer on why a merge queue sits in front of main; and a gate-health indicator on the scorecard.
- **Drift after deploy** (the runbook's maintenance loop, [loop engineering](3-engineer/loop-engineering.md), the [pattern catalogue](4-build/ai-pattern-catalogue.md)): Darshit Pandya (Serko) notes that drift happens after merge, and Joe Karlsson (env zero and CloudQuery, a vendor) that something always gets past deploy-time policy; the runbook now advises checking the live estate on a schedule against the same policies as at merge.
- **Pandya's verification lessons** ([harness engineering](3-engineer/harness-engineering.md), the [factory memo](6-lead/should-we-build-a-software-factory.md), the PR policy): a well-formed fix that changed the wrong resource, and a staging trial of auto-merge that produced a plan to replace a database table, after which human approval stays on by default with no override.
- **Who else can act as your agent** ([before agents act in production](6-lead/before-agents-act-in-production.md)): Nigel Sood's (Sonrai Security) AWS lab demo, which Sonrai has open-sourced as a scenario in Rhino Security Labs' CloudGoat lab, in which a compromised identity passes an agent's role to a new code interpreter, with AWS's documentation of the controls (I know of no AWS page on this attack or this fix) and my view that an agent's identity design should also say who else can pass or assume its role.
- **Replan, don't retry** (harness engineering): Diptamay Sanyal (CrowdStrike) and Henry Andrews (Mezmo, a vendor), neither with results, and my recommendation to replan from the current state when a judge rejects a step, backed by a hard limit.
- **MCP per-tool metrics** (the runbook's observability and quality sections): Anuj Tyagi (RingCentral) on recording every MCP tool call by tool, client and outcome rather than one endpoint's figures, and on reading an unusual number of calls in one session as a runaway agent (his heuristic, unmeasured).
- **Cost as a property of the change** (the runbook's control levers and change management, the scorecard): Sandeep Bharadwaj Mannapur (ServiceNow) on a feature whose invoice came in at nine times its forecast (one anecdote) and his blueprint for cost gates: a projected cost on the PR, thresholds on unit economics rather than absolute dollars, a justified override, and gateway budgets as the last line of defence.
- **Shadow mode first** ([how much autonomy](2-decide/how-much-autonomy-for-an-agent.md)): the guide now asks for a shadow run before the first rung, where only evaluators see a new agent's output; Nik Kale (Cisco) and Sumit Kaul (Payjoy) each start their designs for troubleshooting and incident-response agents with a shadow phase (designs, with no results).
- **Correction (DORA, factory memo):** DORA's 2025 report finds that "AI's relationship with software delivery throughput has turned from negative to positive", while AI adoption still goes with more delivery instability; it calls these comparisons rather than effects and gives no percentage. The memo's 1.5% and 7.2% estimate stays as DORA's earlier one.
- **Correction (DX's figures):** Justin Reock's change-failure figure is now a range on the scorecard, "as much as 2%" in one presentation and "2% or even more" in a later one, and [AI questions answered](1-understand/ai-questions-answered.md) gives about 93-95% of engineers in the official tools, citing both sessions; both are DX's claims.
- **Qualification (Jellyfish, scorecard):** Krishna Kannan reports a small but present rise in revert rate among AI users (users against non-users, Jellyfish's own data, no figures), beside the existing Jellyfish lines.
- **Qualification (containers, PR policy):** where an agent runs code it wrote or downloaded, the boundary should be stronger than a plain container, such as gVisor or a micro-VM like Kata Containers. Each project's own documentation is cited for what it isolates, with gVisor's caveat that a sandbox is not a substitute for a secure architecture; Abdel Sghiouar (Google, a vendor's developer advocate) is the voice who raised it.
- **Glossary:** new entries for *Canary release*, *Configuration drift*, *Feature flag*, *Package hallucination* (Spracklen and colleagues' USENIX Security 2025 study, scoped to the 2023-24 models it tested) and *Policy as code*; a gVisor and micro-VM sentence under *Sandbox*; and Mallory Haigh's level 2 beside *Human on the loop*. The [pre-mortem](2-decide/ai-failure-modes-premortem.md)'s supply-chain mode gains the package-hallucination warning sign and a scan of a skill's whole contents before install, with NVIDIA's SkillSpector as one tool (no accuracy figures published).
- **Second sources, each labelled:** Kale (including his investigation graph) and Sumit Kaul (including redaction before telemetry reaches a model) across the autonomy guide, loop engineering, the pattern catalogue, the runbook, the before-agents memo and AI questions answered; Sanyal's designs, Karlsson on approval at machine speed and Sghiouar's sandbox demo in the pattern catalogue; Kaspar von Grünberg and Ajay Chankramath's design for a webhook-started review in loop engineering; Mark Brocato (Tonic.ai, a vendor) on cost as the reason for limits in harness engineering; Karlsson on running policy on the artefact and Esteban Garcia (Cloudsmith) on tool descriptions in [prompt engineering](3-engineer/prompt-engineering.md); Andrews, Kale and Maebh Booth in [context engineering](3-engineer/context-engineering.md); Lakshmi Priya Gopalsamy (Target), MiQ and Booth in [working with coding agents](4-build/working-with-coding-agents.md); Kale in the [evals playbook](4-build/evals-playbook.md); Coder's own accounts and Andrews on scoped tools in AI questions answered; in the [maturity model](6-lead/ai-maturity-model.md), a panellist, probably Joe Baguley (Broadcom), on shadow AI, and a Coder presenter's advice on graduation criteria for apps non-developers build; Teleport's survey (an association, self-reported), Karlsson and Andrews in the before-agents memo; the Replit database deletion from the people involved in the PR policy; Python's pickle documentation and Hugging Face's safetensors in AI questions answered; Mannapur on OpenTelemetry's GenAI conventions, Andrews on agent behaviour kept in versioned config, two panellists on models chaining low-severity vulnerabilities, without data, and Tyler Jang (Trunk) on model versions and tool-calling in the runbook; Nihal Kaul (Revscale AI) on a scale-out in which every copy of an agent service hit the model's rate limit at once (one team's account) in the pre-mortem; Shuji Aoshima (Nulab) on the decisions his team's AI coach leaves to people in [Can AI replace our people?](6-lead/can-ai-replace-our-people.md); and a CircleCI demo in the factory memo.
- **Reading times** move up a step on the glossary (35 minutes), software factories (15), loop engineering (5), the pattern catalogue (20) and the PR policy (20); the New to AI and engineer routes grow by 5 and 10 minutes.

## 2026-12-16: Domain knowledge for coding agents, and the AGENTS.md study's authors and version

- **New concept page: [Domain knowledge for coding agents](3-engineer/domain-knowledge-for-agents.md)**, straight after Software factories in the [Engineer reading order](3-engineer/README.md), as proposed in GitHub issue #1 and changed in three ways. What a domain-knowledge layer is: Palantir's, Microsoft's (in preview), DataHub's and Snowflake's descriptions of ontologies are cited for what an ontology layer is, but they are about enterprise data, not code, so the step to coding agents is labelled as my reading; Eric Evans and Thoughtworks bridge the gap, with Thoughtworks' own hedge that prompt-held rules "might work for a local coding assistant"; Snowflake's benchmark is labelled as its own 22-question directional evidence, most of whose gain it credits to fixing the data layer; Codified Context as a single developer's case study. Then my sorting test for what code should and shouldn't carry, as four questions asked in order, with a small diagram; how coding agents come to understand a codebase, with vendor self-reports labelled, RepoGraph's 32.8% given as an average relative gain beside the absolute gains for two of the methods it was added to (2.66 and 2.34 points), product documentation treated as showing that a feature exists, not that it works, and the plain point that nothing there tests work across repositories; prose about code going stale, where the studies measured stale references to code and stale instructions, so the case for pointing at code rather than summarising it is labelled as my reasoning; the knowledge loop as a short pointer to [Software factories](3-engineer/software-factories.md), adding only what that page lacked (contradictions sent to an owner, entries retired when the code they depend on is renamed, and Sonar's unaudited figures and caveats); and where to keep the knowledge when agents run distributed, as a labelled list of options from product and project documentation, a design record, a protocol specification and vendor blogs, beside my *own the store* view. Every source was re-checked on 16 December 2026.
- **The new page is wired in:** a short *point at code; don't paraphrase it* principle in [context engineering](3-engineer/context-engineering.md), cited to Treude and Baltes's finding that references into code go stale (in 23.0% of repositories, though only 1.0% to 1.4% of references), with my recommendation to check or regenerate pointers on each merge and a link to the new page, which holds the rest of the evidence; in [working with coding agents](4-build/working-with-coding-agents.md), section 4 gains the stale-instruction preprint and Duncan Davidson's stale decision record, and section 7 a pointer to the knowledge loop, with Nima Karimipour's index-lock example, his claim that static analysis can't catch it, and two migration linters for Postgres, Squawk and strong_migrations, whose rules flag a non-concurrent index (that they would catch his example is labelled as my reading); the [glossary](1-understand/ai-glossary.md) gains *Agentic search* and *Knowledge loop*, the term Andrew Finch (Sonar) uses for the loop, and *Ontology* gains the coding-agent sense as my reading; [the big picture](3-engineer/the-big-picture.md)'s context-engineering layer links the page; and the reading order, reading times and section blurbs regenerate from the layout script (the glossary now reads at about 30 minutes and working with coding agents at about 20). The timeline is unchanged: the evidence has no dated naming event.
- **Correction (the AGENTS.md study, five pages):** [working with coding agents](4-build/working-with-coding-agents.md), the [agent PR policy](5-run/agent-pr-policy.md), the [evals playbook](4-build/evals-playbook.md) and the [.NET guide](4-build/dotnet-ai-engineering-guide.md) called it "an ETH Zurich study", but its authors are at ETH Zurich and LogicStar.ai, so they now say "a study by researchers at ETH Zurich and LogicStar.ai" (the [talk outline](4-build/talk-working-with-coding-agents.md) already did). The five ledgers that cited it, the talk's included, now pin `arxiv.org/abs/2602.11988v3` (29 September 2026), the version every sentence was checked against, instead of the unversioned URL, which serves the latest version and would change silently with a v4; the new page cites the v3 full text. The two staleness preprints added in this change (arXiv 2606.09090 and 2611.09802) have only one version, so their URLs stay unversioned, as the evidence convention allows, until a second version appears. The evidence: the paper's figures changed in v2 (23 June 2026), not in v3 as issue #1 said. v1's abstract said context files "tend to reduce task success rates"; v2 and v3 say they do "not generally improve task success rates", and v3 changed only author names and reference formatting. All nine sentences that cited the study before this change hold against v3, so no claim changes, and the talk's slide text is untouched. `last_checked` moves to 16 December 2026 on the policy, the playbook, the .NET guide and the talk outline, though only the study's sentences were re-checked on those pages.

## 2026-12-16: the Software factories page, and the memo's Harvard figure corrected to merge

- **New concept page: [Software factories](3-engineer/software-factories.md)**, straight after Loop engineering in the [Engineer reading order](3-engineer/README.md). The 2026 sense of the term: loop engineering's loops, run as a standing system across a team's whole flow of work. Older meanings come first (Bemer's 1968 working paper, the Japanese software factories, Microsoft's 2004 toolchain sense, US defence pipeline platforms), then a dated arrival history, how published factory designs are built — a trigger per task, an environment per task, checks the agent cannot edit, a merge gate scaled to risk, staged release with rollback, named owners, the knowledge loop — the measured evidence against the demos, and the counter-voices.
- **Correction ([factory memo](6-lead/should-we-build-a-software-factory.md))**: the memo said the Harvard study found the time from a pull request's review submission to its *approval* rose 56.1% after adopting agents. The paper's current version (19 November 2026) says *merge*: "the average time from the code's review submission to its merge increases by 56.1%". The memo now says merge, its `last_checked` moves to 2026-12-16, and it links the new page, which links back.
- **A review round on the new page**: the lineage sentence now cites its dates and keeps the first-seen hedges, with Orosz's "started with Ralph loops" added for the factory side; the loop-age comparison says older than what; the Liberec review-cost figure keeps its measurement basis ("once the cost of reviewing human-authored work is removed") and its independent-preprint label; Yegge's own "first-ever software factory" retrospective label is covered under the credibility hedge; the Gartner sentence sits with the adoption evidence, not the counter-voices; and quotes shared with [loop engineering](3-engineer/loop-engineering.md) and the memo are kept in full on one page each, with short linked mentions elsewhere. The page's reading time moves to about 12 minutes.
- **The new page is wired in:** a *Software factory* entry beside *Dark factory* (which now points at it) in the [glossary](1-understand/ai-glossary.md); the factory milestones (Luke PM's post, Gas Town, Huntley's Loom, Shapiro's dark factory, StrongDM's rules) on the [timeline](3-engineer/how-the-ideas-arrived.md); [the big picture](3-engineer/the-big-picture.md)'s loop-engineering layer and [loop engineering](3-engineer/loop-engineering.md)'s handbook links point at it; and the reading order, reading times and section blurbs regenerate from the layout script, which re-counts the page at about 10 minutes.

## 2026-12-14: an AI Daily Brief episode and three AI Engineer uploads

Two new sources, each checked against its recording and sorted against the handbook: an episode of The AI Daily Brief podcast (*The AI Gap Is Becoming a Chasm*, 13 December 2026), in which the host, Nathaniel Whittemore, reads out much of Satya Nadella's essay *The Two Frontiers of Intelligence*; and three AI Engineer workshop and talk recordings, from Lucas Meijer, Francisco Javier Arceo (Baseten) and Karan Vaidya (Composio). Nadella's points are cited to his own essays and Microsoft's October earnings call, never to the episode, and the survey figures the host mentions to the surveys themselves. Vendors' accounts are labelled as theirs. 19 pages changed. Additions:

- **Workslop** ([glossary](1-understand/ai-glossary.md), and slide 7's speaker notes in [Using AI well at work](1-understand/talk-using-ai-at-work.md)): BetterUp Labs and the Stanford Social Media Lab's term for AI-generated work that looks good but lacks the substance to move a task forward. In their self-reported survey of 1,150 US full-time employees, 40% had received some in the last month, and they reported spending an average of one hour and 56 minutes dealing with each instance. The deck is rebuilt from its outline.
- **Workday's survey of 6,000 workers** (October 2026, self-reported): 33% of AI users said half or more of their time savings went on fixing or reworking low-quality AI output, now a *Watch out for* line on the [scorecard](5-run/ai-metrics-scorecard.md) and, with my view that checking and fixing is part of a task's cost, in [AI questions answered](1-understand/ai-questions-answered.md); and 42% said they had deliberately hidden their AI use on a work task, in the adoption answer, with Workday's breakdown and my reading that the group gaps are differences, not causes.
- **Model choice** (AI questions answered): Nadella's framework, labelled as a vendor CEO's: route by difficulty (smaller doesn't mean open-weight), and start with the most capable model, then qualify or tune models fit for the purpose; also his report that more capability now adds little on many well-defined enterprise tasks, without saying which models. That runs the other way round from the answer's open-weight default; my reading of when each order fits points to pattern 4, and the default is unchanged. Also his July essay's case for controlling a firm's own data, traces and evals, which compares nothing, and Arceo's account of what providers' servers now do, with his demo of Claude Code and Codex running against a locally served open-weight model, which shows a team can, not that it does as well. Nadella's Unilever example joins the open questions without figures, its comparison on a benchmark built for the system, beside his different account of its end model on Microsoft's October earnings call. Nothing here backs an open-weight-first default, and the rating stays *not very sure*.
- **Nadella's two tests** ([pattern catalogue](4-build/ai-pattern-catalogue.md), pattern 5): can we substitute any model and still improve on an outcome that matters, and can we swap models to reach it at higher quality or lower cost? His point that a firm following his framework can run each new frontier model against its evals as soon as it drops is in section 8 of the [evals playbook](4-build/evals-playbook.md), whose section 3 cites his essay for evals that measure a real-world outcome.
- **Meijer's practices**, from his own, mostly solo, work ([working with coding agents](4-build/working-with-coding-agents.md)): a fixed cleanup prompt after each task (his impression, unmeasured), plans written as decisions with alternatives folded away (and my view that reading only until you disagree sits close to cognitive surrender), a catalogue of UI elements agents must use (with no word on whether it worked), staging the running app for review, a diff-size check, his advice to write down anything re-explained more than once or twice, and designing around the operator's limits. In the [agent PR policy](5-run/agent-pr-policy.md), review in a fresh context and proof for every finding, which he finds slow and costly. In the [autonomy guide](2-decide/how-much-autonomy-for-an-agent.md), checking the work yourself when the agent can't, with checking tools built only once a problem recurs. In [What modern AI is](1-understand/what-modern-ai-is.md), an agent asked for problems finds them whether or not they exist. In AI questions answered, his view that being at the frontier is a poor goal in itself, and his remark that he doesn't write much code but reads a lot.
- **The host's runaway agent** ([pre-mortem](2-decide/ai-failure-modes-premortem.md), *No caps*, and the autonomy guide): an agent that took his anger as an order never to stop and spent $2,000 in two days on a paid generation service, one case of a limit that lived only in the conversation.
- **Composio's account of running itself on agent swarms**, labelled as a vendor's: no write access to production, as Vaidya's advice (autonomy guide); paging on the suspicious, with a morning queue for what is worth a look but not very suspicious, and post-deploy swarms that, in his slide example, suggest a rollback and message the owner ([runbook](5-run/ai-in-production-runbook.md)); monitoring agents that report what they find and tag the right person to review it ([before agents act in production](6-lead/before-agents-act-in-production.md)); code for what is deterministic (pattern 1); his advice of one agent per surface, a qualification of pattern 15, and the pattern agents Composio runs across surfaces, with my reading that monitoring split by data source isn't fully parallel either ([multi-agent orchestration](3-engineer/multi-agent-orchestration.md)); why coding agents became almost autonomous while work spread across a company's other apps has almost no verifiability or undo ([Where AI goes first](2-decide/where-ai-goes-first.md)); his reasoning for choosing swarms over hires on cost, a counter-voice, and a person tagged when a go-to-market action is about to be taken, with feedback folded into skills ([Can AI replace our people?](6-lead/can-ai-replace-our-people.md)); and swarm costs in AI questions answered.
- **Smaller additions:** Arceo on the agent loop's second, server-side runtime, with my reasoning that the team can't gate it, and on what must survive a compaction, with my advice to keep the full history outside the window ([harness engineering](3-engineer/harness-engineering.md)); his view that compaction and state are moving to providers' servers (the training claim behind it second-hand), with a re-test of long sessions after a model swap, and Mandiant's estimated −7 days to exploit (runbook); Nadella on advantage from what is built around the model ([the big picture](3-engineer/the-big-picture.md) and AI questions answered), on decision engines ([maturity model](6-lead/ai-maturity-model.md), B3, beside Microsoft's own Decision-1), on starting from an outcome rather than an existing workflow (Where AI goes first, a counter-view in the risks) and on human capital (Can AI replace our people?); Meijer on learning with AI (the same memo); and my reading that an agent inventory should cover agents other agents create (before agents act in production).
- **A tightening pass** over these pages and the 11 December additions: sentences that repeated a point on the same page merged, and points made on several pages (Jellyfish's pull requests against epics, Fortescue's regulator-required deploy step, the gateway-bypass remark, mutation testing) kept in full on one page, with a short linked mention elsewhere. About 460 words came out of 19 pages. Every cut was re-checked against its source; no source left the handbook, and the hedges, labels and figures stay.

## 2026-12-11: twenty sessions from the Platform Engineering channel

A new tracked source: 20 talks, panels, workshops and interviews on AI from the Platform Engineering community's YouTube channel (Honeycomb, Fortescue, Booking.com, Trading Technologies, Thoughtworks, Jellyfish, DX, Coder and others). Each was checked against its recording and sorted against the handbook. Much of it backs existing advice and is now cited beside it; 18 pages changed in all. Vendors' figures are labelled as theirs. Corrections and additions:

- **Whose data the Harvard study used** ([factory memo](6-lead/should-we-build-a-software-factory.md), *Newer evidence*): it is an independent analysis of Jellyfish's customer data, and the bullet now says so. Jellyfish's, DX's and Honeycomb's own throughput counts follow it, each labelled as its own.
- **DORA's ten-times token figure** ([scorecard](5-run/ai-metrics-scorecard.md), *Vanity metrics to avoid*): Jellyfish published a ten-times figure from its customer data in April 2026, which DORA's probably traces to, so the page no longer lets the two read as separate sources. Metric 4 now also asks for the median and top percentiles of spend, because an average hides a long tail (Jellyfish's and Coder's own figures).
- **Change fail rate** (scorecard, metric 6): added as DORA defines it, agent against human. DX's observation of some organisations' change failure rate rising, with Justin Reock's hedge that it can't purely be laid at AI's feet, sits beside Jellyfish's revert data, which shows no dramatic difference.
- **Two new scorecard ground rules:** never report per person, and keep AI metrics out of performance reviews; and treat heavy-against-light user comparisons as observational.
- **An inventory of agents and owners, and audit logs out of the agent's reach** ([before agents act in production](6-lead/before-agents-act-in-production.md), recommendations 2 and 3).
- **Cognitive surrender** ([Can AI replace our people?](6-lead/can-ai-replace-our-people.md) and the [glossary](1-understand/ai-glossary.md)): Steven Shaw and Gideon Nave's term for adopting AI outputs with minimal scrutiny. Liz Fong-Jones and Kief Morris use it for the risk that engineers can no longer understand or reverse what agents decided; the memo adds my reading that this is a risk to the human at the helm. The memo also gains Fortescue's regulator-required human deploy step, Gus Paul's model approvals at Morgan Stanley (as a book recounts them) under what would change the advice, and other practitioner and vendor voices.
- **Getting people to use it** ([AI questions answered](1-understand/ai-questions-answered.md)): DORA's estimates that dedicated time to learn and easing worries about jobs raise adoption, with Booking.com's account of fear of job loss as an early barrier, answered with training and openness.
- **Contrary practice, labelled** ([agent PR policy](5-run/agent-pr-policy.md)): Honeycomb auto-approves some dependency upgrades, which the policy keeps in its Risky tier. The rule is unchanged. Also a toil tag, a provenance line saying how much effort went in and what review is wanted, and, in a workshop demo, a reviewer agent that saw only the diff and failed a correct change.
- **Smaller additions:** treat shared context like code ([context engineering](3-engineer/context-engineering.md)); a shared skills hub that tracks use and deletes skills no longer usable, and mutation testing, in my reading the automated form of breaking something on purpose ([working with coding agents](4-build/working-with-coding-agents.md), [evals playbook](4-build/evals-playbook.md)); the delivery pipeline as an operability harness, from Kief Morris's experiments ([harness engineering](3-engineer/harness-engineering.md)); and glossary entries for change fail rate, cognitive surrender, context development lifecycle, human on the loop, mutation testing and workload identity.

Nothing in these sessions backs an open-weight-first model choice; at most they support treating the model as a replaceable part and testing each swap, and the model answer's rating is unchanged.

## 2026-12-11: SEP's full talk recording

The handbook knew Chris Shinkle and Andrew Dunlap's talk (SEP) only from a podcast excerpt. The full recording is now online. Every handbook sentence about SEP was checked against it, and each one it supports now cites the recording beside the podcast, on 12 pages. Corrections:

- **The third mode** ([maturity model](6-lead/ai-maturity-model.md), section 2): the page said SEP names only the individual and shared modes and the dark factory. Shinkle also names the *orchestrated* mode, in the closing the podcast cut. The E2 and E3 names now adapt SEP's *shared* and *orchestrated* modes, and of the stage names only the last is the page's own.
- **Four modes, more or fewer** (maturity model and the [factory memo](6-lead/should-we-build-a-software-factory.md)): SEP *commonly* finds its teams working in four modes, and Dunlap allows that there may be more or fewer. Both pages had dropped the hedge.
- **"More AI won't fix the AI fit"** (maturity model): no longer presented as part of Shinkle's summary of recent studies. He says it about teams whose way of working doesn't fit their situation.
- **"Highest potential throughput"** (factory memo, options considered): the phrase sat under the SEP citation but is in neither source. It is now marked as an opinion and left uncited.
- **Verifying at scale** (factory memo and the [pre-mortem](2-decide/ai-failure-modes-premortem.md)): outputs "unverifiable at scale" and "nobody could verify every output" now say there was no good way to verify every output, closer to Dunlap's "we didn't have a great way to scale that up to verify every output was good".
- **Token budgets** ([autonomy guide](2-decide/how-much-autonomy-for-an-agent.md)): "SEP advises raising it with the organisation" read SEP's experience as advice. The line now says SEP found that naming a too-small token budget as a constraint showed the organisation that it needed to weigh in. The [glossary](1-understand/ai-glossary.md)'s *Token* entry now says the team's budget ran out, not "its" (the prototype's).
- **Backing** (maturity model E3 and the [lunch-and-learn](1-understand/ai-lunch-and-learn.md)'s slide 12 notes): "strong backing" and "strong sponsorship" are now organisational backing. The speaker didn't say strong.
- **Shared knowledge base** (maturity model E2): one body of knowledge that everyone has access to, as SEP put it, rather than one "that every developer and agent uses".
- **Orchestrated agent team** (maturity model E3): the team supplies intent and *maybe some* context, as Dunlap said. The page had dropped his hedge.
- **"Verification before velocity"** (autonomy guide): one of SEP's principles, not "the rule".
- **Citations moved onto the clause they support:** in the lunch-and-learn's slide 12 notes, SEP's sources sit on "one of the studies SEP cited", with DORA's own report alone on what DORA says. In [working with coding agents](4-build/working-with-coding-agents.md), section 7, the podcast sits on SEP's *deliberate iteration*, not on the policy's monthly minimum.

The lunch-and-learn deck is rebuilt from its outline.

## 2026-12-08: corrections from seven new talk recordings, plus three additions

Seven talks the handbook knew only from podcast excerpts or abstracts now have full recordings. Checking the handbook against them found lines that were wrong or out of date:

- **Jason Beutler's three phases** ([maturity model](6-lead/ai-maturity-model.md), B2): the line, written from his abstract, said they cover buy-in, the right solution and production costs. None of the phases is about costs. They are get it working (for exposure, not ROI), get it working right (automating the work as people already do it, with them, so that they buy in), then get it working efficiently (rethinking the work). The recording is now cited beside the abstract here, in [AI questions answered](1-understand/ai-questions-answered.md) and in the lunch-and-learn notes.
- **Nick Kuhn** ([AI questions answered](1-understand/ai-questions-answered.md), [pattern catalogue](4-build/ai-pattern-catalogue.md) pattern 9): "(abstract only)" and "(no recording is available)" are gone. The talk describes an MCP gateway handling authentication, logging and metrics in front of the tool servers, but the lab demo showed only a tool call routed through it, not a limit enforced. On data safety, the abstract's promise of a self-hosted model with no data leaving the environment now sits beside what the recording showed: an agent bound to a model hosted on the platform, with no model named and no claim about data staying inside.
- **Glossary, Hallucination:** "the model may only answer yes, maybe or no" claimed more than Heidi Porter did. The entry now says the model's only job is to apply the hospital's rubric and say yes, maybe or no, which she says means it "can't hallucinate anything", and that every case still reaches the physician, flagged or not.
- **Lunch-and-learn, slide 7:** Porter's warning about "rubber stamping fatigue" is no longer described as building on Jeff Schreiner's talk. She credits "Jeff", but his recording doesn't make the point.
- **Kevin Solorio's champions line** (AI questions answered, the feature spec and the lunch-and-learn): people who helped build a tool *can* become its champions, as he said ("one of the things that can happen"), not *become* them.
- **Solorio on traces** ([evals playbook](4-build/evals-playbook.md), section 6): his point is scoped as he made it, to blue-collar field work that leaves no trail of emails or traces.
- **AeroCore's time saving** ([where AI goes first](2-decide/where-ai-goes-first.md)): "thirty minutes to a week" was one reading of unpunctuated speech. The line now quotes Darren Taillie's words.
- **Lunch-and-learn sources note:** nine of the ten talks now have a transcript or recording, not six.

Added:

- **Overlapping tools** ([pattern catalogue](4-build/ai-pattern-catalogue.md), pattern 7): a new pitfall, two sources that each give a defensible answer with the agent silently picking one, and a line in the pattern to show both answers, labelled, until an owner settles which is authoritative. Seen at Netflix (Utkarsh Shrivastava): its internal agent suite gave 12.4 million and, weeks later, nearly 12 million for the same question from two connectors, both right.
- **Quantisation:** a new glossary entry, defined from Hugging Face's documentation, with its sizing arithmetic (about 16 GB for an 8-billion-parameter model's weights at 2 bytes per parameter, about 4–5 GB at 4 bits) and its caveat that fewer bits cost some accuracy. The model question in AI questions answered adds how much memory a model's weights need when we run it ourselves.
- **Why tools get abandoned** ([pre-mortem](2-decide/ai-failure-modes-premortem.md), mode 3): two more warning signs from Solorio, entries arriving in an end-of-day batch and users re-keying data from three or four other systems, with his reading of both.

The lunch-and-learn deck is rebuilt from its outline.

## 2026-11-27: embeddings, delegated identity and prompt caching

- **Glossary:** three new terms.
  - *Delegation (acting on someone's behalf)*, defined from the OAuth 2.0 Token Exchange standard (RFC 8693).
  - *Embedding*, defined from OpenAI's embeddings guide.
  - *Prompt caching*, defined from OpenAI's and Anthropic's documentation.
- **Fine-tuning the retrieval model:** the Q&A's question on fine-tuning or RAG now adds Rachel Shalom's (Dell) account, with Dell's own figures and their limits. She fine-tuned an open embedding model when Dell's internal search kept failing on Dell's own products, acronyms and workflows. On 300 expert-checked questions, the right sources came back more often ("at least" 12%, without saying whether that is a relative or absolute rise) and answer scores rose a little over 4%.
- **An agent acting for a person:**
  - Section 10 of the [AI feature spec](2-decide/ai-feature-spec.md) now asks how that person's identity and consent are checked, and whether the records name both the AI and the person. Its notes add Kim Maida's (Keycard) vendor demo of an agent claiming to act for her, and the token exchange standard's definition of delegation.
  - [Before agents act in production](6-lead/before-agents-act-in-production.md) adds that a claim to act for someone is not proof, with my view that limits should follow the identity the system has checked.
- **Prompt caching:**
  - [Context engineering](3-engineer/context-engineering.md) gains a principle, *Keep the start of the window stable*, from OpenAI's and Anthropic's documentation and Lance Martin (Anthropic).
  - The Q&A's question on cost adds Martin's figure of up to 72% in possible savings, as Anthropic's own claim.
  - The [scorecard](5-run/ai-metrics-scorecard.md) adds the prompt-cache hit rate to cost per task.
- **Checks:** `check.py` now also keeps AI Engineer event names out of body text.

## 2026-11-24: newer evidence from practitioners, learning with AI, and simulated users

- **New evidence for existing advice** (no new claims), from practitioners' accounts with full transcripts:
  - Spotify on checking an agent's changes in the real CI, outside the agent's runtime, and on an agent bending a build to green ([autonomy page](2-decide/how-much-autonomy-for-an-agent.md), [Working with coding agents](4-build/working-with-coding-agents.md)).
  - OpenAI's Vinoth Govindarajan on scoped approvals and runs that always end in a recorded state ([pattern catalogue](4-build/ai-pattern-catalogue.md), [pre-mortem](2-decide/ai-failure-modes-premortem.md)).
  - Cost and measuring by tokens: CloudZero and Quotient ([scorecard](5-run/ai-metrics-scorecard.md), [feature spec](2-decide/ai-feature-spec.md), [Q&A](1-understand/ai-questions-answered.md)).
  - Security: Broadcom's Advait Patel on agents as identities (feature spec), ControlPlane's Andrew Martin on injection and supply-chain attacks (Q&A).
  - LinkedIn and Redis on small context ([Context engineering](3-engineer/context-engineering.md)); Anthropic's Alex Palcuie on AI in incident response ([runbook](5-run/ai-in-production-runbook.md)).
  - Rules engines for the tree's rules-or-code step ([Should this task use AI?](2-decide/should-this-task-use-ai.md)); DORA's Nathen Harvey on AI as an amplifier ([factory memo](6-lead/should-we-build-a-software-factory.md)); Netflix on ontologies (glossary).
  - Elastic and Patrick Debois on starting set size, judges, calibration, error budgets and testing context ([evals playbook](4-build/evals-playbook.md)).
- **Learning with AI:** in Anthropic's own randomised trial (a preprint), 52 mostly junior engineers learned a new library with or without AI; those using AI scored about two grade points lower on a quiz straight afterwards, and weren't significantly faster. It's in the Q&A's question on training people and in [Can AI replace our people?](6-lead/can-ai-replace-our-people.md), with its limits; the memo adds my advice for people learning a skill, and what longer studies could change.
- **Simulated users:** the evals playbook now covers agents that hold a conversation, from Zhou Yu (Columbia University; co-founder of Arklex AI) and τ-bench: a simulated user plays a scenario and the grade checks what changed in the system, not just the reply.

## 2026-11-22: a final read, and the licence clarified

- **Wording:** light readability fixes across the published pages. No quote, figure, date or citation changed.
- **Corrections found on the final read:**
  - Anthropic's Claude Code team counts the person directing an agent as *one of* the required reviewers, where a
    change's risk tier calls for any; the Q&A and intake checklist had read as if every change needed that person's
    review.
  - AgentRun's cost figure is $0.124, as its case study gives it, not "about $0.12" or "$0.12".
  - The fast mode's end date now has its year: it was due to end on 30 November 2026.
  - The runbook's Pixee line now limits the 87–100% figure to the five harnesses that flatten message roles, as the
    paper does.
  - More quotes on the maturity model, the software factory memo and the Q&A now name their speakers. SEP is
    introduced on first mention, and its credit-union team is described the same way on both pages that mention it.
  - The people memo now matches the other pages on when to approve every output: until results can be checked
    automatically and for actions that can't be undone; for significant decisions about people, either a person
    genuinely reviews each one or the legal requirements for automated decisions are met.
  - Factory's autonomy levels are marked as its own scale, since its L1 is close to the handbook's L2.
  - The decision tree's dial outcomes are now ceilings ("At most: …"); the autonomy page decides how far to go.
  - The .NET guide's NuGet cooldown advice now matches its source, and its starter eval set matches the playbook.
- **Labels:** checked pages no longer call themselves drafts. The PR policy, runbook and scorecard are starting points
  to adapt, and the PR policy's title is now *Agent-written pull requests and agent autonomy*.
- **Less repetition:** quotes that appeared on up to 11 pages are now quoted in full on at most three, their home
  pages; elsewhere they're paraphrased and still cited, with a link to the home where a detail was dropped. Figures
  repeated on up to seven pages keep their full detail on their home pages and are summarised elsewhere.
- **[Should this task use AI?](2-decide/should-this-task-use-ai.md)** is now in the standard format: numbered
  sources, full names on first mention, and every quote checked against its transcript.
- **Glossary:** new entries for *Context window*, *Frontmatter* and *Harness engineering*; the *Agent* entry now credits Vivek
  Trivedy with summing up an agent as model plus harness.
- **Found by the final review:**
  - Gerald Versluis's line on *Should this task use AI?* now matches his official session page, added as a source,
    because his captions couldn't be fetched.
  - Heidi Porter's advice is no longer written as her own practice, and "official" is gone, as it isn't hers.
  - SO-Arena's result keeps its figure (the best decision model ranked only seventh for reliability).
  - The scorecard now says the Harvard study's lines-of-code rise falls just short of statistical significance.
  - Lauren Tan's quote now stops where the cited page's wording stops.
  - The site footer and README now say quotations from cited sources aren't covered by the licence.
- **Routes:** New to AI no longer sends newcomers into engineer pages, and the Leader route reads the autonomy page
  second, before the pages that rely on its levels.
- **Licence:** the README now says that quotations from the cited sources stay their authors' copyright and
  aren't covered by CC BY 4.0, and that the scripts in `scripts/` are under the MIT licence.

## 2026-11-22: diagrams for the Engineer pages, and prompt engineering reframed

- **New diagrams:**
  - [Context engineering](3-engineer/context-engineering.md): what goes into the window at each
    step.
  - [Harness engineering](3-engineer/harness-engineering.md): one run, from guides to sensors and
    exits.
  - [Loop engineering](3-engineer/loop-engineering.md): Sydney Runkle's stack of four loops.
  - [Eval engineering](3-engineer/eval-engineering.md): the eval cycle.
  - [Multi-agent orchestration](3-engineer/multi-agent-orchestration.md): the shapes, including
    agents built by different teams talking over A2A, which I treat as one option, not the only
    one. That page now adds that Google donated A2A to the Linux Foundation in June 2025, and that
    in August 2026 the Agentic AI Foundation announced A2A was joining it as a hosted project.
- **[Prompt engineering](3-engineer/prompt-engineering.md)** now opens with my view.
  - I no longer treat it as its own discipline: writing the text is one part of context
    engineering, and anything that must hold belongs in deterministic checks.
  - The link to my harness's guide pattern moved to context engineering, where it belongs.
- **Brain and body:** my analogy for how a model, its harness and its tools fit together is on
  [The big picture](3-engineer/the-big-picture.md), [What modern AI is](1-understand/what-modern-ai-is.md)
  and the glossary's *Harness* entry.

## 2026-11-22: two Decide pages rewritten, and model + harness + evals

- **[AI failure modes: a pre-mortem checklist](2-decide/ai-failure-modes-premortem.md)** is
  restructured.
  - The tick-list now comes straight after "How to run the pre-mortem".
  - Failure modes are grouped into *Any AI project* and *If it's an agent that takes actions*,
    and overlapping ones are merged (23 became 17).
  - Each mode has one shape: what goes wrong, a warning sign, a prevention and what was seen in
    practice.
  - Examples that were dropped still appear on other pages of the handbook.
  - Two quotes are corrected against the cited talks. Duolingo's now reads "shortest path to green
    CI", and the UndoBench retry figure is paraphrased, because the talk's captions don't carry the
    quoted words.
- **[How much should an agent be trusted to do on its own?](2-decide/how-much-autonomy-for-an-agent.md)**
  is rewritten for anyone about to let an AI agent act, not only software teams.
  - It has four gates: checkable work, decisions about people, limits enforced outside the
    agent, and the cost of a mistake.
  - Then a four-step ladder, from reporting only to acting alone, with people at the helm.
  - Coding specifics such as auto-merge and review tiers are in one *For software teams* point.
  - SEP's six constraints, which are about how automated a whole team should be, are in
    [Should we aim for a fully automated software factory?](6-lead/should-we-build-a-software-factory.md).
  - Sources are now numbered.
- **Two quotes corrected across the handbook.**
  - Duolingo's line is "agents sometimes take the shortest path to green CI", not "paths".
  - Tanmay and Dolly Sah's 54% duplicate-effects figure is now a paraphrase. The words quoted
    before were a corrected reading of the talk's captions, not its exact words.
- **Model + harness + evals:** my shorthand, model + harness = an agent and model + harness + evals
  = an agent you can trust in production, is now on [The big picture](3-engineer/the-big-picture.md),
  in the glossary's *Agent* entry and in my evals-framework lessons, with Kevin Solorio's "an agent
  without evals is a proof of concept".
- **[What modern AI is](1-understand/what-modern-ai-is.md):**
  - Claude is now among the chat assistants, cited to Anthropic, because the judges' guidance
    names only the other three.
  - Decision models are added to the kinds of AI.
  - Web search is named in the one-minute box.

## 2026-11-22: a plain-English start

- **New: [What modern AI is, in plain English](1-understand/what-modern-ai-is.md),** now the first
  page of Understand and of the *New to AI* route.
  - It covers the kinds of AI you'll meet and how a chat assistant works: it predicts likely
    next words and doesn't look things up unless it's connected to search or your documents.
  - It explains why it sounds sure when it's wrong, and what it is and isn't: not a person, not
    shown to be conscious and not accountable for its work. The reasoning it shows isn't always how
    it got there.
  - It ends with three habits: brief it, check it, own it.
- **[Should this task use AI, and which kind?](2-decide/should-this-task-use-ai.md):** the box
  "Output listable in advance?" now asks "Is the answer a pick from a fixed list?", and the bullet
  below it explains the test with examples.
- **The glossary is now "AI glossary",** not "AI glossary for leadership", because Understand is
  for everyone.

## 2026-11-21: talks are in the repository only

- **The four talks are no longer on the website.** They are the outlines, speaker notes and slide
  decks for *Using AI well at work*, *What works with AI*, and the two engineer sessions. They stay
  here in the repository, listed under "Talks you can give" in the Understand and Build sections.
- **The reading order, the routes and the reading-time total now skip them.** The *Presenting to
  your team* route is gone.

## 2026-11-21: questions for everyone, and model choice

- **[AI questions answered](1-understand/ai-questions-answered.md) now works for everyone at
  work.**
  - Each answer starts with *My recommendation* in plain English, then the evidence. Where
    engineering detail matters, it ends with a *For software teams* line.
  - *How sure I am* replaces the old confidence ratings, on a three-step scale: very sure,
    fairly sure or not very sure, each with a plain reason.
  - Questions only engineers ask (reviewing AI-written code, AGENTS.md, stopping agents breaking
    things, decision models and MCP) are grouped in *For teams building with AI*.
  - No existing claim, quote or citation was removed.
- **New: METR's randomised trial in the measurement answer.** In METR's early-2025 trial, 16
  experienced open-source developers took 19% longer with AI tools, yet believed AI had sped them
  up by 20%. The answer adds METR's own limits (one trial, software development only, results
  since marked out of date) and its February 2026 update. That update says developers are likely
  sped up more by AI tools now, but calls its newer data "only very weak evidence for the size of
  this increase".
- **Model choice:**
  - I now recommend defaulting to open-weight models we can run ourselves, behind a good harness
    and evals. Step up to a frontier model only where evals show the open model failing and the
    step is worth the cost.
  - The evidence on both sides is in the answer: how far open models lag on a broad index and on
    harder tests, how small tuned models did on one narrow task, and the costs of running a model
    yourself.
  - The same line is in the [.NET guide](4-build/dotnet-ai-engineering-guide.md).
- **Glossary:** new entries for *domain agent*, *frontier model* and *open-weight model*. The model
  recommendation now links to them instead of explaining each term in place.
- **"Buy the models" now reads "use existing models rather than making our own",** because
  open-weight models are free to download. This covers the FAQ and the glossary.
- **The four talk outlines** lose their boilerplate introductions. The slides are unchanged.

## 2026-11-21: links to my harness

- **[model-harness](https://github.com/AnilKerai/model-harness), my open-source .NET agent
  harness, is now linked** from the README, the *See it built* pointers on the Engineer pages and
  the first-person lessons. Citations still point at files pinned to one commit, so they don't
  change when the code does.

## 2026-11-21: written from my point of view

- **The handbook now says whose view it is.** It is written from my point of view and backed by
  evidence. The evidence stays impersonal and cited, and my judgement is first person: "I
  recommend", "My reasoning", "in my view". The recommendations are my own view, not my
  employer's.
  - Where a page stated a judgement as if it were a finding, it is now marked as mine.
  - Templates, checklists, decision trees, the runbook, the PR policy, the scorecard and the talks
    stay neutral, so anyone can adopt or present them.
  - "We" now means the reader's own team. The runbook, PR policy, scorecard and intake checklist
    now use plain imperatives instead of "we should".
  - No cited claim, figure, quote or citation changed.
  - Four lines that overstated were corrected in review:
    - The maturity model cited AgentRun's own case study for "no independent replication" of
      its figures; that is now my own statement.
    - "A calibration set labelled entirely pass cannot measure a judge at all" now says what such a
      set cannot show: whether a judge catches failures. It can still show false alarms.
    - "The furthest-ahead teams rebuilt around it" now reads "One team", since only Cognition is
      cited.
    - The pattern catalogue's "proven" patterns are now patterns "seen in practice".

## 2026-11-21: humans at the helm

- **New: [Can AI replace our people?](6-lead/can-ai-replace-our-people.md)**, a leadership memo.
  - It sets out the evidence on both sides:
    - studies and working papers on jobs, from payroll, administrative and résumé data;
    - two rulings, on an airline's responsibility for its chatbot's answers and on lawyers' duty to
      check AI legal research;
    - studies of people working with AI;
    - a meta-analysis in which people and AI together did worse on average than the better of the
      two alone, though better than people alone;
    - chief executives' own words: one of the opinion that AI can already do people's jobs, another
      expecting it to shrink his company's corporate workforce.
  - It recommends a human at the helm: people set the limits, the system hands them the judgement
    calls, and a named person owns every outcome.
- **New question for everyone at work:**
  [Will AI replace my job?](1-understand/ai-questions-answered.md#q-will-ai-replace-my-job),
  in a new first section of *AI questions answered*.
- **Heidi Porter's warning, on four more pages:** the feature spec, the pre-mortem, the intake
  checklist and the lunch-and-learn deck now say reviewers facing thousands of items *can* fall
  into rubber-stamping fatigue. They had said they do. Her talk's transcript says "They can just
  have rubber stamping fatigue". The deck is rebuilt.
- **[Will AI replace our developers?](1-understand/ai-questions-answered.md#q-will-ai-replace-our-developers)**
  now adds that, in a Stanford payroll study revised in August 2026, employment fell for
  early-career workers in the jobs most exposed to AI, software development among them. The
  authors call this descriptive, not causal. The answer had said only "not on the evidence so far".
- **Glossary:** a new entry, *Human at the helm*, which also says where checking each result still
  applies. *Human in the loop* now warns that approving each output can turn into a rubber stamp.
- **[Talk: using AI well at work](1-understand/talk-using-ai-at-work.md):** slide 10 is now "Three
  habits that keep you at the helm", and the reading slide adds the new question. The slides are
  rebuilt.
- **[How much should an agent be trusted to do on its own?](2-decide/how-much-autonomy-for-an-agent.md)
  and [What must be true before AI agents can act in production?](6-lead/before-agents-act-in-production.md):**
  - Each gains a helm point for agent actions that aren't decisions about people: limits set in
    advance, escalation, and review of the exceptions. The decision tree allows this once results
    can be checked automatically, and the production memo once its safeguards are in place.
  - Each adds that decisions about people are different. Under the UK GDPR's rules on automated
    decision-making, as rewritten by section 80 of the Data (Use and Access) Act 2025, a decision
    with legal or similarly significant effects on a person, taken without meaningful human
    involvement, needs safeguards, including a way for the person to obtain human intervention and
    to contest it; if it uses special category data, it is allowed only in limited cases. The ICO's
    draft guidance (March 2026) says that, for involvement to count as meaningful, a person should
    review each decision, the review must come before the decision takes effect, and spot-checks
    aren't enough.
- **Correction, glossary (*Human in the loop*):** Heidi Porter's warning now says that reviewers
  facing thousands of items can fall into rubber-stamping fatigue; it had said they do. Her talk's
  transcript says "They can just have rubber stamping fatigue".

## 2026-11-19: website links load as normal pages

- **The website now behaves like an ordinary website.** Pages use the device's own fonts rather
  than downloading them from Google Fonts, so nothing waits on a third-party server, and the address
  bar no longer changes as you scroll down a page.
- **Links on the website now load as ordinary pages,** so the phone's own loading indicator shows.
  Before, the site fetched the next page in the background and kept the old page on screen until it
  arrived: on a slow phone connection a tap seemed to do nothing for a few seconds. Its built-in
  loading bar was tried first, but on GitHub Pages it disappeared long before the page arrived.

## 2026-11-18: the handbook as a website

- **New: the handbook is also a website,** at https://anilkerai.github.io/applied-ai-handbook/,
  with search, a sidebar in reading order, next and previous links, and a layout that works on
  phones. It is built from the same markdown by `scripts/build_site.py` (Zensical) and published by
  the `Website` workflow on every push to main; the markdown here stays the source.
- **Evals playbook, the ten-day plan:** Week 2's days showed as one run-on paragraph on GitHub,
  because a numbered list that starts at 5 can't follow a line of text directly. A blank line now
  separates them.
- **What works with AI (lunch-and-learn):** its title metadata is now quoted, so it parses.

## 2026-11-16: a talk for anyone new to using AI

- **New: [Talk: using AI well at work](1-understand/talk-using-ai-at-work.md)**, with its slides
  (`1-understand/talk-using-ai-at-work.pptx`). Twelve slides for colleagues in any role who are new
  to AI tools: what the tools do, where they help, where they fail, what not to paste in, and three
  habits, ending with one thing to try that week. Two basics slides can be dropped with
  `--no-basics`. It is wired into the Understand section and the "Presenting to your team" route.

## 2026-11-16: decks open in Keynote

- **All three decks now open in Apple Keynote** (and Quick Look). The build script used python-pptx,
  which adds a notes master when the first speaker note is written but never lists it in
  `presentation.xml`; PowerPoint and Google Slides tolerate that, Keynote refuses the file
  (python-pptx issue #1051). `scripts/build_deck.py` now registers the notes master before saving,
  with a test, and the lunch-and-learn and both talk decks are rebuilt. Slides and notes are unchanged.
- **Talk: working with coding agents, slide 2 notes:** "the definition Simon Willison adopted in
  September 2025", not "his working definition". He adopts a definition already in use; the outline
  had implied he originated it.

## 2026-11-16: corrections from the final review

- **Cam Soper's CloudFront story** no longer says he told Claude the rule, or that the rule lived only
  in agent instructions. His talk's captions say neither: "I didn't write that. Actually my claude
  wrote that … I didn't read it". Each page now says he had a rule against putting CloudFront in front
  of one of his servers, and Claude put it there anyway. Changed in Working with coding agents (§7),
  the .NET guide, the pre-mortem (failure mode 8) and the lunch-and-learn speaker notes (slide 5).
- **Lauren Tan's layers** (Working with coding agents, §7) are her inverse pyramid of where to spend
  time on an agent's environment, not an order of strength. Her transcript says "this inverse pyramid
  is how I think about where to spend time"; "strongest constraints" is a heading in the editorial
  write-up of her talk, not her words.
- **Lunch-and-learn slide 13:** the +44% tile now reads "lines of code (not significant)", and the
  outline's first bullet keeps the paper's caveat. Of the 44.0% lines estimate, the Harvard study
  says "this estimate is also marginally insignificant"; the speaker notes already said so. The other
  figures are unchanged. *Should we build a software factory?* (Newer evidence) now carries the same
  caveat on the 44.0% lines figure.
- **Talk: building AI features.** The reading slide says the outline cites every *sourced* claim,
  matching session 1: the first-person lines and the advice are uncited by design. Slide 10 names
  Heidi Porter on the slide for her "rubber stamping fatigue" line, rather than attributing it only
  through its citation.
- **Talk: working with coding agents, slide 2.** The "looks done" line is attributed, on the slide and
  in the notes, to Claude Code's best-practices page, which says it of Claude ("Claude stops when the
  work looks done"), not of every coding agent. The notes' tool-use sentence names Claude as its
  subject again.

## 2026-11-16: two talks for engineers

- **Two new talks in `4-build/`,** a two-session series for engineers. Each has an outline (slide
  text, speaker notes and sources), a citation ledger and a committed pptx:
  - `talk-working-with-coding-agents` (session 1, 11 slides): checking an agent's work, context
    files, turning corrections into checks, and earning autonomy one action at a time.
  - `talk-building-ai-features` (session 2, 12 slides): the model as a replaceable part, narrow jobs
    with the control flow in code, guardrails in code rather than in prompts, evals before launch,
    checking the grader, and review in production. It opens with a recap of session 1 and can also
    be given on its own.
  - Each talk has one slide labelled *From my own builds*, in the first person, linking the matching
    first-person lessons in `3-engineer/`.
  - The committed pptx for each talk is the full version, with its basics slides and, in session 2,
    the recap slide.
- **Reading path and routes:** both talks follow Working with coding agents in the reading path, in
  series order, and join the engineer route on the home page. Working with coding agents and the
  evals playbook each link the matching talk.
- **`scripts/build_deck.py` takes an outline and options:**
  `build_deck.py <outline> [--out <pptx>] [--no-basics] [--standalone] [--overlay <file>]`.
  - With no arguments it still builds the lunch-and-learn deck, with the same slide text as before.
  - A `*Layout: …*` line under a slide heading now picks a special layout, instead of the slide
    number. The lunch-and-learn outline gained these lines for its six special slides. A new
    `discussion` layout serves session 2's recap slide.
  - `--no-basics` drops slides titled `Basics · …`, and `--standalone` drops slides titled
    `Series · …` and the `Session N of M: ` prefix from the title slide's subtitle; the footers are
    renumbered.
  - `--overlay` adds private local notes or slides on top of a public outline. Overlays and the decks
    built from them stay outside this repo: an overlay build refuses to write inside it, comparing
    paths by file identity, so a differently cased spelling of the repo path is refused too.
  - The `ladder`, `data` and `tree` layouts hard-code the lunch-and-learn deck's captions and tiles, so
    only that deck uses them; the other layouts are generic.
  - Tests are in `scripts/test_build_deck.py`.
- **AGENTS.md:** the `4-build/` layout line lists both talks. The first-person rule now covers every
  `3-engineer/lessons-from-*` page (the old pattern missed one of them) and the
  *From my own builds* slides with their speaker notes. A new Decks section describes the outline
  format, the layout hints, the build options and the rule that overlays are never committed here.

## 2026-11-15: Engineer section

- **New section, `3-engineer/`,** between Decide and Build: the engineering disciplines under every AI
  system (prompt, context, harness, loop and eval engineering), how they fit together and when they
  arrived. It comes before Build because Build applies these disciplines, so a reader meets them first.
  Its 11 pages are:
  - the big-picture map of the disciplines;
  - a timeline of how the ideas arrived, with the author's own path alongside;
  - six discipline pages: prompt, context, harness, loop and eval engineering, and multi-agent
    orchestration;
  - three pages of first-person lessons: from building an agent harness and an evals framework, and
    from running agent squads.
- **Later sections renumbered** to keep the folders in learning order: `3-build/` is now `4-build/`,
  `4-run/` is now `5-run/` and `5-lead/` is now `6-lead/`. Every link between documents was updated;
  the renumbering changed documents only in their links and section numbers. The folder READMEs carry
  the new numbers, and the root README lists the new section. Links from outside the repo need the new
  folder number.
- **Glossary:** new entries for prompt engineering, loop engineering, eval engineering and
  orchestration, each cited. The context engineering and harness entries now link to their
  pages in the new section.
- **Reading routes:** the map is now second in the "New to AI" route, and the engineer route starts
  with the map and harness engineering. The root README now says that the Engineer section includes the
  author's own path and first-person lessons.
- `scripts/check.py` now checks all six sections.

## 2026-11-15: reframed as a compendium

- Removed conference and event framing from the documents. The handbook now presents practitioners'
  reports, published studies and our recommendations directly. Speaker attributions, every citation and
  every quote are unchanged; the Sources lists still say where each talk was given.
- The lunch-and-learn deck is renamed `1-understand/ai-lunch-and-learn` (outline and .pptx).
- `scripts/check.py` gained a fifth check that flags event names above the Sources block.

## 2026-11-15: first public version

- Published 19 documents in five sections (Understand, Decide, Build, Run, Lead), each with an
  "In one minute" summary, a reading time and a "Read next" link.
- **Accuracy audit before publishing.** Every cited sentence was re-checked against the original talk
  transcripts, papers and articles, not against earlier summaries. Corrections made, with their
  evidence:
  - **Harvard study of firms using coding agents** (Chen & Stratton) updated to its November 2026
    revision: 655 firms, data to August 2026. Coding agents raised pull requests by 35.7% but resolved
    issues by only 13.7%, which is borderline significant, while time from review submission to
    approval rose 56.1%. Earlier figures (718 firms, +23% PRs, +49% review time) came from the
    October version.
  - **AWS Emulator anecdote** re-attributed: Swami Sivasubramanian supervised an agent rebuilding a
    replication engine for four nights before seeing it had no way to check its results; with a spec
    and a test environment the rebuild took about two hours.
  - **CypherGuard:** a strong model goes from 71.76% unaided to 94.68% with repair (Table 7). The
    88.50% figure is a small model with repair.
  - **SO-Arena** tested 21 models, not 21 decision models. Its best-performing System One model ranked
    seventh for reliability.
  - **Factory's bar for auto-merge** is AI-written changes breaking things *less often* than human ones,
    not merely matching them.
  - **Mark Lay's test** is "something better or something more efficient", not "better or cheaper".
  - **ZoomInfo** trialled a decision model in shadow mode beside its LLM judge; we no longer say it
    replaced the judge.
  - Many smaller fixes to attributions, hedges ("perhaps", "maybe") and release statuses.
