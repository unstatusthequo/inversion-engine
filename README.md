# inversion-engine

A Claude skill that runs structured inversion analysis on any plan, strategy, or decision -- mapping every path to failure so the path to success becomes obvious by elimination. Idea first presented by @MillieMarconnni on X. 

## What This Is

A custom skill for Claude (compatible with Claude.ai, Claude Code, and the Claude API) that implements a 5-phase inversion analysis framework. Instead of brainstorming about what could go wrong, the skill systematically reconstructs failure forensically, scores each failure mode quantitatively, and produces actionable deliverables.

Based on Charlie Munger's inversion method ("Tell me where I'm going to die, so I'll never go there"), extended with:

- FMEA risk scoring (Severity x Probability x Detectability = Risk Priority Number)
- Cumulative phase chaining (each phase receives all prior outputs as context)
- Adversarial red-teaming with structural countermeasure validation
- Comparative mode for evaluating competing strategies side by side
- Iterative updates without re-running the full analysis from scratch
- Deliverable generation (scored risk registers and decision briefs, not just conversation)

## The 5 Phases

**Phase 1: Pre-Mortem Reconstruction** -- Assumes total failure at a defined time horizon and works backward. Identifies the sealing decision, the earliest ignored warning sign, the untested assumption, and the silent dissenter. Ranks causes by how invisible they would have been at the point of commitment.

**Phase 2: Hostile Analyst Blueprint** -- Adopts the perspective of an adversary engineering the most efficient path to slow, plausible, undetected failure. Identifies destructive habits that feel productive, vanity metrics that displace real measurement, and optimizations that weaken the core. Then inverts every item into a concrete operating directive.

**Phase 3: Assumption Stress Test** -- Audits every stated and unstated assumption in the plan. For each assumption, identifies the specific real-world conditions (market, team, timing, dependency, behavior) under which it collapses, and surfaces the earliest detectable signal. Scores each assumption on Fragility, Testability, and Blast Radius.

**Phase 4: Second-Order Failure Map** -- Maps failures in two layers. Layer 1 captures obvious risks. Layer 2 captures failures that emerge specifically because Layer 1 was partially fixed -- patches that create new vulnerabilities, solutions that relocate problems. Documents why each Layer 2 failure is harder to detect than its Layer 1 origin.

**Phase 5: Inversion Close** -- Converts every failure path into a specific, observable, recurring, structural countermeasure. Scores countermeasures by coverage (how many failure paths each one neutralizes). Identifies the top 3 protective behaviors that, if maintained, make the largest number of failure paths impossible. Red-tests each countermeasure for durability.

## What It Produces

Two primary deliverables:

**Risk Register** -- A structured table with columns for: ID, Failure Mode, Phase Identified, Severity (1-10), Probability (1-10), Detectability (1-10), RPN (S x P x D), Earliest Signal, Countermeasure, and Status. Sorted by RPN descending.

**Decision Brief** -- A concise summary containing: top 3 failure paths by RPN, the 3 protective behaviors from Phase 5, a Go / No-Go / Conditional-Go recommendation with stated conditions, and open questions that could not be resolved by analysis alone.

## Installation

### Claude.ai (Pro, Max, Team, Enterprise)

1. Download `inversion-engine.zip` from this repository (or clone and zip the `inversion-engine/` directory).
2. Go to Settings > Customize > Skills.
3. Upload the ZIP file. The ZIP must contain the `inversion-engine/` folder at root.
4. The skill activates automatically when you ask Claude to stress test a plan, run a pre-mortem, do failure analysis, red team a strategy, or any variation of "help me figure out how this fails."

### Claude Code

Option A -- Clone this repo and copy the skill directory:
```bash
git clone https://github.com/unstatusthequo/inversion-engine.git
cp -r inversion-engine/inversion-engine/ ~/.claude/skills/inversion-engine/
```

Option B -- Place in a project repo to share with collaborators:
```bash
cp -r inversion-engine/inversion-engine/ /path/to/your/project/.claude/skills/inversion-engine/
```

Claude Code watches skill directories and picks up changes without restart.

### Claude API

Upload via the `/v1/skills` endpoints. See Anthropic's Skills API documentation for details.

## Usage Examples

**Example 1 -- Full analysis on a single plan:**

> I'm planning to launch a new SaaS product targeting mid-market HR teams. Run a full inversion analysis on this go-to-market plan: [paste plan]

**Example 2 -- Comparative analysis:**

> I have two strategic options for expanding into the European market. Compare them using inversion analysis. Option A: [describe]. Option B: [describe].

**Example 3 -- Iterative update:**

> We ran an inversion analysis last week on our fundraising strategy. New information: our lead investor just pulled out. Update the risk register with this change and re-run Phases 3-5.

## Operational Modes

- **Full Analysis (default):** Runs all 5 phases sequentially with cumulative context chaining. Produces the complete risk register and decision brief.
- **Single Phase / Subset:** User can request any individual phase or combination. Useful for targeted analysis when the full pipeline is not needed.
- **Comparative Mode:** Runs the full pipeline on two or more competing strategies independently, then produces a side-by-side comparison of risk profiles, unique vs. shared failure paths, and relative risk assessment.

## Domain Adaptability

The skill is domain-agnostic by default. Users can inject domain-specific context (industry failure patterns, regulatory constraints, technical dependencies, prior experience) at any point during the analysis. The skill incorporates domain knowledge as seeded failure modes and adjusts scoring accordingly. If domain context is not provided, the skill runs on general reasoning and flags assumptions that would benefit from domain-specific input.

## Iteration Support

The skill supports iterative updates without re-running from scratch:

- **New information:** Re-runs affected phases and propagates changes downstream. Prior findings are preserved with change tracking.
- **Domain injection:** User adds domain-specific failure modes after initial results. New modes are scored, and Phase 5 is re-run to update protective behaviors.
- **Comparative pivot:** User decides to compare the analyzed plan against an alternative after initial analysis is complete.

Updated risk registers mark entries as [UPDATED], [NEW], or [RESOLVED] with audit trail.

## File Structure

```
inversion-engine/
  SKILL.md                              # Skill orchestration, workflow, output format
  references/
    inversion-framework.md              # Full 5-phase methodology and scoring definitions
```

## Contributing

Contributions welcome. If you extend the framework (additional phases, alternative scoring models, domain-specific reference files), open a PR with a clear description of what changed and why.

## License

MIT License. See LICENSE file.
