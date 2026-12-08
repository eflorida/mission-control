# Reference Loop: Delivery and Release

## Contract

- **Purpose:** move an eligible candidate through the delivery transitions required by its Goal Contract.
- **Trigger:** a revision with current implementation evidence and an identified recipient.
- **Round bound:** one authorized transition or one explicitly coupled set of transitions.
- **Output:** transition receipt, updated operational state, and observation or rollback evidence.

## Entry gates

- eligible revision and environment are named;
- required checks are current for that revision;
- persistent effects and rollback are understood;
- review, release, or activation authority is identified; and
- an observation owner and window are defined when exposure changes.

## Method

1. Confirm the requested `from` and `to` states and preconditions.
2. Perform the authorized publication, review, merge, deployment, promotion, or activation action.
3. Observe the persistent result in the target system.
4. Evaluate transition checks and exposure signals.
5. Emit a receipt and request recipient acceptance.
6. Continue, hold, return, or roll back according to the contract.

## Exit and rollback

The transition is complete only when its target state is observed and the required recipient decision is recorded. Pause or roll back when a declared threshold is crossed, evidence is invalid, or the actual exposure exceeds authority.

Successful delivery does not itself Land the goal. Landing remains a separate evidence-and-authority decision.
