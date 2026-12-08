# Mission Control Templates

These templates bootstrap repository-native Mission Control. Adapt their depth to risk and coordination cost. Delete fields that do not apply; do not leave material unknowns implicit.

| Template | Use |
|---|---|
| [Goal Contract](goal-contract.md) | Define Problem, Success, Solution constraints, evidence, and Landing authority |
| [Goal State](goal-state.md) | Record concise current operational truth |
| [Loop Contract](loop-contract.md) | Govern a repeatable round of work |
| [Evidence manifest](evidence-manifest.json) | Record machine-readable transition evidence |
| [Evidence summary](evidence-summary.md) | Explain evidence, limitations, and decision relevance for people |
| [Handoff receipt](handoff-receipt.md) | Close the transfer loop with a recipient decision |
| [Work-register item](work-register-item.md) | Route a bounded unit of outstanding work |
| [Goal registry](goal-registry.md) | Project compact portfolio routing from canonical goal objects |
| [Outstanding-work register](outstanding-work-register.md) | Route bounded work without creating a second plan |
| [Role assignment](role-assignment.md) | Define responsibility, capacity, delegation, coverage, and expiry |

The canonical semantics are defined in [Operational State and Delivery Control](../docs/12_Operational_State_and_Delivery_Control.md).

In the evidence manifest, `type` is `human`, `agent`, or `automation`. Check status is `pass`, `fail`, `hold`, `not-run`, `invalid`, or `not-applicable`. Replace all example identifiers before treating a manifest as evidence.

Registries should be generated from Goal Contracts, Goal States, and work items when feasible. If maintained manually, name their refresh time and treat links—not copied narrative—as authoritative.
