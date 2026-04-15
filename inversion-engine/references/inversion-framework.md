# Inversion Framework: 5-Phase Methodology

This document defines each phase of the inversion analysis. Phases execute
sequentially. Each phase receives all prior phase outputs as cumulative context.

---

## Phase 1: Pre-Mortem Reconstruction

### Objective
Assume the subject (plan, strategy, decision) has completely failed at a
defined time horizon. Reconstruct the forensic post-mortem working backward
from total failure.

### Time horizon
Use the user's stated timeline if provided. If not stated, default to 18 months
for business/strategic plans, 12 months for product launches, 6 months for
tactical decisions. State the assumed horizon explicitly.

### Procedure

1. Identify the single decision that sealed the failure. Not a category of
   decisions -- one specific, nameable choice.
2. Identify the warning sign that appeared earliest but was rationalized away.
   Describe who would have seen it and why they dismissed it.
3. Identify the core assumption that was never tested. Describe what testing
   it would have looked like and why it was skipped.
4. Identify the stakeholder who had the dissenting information but did not
   escalate it. Describe the structural reason they stayed silent (incentive
   misalignment, hierarchy, diffusion of responsibility).
5. Rank the top 5 causes of failure by invisibility at launch. Invisibility
   means: how likely is it that the team would have been unaware of this risk
   at the point of commitment?

### Output schema

```
PHASE 1 FINDINGS
================

Time Horizon: [N months]
Subject: [concise label]

Sealing Decision:
  Description: [specific decision]
  When it would occur: [month/stage]
  Why it seems reasonable at the time: [rationale]

Earliest Ignored Signal:
  Signal: [what the warning looks like]
  Who sees it: [role/person]
  Why dismissed: [rationalization mechanism]

Untested Assumption:
  Assumption: [statement]
  Test method: [what validation looks like]
  Why skipped: [structural reason]

Silent Dissenter:
  Who: [role/position]
  What they know: [information]
  Why silent: [structural incentive]

Top 5 Causes by Invisibility (most invisible first):
  1. [Cause] -- Invisibility rationale: [why hidden at launch]
  2. ...
```

---

## Phase 2: Hostile Analyst Blueprint

### Objective
Adopt the perspective of an adversary whose sole objective is to engineer
the most efficient path to failure. Not dramatic, catastrophic failure --
slow, plausible, undetected failure that mimics progress until collapse.

### Procedure

1. Identify 3-5 habits or practices that feel productive but accelerate
   failure. For each, explain the mechanism by which it creates damage
   while appearing beneficial.
2. Identify 3-5 vanity metrics the team would likely track that measure
   activity rather than outcomes. For each, name the real metric it
   displaces and what tracking the vanity metric conceals.
3. Identify 2-3 optimizations that strengthen a visible surface while
   weakening the structural core. Describe the tradeoff being made
   invisibly.
4. Invert every item. For each destructive element, write its logical
   inverse as a concrete, implementable directive. The inversion must be
   specific enough to act on immediately -- not a principle, a behavior.

### Output schema

```
PHASE 2 FINDINGS
================

Destructive Habits (appear productive, accelerate failure):
  1. Habit: [description]
     Damage mechanism: [how it hurts while looking helpful]
     --> INVERTED DIRECTIVE: [specific counter-behavior]
  2. ...

Vanity Metrics (measure noise, conceal signal):
  1. Vanity metric: [what gets tracked]
     Real metric displaced: [what should be tracked instead]
     What it conceals: [the hidden deterioration]
     --> INVERTED DIRECTIVE: [what to measure and how]
  2. ...

Core-Weakening Optimizations:
  1. Optimization: [what gets improved visibly]
     Structural cost: [what weakens invisibly]
     --> INVERTED DIRECTIVE: [how to protect the core]
  2. ...
```

---

## Phase 3: Assumption Stress Test

### Objective
Audit every assumption embedded in the subject. For each, identify the
specific real-world conditions under which it collapses. Then surface the
earliest detectable signal that those conditions are materializing.

This is not pessimism. It is an early warning system.

### Procedure

1. Extract every assumption from the subject. These include stated
   assumptions and unstated ones -- things taken for granted without
   being articulated. Common unstated assumptions: the team stays intact,
   the market does not shift, the technology works as advertised, funding
   remains available, regulations do not change, key dependencies deliver
   on time, the user/customer behaves as modeled.
2. For each assumption, define the collapse condition across five
   dimensions. Not all dimensions apply to every assumption -- only
   populate the relevant ones:
   - Market: what market shift breaks this assumption
   - Team: what team event breaks this assumption
   - Timing: what timing change breaks this assumption
   - Dependency: what external dependency failure breaks this assumption
   - Behavior: what unexpected user/customer/stakeholder behavior breaks it
3. For each collapse condition, identify the earliest detectable signal.
   The signal must be observable (something you can see, measure, or hear
   about) rather than theoretical.

### Scoring

After identifying collapse conditions, score each assumption:

- **Fragility (1-10)**: how many distinct collapse conditions exist.
  1 = only breaks under extreme circumstances. 10 = breaks under many
  plausible scenarios.
- **Testability (1-10)**: how easy it is to validate this assumption
  before committing. 1 = can be validated cheaply in days.
  10 = cannot be validated without full commitment.
- **Blast radius (1-10)**: if this assumption fails, how much of the
  overall plan collapses with it. 1 = minor adjustment needed.
  10 = plan is unrecoverable.

Flag any assumption scoring 8+ on all three dimensions as a
"critical blind spot."

### Output schema

```
PHASE 3 FINDINGS
================

Assumptions Identified: [count]
Critical Blind Spots: [count]

Assumption Register:
  ID | Assumption | Fragility | Testability | Blast Radius | Status
  A1 | [text]     | [1-10]    | [1-10]      | [1-10]       | [Critical/Watch/Stable]
  ...

Detail per assumption:
  A1: [Assumption text]
    Collapse conditions:
      Market: [condition or N/A]
      Team: [condition or N/A]
      Timing: [condition or N/A]
      Dependency: [condition or N/A]
      Behavior: [condition or N/A]
    Earliest signal: [observable indicator]
    Validation method: [how to test before committing, if possible]
```

---

## Phase 4: Second-Order Failure Map

### Objective
Map failures in two layers. Layer 1 captures the obvious risks -- things
the team already worries about. Layer 2 captures the failures that emerge
specifically because Layer 1 was partially fixed. These are the patch
vulnerabilities: solutions that relocate the problem, compress it, or
create new failure surfaces.

Layer 2 failures are almost always harder to detect because the team
believes the problem has been addressed.

### Procedure

1. From Phases 1-3, extract every identified failure mode. These constitute
   Layer 1.
2. For each Layer 1 failure, ask: if the team implements the most obvious
   fix for this, what new failure does that fix create? Consider:
   - Resource reallocation: fixing A starves B
   - Complexity injection: the fix adds moving parts that can break
   - False confidence: the fix creates a belief that the problem is solved
     when it has merely moved
   - Incentive distortion: the fix changes what people optimize for
   - Delayed onset: the fix works short-term but compounds a worse version
     of the original problem
3. For each Layer 2 failure, explain why it is harder to catch than the
   Layer 1 failure it derives from.

### Output schema

```
PHASE 4 FINDINGS
================

Second-Order Failure Chain:
  L1-1: [First-order failure]
    Likely fix: [what the team would do]
    --> L2-1: [Second-order failure created by the fix]
        Why harder to catch: [detection difficulty]
        Earliest signal: [observable indicator]

  L1-2: [First-order failure]
    Likely fix: [what the team would do]
    --> L2-2a: [Second-order failure A]
        Why harder to catch: [reason]
    --> L2-2b: [Second-order failure B]
        Why harder to catch: [reason]
  ...
```

---

## Phase 5: Inversion Close

### Objective
Take the complete failure map from Phases 1-4 and run it in reverse.
Convert every failure path into a specific, observable, daily behavior
or structural system that makes that failure path impossible or
immediately detectable.

This is mechanism design, not motivation. The output is not "try harder"
or "be more careful." It is concrete operational commitments.

### Procedure

1. For every major failure path identified across Phases 1-4, write
   its logical inverse as a specific countermeasure. The countermeasure
   must be:
   - Observable: someone can verify whether it is happening
   - Recurring: it is a practice or system, not a one-time action
   - Structural: it does not depend on individual willpower or memory

2. Score each countermeasure for coverage: how many distinct failure
   paths does it neutralize? Some countermeasures are narrow (they
   prevent one specific failure). Others are broad (they structurally
   prevent entire categories of failure).

3. Rank countermeasures by coverage. Identify the top 3 that, if
   protected, make the largest number of failure paths impossible.

4. For each of the top 3, define:
   - What it looks like when it is working
   - What it looks like when it is degrading
   - The trigger that should prompt escalation

### Red-Team Validation

Before finalizing, pressure-test the top 3 countermeasures:
- Can each be circumvented by rational actors following their own
  incentives?
- Does each survive a change in leadership or team composition?
- Does each remain effective if the plan's scope doubles?

If a countermeasure fails any of these tests, flag it as "fragile
countermeasure" and propose a hardened alternative.

### Output schema

```
PHASE 5 FINDINGS
================

Countermeasure Register:
  ID | Failure Paths Covered | Countermeasure | Coverage Score
  C1 | FM-1, FM-3, FM-7      | [description]  | [count]
  C2 | FM-2, FM-5             | [description]  | [count]
  ...

Top 3 Protective Behaviors:

  1. [Countermeasure label]
     What it covers: [list of failure paths neutralized]
     Working state: [observable indicator of health]
     Degrading state: [observable indicator of erosion]
     Escalation trigger: [when to act]
     Red-team result: [Pass / Fragile -- if fragile, state why and
                        propose hardened alternative]

  2. ...
  3. ...
```

---

## Consolidated Risk Register (Final Output)

After all phases complete, compile the master risk register. Every failure
mode from every phase appears here, deduplicated and scored.

### FMEA Scoring

Each failure mode receives three scores:

- **Severity (S, 1-10)**: impact if this failure occurs.
  1 = minor inconvenience. 10 = total, unrecoverable failure.
- **Probability (P, 1-10)**: likelihood of occurrence given current plan.
  1 = requires extraordinary unlikely conditions. 10 = near certain
  without intervention.
- **Detectability (D, 1-10)**: difficulty of detecting onset before
  damage is done. 1 = obvious, impossible to miss. 10 = invisible
  until catastrophic.

**Risk Priority Number (RPN) = S x P x D**

Maximum RPN = 1000. Minimum = 1.

### Interpretation guidance

- RPN > 500: critical risk, requires structural countermeasure before
  proceeding
- RPN 200-500: significant risk, requires monitoring system and
  contingency plan
- RPN 100-200: moderate risk, requires awareness and periodic review
- RPN < 100: low risk, acknowledge and accept

These thresholds are prioritization aids. They do not represent statistical
probabilities and should not be presented as precise measurements. Their
value is in relative ranking -- which risks deserve attention first.

### Scoring integrity

- Do not assign scores to failure modes that depend on information the
  user has not provided. Mark these as "unscored -- requires domain input"
  with a note explaining what information is needed.
- Do not default to middle-of-the-road scores (5/5/5) to avoid appearing
  biased. If you lack information to differentiate, say so rather than
  assigning undifferentiated scores.
- When the user provides domain context that changes a score, update the
  score and note the prior value and the reason for the change.

---

## Decision Brief Template

The final deliverable, produced after Phase 5 completes.

```
INVERSION ANALYSIS: DECISION BRIEF
====================================

Subject: [plan/strategy/decision label]
Date: [analysis date]
Time Horizon: [N months]
Mode: [Full Analysis / Comparative / Single Phase]

EXECUTIVE SUMMARY
------------------
Total failure paths identified: [count]
Critical risks (RPN > 500): [count]
Significant risks (RPN 200-500): [count]
Critical blind spots (Phase 3): [count]
Second-order failures identified (Phase 4): [count]

TOP 3 RISKS BY RPN
--------------------
1. [FM-ID] [Label] -- RPN: [score]
   Mechanism: [one sentence]
   Earliest signal: [observable indicator]
   Countermeasure: [assigned countermeasure ID and label]

2. ...
3. ...

TOP 3 PROTECTIVE BEHAVIORS
----------------------------
1. [Countermeasure label]
   Covers: [N] failure paths
   Health indicator: [what to monitor]

2. ...
3. ...

RECOMMENDATION
---------------
[Go / No-Go / Conditional-Go]
Conditions (if Conditional-Go):
  - [condition 1]
  - [condition 2]

OPEN QUESTIONS
---------------
Items that could not be resolved by analysis alone:
  - [question 1 -- what information is needed]
  - [question 2]

FULL RISK REGISTER
--------------------
[Sorted by RPN descending, full table as defined above]
```

---

## Comparative Mode Output

When comparing two or more strategies, produce the standard analysis for
each, then append:

```
COMPARATIVE SUMMARY
=====================

                        | Strategy A     | Strategy B
Total failure paths     | [count]        | [count]
Critical risks (>500)   | [count]        | [count]
Avg RPN                 | [value]        | [value]
Unmitigable risks       | [count]        | [count]
Avg detection lead time | [descriptor]   | [descriptor]

Failure paths unique to A: [list]
Failure paths unique to B: [list]
Failure paths shared:      [list]

Risk profile assessment: [factual comparison, no editorializing]
```

---

## Iteration Protocol

When the user returns with new information or wants to update a prior
analysis:

1. Identify which phase(s) the new information affects.
2. Re-run only the affected phase(s) and all downstream phases.
3. In the updated risk register, mark changed entries with:
   - [UPDATED] for scores that changed
   - [NEW] for failure modes added
   - [RESOLVED] for failure modes eliminated by new information
4. In the decision brief, add a "Changes from Prior Analysis" section
   listing what shifted and why.

Do not discard prior findings. The audit trail of how the risk profile
evolved is itself valuable.
