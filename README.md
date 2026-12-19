# Mission Control

Mission Control is an engineering operating model for goal-directed, evidence-backed work performed by humans, agents, and deterministic automation.

It separates durable outcomes from disposable plans, organizes execution through bounded loops, protects evaluation from the system being evaluated, and keeps authority, evidence, decisions, and organizational knowledge available outside any single AI conversation.

It is not a software-factory product, a mandatory delivery pipeline, or an instruction to automate every engineering activity. It is a control model for deciding what outcome matters, executing through bounded feedback, proving what changed, preserving healthy technical foundations, and governing when work is complete.

## Control model

`Mission -> Goal Contract -> Loop Invocations -> Rounds -> Evidence -> Landing`

- A **Mission** defines the organizational change being pursued and why it matters.
- A **Goal Contract** defines an observable outcome, boundaries, evidence, authority, and completion policy.
- A **Loop** defines how a reusable class of work executes, evaluates, and transfers.
- A **Round** closes one attributable causal gap.
- **Evidence** demonstrates behavior, persistent effects, reliability, and retained constraints.
- **Landing** is the governed decision that the goal has been satisfied.

Plans and tasks are revisable routes. They do not define the outcome. Agents may establish candidate completion; only the authority named by the Goal Contract may authorize Landing.

## How the model fits together

- **Direction:** Missions and Goal Contracts preserve why the work matters, the observable desired state, boundaries, and authority.
- **Execution:** Loops and rounds change the system, evaluate evidence, and transfer the next gap without treating the original plan as immutable.
- **Operational control:** Goal, round, delivery, evidence, decision, and exposure state remain distinct so publication, merge, deployment, activation, and Landing cannot be mistaken for one another.
- **Engineering substrate:** Architecture, APIs, types, checks, tests, runtime controls, and feedback paths make correct implementation easier and recurring failure harder.
- **Health:** Change Health evaluates an immediate change; System Health detects cumulative drift and substrate weaknesses across changes.
- **Adoption:** Progressive enhancement improves process, data, evaluation, visibility, tooling, and execution without requiring an organization-wide cutover or a fixed autonomy destination.

## Start here

| Document | Purpose |
| --- | --- |
| [Mission Control Operating Model](docs/03-01_Mission_Control_Operating_Model.md) | Organizational model, control hierarchy, durable state, knowledge, system health, and adoption. |
| [Autonomous Flight](docs/02-02_Autonomous_Flight.md) | Execution model for valid runs, bounded rounds, evaluation, authority, and candidate completion. |
| [Agentic Loop Architecture](docs/05-04_Agentic_Loop_Architecture.md) | Reusable loop contracts, evaluation surfaces, durable control state, and readiness. |
| [Operational State and Delivery Control](docs/12_Operational_State_and_Delivery_Control.md) | Multidimensional state, roles, accepted handoffs, delivery transitions, evidence bundles, and automation progression. |
| [Loop Coordination and System Stability](docs/13_Loop_Coordination_and_System_Stability.md) | Shared capacity, competing writes, delayed feedback, stop and recovery decisions. |
| [Mission Control Implementation](docs/07_Mission_Control_Implementation.md) | Progressive adoption method, readiness analysis, worksheets, and operating guidance. |
| [Product Feature Discovery Brief](docs/11_Product_Feature_Discovery_Brief.md) | Evidence-first Product discovery contract, AI boundaries, review rubric, and template. |
| [Document Suite Alignment](docs/07-03_Document_Suite_Alignment.md) | Shared definitions and responsibilities across the suite. |
| [Document Index](docs/INDEX.md) | Complete map of repository sections, file paths, titles, roles, and descriptions. |

## Repository map

The [Document Index](docs/INDEX.md) is the complete map of canonical methodology, implementation guidance, product theses, portable guides, supporting research, and repository-governance files. Supporting research and examples inform the methodology but do not silently override the canonical operating documents.

Teams applying the model in a code or documentation repository can start with [Repository-Native Mission Control](guides/Repository-Native-Mission-Control.md), the [`templates/`](templates/README.md), and the [`reference/loops/`](reference/loops/README.md).

## Product discovery

Mission Control uses **Problem -> Success -> Solution**, corresponding to **Why -> What -> How**.

Product leads evidence-backed problem and outcome framing. Engineering leads technical solution exploration after the problem and desired observable change can stand independently. Solution ideas discovered earlier remain hypotheses rather than requirements.

AI may retrieve, compare, summarize, and question evidence. It may not manufacture users, requirements, constraints, metrics, edge cases, certainty, or implementation detail. Documentation volume is not evidence of clarity.

## Source of truth

This repository's default branch is the canonical current record. A commit is the immutable reference for a particular version. Chat transcripts, AI memory, exported bundles, and convenience copies may help discovery but do not supersede the repository.

Material changes should:

1. identify the governing document and intended semantic change;
2. update affected cross-document links or alignment statements;
3. preserve decisions, evidence, uncertainty, and authority boundaries;
4. distinguish a methodology change from an example, proposal, or implementation-specific adaptation;
5. record the change in [CHANGELOG.md](CHANGELOG.md).

For external references, prefer a GitHub permalink to the exact commit and file rather than a moving branch URL when the cited wording matters.

## Status

Mission Control is a living methodology. Some documents describe established design decisions; others are working implementation methods, examples, or product theses. Each document should state its own status and scope. No document should imply deployment evidence that has not been observed.
