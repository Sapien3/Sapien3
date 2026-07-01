# Bahaa Rizk

Engineer in Amsterdam. I build systems where AI agents do real work — reliably, cheaply, and mostly without me.

**Days** — engineering AI-driven company discovery at [SalesHunt](https://saleshunt.ai): search & relevancy, agent pipelines, and the chat surfaces that drive them.

**Nights** — a personal Life OS: a native Android app plus an agent broker on a VM, so coding agents, language & chess coaches, and my own life data are all drivable from my phone. Private for now.

## The thesis I keep coming back to

Intelligence has two timescales. Frontier models are for **judgment at design time** — writing the harnesses, rubrics, evals, and skills that encode it. Cheap models **execute inside those artifacts** at near-zero marginal cost. The economics of software, applied to intelligence: the expensive engineer writes the program once; the program runs forever. The harness is the moat; the model is the CPU.

How that looks in my daily practice:

- **Multi-model fleets** — Claude tiers routed by cost-of-judgment, Codex as the bulk implementer, adversarial cross-checks between independent engines before committing to a decision
- **Everything gated** — test-gated deploys, drill-based review (*prove it against reality, not by reading the diff*), eval sets before any model downgrade
- **Compiled judgment** — the durable output of an expensive session is never the chat; it's the skill, rubric, or harness that outlives it

Working on opening parts of this up — the deliberation primitives and the orchestration doctrine first.
