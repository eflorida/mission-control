# Change Health and Knowledge Maintenance

Status: adopted methodology contract; repository implementation is a separate mission.
Updated: 2026-12-19.

## Purpose and scope

Change Health evaluates the immediate change against accepted intent, retained constraints, and maintained knowledge. System Health evaluates the accumulated effects of changes over time. Immediate evaluation helps prevent drift; cumulative review catches patterns that local evaluation cannot establish.

Applicable change-producing loops carry this contract within their evaluation and transfer rules. It does not prescribe a universal stage sequence, require a separate mission for every change, or require documentation edits when nothing material changed. Humans, automation, and agents may satisfy it under the same evidence and authority rules.

## Knowledge responsibilities

| Surface | Owns | Does not replace |
| --- | --- | --- |
| Documentation | Requirements, architecture, interfaces, constraints, decisions, rationale, and current descriptions | Runtime evidence and enforceable checks |
| Skills | Reusable execution and verification procedures | Governing project decisions |
| Agent instructions | Applicable rules and routes to authoritative context | A complete architecture manual |
| Goal Contract / Goal State | Accepted outcome / mutable execution progress | General project knowledge |
| Memory and transcripts | Preferences, continuity clues, and source evidence | Approved current project records |
| Executable checks | Deterministically enforceable constraints | Semantic judgment and decision authority |

Each material claim has one authoritative location. Other surfaces link to it or expose derived views. Describe verified implementation without inventing intent. Distinguish proposed, approved, implemented, and superseded decisions. Update current-state descriptions; preserve historical decisions, rationale, exceptions, and acceptance evidence through versioned records.

## Discovery contract

A monorepo provides a small root entry point and a system map. User-facing names and aliases resolve to actual app/service directories, local instructions, route or capability indexes, interfaces, data ownership, and dependencies. Route maps include user terms, URL or capability, source entry point, relevant feature context, and important shared dependencies. Mark planned entries explicitly; unknown paths are gaps, not facts.

The normal path is request vocabulary -> system map -> app context -> route/capability -> relevant intent and code. The agent performs targeted inspection and expands scope when dependencies or ambiguity require it. A simple route does not need its own document. Complex features document contracts, rationale, and boundaries instead of paraphrasing every component.

Paths and inventories may be generated or checked against source. Purpose, authority, and rationale require deliberate maintenance. Renames and removals update navigation in the same change. Validate scoped instructions explicitly for the executing harness; do not assume every harness loads nested files identically.

## Knowledge maintenance procedure

1. Consult relevant authoritative records before making decisions. Resolve conflicts or record gaps rather than silently guessing.
2. Assess the full change's impact on discovery, behavior, interfaces, dependencies, ownership, constraints, and decisions.
3. Maintain affected current-state knowledge while the working context is available. Propose governing revisions under their authority.
4. Verify deterministic structure and semantic agreement. Use independent review where policy requires it or uncertainty makes it necessary.
5. Retain attributable evidence and transfer under policy. Relevant subsequent edits require renewed assessment.

When an assessment finds a repeated or readily propagated failure, include a substrate disposition: eliminate the invalid path, add or improve an executable check, improve runtime detection or recovery, retain a concise judgment rule, accept a bounded exception, or explain why a generalized control would cost more than the risk it addresses. This is a decision prompt, not a requirement to add infrastructure for every defect.

## Check placement and acceptance

| Boundary | Responsibility |
| --- | --- |
| During work | Consult, maintain, and gather evidence without waiting for session end. |
| Pre-commit | Fast staged-change feedback; check relevant local links, registered paths, inventories, and required assessment structure. |
| PR / equivalent acceptance boundary | Evaluate the full diff against a declared base; repeat enforceable checks; require semantic assessment and dispositions. |
| Candidate completion / Landing | Confirm evidence is current and required findings are resolved or explicitly excepted by authority. |
| System Health cadence | Review cumulative code and knowledge drift, copied workarounds, missed impacts, recurring exceptions, obsolete paths, and checker or feedback weaknesses. |

Hooks are useful feedback, but bypassable and not the sole enforcement boundary. Semantic review can run before commit; it need not be a slow hook. Structural checks cannot prove that an explanation or no-impact claim is correct. Do not reject a change merely because no Markdown file changed. Do not accept one merely because Markdown did change.

Use the existing floor of tests, lint, type checks, and builds as applicable. Broken required references or unmet governing constraints block acceptance. Ambiguous intent routes investigation or decision. A checker that cannot run yields invalid or unavailable evidence, not a pass. Baseline failures are recorded and handled under existing policy; the change cannot silently exempt them.

## Evidence contract

An assessment records:

- Stable record ID and applicable mission, goal, change, and scope identifiers.
- Declared base and candidate revision or content/tree identity, plus governing-document versions.
- Impact outcome: documentation updated, no documentation impact, or unresolved impact; affected records or a concrete no-impact rationale.
- Deterministic checks, results, evidence links, and valid/invalid execution classification.
- Semantic reviewer identity, method, rationale, uncertainty, and required independent review when applicable.
- Findings and dispositions, decision/approval references, exception authority, owner, and revisit trigger.
- Time, policy version, next action, and acceptance relevance.

Lifecycle (not assessed, pending, current, stale, blocked) is separate from disposition (satisfied, correction required, decision required, authorized exception). These fields do not replace Goal State or authorize Landing. An exception has a bounded scope and expiry or revisit trigger. A low-confidence assessment cannot silently become acceptance.

Invalidate evidence when relevant code, docs, governing rules, or evaluation change. PR evidence covers all commits in the proposed change. Pre-commit evidence identifies the staged candidate and any relevant dirty inputs; do not imply it covers unstaged changes. Evidence content is not included in its own candidate hash: exclude the assessment record from hashing, then verify that all other evaluated inputs still match. Prefer existing CI revision/artifact mechanisms to bespoke signing infrastructure.

The general evidence-bundle contract is defined in [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md). Change Health adds the knowledge-impact fields above. Large logs, binaries, recordings, and generated reports should normally remain in an artifact system; the durable repository record keeps the summary, stable location, integrity metadata where useful, classification, retention expectation, freshness, and invalidation conditions.

## Authority and exceptions

The working executor may maintain verified descriptions within scope. Governing intent, architecture decisions, Goal Contracts, and protected tests retain their named authority. Proposed policy revisions and approved exceptions are separately attributable; an implementation cannot edit its rule and claim independent compliance in the same round. Existing free/propose/frozen classifications apply.

Record contradictions between code and docs as findings. Determine whether code is wrong, current guidance is obsolete, or an intentional exception applies. Do not automatically treat either prose or observed implementation as infallible.

## Observability and progressive adoption

Flight Deck shows affected scope, evidence freshness, structural versus semantic results, unresolved decisions, exceptions, and source links. It separates immediate assessments from cumulative health findings and gives humans and agents compatible permission-filtered access. Initial visibility can be a PR summary and repository/CI artifact; dashboard implementation is optional until a real consumer requires it.

Start with a system map, context for real apps and important routes, a small deterministic checker, and a concise impact assessment. Add detail as capabilities grow. Evaluate discovery success, missed impacts, stale references, recurrence, review effort, and downstream rework. Volume of documentation is not a success measure.

Operator Memory's catalog and consult/build/update pattern are an optional implementation aid, not required infrastructure or authority. If adopted, shared governing knowledge remains available in the repository, and integration must respect approved decisions and publication boundaries.

## Editorial review across changes

Keep immediate technical corrections with the change that affects them. A separate reviewer can periodically read a complete user journey across several changes, using the current product and published guidance before consulting individual task descriptions. Look for duplicated instructions, stale steps, disproportionate coverage and missing connections. Consolidate or remove material while preserving decision history and checking inbound references.

For example, three changes to invitation handling may warrant one revised troubleshooting section. An inaccurate access requirement still needs correction at the original acceptance boundary. A later editorial pass cannot waive it.

## Related documents

- [Operating Model](03-01_Mission_Control_Operating_Model.md)
- [Loop Architecture](05-04_Agentic_Loop_Architecture.md)
- [Flight Deck thesis](08-project-centric-knowledge-workspace-product-thesis.md)
- [Codex implementation mission](10_Codex_Mission_Documentation_Health.md)
- [Operational State and Delivery Control](12_Operational_State_and_Delivery_Control.md)
