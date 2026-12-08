# Mission Control
## A portable implementation guide for engineering leaders and agents

**Use this document as shared context in Claude, Cursor, or another work environment.** It describes the Mission Control operating model, how to introduce it into an existing engineering organization, and a starting point for Raiven. The operating principles are portable. The pilot ideas are proposals to evaluate against local evidence.

## 1. The operating model

Mission Control organizes engineering around outcomes, reusable loops, durable artifacts, and evidence-backed decisions. Leadership sets direction, allocates capacity, and names decision authorities. Product, Engineering, and QA shape the outcome and its verification. Humans, agents, and deterministic automation can execute different parts of the same loop under explicit rules.

| Layer | Responsibility |
|---|---|
| Mission Control | The organizational operating model for setting direction, governing work, and learning from results. |
| Autonomous Flight | The execution model for pursuing a goal in bounded rounds, evaluating results, and escalating or proposing completion. |
| Agentic Loop Architecture | The contracts, state, evaluation, and permissions that make loops repeatable. |
| Flight Deck | The engineering control plane and experience for inspecting goals, evidence, exceptions, and decisions. Existing tools can provide the first views. |

A **Mission** connects work to a strategic outcome. A **Goal Contract** defines a bounded result. A goal may invoke several **Loops**. A **Round** is one bounded attempt to resolve an attributable gap. **Landing** is the governed acceptance decision. Choose loops based on the work and evidence. New information can send work back for clarification, investigation, or another round.

The **Governor** is the policy and decision function. It governs routing, authority, evidence requirements, goal revisions, exceptions, and Landing. A named human, existing review mechanism, or policy-driven automation can perform that function within explicit bounds.

## 2. How Product and Engineering work together

**Problem → Success → Solution** is the working language. It maps to **Why → What → How** and tells the story in the order people need it.

| Step | What to capture | Who leads |
|---|---|---|
| **Problem · Why** | Who is affected, what happens today, why it matters, and what evidence supports it. | Product leads problem framing. Support, Engineering, and QA contribute observations. |
| **Success · What** | What will be observably different, relevant constraints and exclusions, and what evidence will establish acceptance. | Product leads outcome definition. Engineering and QA help make success verifiable and surface tradeoffs. |
| **Solution · How** | The proposed approach, user-facing tradeoffs, and an implementation plan grounded in the actual system. | Engineering leads solution exploration and owns the technical plan. Product helps resolve user-facing choices. QA shapes verification. |

A solution idea offered during intake is a hypothesis. Preserve it as context and keep the problem and success criteria independently readable. When Engineering picks up the work, the implementation plan becomes the primary build artifact. Scale it to the change. A small fix may need a few lines. A cross-service change may need sequencing, data migration, rollout, and recovery.

Use a concise Product Discovery Brief before Goal Contract formation when the problem still requires research. Separate confirmed facts, interpretations, assumptions, and open questions; link claims to source evidence; and keep proposed solutions in a clearly non-binding section. AI can help retrieve and synthesize evidence or expose contradictions, but it must not manufacture requirements, edge cases, or implementation detail. The brief is ready when the problem and desired observable change are decision-ready, not when the document is exhaustive.

Two useful handoffs are **Ready for Engineering**, when Problem and Success are clear enough to investigate, and **Ready to Build**, when the approach, plan, and verification path are adequate for the risk. Use these as acceptance conditions in whichever workflow the team already has. If implementation exposes a better route, Engineering can revise the plan within scope. If it changes the promised behavior, scope, or acceptance criteria, bring the decision back to the named authority.

**Example.** Customers resubmit requests because they cannot tell whether the first attempt succeeded. Success means customers can tell whether the request was received and know how to recover from failure. Engineering investigates the existing flow and proposes a confirmation and status treatment. The implementation plan identifies where state comes from and how QA will verify success, delayed responses, and retries.

## 3. Record the goal separately from the plan

The **Goal Contract** is the versioned agreement. The **Goal State** is the current operational record. Both can begin in an issue and linked artifacts.

| Record | Minimum useful content |
|---|---|
| Goal Contract | Owner and decision authority, Problem, Success, scope and exclusions, observable completion conditions, required evidence, permitted actions, budget or timebox, escalation and stop rules, Landing authority. |
| Goal State | Goal lifecycle plus relevant round, delivery, evidence, decision, and exposure state; owner; revision and environment; next action or causal gap; blockers; and evidence links. |
| Implementation plan | Selected approach, affected surfaces, sequence, risks, verification, and rollout or recovery where applicable. |
| Decision and evidence | What was observed, source or revision, who decided, rationale, and any exception with its owner and revisit trigger. |

The approved Goal Contract controls changes to success criteria. A build agent can propose completion once the evidence is assembled. Only the authority specified in the contract can mark the goal **landed**. Keep evidence and decisions where the next person or agent can resume without the original conversation.

Do not use one status to hide distinct facts. Implementation, branch publication, review, merge, deployment, promotion, activation, observation, and Landing are separate transitions unless the contract explicitly couples low-risk steps. A handoff completes when its recipient accepts, returns, rejects, or routes it—not when the sender posts an artifact.

## 4. Design and operate a loop

A loop is a reusable operating contract for a class of work such as production triage, feature shaping, implementation, verification, or architectural stewardship.

**Input → Work → Evaluate → Artifact and evidence → Transfer**

Define:

1. **Entry.** Trigger, accepted cases, required context, and how to handle missing or invalid inputs.
2. **Work and authority.** Accountable owner, executor, allowed actions, and protected surfaces. State what the executor may change, what it may propose, and what stays frozen for the run.
3. **Evaluation.** Preconditions, retained constraints, evidence of the intended effect, and who judges uncertain cases.
4. **Output.** The artifact a recipient can use, its provenance, and the evidence attached to it.
5. **Transfer.** Recipient, acceptance conditions, ownership transfer, and how to prevent duplicate actions. The recipient records acceptance, return, rejection, or routing; notification alone is not acceptance. Triage can return for information, reject, route, investigate, or escalate.
6. **Recovery.** Time and retry limits, stop rules, escalation, and how the work continues if the agent or integration is unavailable.

For goal-directed development, use a reproducible baseline. Verify the served revision, configuration, services, and fixtures needed for evaluation. An invalid run routes to environment or harness recovery. A valid failure informs the next causal gap. Keep three judgments distinct:

- **Floor.** Deterministic tests, contracts, and effect checks protect capabilities already earned.
- **Direction.** Approved realistic scenarios reveal the next meaningful shortfall. For variable behavior, repeat and calibrate against human judgment where needed.
- **Sufficiency.** The named authority judges whether the evidence satisfies the goal.

A round can span several layers when they contribute to one causal gap. Verify through a real interface and inspect the persistent effect where applicable. Preserve the new behavior with a check where feasible. Keep the approved scenarios, existing regression floor, and scoring criteria protected from the executor being evaluated. Route repeated harness failures to improve the harness. Route decisions about goal scope, continuation, or stopping to the direction authority. Each operational loop can use a simpler protocol appropriate to its work.

## 5. Keep knowledge and system health in the work

**Change Health** evaluates the immediate change before acceptance. Start with a concise repository entry point and an authoritative map from user-facing capabilities to apps, routes, services, dependencies, ownership, and relevant decisions. Load deeper guidance for the affected scope. Maintain implementation descriptions in the same change when behavior or boundaries move. A justified no-impact assessment is valid.

Use fast local feedback for checkable links, paths, inventories, and invariants. At PR or acceptance, assess the full change against its declared baseline and review semantic accuracy where relevant. Attach the assessment to the reviewed revision and governing context. Relevant edits invalidate prior evidence. Route proposed changes to governing decisions separately and capture authorized exceptions.

**System Health** looks across changes over time. A weekly PR audit can identify divergent conventions, duplicated business logic, incompatible cross-service behavior, or unmanaged coupling. Cite concrete changes and the governing decision or pattern. A qualified owner confirms, dismisses, investigates, records an exception, updates obsolete guidance, or routes a bounded repair. Verify the repair and look for recurrence. Measure consequential findings resolved and review cost alongside recurrence.

## 6. Adopt through progressive enhancement

1. **Study actual work.** Sample recent cases with the people who receive and perform it. Record delays, missing context, repeat clarification, rework, ownership, exceptions, and where authoritative state lives. Ask leadership which outcome warrants investment.
2. **Choose a bounded first loop.** Compare candidates by value, case volume, verification cost, readiness, risk, and fit with current work. Give the pilot one owner, a sponsor, operating capacity, a timebox, and an explicit review decision.
3. **Assess data in three dimensions.** For each input ask whether it exists, whether agents can access and use it appropriately, and whether humans can inspect and act on it. Check ownership, freshness, provenance, and permissions separately. Narrow scope or fund a prerequisite when evidence is missing.
4. **Operate the contract with current capabilities.** A human-operated loop is a valid implementation. Introduce agents first where drafting, retrieval, or analysis reduces effort. Give each state claim one authoritative home and specify how existing processes receive transfers.
5. **Measure the whole loop.** Establish a baseline for comparable cases. Track time to usable disposition or verified completion, human effort, clarification, rework, exceptions, and evidence quality. Include maintenance and downstream review. Sample ordinary team members with different levels of AI experience.
6. **Decide what to change next.** Improve the current loop, add an adjacent loop, invest in a shared dependency, delegate a specific action, or narrow or stop the pilot. Increased autonomy is a separate decision for each action. It requires evidence for the case mix, permissions, evaluation, and recovery appropriate to the consequences.

Flight Deck gives humans and authorized agents access to the same governed state, evidence, uncertainty, and pending decisions. Start with issue views, PR summaries, and linked CI evidence. When assembling a trustworthy view repeatedly costs time or hides decisions, consider an integration or control plane. Engineering can own the workflow and publish useful status to others through their existing channels.

## 7. Starting the conversation at Raiven

Treat the following as starting hypotheses and confirm the current workflow with the team.

- **Product-to-Engineering readiness.** Try Problem → Success → Solution on one stream of new work. Compare clarification after pickup, review effort, and acceptance rework. This is a strong candidate if vague briefs or premature commitments are the recurring friction.
- **Production support.** Use one category with recurring cases and a clear verification path. Start with agent-drafted, source-linked assessment and proposed routing. Have a named human confirm disposition and carry the success criteria through QA where a fix proceeds.
- **System Health.** Build on the weekly agent-assisted PR review Erik has described. Give confirmed findings an owner and disposition, then track which repairs held. Establish the baseline and current follow-through before claiming results.

Choose one primary pilot based on recent cases. Azure Boards and the repo are viable starting surfaces. Linear and Slack are a separate tooling hypothesis. If testing them, choose one stream of new work, name its authoritative tracker, and compare the coordination effort of a representative group. Evaluate whether shared templates, issue context in Cursor or Claude, and linked conversation actually improve the workflow before committing to migration.

## 8. Handoff prompt for Claude or Cursor

> Use the attached Mission Control guide as the operating model for helping me improve engineering delivery at Raiven. Begin in discovery and design. Use the work context I provide and the company sources I authorize. Distinguish observed facts, reported practices, and hypotheses. Look at recent cases, existing ownership and handoffs, and the evidence used to verify work. Compare a small set of first-loop candidates and recommend one based on value, readiness, and verification cost.
>
> Draft a pilot Goal Contract and Loop Contract using the guide. Include Problem → Success → Solution, the current baseline, named decision roles, accepted case types, agent permissions, transfer and recovery rules, where durable state lives, and how we will measure outcomes and human effort. Keep the pilot proportional to the team and its existing tools. Treat tooling changes and expanded agent authority as decisions supported by evidence. Ask me for material missing facts and surface decisions for review before changing workflows or systems.
