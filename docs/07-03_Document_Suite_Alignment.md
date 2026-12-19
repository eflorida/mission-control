# Alignment

Mission Control = organizational operating model.

Autonomous Flight = execution/control model.

Agentic Architecture Reference = application architecture optimized for this execution model.

To the Moon = communication/book layer.

## Shared goal model

All layers use the same definition of a goal: a durable, versioned contract for a bounded, observable outcome.

| Layer | Responsibility for goals |
| --- | --- |
| Mission Control | Defines the relationship among missions, Goal Contracts, authority, evidence, and Landing. |
| Autonomous Flight | Defines how rounds pursue goals, preserve the floor, discover direction, and reach candidate completion. |
| Agentic Loop Architecture | Defines loop contracts, state, evaluator separation, protected surfaces, and executable control flow. |
| Agentic Architecture Reference | Defines the technical seams that make demand, behavior, effects, and proof observable and reproducible. |
| Flight Deck | Exposes Goal Contracts, Goal State, evidence, provenance, exceptions, and decisions to humans and external agents. |
| To the Moon | Explains goal-directed autonomous delivery as a leadership and organizational model. |

A Mission may contain multiple goals. A goal may invoke multiple loops. A round closes one causal gap. Landing is the governed acceptance event.

## Shared operational-state and delivery model

Operational state is multidimensional. Goal lifecycle, round state, delivery state, evidence state, decision state, and exposure state are recorded separately when relevant. Implementation, publication, review, merge, deployment, promotion, activation, observation, and Landing are not synonyms. A handoff completes when its recipient accepts, returns, rejects, or routes it—not merely when an artifact is posted.

| Layer | Responsibility for operational control |
| --- | --- |
| Mission Control | Defines accountable roles, Goal State, portfolio projections, delegation, and the distinction between delivery and Landing. |
| Operational State and Delivery Control | Owns state dimensions, transition contracts, role and handoff semantics, evidence bundles, release control, and automation progression. |
| Autonomous Flight | Performs only authorized transitions and produces evidence-backed candidate state. |
| Agentic Loop Architecture | Defines round execution, claims, transfer conditions, authority, stop conditions, and durable control state. |
| Mission Control Implementation | Adapts the model to organizational roles, existing systems, and progressive adoption. |
| Flight Deck | Exposes compatible views for people and agents without collapsing distinct state dimensions into one score. |
| To the Moon | Explains how teams govern execution, delivery, transfer, and outcome acceptance at increasing throughput. |

[Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md) owns the canonical semantics. Repository templates and reference loops are applications of those semantics, not new authority. Personnel control supports assignment, capacity, accountability, and escalation; it is not an employee-performance scoring model.

## Shared discovery and shaping model

The suite uses **Problem -> Success -> Solution** as the order for feature shaping. Discovery evidence may motivate a Mission or Goal Contract, but it does not become a protected requirement merely because it appears in a product document or AI-generated draft.

| Layer | Responsibility for discovery and shaping |
| --- | --- |
| Mission Control | Separates evidence-backed problem and success framing from solution authority and implementation planning. |
| Product Feature Discovery Brief | Captures affected people, present conditions, evidence, observable success, constraints, exclusions, assumptions, unknowns, and non-binding solution hypotheses. |
| Goal Contract | Converts an approved direction into a bounded outcome, completion conditions, evidence requirements, authority, and Landing policy. |
| Autonomous Flight | Allows the implementation route to change while protecting the approved outcome and evaluation surface. |
| Flight Deck | Exposes source evidence, uncertainty, decisions, current state, and proposed solutions without collapsing them into one undifferentiated specification. |
| To the Moon | Teaches outcome-oriented Product and Engineering collaboration without treating documentation volume as clarity. |

The [Product Feature Discovery Brief](11_Product_Feature_Discovery_Brief.md) owns the reusable discovery contract and template. It is intentionally not a comprehensive PRD, technical design, or implementation plan.

## Shared implementation model

**Progressive enhancement** is the adoption principle: establish useful bounded loops with current capabilities, improve them through evidence, and use the resulting knowledge and foundations to enable further improvements and loops.

**Progressive autonomy** concerns the allocation of execution and authority within that approach. It is assessed per loop and proposed action. It is not a prerequisite for adoption or a mandatory destination.

All layers distinguish data collection/existence, AI access/usability, and human visibility/use. Reliability, provenance, freshness, ownership, and permissions apply across these dimensions.

| Layer | Responsibility for implementation |
| --- | --- |
| Mission Control | Establishes progressive enhancement, adoption goals, leadership ownership, and investment decisions. |
| Autonomous Flight | Defines how execution and authority change while contracts and governing policy remain effective. |
| Agentic Loop Architecture | Defines readiness, valid inputs, evaluation, coexistence boundaries, evidence, and governed contract changes. |
| Mission Control Implementation | Maps organizational starting conditions to loop selection, prerequisites, operating arrangements, measurement, and expansion using reusable worksheets and repository-native guidance. |
| Agentic Architecture Reference | Supports the technical boundaries, observable effects, and checks required by a selected implementation. |
| Flight Deck | Makes goals, state, data, evidence, uncertainty, and decisions accessible to the appropriate humans and agents. Existing tools can supply initial views. |
| To the Moon | Leads readers through the initial sell, explanation, final commitment, and practical implementation using the shared method. |

The [implementation document](07_Mission_Control_Implementation.md) owns the reusable adoption method. The book teaches that method; it does not create a separate maturity ladder, mandatory loop sequence, or tool dependency.

## Shared engineering-substrate model

The **engineering substrate** is the codebase and executable environment that makes change possible and constrains its form. **Codebase Stewardship** is the continuing responsibility to improve that substrate. It is not a new universal stage. System Health can discover and route substrate weaknesses; Change Health can protect against recurrence within an immediate change; a bounded foundation goal can address a larger readiness gap.

The suite prefers deterministic constraint placement when the decision is reliable and proportional: codebase shape and architecture, static analysis, behavioral tests, formal methods where warranted, runtime controls, and fast reproducible feedback before prose or repeated human correction. Documentation remains authoritative for intent, rationale, tradeoffs, and decisions that executable mechanisms cannot make.

| Layer | Responsibility for the engineering substrate |
| --- | --- |
| Mission Control | Defines substrate stewardship, proportional constraint placement, investment decisions, and its relationship to progressive autonomy. |
| Autonomous Flight | Classifies whether observed failure belongs to the product, harness, direction, or shared substrate and transfers accordingly. |
| Agentic Loop Architecture | Defines substrate readiness, constraint layers, verification interfaces, and evidence within loop contracts. |
| Agentic Architecture Reference | Defines technical seams, executable controls, reproducibility, and observable effects. |
| Change Health | Records immediate impact and considers recurrence protection without forcing generalized infrastructure. |
| System Health | Detects propagation, repeated corrections, copied workarounds, weak boundaries, and feedback failures across changes. |
| Flight Deck | Exposes substrate findings, dispositions, evidence, owners, recurrence, and readiness without collapsing them into a speculative health score. |
| To the Moon | Explains why high-throughput agentic work makes codebase quality and deterministic foundations an operating concern. |

## Shared knowledge and health model

**Change Health** evaluates immediate-change coherence before acceptance. **System Health** evaluates cumulative effects across changes. Applicable change-producing loops own knowledge maintenance and assessment within their existing evaluation contract; the model does not require a separate mission or stage for every change.

| Layer | Responsibility |
| --- | --- |
| Mission Control | Defines knowledge ownership, discoverability, decision authority, and health acceptance policy. |
| Autonomous Flight | Maintains affected knowledge and revision-bound evidence before transfer or candidate completion. |
| Agentic Loop Architecture | Defines inputs, evaluation, dispositions, exceptions, and invalidation of the immediate-change assessment. |
| Agentic Architecture Reference | Provides system and route maps, scoped discovery, checkable references, and exportable evidence. |
| Flight Deck | Exposes change assessments separately from cumulative findings, with evidence, revisions, pending decisions, and exceptions. |
| To the Moon | Teaches durable knowledge and the two health horizons with practical implementation examples. |

[Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md) owns the shared detailed contract. Documentation owns intent and rationale; skills own procedures; agent instructions own routing and applicable rules; Goal State owns progress. Retrieval and memory support access without becoming competing authority. Current guidance is maintained, while decision history and evidence are preserved.

[The Codex documentation-health mission](10_Codex_Mission_Documentation_Health.md) applies this contract to the personal website monorepo. It is a proposed repository mission for local registration and prioritization, not evidence that implementation has occurred.

## Shared loop coordination model

[Loop Coordination and System Stability](13_Loop_Coordination_and_System_Stability.md) owns shared capacity limits, competing writes, delayed feedback and stop and recovery rules. Loop Architecture applies them to each relevant contract. Autonomous Flight bounds action while observations are pending. Operational State records holds and releases. Flight Deck displays these records, and System Health investigates recurring patterns. None of these roles grants new Landing authority.

## Repository navigation

The top-level [README](../README.md) provides the general overview and recommended entry path. The [Document Index](INDEX.md) maps every maintained file to its title, role, and brief description. [Repository-Native Mission Control](../guides/Repository-Native-Mission-Control.md), the [templates](../templates/README.md), and the [reference loops](../reference/loops/README.md) apply the canonical model without redefining it. The index owns navigation metadata; the methodology documents own their respective concepts and contracts.
