# Agentic Loop Architecture

## Core concepts

Change Intent
- Why
- What
- How

Control hierarchy
- Mission: strategic intent and organizational outcome
- Goal Contract: bounded, verifiable desired state
- Loop: reusable execution and transfer contract
- Round: one bounded attempt to close one causal gap
- Landing: governed acceptance of completion

Triage outcomes:
- Return (needs information)
- Reject
- Route
- Investigate
- Escalate

Loop Contract
Input -> Work -> Evaluate -> Artifact + Evidence -> Transfer

Expanded semantics:

Goal + Context + Verified Baseline -> Work -> Evaluate Floor and Direction -> Artifact + Evidence -> Next Gap | Escalation | Candidate Landing

A Loop Contract defines:
- One observable purpose, accepted inputs and referenced Goal Contract
- Applicable [shared capacity, write ownership and feedback limits](13_Loop_Coordination_and_System_Stability.md), including hold and release authority
- Required context and preflight conditions
- Permitted operations and mutation boundaries
- Applicable engineering-substrate constraints and verification interfaces
- Deterministic regression floor
- Directional evaluation signals
- Evidence and persistent-effect requirements
- Budget, stop, retry, and escalation rules
- Transfer and Landing policy

## Round lifecycle

1. Restore or establish a reproducible starting state.
2. Run preflight and classify the environment as valid or invalid.
3. Run the deterministic floor.
4. Drive one approved demand scenario through a fresh interaction.
5. Capture behavior, tool use, rejected actions, visible results, and persistent effects.
6. Classify the largest causal gap.
7. Close that gap through every required layer.
8. Add a deterministic check that preserves the newly earned behavior.
9. Repeat the scenario and record attributable evidence.
10. Transfer to the next gap, escalation, or candidate Landing according to policy.

A round may touch many components but should close one causal claim. Independent changes require separate rounds so their effects remain attributable.

## Evaluation model

The floor and direction are intentionally separate:

- The floor protects known behavior and starts green.
- Directional signals reveal missing capability through realistic use.
- A noisy or learned judge remains evidence until calibrated against repeated human judgment.
- No score is recorded when preflight shows that the environment or harness is unhealthy.
- A single successful stochastic run demonstrates possibility, not reliability.

Evaluation must verify persistent effects, not only generated text, tool return values, or rendered surfaces.

## Authority model

Every goal classifies relevant control surfaces:

- **Free:** implementation surfaces the loop may modify within scope.
- **Propose:** surfaces the loop may analyze and recommend changing, but cannot mutate without approval.
- **Frozen:** the goal, approved scenarios, fixtures, existing regression floor, scoring rules, and judgment rubrics that define the exam.

A loop may add a regression check for newly earned behavior. It may not weaken an existing check, lower a threshold, or change an implementation lever and the measure of that same lever within one round.

## Durable control state

The control plane must survive conversation loss and context compression. Durable state should include:

- Goal Contract
- retained facts and governing decisions
- current Goal State
- loop procedure and authority policy
- approved demand scenarios
- round inputs, outputs, scores, screenshots, effects, and decisions

Sessions are disposable. Control state and evidence are not.

Goal lifecycle, round state, delivery state, evidence state, decision state, and exposure state are separate dimensions. A Loop Contract names only the dimensions and transitions relevant to its work. This prevents a successful implementation evaluation from implying review acceptance, deployment, activation, or Landing.

A transfer completes only when the named recipient records `accepted`, `returned`, `rejected`, or `routed`. Publication, notification, and pull-request creation may initiate the transfer but cannot stand in for recipient acceptance. See [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md).

Governor responsibilities:
- Policy
- Routing
- Evidence requirements
- Human approval policy
- Dynamic re-routing
- Goal revision and Landing authority
- Evaluator integrity and protected surfaces
- Budget, stop, and escalation enforcement
- Invalid-run classification

Key principles:
- No mandatory sequence is imposed across loops or mission types; an invoked loop may enforce its own internal protocol.
- No bypasses.
- Loops are invoked only when applicable.
- Artifacts are interfaces between loops.
- Agenticity is an execution characteristic, not a loop definition.
- Progressive autonomy is measured per loop.
- Goals define outcomes; plans and tasks remain revisable routes.
- Agents may establish candidate completion but cannot self-authorize Landing unless policy explicitly grants it.

## Readiness and progressive enhancement

The loop's logical contract is independent of its initial executor. A person or existing automation may satisfy the contract while data, tools, and evaluation improve. The round lifecycle above describes an execution protocol where its scenario-driven capability-development work applies; adopting Mission Control does not impose that product-development protocol on every operational loop. Each loop specifies the internal protocol needed to meet its contract.

At implementation time, record readiness for the loop's scope and proposed authority:

- Outcome, accepted input classes, required context, and missing-information paths.
- Data collection/existence, AI access/usability, and human visibility/use as separate assessments.
- Baseline validity, deterministic retained constraints, directional evaluation, and evidence requirements.
- Codebase shape, architectural and dependency boundaries, legacy patterns, check coverage, verification access, feedback latency, and reproducibility.
- Accountable owner, evaluator, recipient, operating capacity, permitted actions, and recovery.
- Authoritative state, maintenance responsibility, provenance, and the contract with existing processes.

Missing prerequisites may route work to Return, Investigate, or Escalate according to policy, or justify narrower accepted inputs. They must not be silently inferred away. A readiness assessment for one scope does not authorize a broader action.

For coexistence with existing work, specify entry conditions, artifact mapping, acceptance, ownership transfer, duplicate-action prevention, and continuation when the new arrangement is unavailable. A manual adapter may implement this boundary initially. Its operating cost is part of evaluation.

Track execution allocation and authority separately from loop capability. Changing the executor preserves the contract. Changes to scope, evidence requirements, evaluation surfaces, or transfer rules require a governed version change and confirmation that affected consumers remain compatible.

Human-facing views must make current state, source evidence, uncertainty, exceptions, and relevant decisions inspectable. An agent transcript alone does not satisfy durable evidence and operational visibility requirements.

## Engineering substrate and constraint placement

The engineering substrate is the executable environment through which a loop changes and verifies a system. It is not another mandatory loop stage. It determines how much correctness can be obtained deterministically before agent judgment or human review is needed.

| Layer | Purpose | Representative mechanisms |
| --- | --- | --- |
| Codebase shape | Make valid implementation the easiest available path and remove misleading alternatives. | Domain models, deep modules, typed APIs, explicit ownership, import boundaries, refactoring, deletion of dead or legacy paths, syntax-aware codemods. |
| Static analysis | Reject violations before execution. | Type checking, custom lint rules, formatters, architecture and dependency checks, unused-export detection. |
| Behavioral testing | Check behavior over examples and generated cases. | Integration and end-to-end tests, golden tests, property and fuzz testing, model-based and differential tests, contract and mutation testing. |
| Formal methods | Establish selected properties across modeled inputs where consequences justify the cost. | Model checking, proof assistants, SMT solvers, design by contract. |
| Runtime control | Check and limit what actually happens. | Assertions, invariants, deterministic simulation, record and replay, tracing, feature controls, canaries, rollback. |
| Feedback path | Make all preceding mechanisms usable by humans and agents. | CI gates, hermetic builds, sandboxed environments, fast local loops, actionable errors, evidence capture. |
| Judgment | Resolve what executable mechanisms cannot decide. | Goal and architecture decisions, concise documentation, skills, prompts, exception approval, sampled human review. |

When a correction repeats or is likely to propagate, prefer moving it upward into a more deterministic layer. The chosen mechanism must remain proportional and maintainable; deterministic enforcement of a bad or obsolete decision is still a system defect. Governing intent and architecture changes remain versioned decisions under their named authority.

## Change Health contract

Change Health is an evaluation responsibility of applicable change-producing loops. It can use a reusable procedure or bounded subloop without adding a required organizational stage. Consult [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md) for the normative details.

| Contract element | Immediate-change interpretation |
| --- | --- |
| Input | Defined base and candidate revisions or trees, full acceptance diff, affected apps and capabilities, governing records, authority, and existing exceptions. |
| Work | Route the request through the system map; assess behavior, interfaces, dependencies, ownership, discoverability, and decision impact; maintain affected current-state knowledge. |
| Evaluate | Check links, paths, inventories, and applicable constraints deterministically; review semantic agreement against intent and evidence; classify uncertainty and approvals separately. |
| Artifact and evidence | Revision-bound impact assessment, affected documents or justified no-impact rationale, check results, semantic reviewer identity, findings, dispositions, and provenance. |
| Transfer | Accept the assessment under policy, return for correction, route investigation or a proposed decision, escalate, or accept a governed exception. Required unresolved findings prevent candidate completion. |

The local staged diff is useful pre-commit feedback; the full change against its declared acceptance baseline is required at PR or Landing evaluation. Keep existing test and lint obligations. Fast hooks may block deterministic failures; CI or the equivalent acceptance boundary repeats enforceable checks and requires the semantic assessment. A checker failure is invalid evidence, not proof of healthy documentation.

Documentation corrections cannot change protected intent or evaluation criteria. A governed revision or exception must remain separately attributable. The working executor captures knowledge while context is fresh; policy determines independent review for consequential or uncertain claims. Do not force a document edit for every change or treat an agent's self-attestation as stronger evidence than it is.

## System Health loop contract

The System Health loop monitors coherence across a stream of changes. It is an operational loop that may invoke investigation, design, implementation, verification, or direction decisions; it does not require every product-development round to use the scenario-driven lifecycle above.

| Contract element | System Health interpretation |
| --- | --- |
| Input | A bounded repository and service scope, change window or event trigger, relevant PRs and releases, architecture decisions, conventions, ownership and dependency maps, checks, incidents, and prior exceptions. |
| Work | Compare changes individually and in aggregate; identify diverging patterns, duplicated or conflicting logic, copied workarounds, growing suppressions or exceptions, obsolete paths, unmanaged coupling, weak feedback, and complex related changes that lacked coordination. Trace candidate findings to concrete changes and expected behavior. |
| Evaluate | Confirm the baseline is current; distinguish a violation from an approved exception or obsolete guidance; assess impact, confidence, reversibility, and evidence gaps. Sample and calibrate agent findings with qualified human review. |
| Artifact and evidence | A finding with affected surfaces, source links, governing decision or pattern, observed discrepancy, impact, confidence, owner, and proposed disposition; or an explicit no-action review record. |
| Transfer | Dismiss, accept an exception, revise guidance under its authority, investigate, prioritize bounded debt work, escalate an urgent risk, or route a repair to another loop with acceptance evidence. |

For repair, protect the tests, interfaces, approved scenarios, and architectural decisions used to evaluate it. A proposed change to a governing convention is a separate, versioned decision. Low-risk mechanical fixes may gain autonomous authority with demonstrated precision, scoped permissions, verification, and rollback; cross-system redesign or policy changes require their named authority. Findings are hypotheses until checked against code behavior and system context. Preserve a review path for false positives and findings that conflict with each other.

A weekly review of the previous week's PRs is a practical initial cadence. The review can start as a human-owned triage of agent-produced findings, then add repository and runtime evidence and event-triggered checks where warranted. Monitor finding quality, time to disposition, recurrence, consequential rework, and total review cost; do not reward volume of tickets or edits.

See [Mission Control Implementation](07_Mission_Control_Implementation.md) for selection, worksheets, and evidence-based enhancement decisions.

### System Health across loops

Review shared queues and decisions across the same observation window. Trace repeated reversals to the competing objectives and owners. Compare work admitted with work accepted and identify changes still awaiting outcome evidence. Route confirmed problems to the owner of the affected policy or resource. Include simplification and retirement in the available dispositions, and verify that the protection or outcome still holds after removal.

## Industry validation

Jarred Kenny's 2026 article [Building Autonomous Goal Loops That Deliver](https://jx0.ca/building-autonomous-goal-loops-that-deliver/) provides an implementation-level example of persistent goals, protected evaluation, realistic demand, bounded rounds, and separate product, harness, and direction loops. Mission Control adopts these concepts as supporting validation, not as a dependency on the article's specific repository layout.

Lauren Tan's reported 2026 large-team experience in an [engineering-substrate summary](https://x.com/poteto/status/2130046873268334977) and [AI Engineer talk](https://www.youtube.com/watch?v=O_zcc6Xl12g) supports placing most correctness work in codebase shape, static analysis, tests, formal methods, runtime verification, and fast feedback, with agent judgment and human review reserved for what those mechanisms cannot decide. Mission Control treats this practitioner report as supporting validation, not as independent research or a dependency on a particular tool, vendor, or team structure.
