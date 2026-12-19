# Mission Control Operating Model

Mission Control is the organizational operating system for engineering.

Core concepts:
- Change is represented as durable artifacts.
- Work progresses through bounded loops rather than fixed stages.
- Leadership governs missions, goals, priorities, authority, and policy.
- Execution occurs through feedback loops connected by evidence-backed transfers.
- Human and autonomous execution are interchangeable behind stable loop contracts.
- Agents may establish candidate completion; Landing authority determines whether evidence is sufficient to close a goal.
- The engineering substrate is part of the control system; deterministic constraints should carry rules that do not require judgment.
- System health is continuously observed across changes; significant architectural drift becomes governed improvement work with its own evidence and owner.

## Control hierarchy

Mission Control distinguishes strategic intent from executable outcomes:

`Mission -> Goal Contract -> Loop Invocations -> Rounds -> Evidence -> Landing`

- A **Mission** defines the organizational change being pursued and why it matters.
- A **Goal Contract** defines an observable outcome, its boundaries, and the evidence required to consider it complete.
- A **Loop** defines how a class of work executes, evaluates, and transfers.
- A **Round** is a bounded attempt to close one attributable causal gap within a goal.
- **Evidence** demonstrates behavior, persistent effects, reliability, and retained constraints.
- **Landing** is the governed decision that the goal has been satisfied and may close or transfer.

A mission may contain multiple goals. A goal may invoke several loops, and a loop may be reused by many goals. Tasks and plans are candidate routes through the work; neither defines the outcome.

## Goal Contract

A Goal Contract is a durable, versioned control artifact. It should contain:

- objective and desired state;
- relationship to the parent mission;
- scope and explicit exclusions;
- completion conditions and observable persistent effects;
- deterministic regression floor;
- approved scenarios or demand examples;
- required evidence and reliability thresholds;
- authority boundaries and protected evaluation surfaces;
- budget, stop, and escalation rules;
- Landing authority;
- provenance and version history.

The Goal Contract remains stable during autonomous execution unless its governing authority approves a versioned change. The implementation may change; the loop may not silently rewrite the outcome or the standard that judges it.

## Goal State

Goal State is the mutable operational companion to the Goal Contract. It records the active round, current gap, known failures, accumulated evidence, next action, blockers, and state.

Operational state is multidimensional. At minimum, distinguish the goal lifecycle (`proposed`, `active`, `blocked`, `candidate-complete`, `landed`, or `abandoned`) from round, delivery, evidence, decision, and exposure state whenever those dimensions matter. A merged or deployed change can still be awaiting activation, evidence, a recipient decision, or Landing authority. Do not compress these facts into a single optimistic status string.

Goal State enables disposable agent sessions without disposable organizational memory. Every material state claim should retain provenance to the evidence that supports it.

Major concepts:
- Command Deck
- Mission Profile
- Goal Contract
- Goal State
- Flight Deck
- Telemetry
- Mission Log
- Landing

See [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md) for the canonical state dimensions, role model, handoff semantics, evidence bundles, and delivery transitions.

## Delivery, handoffs, and personnel control

Mission Control governs people, teams, agents, and automation through the same explicit responsibilities and authority boundaries. A Goal Contract names accountable ownership and Landing authority; a Loop Contract names the operator, evaluator, recipient, transition authority, and stop conditions. Delegation records scope, permitted actions, constraints, expiry, and the principal that remains accountable.

A handoff is not complete when work is merely posted. The recipient must accept, return, reject, or route it. Likewise, implementation, branch publication, review, merge, deployment, promotion, activation, observation, and Landing are distinct events. Projects may combine low-risk transitions, but they must not infer outcome completion from a delivery event.

Goal registries and outstanding-work registers help route a portfolio. They remain projections of Goal Contracts, Goal States, and round evidence rather than competing sources of truth. This supports assignment, capacity, escalation, and accountability without turning Mission Control into an employee-scoring or surveillance system.

## Product discovery and feature shaping

Product discovery provides evidence and direction to Mission and Goal Contract formation. It does not pre-author the solution.

Use **Problem -> Success -> Solution** as the working order:

- **Problem** identifies who is affected, what happens today, why it matters, and the evidence supporting that claim.
- **Success** describes what would be observably different, along with known constraints, exclusions, and the evidence that could establish the outcome.
- **Solution** is a hypothesis developed after the first two are independently understandable. Engineering leads technical solution exploration; Product resolves user and business tradeoffs; Design and QA contribute interaction and verification expertise.

A Product Discovery Brief is an input to direction and goal formation, not a replacement for a Goal Contract or implementation plan. It separates confirmed facts, stakeholder interpretations, assumptions, and open questions; links claims to source evidence; and preserves suggested solutions only as non-binding hypotheses. It should be short enough for the responsible humans to read and challenge.

AI may help retrieve, compare, summarize, and question source material. It may not manufacture requirements, edge cases, certainty, or implementation detail to make the artifact appear complete. Uncertainty remains explicit until research or an authorized decision resolves it.

The brief is ready for Goal Contract formation when the problem, affected people, desired observable change, material constraints, exclusions, evidence, and consequential unknowns are clear enough to choose whether and how to invest. It does not need exhaustive requirements or a selected implementation.

See [Product Feature Discovery Brief](11_Product_Feature_Discovery_Brief.md) for the reusable contract and template.

## Engineering substrate and codebase stewardship

Mission Control treats the engineering substrate as an active control surface, not a passive container for implementation. It includes codebase shape, architecture, APIs, domain models, types, module and dependency boundaries, build and delivery systems, static analysis, tests, formal methods where warranted, runtime controls, observability, and the feedback paths that make failures attributable and repair verifiable.

This matters more as throughput increases. Humans and agents learn from the paths already present in the system. A clear abstraction makes the intended implementation easy to extend; an obsolete API, workaround, duplicated rule, or porous boundary can be copied as though it were approved precedent. Technical debt therefore creates both maintenance cost and propagation risk.

Place a retained constraint at the highest deterministic layer that can decide it reliably:

1. Eliminate the invalid path through architecture, API design, domain modeling, types, boundaries, refactoring, or deletion of obsolete alternatives.
2. Detect remaining violations through compilers, static analysis, dependency rules, tests, model checking, or other executable checks.
3. Observe production behavior through runtime assertions, invariants, traces, simulations, canaries, feature controls, and rollback signals.
4. Keep concise documentation, skills, instructions, or human review for intent, tradeoffs, procedures, and judgments that executable mechanisms cannot decide.

This ordering is a preference, not permission to over-engineer. A proposed constraint must be proportional to recurrence, consequence, confidence, maintenance cost, and reuse. Do not encode a disputed architectural preference as an invariant merely to avoid a decision.

**Codebase Stewardship** is the continuing responsibility to improve this substrate. Repeated corrections, review comments, exceptions, incidents, slow or ambiguous verification, and System Health findings are inputs. The steward asks whether the failure class can be eliminated, detected earlier, explained by a better interface, or made cheaper to verify. The resulting refactor, check, removal, exception, or governing decision remains attributable and is evaluated against behavior.

Engineering-substrate readiness is part of progressive autonomy. High performance on isolated tasks does not justify greater authority when builds are irreproducible, verification is slow or unavailable, boundaries are unclear, or legacy examples encourage unsafe imitation. A bounded foundation mission may improve these conditions before authority or throughput expands.

## Change Health and maintained knowledge

Change Health evaluates the coherence of an immediate change before its acceptance. System Health evaluates accumulated effects across changes and goals. Both use the same governing decisions, ownership, exceptions, and evidence; neither grants permission to rewrite intent to match an implementation.

Applicable change-producing loops include a knowledge maintenance contract: consult authoritative context, assess the change's impact on that context, update affected knowledge while the working context is available, and verify consistency. This is part of the loop's existing evaluation and transfer conditions, not a mandatory new stage or a separate mission for every change. A no-documentation-impact determination is valid when supported by the reviewed diff and rationale.

Documentation records requirements, architecture, boundaries, decisions, and rationale. Skills specify reusable procedures. Agent entry instructions route work and state applicable rules. Goal State records execution progress. Memory and transcripts can help locate evidence, but do not supersede approved records. Executable checks enforce retained constraints where feasible.

Knowledge must be discoverable through the vocabulary of the requested work. A monorepo maintains a system map linking user-facing app names and aliases to actual app directories, route or capability maps, local guidance, dependencies, and ownership. Root agent instructions provide a concise entry point; deeper context is loaded for the affected scope. Maps distinguish planned capabilities from implemented locations.

The working executor updates descriptions of verified behavior and proposes revisions to governing requirements, architectural decisions, and policy under their named authority. Current guidance stays concise; superseded decisions, approvals, and evidence retain history. Do not turn an unapproved inference into a requirement or silently legitimize drift through a documentation edit.

Change Health evidence identifies the reviewed code and documentation revisions, scope, impact assessment, deterministic results, semantic review, unresolved findings, and dispositions. Relevant later edits invalidate the previous assessment. Local hooks provide fast feedback; the acceptance boundary enforces the required assessment even when a hook was bypassed. Human review is determined by policy and uncertainty, not required for every documentation update.

See [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md) for the shared contract and [the Codex monorepo mission](10_Codex_Mission_Documentation_Health.md) for a bounded implementation.

## System health and architectural stewardship

Local checks can pass while successive changes gradually diverge from architecture decisions, duplicate business rules, or create incompatible behavior between related systems. Faster, partly autonomous delivery increases the rate at which this cumulative drift can appear. Mission Control therefore treats system health as an ongoing source of Change Intent, not merely a cleanup activity after delivery.

A System Health loop periodically or eventfully inspects changes across a defined scope and time window. It compares observed behavior and implementation with versioned decisions, conventions, interfaces, ownership maps, operational signals, and prior exceptions. It also looks for repeated corrections, copied workarounds, growing suppression or exception patterns, obsolete paths, and slow feedback that indicate a substrate weakness. It produces evidence-backed findings and routes them for a decision: dismiss a false positive, record an intentional exception, update obsolete architectural guidance, improve the substrate, investigate, prioritize debt, or authorize bounded repair. Humans and agents may initiate findings; neither may silently redefine the intended architecture.

Findings connect to goals and other loops through normal triage and transfer. Urgent defects may enter incident or support work; a cross-system mismatch may need investigation and design; a safe, bounded correction may enter an implementation loop. Each disposition retains an owner, rationale, and revisit trigger. Repair is complete only when the intended pattern and behavior are verified, relevant checks or guidance are updated, and recurrence can be observed.

Leadership provides capacity and decision rights for architectural stewardship. Evaluate the loop through consequential drift found and resolved, recurrence, downstream incidents and rework, and review effort; a high count of findings or automated refactors is not success by itself.

### Capacity and coordination

Leadership assigns decision rights where loops compete for the same resources or outcomes. Limit new work when recipients cannot absorb it or when additional changes would obscure the evidence needed to judge earlier ones. Preserve capacity for verification and recovery.

System Health also examines how the organization operates. Repeated reversals, aging handoffs and controls that cost more than the risk they address deserve investigation. The owner can simplify or retire work under the same evidence and authority rules used to introduce it. See [Loop Coordination and System Stability](13_Loop_Coordination_and_System_Stability.md).

## Implementation through progressive enhancement

Mission Control is adopted through progressive enhancement of the organization that exists today. A team can adapt a bounded area of work around goals, loop contracts, durable artifacts, evidence, and governed transfers while people continue performing the execution. Working loops create knowledge and evidence that guide further improvements and the addition of other loops.

Progressive enhancement includes process, data, evaluation, human visibility, tooling, and execution. Progressive autonomy is one possible improvement within it. Loop capability and machine authority are assessed separately; authority changes only when the proposed scope is supported by evidence and policy. Different loops may use different combinations of human, deterministic, and AI execution indefinitely.

Readiness is specific to a loop, its accepted case types, and its proposed authority. For required data, assess three dimensions independently:

1. **Collection and existence:** do we collect or have it?
2. **AI access and usability:** can we easily and appropriately share it with AI?
3. **Human visibility and use:** can people inspect and act on the relevant state, evidence, and outcomes?

Accuracy, freshness, provenance, ownership, and permissions apply across all three. Access alone does not establish truth, and agent context cannot substitute for durable organizational state.

Leadership selects adoption goals, allocates operating capacity, resolves decision rights, and funds prerequisites in relation to observable outcomes. Existing systems and useful practices can remain in place while contracts define how new loops connect to them. Expensive migrations and shared foundations require a demonstrated dependency or credible reuse case.

The adoption effort itself operates through goals, bounded improvements, evidence reviews, and governed decisions to continue, enhance, expand, redirect, stop, or land. Its success is sustained organizational value, including downstream quality and total operating effort.

The [Mission Control Implementation method](07_Mission_Control_Implementation.md) provides current-state assessment, loop selection, readiness analysis, operating arrangements, reusable worksheets, and expansion decisions.
