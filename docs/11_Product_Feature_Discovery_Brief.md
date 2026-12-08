# Product Feature Discovery Brief

## Problem before solution

Status: reusable Mission Control discovery contract and template, version 0.1.  
Updated: 2026-12-08.  
Audience: Product, Design, Engineering, QA, Support, Research, and agents assisting feature discovery.

## Purpose

The Product Feature Discovery Brief creates a small, evidence-backed input for deciding whether a problem deserves investment and for forming a Goal Contract. It is designed to prevent two common failures:

1. Product documentation silently chooses a solution before the problem and desired outcome are understood.
2. AI expands limited evidence into thousands of words of invented requirements, edge cases, certainty, and implementation detail.

The brief is not a comprehensive PRD, technical design, backlog, implementation plan, or substitute for discussion. It should be readable by the responsible humans in a few minutes. Supporting research can remain linked as evidence rather than copied into the brief.

## Working order

Use **Problem -> Success -> Solution**, corresponding to **Why -> What -> How**.

| Layer | Core question | Primary leadership |
| --- | --- | --- |
| Problem / Why | What is happening, to whom, in what context, and why does it matter? | Product, informed by users and operational evidence. |
| Success / What | What would be observably different, and what evidence would establish that improvement? | Product, with Engineering, Design, and QA making the outcome testable and exposing tradeoffs. |
| Solution / How | Which approach best produces the desired outcome within the real system and constraints? | Engineering leads technical exploration; Product and Design resolve user-facing and business choices; QA shapes verification. |

A solution suggestion may appear during discovery, but it remains a hypothesis. The Problem and Success sections must remain independently understandable if every proposed solution is removed.

## Required brief

### 1. Decision requested

State the decision this brief is intended to support. Examples include: continue research, approve Goal Contract formation, prioritize the outcome, or decline investment.

Do not disguise a request to approve a particular implementation as a request to understand the problem.

### 2. Problem statement

Describe in plain language:

- who experiences the problem;
- the situation or trigger in which it occurs;
- what happens today;
- the consequence for the user, customer, operator, or business;
- why the current behavior is inadequate.

Prefer one short paragraph. Avoid feature names and interface descriptions unless they are necessary to describe verified current behavior.

### 3. Evidence

Link the strongest available evidence and state what each source establishes:

- direct user or customer observations;
- support cases, sales evidence, interviews, or research;
- product usage, operational data, incidents, or experiments;
- examples of the current workflow and workarounds;
- prior decisions or constraints that materially affect the problem.

Distinguish prevalence from severity. One serious case may justify action without proving that the problem is common. A high-volume complaint may still have low consequence.

For every material claim, classify its basis:

- **Observed:** supported directly by cited evidence.
- **Reported:** stated by a stakeholder or user but not independently established.
- **Inferred:** a reasoned interpretation of evidence.
- **Assumed:** currently believed for planning purposes but unverified.
- **Unknown:** consequential information that has not been established.

### 4. Current behavior and workarounds

Describe how affected people handle the situation today, including manual work, alternate tools, avoidance, repeated clarification, delay, error, or abandonment. Note what already works and should be preserved.

Do not assume the absence of the proposed feature means there is no existing solution.

### 5. Desired observable change

Describe what should become meaningfully different if the problem is addressed. Focus on behavior, effect, or outcome rather than interface or architecture.

Useful prompts:

- What can the affected person accomplish or understand that they cannot today?
- What friction, uncertainty, delay, error, or risk should decrease?
- What existing capability must remain intact?
- What evidence could demonstrate improvement?
- Over what population, scenario, or observation window would the evidence be meaningful?

Metrics are helpful when they represent the outcome. Do not invent a numeric target merely to make the document appear rigorous.

### 6. Scope boundaries

Record:

- people, scenarios, or case types currently in scope;
- explicit exclusions and non-goals;
- known business, policy, regulatory, accessibility, security, or compatibility constraints;
- deadlines or sequencing conditions and their source;
- adjacent problems that should not be silently bundled into this decision.

Constraints must identify their provenance. A preference, precedent, technical limitation, policy, and legal requirement are not interchangeable.

### 7. Assumptions, contradictions, and open questions

List only unknowns capable of changing the investment decision, outcome definition, material scope, or solution space. For each, state:

- why it matters;
- what evidence would resolve it;
- who can provide or obtain that evidence;
- whether the decision can proceed before it is resolved.

Preserve conflicting evidence. Do not force a false consensus to make the brief look complete.

### 8. Solution hypotheses

This section is optional. Capture suggested approaches without converting them into requirements.

For each hypothesis, state:

- the outcome it is expected to influence;
- the evidence or reasoning behind it;
- material tradeoffs or questions already known;
- whether it came from a user, stakeholder, practitioner, or team member.

Do not include UI specifications, API contracts, architecture, task breakdowns, estimates, or detailed acceptance criteria unless a separate, explicitly authorized solution investigation has begun.

### 9. Recommendation and next decision

Recommend one of:

- continue targeted research;
- form a Goal Contract;
- run a bounded experiment or investigation;
- defer with a named revisit trigger;
- reject or archive with rationale.

Name the decision authority and identify the evidence or unknown that most strongly drives the recommendation.

## Readiness for Goal Contract formation

A brief is ready when:

- the affected people and context are bounded enough to reason about;
- the present problem and consequence are supported by evidence or clearly labeled uncertainty;
- the desired observable change can stand independently of a chosen solution;
- material constraints and exclusions are visible and sourced;
- consequential assumptions, contradictions, and unknowns are explicit;
- the decision authority can choose whether to invest without reading an invented implementation plan.

Readiness does not require exhaustive requirements, every edge case, final metrics, a selected design, estimates, or a complete technical plan.

## Product-to-Engineering transfers

Two transfers are useful and should remain distinct:

| Transfer | Acceptance condition |
| --- | --- |
| Ready for Engineering | Problem and Success are clear enough for Engineering to investigate the real system, solution space, risks, and verification approach. |
| Ready to Build | A selected approach, implementation plan, authority, risks, and verification path are adequate for the consequences of the change. |

Engineering may revise the implementation route within the approved outcome and scope. Changes to promised behavior, material scope, protected constraints, or acceptance evidence return to the named direction authority.

## AI assistance policy

AI is useful for:

- retrieving and grouping source evidence;
- producing concise summaries with citations;
- identifying contradictions and missing evidence;
- converting vague statements into questions;
- comparing observed cases without hiding variation;
- reducing duplication and enforcing the brief's length.

AI must not:

- invent users, research, prevalence, metrics, requirements, constraints, or edge cases;
- treat an inference as an observed fact;
- turn a stakeholder preference into a policy or user need;
- select a solution by quietly embedding it in the problem or success statement;
- generate implementation detail merely because a template contains an empty section;
- erase uncertainty, disagreement, provenance, or exclusions;
- expand the document beyond what the evidence can support.

Every AI-assisted revision should preserve source links and the labels **Observed**, **Reported**, **Inferred**, **Assumed**, and **Unknown** where they materially affect a decision. A responsible human owns the final claims and recommendation.

## Review rubric

Before accepting the brief, ask:

1. Could a reader explain the problem and desired outcome without mentioning the proposed solution?
2. Can material claims be traced to evidence or an explicit uncertainty label?
3. Are we describing a real consequence rather than dissatisfaction with a preferred implementation?
4. Are constraints sourced, or have preferences been promoted into requirements?
5. Are exclusions clear enough to prevent adjacent work from entering silently?
6. Are the remaining questions consequential rather than an exhaustive list of conceivable unknowns?
7. Is the brief short enough that accountable people will actually read and challenge it?
8. Does the next decision and its authority appear explicitly?

If the answer to a consequential question is no, return the brief for focused correction or research. Do not request additional prose by default.

## Compact template

```markdown
# [Problem or outcome name]

Status: Draft | Researching | Decision-ready | Archived
Owner:
Decision authority:
Decision requested:

## Problem
Who is affected, in what situation, what happens today, and why it matters.

## Evidence
- [Observed | Reported | Inferred | Assumed | Unknown] Claim — source link and what it establishes

## Current behavior and workarounds
What people do today; what works and should be preserved.

## Desired observable change
What should become meaningfully different and what evidence could demonstrate it.

## Scope, exclusions, and constraints
- In scope:
- Excluded / non-goals:
- Constraint — source and authority:

## Assumptions, contradictions, and open questions
- Question — why it matters, how to resolve it, owner, and whether it blocks the decision

## Solution hypotheses (optional, non-binding)
- Hypothesis — expected outcome, basis, and known tradeoffs

## Recommendation and next decision
Continue research | Form Goal Contract | Run bounded investigation | Defer | Reject
Rationale:
Next authority/action:
```

## Relationship to Mission Control

The brief supplies discovery evidence to Mission and Goal Contract formation. The Goal Contract owns the approved outcome, completion conditions, authority, evidence requirements, budget, stop rules, and Landing policy. The implementation plan owns the selected solution. Goal State owns execution progress. Decisions and evidence remain durable independently of the AI conversation or meeting that produced them.
