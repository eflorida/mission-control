# Loop Coordination and System Stability

Status: methodology contract for interacting loops. The examples illustrate local policy choices.

A review team can accept four changes this afternoon. Three implementation loops each see four free slots and start four changes. Every loop respected its own limit. The team now has twelve changes to review.

**Govern shared capacity where the work converges.** A Loop Contract controls an individual invocation. Coordination limits the combined work that people, systems and customers must absorb. Apply these controls where shared resources, competing writes or delayed evidence create a material risk. A single owner with a visible queue can operate them manually.

## Decide whether to start more work

Give each loop one observable purpose. The Goal Contract retains accountability for the whole outcome across specialized loops. Before starting work or increasing exposure, check the applicable limits at that boundary.

| Constraint | What to observe | What to do at the limit |
| --- | --- | --- |
| Recipient capacity | Outstanding claims, unaccepted transfers, oldest wait and available service window across all producers | Defer new starts feeding that queue. Keep review, correction and acceptance moving. |
| Shared writes | Active claims on a decision, interface, dataset or behavior | Serialize competing changes or route the trade-off to the named decision owner. |
| Delayed feedback | Changes affecting the same outcome that still lack a trustworthy observation, their age and affected population | Hold further exposure that would compound risk or obscure attribution. Continue observation and recovery. |

For each material limit, name the owner, source, unit, scope, trigger, permitted work during a hold and release condition. Derive limits from observed capacity, recovery cost and consequences. If a critical signal disappears, mark it unknown and use the declared fallback. An empty dashboard cannot establish spare capacity.

In the review example, one dispatcher can allocate the four slots from a shared register. Automated producers need an equivalent way to prevent simultaneous claims on the same slot. Count a reservation once as it moves into review. Release it at the agreed acceptance or withdrawal event. Reconcile abandoned claims with the recipient before reuse. A transfer request alone does not free the slot.

## Resolve competing changes

Feedback may travel in both directions. Assign one accountable decision owner for a contested effect, even when different teams edit different files. Multiple writers can proceed where their scopes are demonstrably compatible.

Suppose one loop caches account data to improve response time and another disables caching to prevent stale balances. Both checks pass in isolation. Compare the changes against the same freshness requirement and latency target. If they conflict, suspend competing writes, retain both findings and route the trade-off to the owner. Resume against a recorded decision and a refreshed baseline. If the goal itself must change, use a governed Goal Contract revision.

Look for repeated reversals across revisions, including changes that merge cleanly. Check for deliberate rollbacks and experiments before attributing interference. A conflict count is a signal for investigation.

## Bound change while evidence is pending

Separate the first available signal from the one that answers the goal. A passing build can establish technical readiness while customer adoption remains unknown. Record the baseline, affected cohort, expected observation window, reliable source and decision due when evidence arrives.

For example, a team might allow one onboarding experiment per overlapping cohort until it can observe first-request completion. It can still fix an unrelated defect. If the observation window closes with too little data, the owner can extend the window, narrow exposure or end the experiment. Record the uncertainty. Elapsed time alone cannot justify expansion or Landing.

Protected invariants remain in force. A permitted trade-off needs an agreed measure, allowable range, duration, recovery action and authority before exposure. An executor cannot lower its own regression floor, change the governing instructions or approve its own exception. Route proposed changes to the responsible authority for separate evaluation.

## Stop and recover

Distinguish a routine hold on new work from an emergency stop affecting work already underway.

1. **Contain.** Apply the declared trigger or let a designated operator stop the affected action manually. Stop scheduling retries that would bypass the hold. Identify in-flight work and any effects already committed.
2. **Recover.** Follow the authorized safe stopping point, rollback or forward correction. Keep monitoring and authorized recovery available. Escalate irreversible effects to their owner.
3. **Verify.** Check actual persistent state, outstanding claims and evidence freshness. Resolve the cause or record the authorized mitigation. A cleared queue alone cannot resolve a broken evaluator.
4. **Resume.** The named authority or a preauthorized rule records the release evidence and restarts within current limits. After an incident, a limited trial can establish whether wider operation is safe.

Use [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md) to record these decisions. A stop does not undo a deployment or transfer ownership.

## Inspect the loops themselves

System Health examines recurring congestion, reversals, feedback delays and the cost of controls across goals. Trace a sample to the underlying work. A long queue might reflect slow review, poor submissions or a deliberate exposure limit. Each calls for a different intervention.

Include removal among possible dispositions. For an unused feature, redundant check, stale instruction or obsolete loop, identify the original purpose, remaining consumers, evidence of need, removal authority and recovery path. Test a narrower replacement or withdrawal against representative cases. Verify retained protections and watch for recurrence before closing the change. Preserve decision history. An improving model alone cannot justify retiring a safeguard.

A Flight Deck view should let an operator see **what is waiting, why, who can act and what would release it**. Show shared occupancy and oldest wait, pending outcome evidence and its age, contested writes, active holds and recovery decisions. Link to authoritative records and show when signals were last verified. An existing work register can provide this view.

## Source and scope

[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/) describes practitioner experience with queue limits, independent evaluation, feedback delay and removal. Mission Control extends those ideas to shared organizational capacity and decision rights. The examples above are illustrative and make no claim about deployment or measured results.
