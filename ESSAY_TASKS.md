# Ecosystem Trajectory Ranker: Key Evaluation Tasks

The ecosystem-trajectory-ranker requires exactly 3 tasks to fulfill its evaluation mandate. These tasks are designed to synthesize the eight dimensions outlined in ESSAY.md into a coherent, multi-layered assessment that balances depth with practical implementation constraints.

## Task 1: Ecosystem Health and Community Vitality Assessment

**Purpose**: Evaluate the current state of the library's ecosystem, focusing on community health, documentation richness, and ecosystem breadth.

**What this task evaluates**:

This task assesses whether the library is embedded in a healthy, vibrant ecosystem **right now**. It synthesizes multiple dimensions:

- **Community vitality**: Are there active contributors (not just stargazers)? How responsive are maintainers to issues and PRs? Is the community tone welcoming or toxic? What is the bus factor — could the project survive if key maintainers left?

- **Documentation and learning ecosystem**: Is there comprehensive official documentation (getting started, API reference, conceptual guides)? Beyond official docs, what is the richness of the third-party learning ecosystem — tutorials, blog posts, video courses, Stack Overflow answers? Can a developer encountering an error find solutions quickly?

- **Ecosystem breadth and integration depth**: How many plugins, extensions, and integrations exist? Are they well-maintained or abandoned? Does the library integrate deeply with major tools (build systems, IDEs, frameworks)? Is this library a standalone tool or has it become a platform that others build upon?

- **Technical foundation**: Is there evidence of technical quality through test coverage, CI rigor, and architecture that enables extension? Does the library have a good security track record with transparent vulnerability handling?

**Key discriminations**:

The task must distinguish between:
- **Surface metrics vs. genuine vitality**: 50,000 stars with no recent commits vs. 2,000 stars with weekly releases and active discussion
- **Quantity vs. quality in ecosystem**: 100 abandoned plugins vs. 10 well-maintained ones
- **Documentation quantity vs. usefulness**: Auto-generated API docs vs. conceptual explanations and real-world examples
- **Corporate backing as asset vs. risk**: Well-funded but dependent on a single company's whims vs. diverse organizational contributors

**Output**: A normalized score [0-1] where higher scores indicate a richer, healthier current ecosystem. This task captures the "if I adopt this library today, what ecosystem am I joining?" dimension.

---

## Task 2: Adoption Trajectory and Momentum Evaluation

**Purpose**: Evaluate the library's trajectory — whether it is gaining or losing momentum, and whether that trend is likely to continue.

**What this task evaluates**:

This task is the heart of the "trajectory" in ecosystem-trajectory-ranker. It looks beyond current state to predict future health:

- **Adoption momentum**: Is download/install volume growing, flat, or declining? The derivative (rate of change) matters more than absolute numbers. A library with 1,000 monthly downloads growing 100% YoY may be a better bet than one with 100,000 downloads declining 10% YoY.

- **Mindshare trends**: Is the library gaining or losing mentions in blog posts, conference talks, job postings, and developer surveys? Mindshare is a leading indicator — it precedes adoption. Are developers talking about migrating *to* this library or *away* from it?

- **New vs. legacy adoption**: Are new projects choosing this library, or is usage primarily in legacy codebases that haven't migrated away? The age distribution of adopters reveals whether momentum is fresh or fading.

- **Comparative trajectory**: How does growth compare to direct competitors? A library growing 20% annually in a category growing 50% is actually losing ground. Is this library winning or losing the competitive race for its niche?

- **Hype vs. sustained growth**: Can the task distinguish between a temporary spike after a conference talk vs. sustained, compounding growth? Hype cycles create false momentum signals; genuine adoption shows steady, sustained increases.

**Key discriminations**:

The task must distinguish between:
- **Hype cycles vs. genuine adoption**: Spiky popularity after a trendy conference talk vs. steady sustained growth
- **Growing with vs. losing to the category**: 20% growth in a 50% growth category = relative decline
- **Mindshare leading vs. lagging**: Increasing blog mentions preceding download growth vs. declining buzz despite current high usage
- **Paradigm shift vs. library quality**: jQuery declining because SPAs displaced its paradigm vs. a library declining due to poor maintenance

**Output**: A normalized score [0-1] where higher scores indicate stronger positive trajectory and momentum. This task captures "if I adopt this library today, will the ecosystem be stronger or weaker in 2-3 years?"

---

## Task 3: Sustainability and Long-Term Resilience Assessment

**Purpose**: Evaluate the structural sustainability of the library — whether it has the institutional backing, governance, API stability, and resilience to survive long-term.

**What this task evaluates**:

This task assesses the factors that determine whether a library can survive the inevitable challenges of long-term maintenance:

- **Institutional backing and funding**: What is the funding model (corporate, foundation, donations, none)? Each has different risk profiles. Is there organizational diversity among contributors, or is it all employees of one company vulnerable to strategy shifts? Does a commercial ecosystem exist around the library, creating economic incentives for continued investment?

- **Governance and succession**: Is there a clear governance model? Multiple maintainers with merge access? Evidence of succession planning? Or is this a single-maintainer project one "hit by a bus" away from abandonment?

- **API stability and maturity**: Does the library follow semantic versioning rigorously? Are breaking changes rare and well-managed with migration paths? Or are there frequent breaking changes imposing constant maintenance burden on users? What is the version history — long stability at major versions or rapid churn through v4, v5, v6?

- **Maintainer health and burnout signals**: Are there signs of maintainer burnout (slowing responsiveness, aggressive community interactions, pleas for funding)? Or does the maintainer team seem sustainable and well-supported?

- **Resilience to paradigm shifts**: Can the library adapt to ecosystem transitions (e.g., TypeScript adoption, new frameworks, platform changes)? Or is it locked into a declining paradigm?

**Key discriminations**:

The task must distinguish between:
- **Stability vs. stagnation**: A library at v1.x for three years with regular minor releases (stable) vs. no releases in 18 months (dead)
- **Corporate backing as strength vs. vulnerability**: Well-resourced but tied to company strategy vs. foundation-backed independence
- **Breaking changes as design debt vs. churn**: Necessary breaking changes to fix fundamental mistakes vs. gratuitous API churn
- **Single maintainer dedication vs. bus factor risk**: A committed solo maintainer (risk) vs. distributed maintainer team (resilience)

**Output**: A normalized score [0-1] where higher scores indicate greater long-term sustainability and resilience. This task captures "if I adopt this library today, will it still be maintained and viable in 5-10 years?"

---

## How the Three Tasks Work Together

These three tasks provide complementary lenses on the same question: **which library should I choose?**

1. **Task 1 (Ecosystem Health)** answers: "What am I getting **today** if I choose this library?" It evaluates the richness of the current ecosystem — documentation, community, integrations, technical quality.

2. **Task 2 (Trajectory)** answers: "Will this ecosystem be **better or worse** in the future?" It evaluates momentum, adoption trends, and competitive positioning to predict trajectory.

3. **Task 3 (Sustainability)** answers: "Will this library **still exist and be maintained** years from now?" It evaluates institutional backing, governance, API stability, and resilience factors.

A library could score high on Task 1 (rich ecosystem today) but low on Task 2 (declining trajectory) and Task 3 (poor sustainability) — this describes a legacy library like jQuery in 2024: rich ecosystem, but fading relevance.

A library could score low on Task 1 (nascent ecosystem) but high on Task 2 (explosive growth) and moderate on Task 3 (foundation-backed) — this describes an emerging library that may be worth betting on despite current gaps.

The combination of all three scores provides a nuanced view that captures the full temporal dimension: current state, future trajectory, and long-term resilience.

## Context Sensitivity

All three tasks must be **context-aware** when the optional `context` input is provided. The same library might rank differently for:
- A weekend hobby project vs. enterprise infrastructure
- A TypeScript-native team vs. JavaScript-only team  
- A project requiring proven stability vs. one that can tolerate bleeding-edge risk
- A short-term prototype vs. a decade-long commitment

The tasks should weight dimensions differently based on context. For enterprise infrastructure, Task 3 (sustainability) weighs heavily. For a fast-moving startup, Task 2 (trajectory) may matter most. For a developer learning a new stack, Task 1 (ecosystem richness) drives the decision.

## Evaluation Philosophy

Each task evaluates through the lens of **observable signals**, not assumptions:

- Don't assume GitHub stars = usage
- Don't assume corporate backing = safety  
- Don't assume version number = maturity
- Don't assume documentation pages = useful docs
- Don't assume growth rate = sustainable growth

Each task must be **skeptical but fair** — alert to common pitfalls (hype cycles, vanity metrics, survivorship bias) while recognizing genuine strengths (momentum, network effects, institutional commitment).

The output scores form a probability distribution, inherently comparative rather than absolute. The function ranks libraries against **each other in context**, not against a universal standard.

---

This three-task architecture balances comprehensiveness with implementation feasibility, covering the eight dimensions from ESSAY.md through three well-scoped, independently evaluable tasks that together provide a robust, defensible ranking of library ecosystem trajectory.
