# Autonomous Flight

Autonomous Flight defines how work executes.

Principles:
- Autonomous work pursues an explicit Goal Contract rather than an activity list.
- Autonomy belongs to the system, not an individual agent.
- Loops produce artifacts and evidence.
- Transfers occur only when policy permits.
- Re-entry is expected when new evidence changes understanding.
- Humans participate by policy, not by default.
- The implementation may change the product, but it may not silently change the goal or protected measures that judge the product.

## Goal-directed flight

A Goal Contract provides the stable outcome boundary for autonomous execution. It defines the desired state, exclusions, completion conditions, evidence requirements, authority, budget, and stop rules. Goal State records the mutable queue, failures, next action, and accumulated evidence.

A goal is not an exhaustive plan. When a capability is not fully understood in advance, realistic use reveals the next gap while the Goal Contract preserves direction.

## Floor, direction, and sufficiency

Autonomous Flight uses three distinct measures:

- The **floor** is deterministic. Tests, schemas, validators, contracts, and effect checks protect capabilities already earned.
- The **direction** is evidentiary. Approved realistic scenarios expose the most important remaining shortfall.
- **Sufficiency** is governed. Policy or a human Landing authority decides whether the accumulated evidence satisfies the goal.

A green floor proves that known behavior has not regressed. It does not, by itself, decide what should be built next or whether a product outcome is sufficient.

The floor is strongest when retained constraints are carried by the engineering substrate itself: clear APIs and boundaries prevent invalid construction, executable checks reject known violations, and runtime controls expose failures that cannot be established before execution. Prose and human review remain necessary for judgments the substrate cannot make, but they are not substitutes for a reliable deterministic floor.

## Valid runs

A round begins from a reproducible and verified world. Data, services, models, configuration, fixtures, and served code must be healthy enough to make evaluation meaningful.

- An **invalid run** cannot support a product judgment because the world or harness was unhealthy.
- A **valid failure** is reproducible evidence of a goal shortfall under a verified environment.

Invalid runs route to environment or harness recovery, not indiscriminate product repair.

## One round, one causal gap

A round closes one attributable causal gap. That gap may cross the data model, operation contract, runtime, agent instruction, interface, and effect verification. The constraint is causal coherence, not a one-file or one-layer change.

The preferred proof path is:

`real demand -> representation -> operation -> persistent effect -> visible proof`

## Loops at different speeds

Autonomous Flight separates three kinds of feedback loop:

1. The **product loop** closes capability gaps within the current goal.
2. The **harness loop** improves fixtures, drivers, evaluators, and standing procedure when repeated evidence shows a development-system failure.
3. The **direction loop** decides whether to continue, redirect, revise, stop, or land the goal.

The product loop may propose changes to the other two. It does not own their authority.

### How far ahead of feedback can execution run?

Size each step and limit outstanding changes according to observation delay, confidence and reversibility. A loop that can immediately verify and undo a small change may have more latitude than one affecting a cohort whose outcome takes weeks to measure. When signals weaken, narrow the scope or hold further exposure under the [coordination contract](13_Loop_Coordination_and_System_Stability.md). Keep gathering evidence.

The executing loop may propose revisions to its own procedure. A separate authority evaluates and adopts changes to its governing instructions. For consequential claims, an independent reviewer can first infer behavior from the diff and observed effects, then compare that account with the author's claims and the Goal Contract. Investigate discrepancies before relying on the summary.

### Substrate feedback within a goal

An observed failure may reveal a product gap or a weakness in the environment that produces and verifies changes. When the same correction could recur, the active loop evaluates whether a better abstraction, type, boundary, removal, check, test, runtime invariant, or verification interface can eliminate or detect the failure class. A bounded improvement within the loop's authority may land with the change. A shared or consequential substrate change transfers to its owner or becomes a separate foundation goal.

This does not turn every local defect into framework work. The decision considers recurrence, impact, confidence, feedback speed, maintenance burden, and likely reuse. The loop records whether it repaired one instance, protected against recurrence, or routed a broader weakness for governed disposition.

### System health across goals

Product, harness, and direction describe feedback within an active goal. A System Health loop observes the accumulated effects of many goals and changes over time. It may reveal a new product gap, a weak evaluator, or an architectural decision needing revision, then route that evidence into the appropriate loop and authority. Its findings do not authorize it to change the evaluation surface or redefine the desired architecture.

Self-healing means a governed path from detection through confirmed disposition, bounded correction, and verification. Detection alone is not healing. Autonomous repair is scoped to actions whose risks, tests, and recovery paths justify that authority; changes to shared contracts, cross-system design, or architectural policy are proposed to their owners. Human-initiated and agent-initiated findings follow the same evidence and transfer rules.

## Change Health within execution

Applicable change-producing loops consult governing documentation and discovery maps, maintain affected knowledge during the work, and evaluate the immediate change before transfer. Change Health complements the cross-goal System Health loop; it does not impose a universal extra loop sequence.

Verification includes both deterministic documentation checks and an evidence-backed assessment of whether changed behavior, boundaries, routes, or decisions require updates. A justified no-impact result is valid. Passing link or path checks alone does not establish semantic accuracy. Record the reviewed revision or candidate tree; relevant edits require renewed assessment.

Descriptions of observed implementation can change within scope. Governing decisions and protected evaluation surfaces retain their authority. An executor must propose a rule revision separately rather than editing the rule to make its own implementation pass. Required unresolved findings block acceptance or follow an explicitly authorized exception with an owner and revisit trigger.

The [Change Health contract](09_Change_Health_and_Knowledge_Maintenance.md) specifies knowledge responsibilities, evidence, and acceptance semantics.

## Candidate completion

An autonomous system may mark a goal `candidate-complete` when the required evidence has been assembled and the floor remains green. Only the authority named in the Goal Contract may mark it `landed`.

Implementation, branch publication, review, merge, deployment, promotion, activation, and Landing remain separate operational transitions. Autonomous Flight may perform only the transitions granted by its Goal Contract and Loop Contract. Each material transition records the observed target state, evidence, persistent effects, recipient response, and rollback or recovery path. A posted artifact or open pull request is a handoff request until its recipient accepts, returns, rejects, or routes it.

See [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md) for the shared state and transition model.

## Progressive enhancement and execution choices

An organization can establish a Mission Control loop before it delegates execution to AI. Humans, deterministic automation, and agents can operate behind a stable Loop Contract when they satisfy its inputs, boundaries, evaluation, and transfer policy. Human participation is an explicit operating-policy choice, including during initial adoption.

Improving the loop's process, data, evidence, or human visibility does not automatically grant greater autonomous authority. Evaluate the readiness of each proposed action separately. A human-operated loop may be ready to provide value while AI access is still being established; an AI-assisted loop may be useful before its outputs can transfer without review.

Changes in authority require evidence appropriate to the case mix and consequences, an effective evaluation and recovery path, and approval from the governing authority. Authority can remain unchanged or be reduced when observed performance or conditions warrant it. The organization has no mandatory autonomy destination.

During coexistence with existing processes, retain one authoritative location for each state claim, explicit ownership at transfers, and protection against duplicate actions. Contract changes remain versioned and governed.

See [Mission Control Implementation](07_Mission_Control_Implementation.md) for the adoption method and its three-part assessment of data collection, AI usability, and human visibility.
