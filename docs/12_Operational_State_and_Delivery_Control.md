# Operational State and Delivery Control

Status: adopted methodology contract.
Updated: 2026-12-19.

## Purpose

Mission Control needs to represent more than whether a goal is active or complete. Work can be locally complete but unpublished, merged but inactive, deployed but unverified, or awaiting a human decision. Compressing those facts into one status produces false confidence and weak automation.

This document defines the canonical operational-state model for human, team, and agent work. It also defines how implementation, delivery, transfer, activation, and Landing relate without treating them as the same event.

## State is multidimensional

A Goal State should record the dimensions that matter for the Goal Contract. Omit dimensions that genuinely do not apply; never hide a material unknown inside prose.

| Dimension | Question | Recommended values |
|---|---|---|
| Goal lifecycle | Where is the goal in its outcome lifecycle? | `proposed`, `active`, `blocked`, `candidate-complete`, `landed`, `abandoned` |
| Round state | What is the bounded execution round doing? | `not-started`, `running`, `waiting`, `evaluated`, `stopped` |
| Delivery state | Where is the candidate in its delivery path? | `local`, `branch-published`, `review-requested`, `reviewed`, `merged`, `deployed`, `promoted`, `activated`, `rolled-back` |
| Evidence state | Can current evidence support a decision? | `missing`, `partial`, `current`, `stale`, `invalid` |
| Decision state | Has the required authority made the decision? | `not-requested`, `pending`, `accepted`, `returned`, `rejected`, `excepted` |
| Exposure state | Who or what can experience the change? | `synthetic`, `local`, `preview`, `staging`, `production-disabled`, `production-active` |

These are orthogonal axes, not a universal workflow. For example, a change may be `merged`, `production-disabled`, and `candidate-complete` while evidence from production remains unavailable. A documentation goal may have no deployment or activation transition at all.

Every state value should include an observation time and, when applicable, the revision, environment, actor, and evidence reference that make it true.

## Delivery does not equal Landing

Implementation authorization, branch publication, review request, acceptance, merge, deployment, promotion, activation, observation, and Landing are distinct transitions.

- A commit proves that a candidate exists, not that it was reviewed or delivered.
- A pull request proves that review was requested, not that responsibility transferred.
- A merge proves repository integration, not deployment, activation, or outcome sufficiency.
- A deployment proves presence in an environment, not exposure or customer value.
- Activation proves exposure, not sustained success.
- Landing is the authorized judgment that the Goal Contract has been satisfied with sufficient evidence.

The Goal Contract names the transitions that matter and the Landing authority. Low-risk work may combine transitions. Material work should give delivery or release its own Loop Contract.

## Transition contract

Each controlled transition should make the following explicit:

| Field | Meaning |
|---|---|
| From and to | The state change being requested |
| Preconditions | Required checks, dependencies, and authority |
| Actor | The human, team, agent, or automation performing the transition |
| Evidence | The receipt or observation supporting the transition |
| Recipient | The party accountable for accepting, returning, rejecting, or routing the result |
| Rollback | How to reverse or contain the persistent effect |
| Observation window | How long and where success or harm will be observed |

A transition is incomplete when its required recipient has not responded. Sending a message, opening a pull request, or posting an artifact is an attempted handoff, not an accepted transfer.

## Roles, assignments, and delegation

Mission Control separates responsibility from capability. One person or agent may hold several roles, but each active responsibility should have an accountable owner.

| Role | Accountability |
|---|---|
| Mission owner | Maintains mission direction and resolves goal-level conflicts |
| Goal owner | Owns the Goal Contract, current state, and escalation path |
| Operator | Performs the authorized round of work |
| Evaluator | Applies the declared checks and records evidence |
| Recipient | Accepts, returns, rejects, or routes a handoff |
| Reviewer | Judges a proposed change within review authority |
| Release operator | Performs delivery, promotion, activation, or rollback |
| Landing authority | Decides whether evidence is sufficient to Land the goal |
| Maintenance owner | Preserves an adopted capability, rule, or knowledge surface after Landing |

Delegation records should identify scope, permitted actions, constraints, expiry, substitution rules, and the principal that remains accountable. Agents should claim work before acting when concurrent operators could collide, and release or expire claims when work stops.

Assignments should make operating capacity visible without pretending people are interchangeable resources. Record the role and scope, capacity or service window, current claims, availability constraints, backup or substitution path, escalation route, and review or expiry point. Conflicting commitments and uncovered responsibilities are control-state gaps to resolve, not hidden personal failures.

This model supports staffing, capacity, handoffs, and accountability. It is not an employee-ranking or surveillance system. Personnel assessment requires its own explicit policy, evidence standards, appeal path, and human authority.

## Portfolio and work routing

A Mission may maintain two compact operational views:

1. A **goal registry** showing each Goal Contract, owner, lifecycle, next decision, and latest evidence.
2. An **outstanding-work register** showing stable work IDs, goal linkage, dependencies, owner or claim, next action, and closure evidence.

These are projections, not competing sources of truth. Goal Contracts define outcomes; Goal States record current truth; round records preserve execution history. Registries should be generated from those sources when feasible. A remaining-work register should not become a second plan, a narrative diary, or an alternate status database.

## Evidence bundles and receipts

Material transitions should produce a durable evidence bundle containing:

- the goal, round, contract, loop, revision, build, and environment evaluated;
- the executor and evaluator identities or system identifiers;
- check results using `pass`, `fail`, `hold`, `not-run`, `invalid`, or `not-applicable`;
- persistent effects, limitations, privacy classification, and known gaps;
- artifact locations, integrity hashes where useful, and retention expectations;
- freshness and invalidation conditions; and
- transfer status and intended recipient.

Pair a machine-readable manifest with a concise human-readable summary. Store large logs, binaries, recordings, and generated evidence in an appropriate artifact system; keep durable manifests, links, hashes, and retention metadata in the control repository. Newer evidence should supersede older evidence explicitly rather than silently rewriting history.

AI-generated prose is never evidence merely because it is fluent. It becomes part of an evidence bundle only when grounded in observable sources and evaluated by the declared check.

## Environment capability and human unblockers

Goal State should distinguish a product or process failure from an environment capability gap. When an operator cannot authenticate, reach an environment, obtain an approval, or exercise a required tool, record:

- the unavailable capability;
- the check or transition it blocks;
- the smallest human or system action that can unblock it;
- the accountable recipient and requested decision time; and
- the safe work that can continue without pretending the blocked check ran.

This makes waiting actionable and prevents agents from substituting weaker evidence without authority.

## Release, activation, and cutover

Material exposure changes require explicit entry and exit gates, approval authority, rollback conditions, and an observation window. The Loop Contract should define:

- eligible revision and environment;
- preflight and compatibility checks;
- promotion or activation mechanism;
- exposure boundary and progressive rollout, when applicable;
- signals that trigger pause or rollback;
- ownership during the observation window; and
- the evidence required for the next decision.

## Recording a hold and release

Record a [coordination hold](13_Loop_Coordination_and_System_Stability.md) against the affected queue, operation or exposure in its authoritative record. Capture scope, trigger, timestamp, evidence, owner, actions still permitted, affected claims and release rule. Link affected Goal States. A shared hold can prevent new starts while an existing round remains `running` to complete authorized recovery. Use `waiting` or `stopped` for a round only when that describes its actual state.

Record the release decision, authority, time, verified conditions and remaining limits. Revalidate claims and stale evidence before retrying. Preserve the previous decision in history. Delivery and exposure change only when the corresponding effects are verified.

## Automation progression

Operational control should become more executable without making early adoption dependent on a platform:

1. **Repository-native:** Markdown contracts, state, receipts, and Git history.
2. **Validated:** schemas, linters, link checks, and policy checks reject malformed or contradictory state.
3. **Projected:** registries, dashboards, and summaries are generated from canonical objects.
4. **Event-driven:** agents and automations claim work, run authorized transitions, and emit receipts.
5. **Flight Deck:** people supervise missions, exceptions, evidence, and authority through an integrated control surface.

Automation may accelerate transitions, but it does not inherit authority that the Goal Contract or Loop Contract did not grant.

## Relationship to the document suite

- [Mission Control Operating Model](03-01_Mission_Control_Operating_Model.md) owns the control hierarchy and durable goal objects.
- [Agentic Loop Architecture](05-04_Agentic_Loop_Architecture.md) owns round execution and authority semantics.
- [Autonomous Flight](02-02_Autonomous_Flight.md) owns evidence-driven execution toward a Goal Contract.
- [Mission Control Implementation](07_Mission_Control_Implementation.md) owns organizational adoption.
- [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md) owns maintained-knowledge checks.
- [Repository-Native Mission Control](../guides/Repository-Native-Mission-Control.md) applies this model in a repository.
