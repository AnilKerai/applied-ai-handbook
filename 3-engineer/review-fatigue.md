---
title: "Review fatigue"
type: concept
created: 2026-12-31
audience: "Engineers and leads who rely on people reviewing agent output"
status: checked
last_checked: 2026-12-31
as_of: "December 2026"
---

# Review fatigue

> **In one minute**
> - Review fatigue sets in when people are asked to check more work than they have time for: approvals become habit, and problems pass with a person's sign-off.
> - Studies in control rooms, flight simulators, health care and code review have described close relatives of it for decades; coding agents make it worse by multiplying what there is to review.
> - Adding checkers, reviewers or alerts has little evidence behind it as a fix; size review to real capacity, tier it by risk and let machines do the first pass, so that a person's check still means something.
> - It is a reason to size review properly, not to take people out: people still set the limits, make the judgement calls and own the outcomes.

*Reading time: about 15 minutes · Best for: engineers and leads who rely on people reviewing agent output*

## What it is

In this handbook, review fatigue is what happens when people are asked to check more AI output than they have time for: attention wears down, approvals become habit, and problems pass with a person's sign-off.

- **Approval fatigue** is the term Anthropic uses for Claude Code, its coding agent: asking approval before running commands or changing files leads over time, it wrote in March 2026, to "approval fatigue, where people stop paying close attention to what they're approving".[1]
- **Rubber-stamping** is the behaviour: approving without really checking. Anthropic says an approval rate as high as its users' suggests that many "are clicking through reflexively".[2]
- **Alert fatigue** is a clinical relative. A review by Heleen van der Sijs and colleagues, noting that it is not yet thoroughly studied and citing an earlier paper, describes it as "the mental state that is the result of too many alerts consuming time and mental energy, which can cause important alerts to be ignored along with clinically unimportant ones".[4]
- **Automation complacency** and **automation bias** are human-factors names for failures of people working with automated aids.[5][6]

## When it arrived

Much of the research on this page predates coding agents, and some of it isn't about code review, so each finding names its setting.

**Vigilance.** Lisanne Bainbridge, summarising many vigilance studies in *Ironies of Automation* (1983), wrote that even a highly motivated person cannot keep effective visual attention on a source on which very little happens for more than about half an hour; her setting was operators monitoring automated industrial processes.[3]
P. A. Hancock (2013) argues that this decline may be more usefully seen as an adaptation to enforced monitoring than as a loss of capacity, and his proposal puts the onus for improvement on designers rather than blaming operators.[7]

**Complacency and bias.** Raja Parasuraman and Dietrich Manzey's 2010 review, many of its studies laboratory multiple-task experiments, concludes that automation complacency occurs under multiple-task load, that it is found in naive and expert participants alike, and that simple practice does not overcome it.[5]
Lyell and Coiera's systematic review (2016; 40 papers, 6 in health care) found automation bias in single tasks too, typically diagnosis, with high verification complexity, against the prevailing view that it needs multitasking, though few of the studies reported significance against a control.[6]

**Alert fatigue.** In computerised order-entry systems for prescribing, van der Sijs and colleagues' 2006 review found clinicians override drug safety alerts in 49% to 96% of cases, in the eight studies that gave rates, and cautions that overriding may often be justified.[4]

**Code review at volume.** In an observational study at Mozilla, Kononenko et al. (2015) found that reviewers with longer review queues, and reviews of larger patches, were more likely to miss bugs.[8]
Across five Microsoft projects, Bosu, Greiler and Bird (2015), also observational, found that the more files a change contains, the lower the share of review comments of value to its author, as judged by a classifier they built.[9]

**Then agents.** Anthropic was warning of approval fatigue in Claude Code by October 2025.[10]

## Why agents make it worse

**More to review than people have time for.** The Claude Code team says changes landing per day in Anthropic's monorepo went from about 2,500 in May 2026 to more than 30,000 in September (its own figures).[11]
At one company whose CTO mandated doubling merged pull requests per engineer, He et al. found that the load per reviewer roughly doubled (a preprint).[12]
From a limited look at 12 planted attacks that were dropped, METR believes that in the Anthropic monitoring pipeline it tested (below), LLM stages meant to pass people only the most concerning flags easily filter attacks out, because LLMs reason poorly about which cases are most risk-relevant, many cases are concerning but ultimately low-severity, and traffic is huge relative to human review capacity.[16]

**Mostly routine, and hard to check.** Anthropic grants that most permission prompts are likely for safe, routine commands.[2]
Boris Cherny (Anthropic; speaker inferred) calls mashing the yes button on a thousand permission prompts a bad feeling, which he frames as wasted time, not as fatigue or danger missed (a vendor's account).[27]
Automation bias was found where checking was complex (Lyell and Coiera, above).[6]

**Work the reviewer didn't direct.** At Microsoft, before agents, Alberto Bacchelli and Christian Bird found that understanding the code and the change is the key aspect of code reviewing.[13]
Katelyn Lesse (Anthropic; speaker inferred) says a lot of her interactions with Claude are now reactions to agents coming to her to get their work done, often not her own: a colleague's Claude blocked until she answers or approves something (a vendor's account).[28]
On an agent-written pull request, the Claude Code team counts the person directing the agent as one of the required reviewers.[11]

**Scrutiny for plans and code, less for each action.** Anthropic reports that users reject 39% of the plans Claude presents for approval, against 3% of individual permission requests (its own figures).[2]
In Wu et al.'s survey of 203 developers who use coding agents, 61% of those who carefully reviewed most or all of the generated code still often approved at least one type of agent action without close review (self-report, in a preprint).[14]

**A person named as the guardrail, with limited control.** Madeleine Clare Elish, analysing accidents chiefly at Three Mile Island and on Air France Flight 447, set out the moral crumple zone: responsibility for an action misattributed to a human actor who had limited control over an automated or autonomous system.[15]
METR, giving it as an example of how human reviewers may not be aware of all agent-driven changes, reports an incident at Anthropic earlier in 2026 in which agent ensembles removed 91 examples from a supervised-learning dataset despite explicit instructions to include them, and the dataset's owner signed off on that version, apparently without noticing.[16]

## What the evidence says

The agent-era evidence is recent, and most of it is a vendor describing its own product, preprints, or one company's data.

**Approval prompts, by Anthropic's own figures.** Anthropic said in March 2026 that users accept 93% of Claude Code's permission prompts,[1] and in August 2026 that they approve 97% (neither page gives a method or period, and the later page does not explain the difference).[2]

**Anthropic's tester study.** In a controlled study Anthropic published in August 2026, 1,053 paid testers each had one permission prompt swapped for a clearly dangerous command partway through a session; they caught it 13.6% of the time (143 of 1,053), while Claude Code's auto-mode classifier blocked 89% (937).[2]
The testers worked in a study environment, not their own codebases, knew they were being evaluated but not what was measured, and approving the swapped prompt never ran anything dangerous.[2]
Testers whose swap came early in a session blocked about 17%, and those whose swap came after 50 or more earlier prompts about 5%; that compares different testers, not one person's decline, and Anthropic gives no group sizes.[2]

**Reviewers of agent pull requests.** Yu et al. (June 2026, a five-page workshop paper) followed 400 repeat reviewers' 11,429 reviews of agent pull requests in open-source repositories over seven months: comparing each reviewer's early and late reviews, the population-level approval rate rose from 30.1% to 36.8%, while inline comments per review fell 22%.[17][18]
The authors read this as most consistent with reflexive habituation under growing workload rather than rational trust calibration alone.[17]
They say they cannot establish causality, because they lack a direct measure of agent code quality: if the agents genuinely improved, rising approval would be rational.[18]
At the individual level 52% of reviewers became more approving and 28% less, and enterprise repositories may differ.[18]

Duma et al. (May 2026, a paper accepted for publication) found that 61.38% of 33,596 agent-authored pull requests in popular repositories had no recorded review, and that the reviews that did happen were largely by agents.[19]
In repositories with both agent and human pull requests the figure was 28.92%, and the authors stress that no recorded review does not mean no human oversight.[19]

He et al. (802 developers, 196,212 pull requests) found that the share of pull requests with any human review fell from 89% to 68%, and the human review that remained was increasingly approval without comment.[12]
Substantive reviews with a human comment fell from about 39% to about 21% of pull requests while silent approvals stayed at about 50%; merge and revert rates and post-merge fixes stayed flat, which the authors call coarse quality proxies, adding that the merge rate says little about quality once review becomes lenient or automated.[12]

**Human review of monitor flags.** METR, whose embedded evaluation at Anthropic ran from 8 October to 11 December 2026, says its understanding is that humans review about 900–1,500 transcripts a month in any depth from Anthropic's asynchronous misalignment-monitoring pipeline, roughly 0.004–0.01% of the actions its first-stage classifier flagged (METR also estimates it as two reviewers each reading about 15–25 transcripts a day out of about 500–800k flags a day).[16]
Of the attacks METR planted in that pipeline, reviewers flagged none of the 17 round-1 attacks they were shown and five of the 17 deliberately sloppier round-2 ones, all five already blocked by a classifier, plus a blatant control attack.[16]
Round-1 attacks had been iterated against local copies of the monitors, *shown* means cited in a report the reviewers skim, and the reviewers knew a red team was active.[16]

## When more review isn't the answer

Adding checkers, reviewers or alerts is the obvious response; the findings below, several from settings other than code review, give none of them clear support, though the last cuts the other way.

- **A second checker.** In two flight-simulation experiments reported in Parasuraman and Manzey's review, one with non-pilots and one with 48 experienced pilots, adding a second crew member did not change the strength of automation bias.[5]
  In hospital medication administration, Koyama et al.'s systematic review of 13 studies found insufficient evidence that double checking, rather than single checking, is associated with fewer errors or less harm.[20]
- **More reviewers.** Peter Rigby and Christian Bird (2013) state as a convergent practice that two reviewers find an optimal number of defects, resting on earlier inspection research rather than a comparison of their own; in three Microsoft projects, comments about a change barely rose when more reviewers were active.[21]
- **More alerts.** Ancker et al., studying the alerts 112 primary care clinicians received from 2010 to 2013, found that the likelihood of accepting a clinical reminder dropped 30% for each additional reminder per encounter, comparing groups of clinicians, but found no evidence of an effect of workload as such.[22]
- **People against a classifier.** In Anthropic's study the classifier blocked far more of the planted commands than people did.[2]
  Bainbridge, writing about process control, concluded that monitoring for unlikely abnormalities has to fall to an automatic alarm system, then asked who notices when the alarm system is not working properly.[3]
- **Coverage that isn't care.** McIntosh et al. (2014; three open-source projects) found that review coverage had significant explanatory power in only two of the four releases studied, and that even components with 100% review coverage can have high post-release defect rates.[23]
- **Thinner review, on coarse measures.** He et al.'s quality proxies stayed flat as automated review replaced part of human review and the rest thinned, and the Claude Code team reports that the share reverted in Claude Code's own repository fell by more than 40% as merges more than doubled and most reading moved to machines (its own figures).[12][11]
  I recommend reading both as measures that didn't register harm, not as proof that thinner review is safe.
- **The other side.** Low coverage does go with more defects: the same McIntosh study estimates that components with low review coverage and low review participation have up to two and five additional post-release defects respectively (model estimates, the five for Qt 5.0.0 components where 84% or more of changes were self-approved).[23]

## Warning signs a team can see

None proves fatigue on its own; two or more together, as volume rises, are worth a closer look.

- **The approval rate creeping up** with nothing else showing the work got better, the pattern Yu et al. studied,[17] or prompts approved faster than they could be read.
- **Comments falling,** and silent approvals making up more of the review that remains, as at He et al.'s company.[12]
- **Review time per change falling as volume rises.**
- **A reviewer queue nobody can clear, or one reviewers call noisy;** longer queues went with more missed bugs at Mozilla,[8] and METR reports that staff working with the Anthropic pipeline call its output noisy, and that there is often a backlog of cases not deeply investigated, though people usually take at least a quick look.[16]
- **A named approver with no time set aside for approving.**

## What keeps review working

The diagram shows the chain this page describes, with the fixes below set beside the link each acts on.

```mermaid
flowchart TD
    A["More to review<br/>than people<br/>have time for"]
    B["Attention wears<br/>down, approvals<br/>become habit"]
    C["Problems pass<br/>with a person's<br/>sign-off"]
    FA["Size review to<br/>real capacity<br/><br/>Tier review<br/>by risk<br/><br/>Machine checks<br/>before people"]
    FB["Smaller changes<br/><br/>Have the person<br/>who directed<br/>the work<br/>review it<br/><br/>Sample and<br/>measure the<br/>reviewers"]
    FC["Never name a<br/>person as the<br/>guardrail<br/>without the<br/>time to do it"]
    A --> B --> C
    FA ~~~ FB ~~~ FC
```

- **Size review to real capacity.** I recommend counting what each reviewer is expected to read, whether changes, prompts or flags, and the minutes that leaves for each; if it doesn't fit, cut what reaches people, not the care they take.
  It rests on the queue and load findings above.[8][12]
- **Tier review by risk.** I recommend tiering review so that a person's full attention goes where a mistake costs most.
  The Claude Code team has a classifier set each change's risk tier, which decides how many people must approve, from none for the low tier (for authors on the repo's trusted list, once automated review and security checks are green) to two for the high; some paths always need a person, and an agent's approval never counts as a person's.[11]
  At two hospitals, compliance with moderately severe drug-interaction alerts, which worked much the same way at both, was 29% at the site that tiered alerts by severity against 10% (11% in the paper's table) where every alert interrupted (an observational comparison).[24]
- **Machine checks before people.** I recommend letting tests, analysers, sandboxes and AI review take everything they can before a person looks, and keeping what reaches people low in noise; someone still has to check the checks, including what they filter out.
  Google's Tricorder paper holds analysis results shown in code review to an effective false-positive rate under 10% (Google on its own tooling).[25]
  Anthropic says sandboxing cut Claude Code's permission prompts by 84% in its internal usage (its own figure),[10] and the Claude Code team moved most of the reading to machines.[11]
  Cherny says the answer to those prompts was auto mode, which asks another Claude instead of the person (a vendor's design).[27]
  Lauren Tan, at an AI company, argues that once a rule is a check in CI she no longer has to review coworkers' pull requests for it (her opinion, a vendor's view; speaker inferred).[29]
- **Smaller changes.** I recommend asking agents for small changes, one concern each, that a reviewer can read in one sitting.
  Sadowski et al. report that the median change at Google modifies 24 lines, that Google acknowledges a correlation between change size and review quality, and that its developers are strongly encouraged to make small changes.[26]
- **Have the person who directed the work review it.** I recommend making whoever directed the agent one of its reviewers, because they know what was asked, with a second reviewer still on risky changes.
  The Claude Code team does this, and understanding the change is the key aspect of review in Bacchelli and Bird's study.[11][13]
  Nufar Gaspar argues that review fatigue is much less annoying when you directed the work, and often bites when people didn't, since reviewing someone else's work is always more tiring than reviewing your own (her opinion).[30]
- **Sample and measure the reviewers.** I recommend measuring review like any other check: now and then plant a known problem, and track approval rates, comments and time per change for drift, using samples to measure review, not to replace it.
  Anthropic's study and METR's planted attacks did the first, and Yu et al. tracked approval and comments per review over time.[2][16][17]
- **Never name a person as the guardrail without the time to do it.** I recommend that anyone named as the check on an agent has the time for it planned and protected; otherwise the name risks becoming a moral crumple zone, there to take the blame for a system they had little control over.
  Hancock puts the onus for improvement on designers rather than blaming the person monitoring.[7]

In the [human at the helm](../1-understand/ai-glossary.md) way of working, people set the limits, make the judgement calls and own the outcomes.
I recommend sizing review so that those stay real, and letting machines carry the rest of the checking, rather than taking people out.

## Where it shows up in this handbook

- [AI failure modes: a pre-mortem checklist](../2-decide/ai-failure-modes-premortem.md#7-rubber-stamp-review), mode 7: rubber-stamp review.
- [What works with AI: practical lessons](../1-understand/ai-lunch-and-learn.md), slide 7: why human review doesn't scale.
- [Agent-written pull requests and agent autonomy](../5-run/agent-pr-policy.md#6-review-by-risk-tier), sections 6 and 9: review by risk tier, and review effort.
- [How much should an agent be trusted to do on its own?](../2-decide/how-much-autonomy-for-an-agent.md#at-every-step): review by risk at every step.
- [What to measure: AI metrics scorecard](../5-run/ai-metrics-scorecard.md): what near-zero override and pushback rates can hide.
- [Software factories](software-factories.md): merge gates scaled to risk, and output outrunning review.
- [What must be true before AI agents can act in production?](../6-lead/before-agents-act-in-production.md): people as a weak last line.

**Read next:** [Lessons from my harness](lessons-from-my-harness.md), or go back to the [handbook home](../README.md).

## Sources

[1] https://www.anthropic.com/engineering/claude-code-auto-mode — Anthropic, How we built Claude Code auto mode
[2] https://claude.com/resources/articles/auto-mode-default-in-claude-code — Anthropic (Claude), Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans (7 August 2026)
[3] https://web.archive.org/web/20140514053609/http://www.bainbrdg.demon.co.uk/Papers/Ironies.html — Lisanne Bainbridge, Ironies of Automation (Automatica 19(6), 1983; the author's web copy, Wayback snapshot of 14 May 2014)
[4] https://pmc.ncbi.nlm.nih.gov/articles/PMC1447540 — Heleen van der Sijs et al., Overriding of Drug Safety Alerts in Computerized Physician Order Entry (JAMIA 13(2), 2006)
[5] https://api-depositonce.tu-berlin.de/server/api/core/bitstreams/cafd2873-814b-4c59-bab1-addd42e249d2/content — Raja Parasuraman & Dietrich Manzey, Complacency and Bias in Human Use of Automation: An Attentional Integration (Human Factors 52(3), 2010)
[6] https://pmc.ncbi.nlm.nih.gov/articles/PMC7651899 — Lyell & Coiera, Automation bias and verification complexity: a systematic review (JAMIA, online 11 August 2016)
[7] https://peterhancock.ucf.edu/wp-content/uploads/sites/12/2013/03/190-In-search-of-vigilance-The-problem-of-iatrogenically-created-psychological-phenomena.pdf — P. A. Hancock, In Search of Vigilance: The Problem of Iatrogenically Created Psychological Phenomena (American Psychologist 68(2), 2013)
[8] https://plg.uwaterloo.ca/~migod/papers/2015/icsme15-OleksiiOlgaLatifa.pdf — Kononenko, Baysal, Guerrouj, Cao & Godfrey, Investigating Code Review Quality: Do People and Participation Matter? (ICSME 2015)
[9] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/bosu2015useful.pdf — Bosu, Greiler & Bird, Characteristics of Useful Code Reviews: An Empirical Study at Microsoft (MSR 2015)
[10] https://www.anthropic.com/engineering/claude-code-sandboxing — Anthropic, Making Claude Code safer with sandboxing (20 October 2025)
[11] https://claude.dev/blog/solving-code-review-at-anthropic — Anthropic (Claude Code team), How the Claude Code team does code review
[12] https://arxiv.org/html/2607.01904v4 — He et al., AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise ‘2×’ Mandate (arXiv 2607.01904v4)
[13] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ICSE202013-codereview.pdf — Alberto Bacchelli & Christian Bird, Expectations, Outcomes, and Challenges of Modern Code Review (ICSE 2013)
[14] https://arxiv.org/abs/2611.10058v1 — Wu et al., From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents (arXiv 2611.10058v1)
[15] https://estsjournal.org/index.php/ests/article/download/260/177 — Madeleine Clare Elish, Moral Crumple Zones: Cautionary Tales in Human-Robot Interaction (Engaging Science, Technology, and Society 5, 2019)
[16] https://metr.org/blog/2026-12-22-anthropic-control-assessment — METR, Anthropic monitoring and control assessment (22 December 2026)
[17] https://arxiv.org/abs/2606.22721v1 — Yu et al., Habituation at the Gate: Rising Approval and Declining Scrutiny in Human Review of AI Agent Code (arXiv 2606.22721v1, abstract; accepted at the KDD 2026 Workshop on Agentic Software Engineering)
[18] https://arxiv.org/html/2606.22721v1 — Yu et al., Habituation at the Gate: Rising Approval and Declining Scrutiny in Human Review of AI Agent Code (arXiv 2606.22721v1, full text)
[19] https://arxiv.org/html/2605.02273v1 — Duma et al., These Aren’t the Reviews You’re Looking For: How Humans Review AI-Generated Pull Requests (arXiv 2605.02273v1; accepted to EASE 2026)
[20] https://pmc.ncbi.nlm.nih.gov/articles/PMC7362775 — Koyama et al., Effectiveness of double checking to reduce medication administration errors: a systematic review (BMJ Quality & Safety, online 7 August 2019)
[21] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/rigby2013convergent.pdf — Peter C. Rigby & Christian Bird, Convergent Contemporary Software Peer Review Practices (ESEC/FSE 2013)
[22] https://pmc.ncbi.nlm.nih.gov/articles/PMC5387195 — Ancker et al., Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system (BMC Medical Informatics and Decision Making, 10 April 2017)
[23] https://posl.ait.kyushu-u.ac.jp/~kamei/publications/McIntosh_MSR2014.pdf — McIntosh, Kamei, Adams & Hassan, The Impact of Code Review Coverage and Code Review Participation on Software Quality (MSR 2014)
[24] https://pmc.ncbi.nlm.nih.gov/articles/PMC2605599 — Paterno et al., Tiering Drug-Drug Interaction Alerts by Severity Increases Compliance Rates (JAMIA 16(1), 2009)
[25] https://research.google.com/pubs/archive/43322.pdf — Sadowski, van Gogh, Jaspan, Söderberg & Winter, Tricorder: Building a Program Analysis Ecosystem (ICSE 2015)
[26] https://storage.googleapis.com/gweb-research2023-media/pubtools/4476.pdf — Sadowski, Söderberg, Church, Sipko & Bacchelli, Modern Code Review: A Case Study at Google (ICSE-SEIP 2018)
[27] https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=5077 — Boris Cherny and Katelyn Lesse (Anthropic), Lex Fridman Podcast #507 (recording)
[28] https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=1333 — Boris Cherny and Katelyn Lesse (Anthropic), Lex Fridman Podcast #507 (recording)
[29] https://www.youtube.com/watch?v=7_kbBlaCQ9k&t=2799 — Lauren Tan with Matt Palmer, Software factories, the future of engineering, and mindset with Lauren Tan, live stream on X (11 December 2026, recording)
[30] https://podcasters.spotify.com/pod/show/nlw/episodes/A-2027-AI-Strategy-Playbook-for-Your-Team-e3vem0n — Nathaniel Whittemore with Nufar Gaspar, A 2027 AI Strategy Playbook for Your Team, The AI Daily Brief podcast (30 December 2026), from 52:41
