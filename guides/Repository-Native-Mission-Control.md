# Repository-Native Mission Control

## Purpose

This guide provides a minimal, durable control plane for a real project before a dedicated Flight Deck exists. It is suitable for human teams, agent-assisted work, and increasingly automated loops.

Repository-native control works because contracts, current state, evidence receipts, and implementation changes share revision history. The repository is not required to hold every artifact or conversation.

## Suggested layout

```text
.mission-control/
  README.md
  goals/
    G-EXAMPLE-001/
      contract.md
      state.md
      rounds/
        R1.md
      evidence/
        R1/
          manifest.json
          README.md
  loops/
    bounded-implementation.md
    delivery-release.md
  registers/
    goals.md
    outstanding-work.md
  assignments/
  decisions/
  exceptions/
```

Use only the directories the project needs. The templates in [`templates/`](../templates/README.md) and reference loops in [`reference/loops/`](../reference/loops/README.md) are starting points, not mandatory bureaucracy.

## Authority map

| Object | Owns | Does not own |
|---|---|---|
| Goal Contract | Problem, Success, Solution constraints, evidence, Landing authority | Current operational status |
| Goal State | Current multidimensional truth, next action, blockers, latest evidence | Immutable history or a replacement plan |
| Loop Contract | Round method, checks, authority, stop conditions | Goal outcome definition |
| Round record | Attempt, observations, evaluation, and next decision | Current truth after later rounds |
| Evidence bundle | Verifiable observations and limitations | The Landing decision itself |
| Registry | Compact routing and portfolio projection | A second source of truth |
| Decision or exception | Authorized choice, scope, rationale, expiry | Silent permanent policy change |

## Bootstrap sequence

1. Name the Mission and create the first bounded Goal Contract.
2. Create a concise Goal State with lifecycle, evidence, decision, delivery, and exposure values that matter.
3. Select or adapt a Loop Contract and record its version.
4. Assign the Goal owner, operator, evaluator, recipient, and Landing authority.
5. Run one round against one causal gap and produce an evidence bundle.
6. Update current state, preserve the round record, and request the next decision.
7. Add registries only when coordination requires them; generate them when feasible.

## State and history hygiene

Keep `state.md` short enough to answer “what is true now?” quickly. Move attempt narratives, detailed commands, and chronological logs into round records. Preserve decisions and exceptions as their own durable objects.

Avoid manually repeating status across a large README, a remaining-work page, registries, and Goal State. Link to the canonical object. Generated summaries should say how and when they were generated.

## Work routing and handoffs

Give outstanding work stable IDs and link each item to a goal. Record dependencies, accountable owner or claim, next action, and closure evidence. Close an item only when its declared closure condition is evidenced.

A handoff requires a recipient response. Use a receipt to record `accepted`, `returned`, `rejected`, or `routed`, together with conditions and the next accountable party. Publishing a branch or opening a pull request may initiate a handoff, but does not complete it.

## Team and assignment control

Use role assignments when responsibility, delegation, coverage, or operating capacity would otherwise be ambiguous. Record scope, authority, capacity or service window, current claims, backup, escalation, and expiry. Keep sensitive personnel data outside the control repository unless its presence and access policy are explicitly justified. Mission Control coordinates work and responsibility; it does not infer employee performance from activity volume or agent telemetry.

## Evidence storage

Commit small, durable evidence summaries and manifests. Put large binaries, logs, screenshots, recordings, generated reports, and sensitive artifacts in systems designed for retention and access control. Reference them with stable locations, hashes when useful, classification, and retention metadata.

Evidence is current only for the revision, environment, contract, and observation window it identifies. Mark supersession and invalidation explicitly.

## Automation path

Start with readable files and Git review. Add JSON schemas and validation before automating state transitions. Generate portfolio views from canonical objects before building parallel dashboards. Allow agents to claim work and perform only transitions granted by their Loop Contracts. A future Flight Deck should read and write the same conceptual objects rather than inventing a second operating model.

## Minimum useful review

Before a controlled change advances, confirm:

- the Goal Contract and Loop Contract are identifiable;
- current state names the revision and environment being discussed;
- checks produced evidence or are explicitly `not-run` or `hold`;
- persistent effects and rollback are understood;
- the recipient and required decision are named; and
- Landing, delivery, deployment, and activation have not been conflated.
