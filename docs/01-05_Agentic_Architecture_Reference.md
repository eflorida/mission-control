# Agentic Architecture Reference

This document intentionally summarizes the companion architecture reference.

Highlights:
- Verification over understanding.
- Guardrails over guidance.
- The repository and executable environment form the control plane; the natural-language prompt is only one input.
- Feedback loops are the senses.
- Stable seams over framework choices.
- Explicit boundaries and contracts.
- Goals are durable outcome contracts, not transient prompts or task lists.
- Persistent effects matter more than plausible outputs.
- Evaluation surfaces must be protected from the system they judge.

## Goal-oriented architecture

A goal-capable system requires stable separation between:

- the implementation actor that changes the product;
- the driver that approaches the product through a real user, API, browser, command, or simulator surface;
- the scorer or judge that interprets observed behavior and effects;
- the controller that chooses the next gap under policy;
- the Governor or human authority that changes direction or authorizes Landing.

When the product itself contains an agent, the development agent and product agent must not share privileged context. The product-facing interaction should receive only the information and tools available to a real user.

## Executable verification

The architecture should make the following reproducible and observable:

- data and service fixtures;
- model and configuration identity;
- code revision and served build identity;
- tool contracts and rejected operations;
- visible output and persistent state changes;
- deterministic regression checks;
- directional evaluations and their provenance.

Infrastructure or fixture failure is not product evidence. Preflight must establish a valid world before a score can influence the product loop.

The end-to-end unit of capability is:

`demand -> representation -> operation -> persistent effect -> observable proof`

## Engineering substrate as a control surface

The codebase and executable environment shape what humans and agents are likely and permitted to produce. Existing abstractions, examples, workarounds, deprecated APIs, and boundary violations can propagate as apparent precedent. Architecture and technical debt therefore influence both maintainability and the reliability of future automated change.

Prefer to eliminate invalid paths through domain modeling, typed APIs, clear ownership, stable module boundaries, refactoring, and removal of obsolete alternatives. Enforce remaining retained constraints through static analysis, tests, formal methods where proportional, and runtime controls. Keep feedback fast, reproducible, attributable, and actionable so a failing mechanism helps the executor repair the cause rather than route around it.

Use prose and human review for intent and judgment that executable mechanisms cannot decide. Do not encode uncertain or disputed preferences as deterministic rules without their governing decision, and do not build generalized infrastructure when a bounded correction has no credible recurrence or reuse.

## Architectural drift as a monitored signal

Executable checks protect known invariants, but passing local checks cannot establish coherence across successive PRs and services. Keep versioned architecture decisions, service and data ownership, interface contracts, exceptions, and links to governing checks available for cross-change review. Detect duplicated rules, diverging conventions, coupling growth, and uncoordinated changes to related systems through code and runtime evidence.

A System Health finding links the observed change to the intended rule and states uncertainty. A qualified owner decides whether the implementation should change or the rule is outdated. Repair is verified against behavior and retained constraints; the resulting decision, check, or exception becomes durable context for future changes. This gives the architecture a feedback path without treating a static document or an agent's interpretation as infallible.

## Discoverable knowledge and immediate Change Health

Provide a concise root agent entry point and an authoritative system map: user-facing names and aliases lead to actual app and service paths, route or capability locations, local instructions, dependencies, ownership, and relevant decisions. Load deeper context for the affected scope. Do not create a parallel navigation truth in several files; use links or generated views.

Maintain implementation descriptions with the change and preserve approved intent separately. Validate referenced paths, local links, inventories, and architectural constraints where feasible. Semantic review verifies that documentation still expresses the accepted behavior and rationale; a structural checker cannot prove this.

Tie Change Health evidence to the full reviewed change and governing-document versions. Keep lightweight pre-commit feedback and acceptance-boundary enforcement compatible with existing tools. Relevant edits invalidate previous evidence. Export inspectable records for Flight Deck and later System Health review without requiring a new application or memory service.

See [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md).
