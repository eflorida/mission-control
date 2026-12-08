# Reference Loop: Bounded Implementation

## Contract

- **Purpose:** turn one causal gap into an evaluated candidate change.
- **Trigger:** an active Goal Contract and a ready, claimed work item.
- **Round bound:** one causal gap, one coherent candidate, one evaluation decision.
- **Output:** candidate revision, evidence bundle, updated Goal State, and handoff request when applicable.

## Method

1. Read the Goal Contract, current Goal State, relevant local instructions, and preserved foundations.
2. Claim the work and identify the smallest causal gap.
3. Record the intended change, checks, persistent effects, and rollback approach.
4. Implement only the authorized change.
5. Evaluate required floor, direction, sufficiency, substrate, and Change Health checks.
6. Emit an evidence bundle and update current state.
7. Stop, continue with a newly authorized round, or request a delivery handoff.

## Stop conditions

Stop and route when authority is missing, the environment cannot run a required check, another operator owns a conflicting claim, evidence is invalid, or the candidate exceeds the round bound.

Local completion is not branch publication, review acceptance, merge, deployment, activation, or Landing.
