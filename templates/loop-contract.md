# Loop Contract: [loop name]

- **Loop ID and version:** [identifier]
- **Goal:** [Goal Contract]
- **Trigger:** [entry condition]
- **Operator:** [human, team, agent, or automation]
- **Evaluator:** [independent evaluator where required]
- **Recipient:** [handoff recipient]

## Round method

1. Observe current state and select one causal gap.
2. Plan the smallest authorized action.
3. Act within the authority boundary.
4. Observe persistent effects.
5. Evaluate declared checks.
6. Update state and request the next decision.

## Checks and evidence

[Floor, direction, sufficiency, environment, and evidence-bundle requirements.]

## Authority

- **Free:** [actions]
- **Propose:** [actions]
- **Frozen:** [actions]

## Coordination where applicable

Use [Loop Coordination and System Stability](../docs/13_Loop_Coordination_and_System_Stability.md) for shared limits.

- **Capacity:** [shared recipient, signal, limit, claim and release event]
- **Writes:** [contested effect, compatible writers and decision owner]
- **Feedback:** [observable outcome, delay, outstanding exposure limit and fallback if evidence is missing]
- **Hold and release:** [automatic trigger, manual stop authority, safe in-flight work, recovery evidence, restart rule and owner]

## Stop, escalation, and rollback

[Round bounds, capability gaps, unsafe signals, contention, rollback, and escalation recipient.]

## Handoff

[Required recipient response and transfer evidence.]
