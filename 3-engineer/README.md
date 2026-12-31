# 3. Engineer

The disciplines under every AI system: context engineering (prompts included), harness, loop and eval engineering, software factories, domain knowledge for coding agents, and multi-agent orchestration; how they fit together, when they arrived, and first-hand lessons from building them; and review fatigue, the risk when people are asked to check more agent output than they have time for.

Read in this order:

1. **[The big picture](the-big-picture.md)** (5 min): A map of the engineering disciplines around a model, what each one is for, and where each part of this handbook sits on it.
2. **[How the ideas arrived](how-the-ideas-arrived.md)** (5 min): A timeline of when each engineering idea was named or caught on, with my own path through them alongside.
3. **[Prompt engineering](prompt-engineering.md)** (5 min): What prompt engineering is, why I now treat it as part of context engineering, and the principles that still hold.
4. **[Context engineering](context-engineering.md)** (10 min): What context engineering is: deciding what the model sees at each step, and the principles for doing it well.
5. **[Harness engineering](harness-engineering.md)** (15 min): The deep page: the code around a model that makes one run reliable, from budgets and stopping rules to structured output and prompt-injection defences.
6. **[Loop engineering](loop-engineering.md)** (5 min): What loop engineering is: running an agent many times and improving it from one run to the next.
7. **[Software factories](software-factories.md)** (15 min): What a software factory is in the 2026 sense — loop engineering run as a standing system across a team's whole flow of work — how one is built, and what the evidence says.
8. **[Domain knowledge for coding agents](domain-knowledge-for-agents.md)** (10 min): What coding agents should be told about a business domain and what to leave to the code, how agents come to understand a codebase, and why prose about code goes stale.
9. **[Eval engineering](eval-engineering.md)** (4 min): What eval engineering is: measuring AI runs so changes can be judged, with a pointer to the evals playbook for the practice.
10. **[Multi-agent orchestration](multi-agent-orchestration.md)** (5 min): How several agents are connected and coordinated, and the principles for when and how to do it.
11. **[Review fatigue](review-fatigue.md)** (10 min): Why human review can stop catching problems once agents produce work at volume, what the evidence says, and what keeps review working.
12. **[Lessons from my harness](lessons-from-my-harness.md)** (5 min): First-person lessons from building an agent harness: what held up, what didn't, and why.
13. **[Lessons from my evals framework](lessons-from-my-evals-framework.md)** (5 min): First-person lessons from building an evals framework, written as general principles.
14. **[Lessons from running agent squads](lessons-from-running-agent-squads.md)** (5 min): First-person lessons from running teams of AI agents that work together on real tasks.

[Back to the handbook home](../README.md)
