# Mission Control Document Index

This index maps the maintained Mission Control repository. The top-level [README](../README.md) provides the general overview and recommended entry path. This file owns navigation metadata; each linked document owns its subject matter.

## Canonical methodology

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`docs/03-01_Mission_Control_Operating_Model.md`](03-01_Mission_Control_Operating_Model.md) | Mission Control Operating Model | Primary organizational model | Defines Missions, Goal Contracts, loops, rounds, evidence, Landing, Product discovery, engineering substrate, health, knowledge, authority, and progressive adoption. |
| [`docs/02-02_Autonomous_Flight.md`](02-02_Autonomous_Flight.md) | Autonomous Flight | Execution and control model | Defines valid runs, the deterministic floor, directional evidence, bounded causal rounds, product/harness/direction feedback, transfers, and candidate completion. |
| [`docs/05-04_Agentic_Loop_Architecture.md`](05-04_Agentic_Loop_Architecture.md) | Agentic Loop Architecture | Reusable loop contract | Defines loop inputs, permissions, evaluation, durable state, readiness, engineering-substrate layers, Change Health, System Health, and transfer semantics. |
| [`docs/12_Operational_State_and_Delivery_Control.md`](12_Operational_State_and_Delivery_Control.md) | Operational State and Delivery Control | Operational control model | Defines orthogonal state dimensions, roles and delegation, accepted handoffs, delivery and activation transitions, evidence bundles, release control, and automation progression. |
| [`docs/13_Loop_Coordination_and_System_Stability.md`](13_Loop_Coordination_and_System_Stability.md) | Loop Coordination and System Stability | Coordination contract | Governs shared capacity, conflicting writes, pending feedback, stops, recovery and review of interacting loops. |
| [`docs/01-05_Agentic_Architecture_Reference.md`](01-05_Agentic_Architecture_Reference.md) | Agentic Architecture Reference | Technical architecture summary | Defines technical seams for reproducible demand, operations, persistent effects, proof, substrate controls, drift detection, and discoverable knowledge. |
| [`docs/07-03_Document_Suite_Alignment.md`](07-03_Document_Suite_Alignment.md) | Document Suite Alignment | Cross-document authority map | Defines shared terminology and assigns responsibility for goals, discovery, implementation, substrate, knowledge, and health across the suite. |
| [`docs/09_Change_Health_and_Knowledge_Maintenance.md`](09_Change_Health_and_Knowledge_Maintenance.md) | Change Health and Knowledge Maintenance | Detailed adopted contract | Defines immediate-change knowledge responsibilities, discovery, checks, evidence, authority, recurrence protection, observability, and progressive adoption. |
| [`docs/11_Product_Feature_Discovery_Brief.md`](11_Product_Feature_Discovery_Brief.md) | Product Feature Discovery Brief | Discovery contract and template | Keeps Product focused on evidence-backed Problem and Success before Solution, with explicit AI boundaries, readiness criteria, and review prompts. |

## Adoption and application

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`docs/07_Mission_Control_Implementation.md`](07_Mission_Control_Implementation.md) | Mission Control Implementation | Reusable adoption method | Maps current organizational conditions to loop selection, readiness, prerequisites, operating arrangements, evidence, and progressive expansion. |
| [`docs/10_Codex_Mission_Documentation_Health.md`](10_Codex_Mission_Documentation_Health.md) | Codex Mission: Documentation Health | Bounded implementation mission | Applies Change Health and knowledge maintenance to a specific monorepo; it is an implementation proposal, not universal methodology or proof of completion. |
| [`guides/Mission-Control-Implementation-Guide.md`](../guides/Mission-Control-Implementation-Guide.md) | Mission Control Implementation Guide | Portable application guide | A single-file guide for bringing the methodology into another organization or agent environment without importing the entire repository. |
| [`guides/Repository-Native-Mission-Control.md`](../guides/Repository-Native-Mission-Control.md) | Repository-Native Mission Control | Repository application guide | Provides a minimal control-plane layout, authority map, bootstrap sequence, state/history hygiene, work routing, evidence storage, and automation path. |

## Reusable templates and reference loops

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`templates/README.md`](../templates/README.md) | Mission Control Templates | Template index | Maps the generalized repository-native contracts and receipts. |
| [`templates/goal-contract.md`](../templates/goal-contract.md) | Goal Contract Template | Outcome contract | Captures Problem, Success, Solution constraints, evidence, authority, and Landing rules. |
| [`templates/goal-state.md`](../templates/goal-state.md) | Goal State Template | Current-state record | Records concise multidimensional operational truth, evidence, blockers, and the next accountable action. |
| [`templates/loop-contract.md`](../templates/loop-contract.md) | Loop Contract Template | Execution contract | Defines round method, checks, authority, stop conditions, rollback, and handoff requirements. |
| [`templates/evidence-manifest.json`](../templates/evidence-manifest.json) | Evidence Manifest Template | Machine-readable receipt | Captures evaluated revisions and environments, actors, checks, effects, artifacts, privacy, freshness, and transfer state. |
| [`templates/evidence-summary.md`](../templates/evidence-summary.md) | Evidence Summary Template | Human-readable evidence receipt | Explains what an evidence bundle establishes, check results, effects, limitations, and the requested decision. |
| [`templates/handoff-receipt.md`](../templates/handoff-receipt.md) | Handoff Receipt Template | Transfer receipt | Records the recipient's accepted, returned, rejected, routed, or pending decision and next accountability. |
| [`templates/work-register-item.md`](../templates/work-register-item.md) | Work-Register Item Template | Work-routing record | Gives bounded outstanding work a stable ID, goal link, dependencies, claim, next action, and closure evidence. |
| [`templates/goal-registry.md`](../templates/goal-registry.md) | Goal Registry Template | Portfolio projection | Projects goal ownership, lifecycle, evidence, and next decisions from canonical objects. |
| [`templates/outstanding-work-register.md`](../templates/outstanding-work-register.md) | Outstanding-Work Register Template | Work-routing projection | Projects dependencies, claims, state, next actions, and closure evidence without becoming a second plan. |
| [`templates/role-assignment.md`](../templates/role-assignment.md) | Role Assignment Template | Personnel and agent control record | Defines scope, responsibility, authority, capacity, coverage, escalation, substitution, and expiry. |
| [`reference/loops/README.md`](../reference/loops/README.md) | Reference Loops | Reference-loop index | Explains how reusable loops demonstrate but do not grant authority. |
| [`reference/loops/bounded-implementation.md`](../reference/loops/bounded-implementation.md) | Bounded Implementation | Reference Loop Contract | Controls one implementation round from causal gap through evidence and delivery handoff. |
| [`reference/loops/delivery-release.md`](../reference/loops/delivery-release.md) | Delivery and Release | Reference Loop Contract | Controls publication, review, merge, deployment, promotion, activation, observation, and rollback. |

## Communication and product exploration

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`docs/04-06_To_the_Moon_Book_Outline.md`](04-06_To_the_Moon_Book_Outline.md) | To the Moon Book Outline | Communication layer | Organizes the methodology into a leadership narrative: problem recognition, operating model, implementation, evidence, and organizational adoption. |
| [`docs/08-project-centric-knowledge-workspace-product-thesis.md`](08-project-centric-knowledge-workspace-product-thesis.md) | Project-Centric Knowledge Workspace Product Thesis | Product thesis | Explores a workspace and Flight Deck product that could expose Mission Control state, evidence, knowledge, and decisions; it does not define the methodology. |

## Supporting research

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`research/Full-Stack_Architecture_Reference.md`](../research/Full-Stack_Architecture_Reference.md) | Full-Stack Architecture Reference | Supporting technical research | Provides broader architecture patterns that may inform implementations without becoming universal Mission Control requirements. |
| [`research/Atlassian_AI_SDLC_Analysis.md`](../research/Atlassian_AI_SDLC_Analysis.md) | Atlassian AI SDLC Analysis | Comparative research | Compares external AI-SDLC observations with Mission Control and identifies reinforcement, gaps, and adoption considerations. |

## Repository governance

| Path | Title | Role | Brief description |
| --- | --- | --- | --- |
| [`README.md`](../README.md) | Mission Control | Top-level overview | Introduces the methodology, control model, major components, recommended reading order, source-of-truth policy, and repository map. |
| [`docs/INDEX.md`](INDEX.md) | Mission Control Document Index | Authoritative repository map | Maps every maintained file to its path, title, role, and brief description and supplies recommended reading paths. |
| [`AGENTS.md`](../AGENTS.md) | Repository Instructions | Contributor and agent policy | Defines methodology-preservation rules and the required Change Health review for repository edits. |
| [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Contributing | Contribution guide | Describes how to propose and review methodology, guide, and research changes. |
| [`CHANGELOG.md`](../CHANGELOG.md) | Change Log | Version history | Records material semantic changes to the document suite and repository structure. |

## Recommended reading paths

### Understand the operating model

1. [README](../README.md)
2. [Mission Control Operating Model](03-01_Mission_Control_Operating_Model.md)
3. [Autonomous Flight](02-02_Autonomous_Flight.md)
4. [Agentic Loop Architecture](05-04_Agentic_Loop_Architecture.md)
5. [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md)

### Adopt Mission Control in an organization

1. [Mission Control Operating Model](03-01_Mission_Control_Operating_Model.md)
2. [Mission Control Implementation](07_Mission_Control_Implementation.md)
3. [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md)
4. [Repository-Native Mission Control](../guides/Repository-Native-Mission-Control.md) when the first control plane is a repository
5. [Document Suite Alignment](07-03_Document_Suite_Alignment.md)
6. The contract or guide relevant to the first selected loop

### Implement codebase and knowledge health

1. [Engineering substrate in the Operating Model](03-01_Mission_Control_Operating_Model.md#engineering-substrate-and-codebase-stewardship)
2. [Engineering substrate and constraint placement](05-04_Agentic_Loop_Architecture.md#engineering-substrate-and-constraint-placement)
3. [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md)
4. [Agentic Architecture Reference](01-05_Agentic_Architecture_Reference.md)
