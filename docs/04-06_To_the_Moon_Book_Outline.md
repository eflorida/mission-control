# To the Moon

Proposed leadership book.

Themes:
- Engineering leadership in the age of AI.
- Mission Control as an operating system.
- Autonomous Flight as the execution model.
- Goal Contracts as the bridge between strategic missions and autonomous execution.
- Evidence-driven delivery.
- Separating deterministic floors, evidence-driven direction, and governed sufficiency.
- Protected evaluators and authority-aware autonomy.
- Product, harness, and direction loops operating at different speeds.
- Progressive autonomy.
- Replacing human-centric SDLCs with governed feedback systems.
- Progressive enhancement of existing organizations, including human-operated loops.
- Data collection, AI usability, and human visibility as distinct implementation needs.
- A practical implementation method that adapts to organizational strengths and constraints.

## Editorial purpose

*To the Moon* should give engineering leaders a compelling account of the problems they recognize, a coherent explanation of Mission Control, a reasoned commitment to change, and practical tools for implementing it.

The reader should feel the author's conviction and experience while being able to assess the claims. Explain what is distinctive about the synthesis of missions, goals, bounded loops, durable artifacts, evidence, and governed autonomy. Support that case with careful comparisons, concrete examples, and documented outcomes as the manuscript develops.

The book's promise includes a path from current operations to Mission Control. It must make room for organizations with uneven data, limited capacity, strong existing practices, legacy systems, and different authority structures.

This is an editorial outline, not a completed manuscript. Chapter titles are working titles. Examples proposed below are illustrative until replaced or supported by documented cases.

## The four high-level layers

| Layer | Reader experience | What the book must accomplish | Transition |
| --- | --- | --- | --- |
| Initial sell: recognition and possibility | "These are our problems. There must be a better way." | Hook the reader through recognizable friction, explain why the opportunity matters, and make the proposed direction tangible. | "Show me how it works." |
| Inform: understanding and connection | "I understand this system and can imagine leading this way." | Teach the methodology, communicate the conviction behind it, and connect principles to concrete work and decisions. | "Could this become our operating model?" |
| Final sell: informed commitment | "I understand the case, the tradeoffs, and why I want to pursue it." | Revisit the original problems, show how the model addresses them together, resolve objections, and make the commitment concrete. | "I'm in. Where do we begin?" |
| Implementation: practical transition | "I can map this to our organization and start a bounded change." | Supply assessment, selection, contracts, worksheets, worked examples, and evidence-based expansion decisions. | "Here is our first adoption goal and how we will evaluate it." |

Implementation is a full part of the book. Earlier parts should make adoption feel plausible, while Part IV delivers the method in enough detail to use.

## Part I — Recognizing the problem and the opportunity

### 1. The work behind the work

Open with a concrete engineering situation: an issue crosses teams and systems while people reconstruct context, interpret status, chase decisions, and determine whether the work is actually complete. Show the human experience and business consequences without assuming that every organization fails in the same way.

Help the reader identify where their own organization spends effort maintaining coordination and organizational memory. End with the possibility of making those responsibilities explicit and durable.

### 2. Why adding AI exposes the operating model

Explain why a capable model still needs accessible context, clear authority, observable outcomes, and evidence. Introduce the three data questions in plain language: do we have it, can AI use it, and can people see what it means?

Show how AI can also help capture and organize knowledge during useful work. Avoid implying that company-wide cleanup is required before any benefit is possible.

### 3. A first view of Mission Control

Present one understandable outcome handled through a bounded loop with durable evidence and a governed transfer. Give the reader a view of the proposed operating experience before introducing all the terminology.

Establish the promise of progressive enhancement: a company can improve a part of its operation while continuing to serve customers and deliver work.

## Part II — Understanding and feeling the model

### 4. Leadership through missions and goals

Explain the distinction among strategic intent, Goal Contracts, plans, and mutable Goal State. Show leadership governing outcomes, priorities, authority, investment, and Landing.

### 5. Work organized around bounded loops

Teach Loop Contracts, accepted inputs, evaluation, artifacts, evidence, transfers, and re-entry. Show why applicability determines which loops run and why there is no mandatory sequence across all work.

Introduce System Health as an ongoing loop that notices accumulated drift across changes. Use a weekly cross-PR review to show how individually passing changes can create duplicated rules or uncoordinated system behavior, and how findings are investigated, routed, repaired, and verified.

### 6. Organizational memory that survives the conversation

Explain durable artifacts, current state, provenance, and evidence. Connect the principles to decisions, requirements, investigation results, and commitments that people repeatedly reconstruct today.

Teach the distinction among documentation (intent and rationale), skills (procedure), agent instructions (routing and rules), operational state, and conversational memory. Use a monorepo request such as "change the marketing website's About page" to show progressive discovery from system map to app, route, and relevant decisions.

Introduce the knowledge maintenance contract: consult, assess impact, maintain, verify, and retain evidence. Explain current-state updates versus preserved decision history, and why implementation agents cannot rewrite governing intent to conceal drift.

### 7. Evidence, authority, and Landing

Teach deterministic floors, evidence-driven direction, and governed sufficiency. Explain candidate completion, protected evaluators, valid failures, invalid runs, and the difference between generating a plausible result and proving an accepted outcome.

Explain Change Health as immediate-change evaluation alongside relevant tests and static checks. Contrast it with System Health's review of accumulated effects. Include a valid no-documentation-impact result, a moved route caught by a deterministic check, and a semantic conflict requiring a governed decision. Bind evidence to the reviewed revision and avoid treating a pre-commit hook as the sole acceptance control.

### 8. Autonomous Flight

Explain autonomy as a system property. Show human, deterministic, and agent execution behind stable contracts; bounded rounds; and product, harness, and direction loops at different speeds.

Explain how the cross-goal System Health loop complements these within-goal feedback paths. Define self-healing as governed detection, disposition, repair, and verification, with authority proportional to the action's risk.

Separate improving a loop from increasing its authority. Include the case for retaining or reducing autonomy when evidence warrants it.

### 9. Flight Deck and the human operating experience

Show what leaders, operators, reviewers, and recipients need to see: goals, current state, evidence, uncertainty, exceptions, and decisions. Connect agent access and human visibility to compatible governed state.

Use concrete scenes to convey what it feels like to lead and work in this model. Initial views can live in existing tools; a new application is not a prerequisite.

## Part III — Choosing to make the change

### 10. Return to the original problems

Revisit the opening situation with the full model in view. Trace how the elements work together and where they depend on organizational decisions, data, evaluation, or technical foundations.

Make the final case for the methodology's coherence and distinctive contribution. Be precise about the difference between a complete conceptual model and a completed implementation in a particular company.

### 11. The objections worth taking seriously

Address practical objections: fragmented data, undocumented work, unclear ownership, legacy systems, limited capacity, unreliable evaluations, human trust, review cost, and ongoing delivery commitments.

Explain why progressive enhancement makes an entry point possible and where real investment is still necessary. Include conditions under which a proposed first loop is a poor choice. The closing argument should earn commitment through a credible path and honest tradeoffs.

### 12. The commitment leadership actually makes

Translate conviction into sponsorship, a meaningful adoption goal, operating capacity, decision rights, and a commitment to evaluate evidence. Help readers choose a bounded first investment with explicit review conditions.

Close this part with the reader ready to act. The commitment is to begin an evidence-driven transition; each later investment remains a governed decision.

## Part IV — Implementing in the organization you have

Use [Mission Control Implementation](07_Mission_Control_Implementation.md) as the canonical method. Each chapter should help the reader produce or improve a concrete artifact.

### 13. Discover your starting position

Examine real work with operators and recipients. Capture strengths, friction, outcomes, systems, authority, capacity, and uncertainty. Contrast several starting situations so readers see why implementation must adapt.

**Reader output:** an organization and opportunity profile grounded in recent cases.

### 14. Assess data and select the first loop

Teach the three-part assessment: collection/existence, AI access/usability, and human visibility/use. Explain reliability and governance across all three.

Compare candidate loops by meaningful value, verification cost, readiness effort, operating fit, and useful foundations they can create. Show what to defer and when a prerequisite is worth funding.

**Reader outputs:** a readiness register, a small candidate comparison, and a first-loop selection rationale.

### 15. Establish the first operating contract

Define the adoption Goal Contract and initial Loop Contract. Show an implementation using existing people and systems. Specify inputs, outcomes, evaluation, authority, visibility, transfer acceptance, recovery, and coexistence.

Explain how process can improve before AI execution is ready and how assistance can help build the necessary data foundation. No organization-wide cutover is assumed.

**Reader outputs:** an adoption Goal Contract, an initial Loop Contract, and a practical operating arrangement.

### 16. Learn through operation

Walk through actual or explicitly illustrative cases, including missing information, rejected outputs, invalid runs, and downstream rework. Account for collection, review, correction, maintenance, and exception effort.

Show validated knowledge and evaluation examples accumulating through useful work. Improve one attributable gap at a time and keep the definition of success protected.

Include an explicitly illustrative weekly PR audit: an agent flags apparent drift, an owner confirms a real cross-service discrepancy and dismisses a false positive, a bounded correction updates behavior and checks, and a later audit tests recurrence. Count the review and repair effort.

**Reader output:** an evidence review and a justified next decision.

Show operational state without a single overloaded status: the goal can be candidate-complete while review is pending, merged while activation is disabled, or deployed while outcome evidence remains partial. Include a handoff that is returned with conditions so the reader sees why sending work is not the same as transferring accountability.

Include a bounded documentation-foundation mission before substantial app expansion. Demonstrate discovery without a full repository scan, documentation updates with a route change, detection of a deliberately stale map, and evidence that a fresh session can continue. Treat these as proposed illustrative acceptance scenarios rather than measured outcomes. Show initial observability in existing PR and artifact views, followed by Flight Deck integration when warranted.

### 17. Enhance, expand, and invest

Demonstrate several possible next moves: improve the current loop, delegate a bounded action, add an adjacent loop, replicate a proven contract, or fund a shared dependency. Include narrowing scope, retaining human execution, and stopping an unsuccessful intervention.

Explain how a collection of useful loops can grow into an organization-wide operating model without requiring uniform maturity. Keep authority, compatibility, evidence, and maintenance visible as the system grows.

**Reader output:** an evidence-based adoption backlog, deferred investments with revisit triggers, and the next bounded goal.

Include the progression from repository-native contracts and receipts to validation, generated portfolio views, event-driven agent operation, and Flight Deck. Preserve explicit roles, delegation, release authority, rollback, and observation as throughput grows.

### 18. When delivery outruns learning

Follow three teams that each reserve the same four review slots. Then remove the review bottleneck and show how a second problem emerges when several onboarding experiments change the same customer journey before results arrive. Ask readers which work they would pause, which evidence they would protect and what they would keep running.

Use [Loop Coordination and System Stability](13_Loop_Coordination_and_System_Stability.md) to build a shared capacity and feedback policy. Close with a control the team can retire and the evidence that makes removal responsible.

## Companion tools and narrative devices

The five implementation worksheets should be available as downloadable Markdown and usable in existing work systems. The book should remain actionable without a proprietary implementation product.

Use a recurring organization or team to connect recognition, explanation, commitment, and implementation. Add contrasting organizations with different strengths and weaknesses. Distinguish illustrative narratives from documented case studies and label proposed metrics separately from measured results.

Use selected diagrams to clarify contracts, authority, and feedback. Use tables to compare starting conditions and investment decisions. End implementation chapters with completed examples and a blank worksheet, not just reflection questions.

## Manuscript development requirements

- Preserve the shared definitions and authority model across the document suite.
- Develop the implementation chapters as core manuscript content, not an appendix added after the argument is complete.
- Gather and verify real cases, including failures and expensive prerequisites, before claiming demonstrated organizational results.
- Support comparisons and novelty claims with appropriate sources during drafting.
- Show human benefits, leadership judgment, and operating costs alongside technical execution.
- End with a usable first implementation and a learning method, without promising a universal schedule or autonomy target.
