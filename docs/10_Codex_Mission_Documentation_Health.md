# Codex Mission: Establish Documentation Discovery and Change Health

Transfer this file and the companion [Change Health contract](09_Change_Health_and_Knowledge_Maintenance.md) into the personal website monorepo. Use the updated methodology suite as reference. This is a standalone proposed mission; register it in the repository's existing Mission Control plan and let Erik prioritize delivery order locally.

Status: proposed, not implemented.
Suggested stable slug: `documentation-discovery-and-change-health`.
Mission ID: allocate using the repository's actual convention; do not assume an available number.
Owner and Landing authority: Erik Florida, unless existing explicit repository policy names a different authorized authority.

## Outcome

The existing Turborepo personal website, writing, Mission Control content, and agentic lab have a discoverable, maintained knowledge structure before substantial further app expansion. A fresh agent can map user language to the correct app and route, obtain relevant instructions and intent, make a bounded change, maintain affected knowledge, and produce current Change Health evidence before acceptance.

Repository inspection determines actual frameworks, paths, scripts, app boundaries, and current implementation. Previous architectural discussions are context, not proof that a particular folder or feature exists. Flight Deck and Mastra may be planned or partial; do not create either solely for this mission.

## First step: register this mission in the existing plan

Read root and applicable local agent instructions, active plan, mission registry, architecture, reference suite, and existing reconciliation artifacts. Identify the authoritative plan rather than creating a competing one. Use targeted file discovery if no index exists.

Allocate a mission ID, create its Goal Contract and initial Goal State using existing schemas, and add a proposed backlog entry to the active plan and registry. Record the paths changed and a rationale for early scheduling: later app/route missions should grow documentation through this foundation. Preserve completed work, active mission state, existing acceptance criteria, and ordering; Erik controls prioritization. Do not stop after proposing this registration: make the authorized plan update and continue the bounded mission work permitted by local authority.

Suggested entry, adapted to the actual plan:

> Establish Documentation Discovery and Change Health — create system/app/route context, require documentation-impact assessment with change verification, and retain revision-bound evidence. Proposed for early delivery before substantial website/lab expansion. Dependencies: working repository baseline and any active reconciliation constraints. Delivery order: owner-controlled.

If an existing reconciliation mission restricts modifications, preserve that restriction and register this as its successor or dependency under the plan's rules. Escalate only an actual authority conflict. If no authoritative plan exists, record that gap and create a minimal registry using established Mission Control conventions; do not rewrite the whole roadmap.

## Scope

- Root discovery entry point, one canonical system map, and app/route or capability indexes for actual apps.
- Initial documentation for current boundaries and important existing features, including the website's About route if present.
- Explicit separation of project documentation, skills, agent instructions, operational state, and historical decisions.
- Immediate Change Health impact assessment, structural verification, acceptance enforcement, and evidence.
- Observable records usable by future Flight Deck views and System Health review.
- Registration in the active project plan and a durable implementation handoff.

Exclude feature expansion, app migrations, a new dashboard or database, vector memory infrastructure, automatic policy changes, public exposure of internal engineering docs, and wholesale rewriting of the repository plan. Operator Memory installation is optional and not required for completion.

## Execution plan

### 1. Establish the current baseline and layout

Inventory actual apps, packages, route systems, CI, hooks, test commands, docs, skills, and mission state. Run the relevant existing baseline and record failures. Identify duplicate or contradictory context. Document unknowns without inferring requirements from code. Retain useful existing structure.

### 2. Build progressive discovery

Keep root `AGENTS.md` concise: repository-wide rules, user-facing app names/aliases, paths, and links to canonical context. Add or adapt a system map and scoped app guidance. Each real app has purpose, entry points, dependencies, ownership, authoritative docs, and route/capability navigation. For services, map APIs or operations rather than inventing browser routes.

Route entries connect the words a user uses, actual URL/capability, source entry point, relevant context, and important shared dependencies. Respect route groups, dynamic segments, MDX/content routes, rewrites, and framework conventions discovered in the repo. Mark planned apps and unresolved mappings explicitly. Choose generated inventories where useful, with authored rationale separate; avoid two independently maintained path inventories.

Use this illustrative organization only if compatible with current conventions:

| Surface | Suggested location / responsibility |
| --- | --- |
| Root instructions | `AGENTS.md`: rules and discovery entry |
| System map | `docs/system-map.md`: app/service boundaries and aliases |
| Governing architecture | Existing architecture document; preserve authority |
| Decisions | Existing ADR/decision location and statuses |
| App guidance | Existing app docs and scoped instructions |
| Route/capability index | App-local index linking actual implementation and context |
| Execution records | Existing `.mission-control/` or equivalent artifact location |

Ensure the current harness explicitly loads applicable scoped instructions. Keep shared essential context committed and reachable by a fresh checkout. Internal docs stay outside public content ingestion and deployed public assets.

### 3. Introduce Change Health verification

Add the knowledge-maintenance procedure to applicable execution skills/instructions without copying governing decisions into them. The working agent assesses discovery, behavior, interfaces, dependencies, ownership, constraints, and decision impact; updates affected docs; or supplies a concrete no-impact rationale.

Integrate a small checker with existing scripts and CI. Validate canonical registered paths, required local links, relevant inventories, assessment structure, and evidence input identity. Define supported link formats and exclusions explicitly; distinguish missing references from intentionally planned entries. Handle file deletion/rename and full PR diffs. Do not add a network-dependent external-link crawler to the commit path.

Provide fast pre-commit staged checks using existing hook infrastructure where present. Repeat deterministic checks at the acceptance boundary and require the semantic assessment there. Preserve existing lint/test/typecheck/build obligations. A hook bypass must not let a required invalid assessment pass acceptance. Do not use a Markdown-change heuristic as proof of maintenance.

Semantic review records evidence and limitations. Independent review applies under the actual policy, especially for governing changes or uncertainty; it does not require a new agent service. An unapproved rule revision routes decision instead of silently becoming accepted documentation.

### 4. Retain observable evidence

Use existing artifact conventions for a compact machine-readable assessment and readable PR/mission summary. Capture base and candidate identity, affected apps/routes, consulted governing records, impact outcome, document updates or no-impact rationale, structural results, semantic reviewer, findings, dispositions, exception owner/trigger, and evidence links.

Separate lifecycle from disposition as specified in the companion contract. Relevant changes invalidate old evidence. Avoid a self-referential hash by excluding assessment output from evaluated-input identity. Final CI evidence should point to the tested revision and immutable result/artifact where available. A self-reported assessment alone does not prove its inputs match.

If Flight Deck already consumes mission evidence, add this record through its existing adapter and a minimal view only if within the current architecture and scope. Otherwise document the data contract and retain visible artifacts; do not build Flight Deck as a prerequisite. Keep permission and publication boundaries explicit.

### 5. Verify, hand off, and update mission state

Run acceptance scenarios below and required existing checks. Record actual commands/results, known baseline failures, implementation limitations, and recovery. Update the active plan to show actual completion state, keep delivery order intact, and produce a maintainer guide describing how to add an app/route and assess a change. Mark candidate-complete only with current evidence; Landing follows named authority.

## Acceptance scenarios and required evidence

| Scenario | Observable completion evidence |
| --- | --- |
| Fresh-session About-page request | Starting from root context, "add a feature to the About page on the marketing website" resolves the actual app, route, local instructions, and relevant intent without a full-repository scan. Record the consulted files. If the route does not exist, correctly report absence; prove implemented-route discovery with another real route. Do not build About solely for this test. |
| Real affected change | A bounded route/context update follows existing paths; assessment identifies impact and includes updated documentation plus passing checks. Use a temporary fixture/worktree when no product change is authorized. |
| Valid no-impact change | A scoped change with no material knowledge effect passes with a concrete rationale and no forced document edit. |
| Stale path / broken local link | Temporary deliberate breakage fails the checker; correction restores it. Planned entries do not falsely count as implemented paths. |
| Evidence invalidation | A relevant edit after assessment marks it stale or fails acceptance until reassessed. Test code and governing-doc inputs, and staged versus full-PR coverage. |
| Decision conflict | A proposed architectural deviation is reported as decision-required; editing the governing rule without authority cannot turn it into a satisfied assessment. |
| Acceptance enforcement | Running the CI-equivalent checks with missing/invalid required evidence fails even when a local hook is bypassed. |
| Publication boundary | Internal guidance and assessment records are excluded from the website's content pipeline and public assets. |
| Existing floor | Applicable lint, type checks, tests, and builds pass, or pre-existing failures are explicitly handled under existing policy; no protected checks are weakened. |

Add focused tests for checker failure modes and input invalidation where necessary. Avoid tests that merely repeat field assignments. Record discovery and semantic scenarios honestly as observed evidence, not deterministic proof of every future agent's reliability.

## Authority, stop, and recovery

Free: bounded documentation/navigation changes, checker implementation, permitted integration, and mission/plan registration consistent with existing policy.
Propose: changes to approved architecture, requirements, policy, or deployment/publication boundaries; optional tool adoption that affects the harness.
Frozen: approved goal and acceptance criteria, existing protected evaluation, unrelated product work, and owner-controlled mission ordering.

Continue within authorized scope. If context is missing, make progress on unaffected work and record the specific blocker. Stop the affected action when it needs unavailable authority, would weaken protected checks, or crosses the defined scope. Do not install optional tools as a hidden prerequisite.

Keep changes reversible through ordinary Git diffs. Roll back faulty hooks/checker wiring without dropping the knowledge obligation; record temporary exceptions with authority and a revisit trigger. Recovery cannot silently bypass acceptance.

## Completion handoff

Provide registered mission ID; active-plan and registry diff; authoritative document paths; checker and verification commands; hook/CI integration; acceptance evidence; observability record example; known gaps; and next maintenance responsibilities. State precisely whether work is proposed, active, candidate-complete, or landed.

The minimum useful result is a working discovery and Change Health foundation now, with feature detail maintained as the apps grow. Success is easier correct re-entry and less drift, not a large generated wiki.
