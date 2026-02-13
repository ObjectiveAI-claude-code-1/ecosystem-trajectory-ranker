# Ecosystem Trajectory Ranker

A sophisticated ranking function that evaluates software libraries across three critical dimensions: ecosystem richness, adoption momentum, and long-term sustainability.

## Overview

Choosing a software library is one of the most consequential technical decisions in software development. While many evaluation frameworks focus on individual features or metrics, ecosystem-trajectory-ranker recognizes that the best library choice depends on understanding the full landscape of community health, adoption trends, and institutional resilience.

This function synthesizes complex, multi-dimensional signals into actionable rankings that help developers, architects, and engineers make informed technology choices.

## How It Works

The function evaluates each library across three independent but complementary dimensions:

### Task 1: Ecosystem Health and Community Vitality
Assesses the **current state** of a library's ecosystem:
- Active, diverse contributors (not just stargazers)
- Documentation richness (official + third-party tutorials)
- Ecosystem breadth (plugins, integrations, extensions)
- Technical foundation quality (tests, CI, architecture)

### Task 2: Adoption Trajectory and Momentum  
Evaluates the **direction of movement**:
- Download/installation growth rate
- Mindshare trends (blog posts, conference mentions, jobs)
- New vs legacy adoption patterns
- Comparative trajectory vs direct competitors
- Sustained growth vs hype cycles

### Task 3: Sustainability and Long-Term Resilience
Predicts **long-term viability** over 5-10 years:
- Institutional backing and funding models
- Governance clarity and maintainer diversity
- API stability and version discipline
- Maintainer health (burnout signals)
- Resilience to ecosystem transitions

## Input Format

```json
{
  "items": [
    "Library description (text, image, audio, video, or composite)",
    "Another library description",
    ...
  ],
  "context": {
    "project_type": "enterprise|startup|prototype|hobby|education",
    "time_horizon": "months|1-2 years|5+ years",
    "team_size": "solo|small|large",
    "stack_constraints": "TypeScript-first, Python 3.10+, etc."
  }
}
```

- `items`: Array of 2+ library descriptions (required)
- `context`: Optional project context that influences weighting

## Output Format

Array of normalized scores [0-1], one per library, where:
- Higher scores indicate better ecosystem richness and trajectory
- Scores form a probability distribution (sum ≈ 1.0)
- Scores are inherently comparative (relative ranking within the input set)

## Design Philosophy

This function embodies several core principles:

### Observable Signals Over Assumptions
- GitHub stars ≠ active usage
- Corporate backing = resources AND strategic risk
- Version numbers ≠ maturity
- Documentation pages ≠ useful docs
- Growth rate ≠ sustainable growth

### Multi-Dimensional Analysis
No single metric captures library quality. The three-task architecture ensures:
- A rich ecosystem today (Task 1) + declining trajectory (Task 2) = legacy library (jQuery)
- Small ecosystem (Task 1) + explosive growth (Task 2) + foundation backing (Task 3) = emerging opportunity
- Mature ecosystem + stable API + diverse funding = long-term safe choice

### Context Sensitivity
The same library ranks differently for:
- Enterprise infrastructure (sustainability weighted heavily)
- Fast-moving startup (trajectory weighted heavily)
- Educational project (ecosystem documentation matters most)
- Solo developer (total ecosystem size matters less)

## Example Usage

Comparing Python web frameworks for an enterprise project:

```json
{
  "items": [
    "Django: 20 years old, foundation-backed, massive ecosystem, excellent documentation, mature API, slow growth",
    "FastAPI: Modern, 150% YoY growth, excellent docs, foundation backing, emerging but proven at scale",
    "Flask: Minimal but well-designed, stable, niche adoption, minimal community growth"
  ],
  "context": {
    "project_type": "enterprise",
    "time_horizon": "5+ years",
    "team_size": "large"
  }
}
```

Expected result: Django likely highest (resilience), FastAPI moderate (good trajectory but less proven), Flask lowest (limited enterprise appeal).

## Evaluation Criteria

Each task uses calibrated response scales to avoid false precision:

- **Task 1** (Ecosystem): 5-level scale (Poor → Exceptional)
- **Task 2** (Trajectory): 4-level scale (Declining → Surging)
- **Task 3** (Sustainability): 6-level scale (Fragile → Highly Durable)

Response scoring:
- Task 1: [0.01, 0.25, 0.5, 0.75, 1.0] - pyramid weighting
- Task 2: [0.0, 0.33, 0.67, 1.0] - asymmetric (emphasizes growth)
- Task 3: [0.0, 0.2, 0.4, 0.6, 0.8, 1.0] - linear hexagon

Scores are normalized to probability distribution summing to ~1.0.

## Key Insights

### Trajectory Over Magnitude
- 1,000 monthly downloads with 100% YoY growth > 100,000 downloads with -10% decline
- Momentum is the first derivative of adoption; it predicts future state better than current state

### Community Network Effects
- Healthy ecosystems self-reinforce: more users → more contributors → more plugins → more users
- Winner-take-most dynamics in many library categories identify which libraries crossed tipping point

### Hype Cycles vs Sustained Growth
- Spiky popularity (conference talks) differs from compounding growth (consistent YoY increases)
- Mindshare precedes adoption; both should be considered

### Paradigm Shifts vs Quality Issues
- jQuery declining due to SPA paradigm shift ≠ jQuery declining due to poor maintenance
- Context matters: a library may be declining not because it's bad but because its whole category is

## Multimodal Support

The function accepts library descriptions in multiple formats:
- **Text**: README excerpts, feature lists, GitHub descriptions
- **Image**: Screenshots, architecture diagrams, feature matrices
- **Audio**: Podcast discussions, conference talk summaries
- **Video**: Tutorial demos, maintainer talks, feature presentations
- **Composite**: Any combination of the above

This enables rich, nuanced descriptions beyond text alone.

## Limitations and Assumptions

This function:
- Ranks libraries against **each other** in context, not against universal absolute standards
- Relies on available information about the library (may be incomplete for newer or niche projects)
- Cannot predict unforeseen events (funding loss, maintainer health crisis, paradigm shifts)
- Reflects community signals as of evaluation time (rapidly changing environments may age quickly)
- Is meant to **inform** human judgment, not replace it

## Further Reading

See ESSAY.md for deep philosophical grounding on ecosystem evaluation, the eight dimensions of library assessment, and the principles guiding this function's design.

See ESSAY_TASKS.md for detailed descriptions of each task, the signals it evaluates, and the discrimination challenges it addresses.
