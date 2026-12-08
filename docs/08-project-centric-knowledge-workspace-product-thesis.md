# Project-Centric Knowledge Workspace
## Product Thesis and Defining Principles

### Purpose of this document

This document captures the product vision, problem definition, defining principles, and key conceptual decisions for a new knowledge-work platform.

It is intentionally **not an implementation plan**. It should serve as the source material for a separate planning effort using a mission-control methodology, where the initial product scope, milestones, experiments, and implementation approach can be derived from the principles established here.

---

# 1. Product thesis

Modern knowledge work is fragmented across applications that organize information according to the application that produced it rather than the work it belongs to.

Email organizes communication into inboxes and threads.

Slack and Teams organize communication into workspaces, channels, direct messages, and chronological streams.

GitHub organizes engineering work into repositories, issues, pull requests, and commits.

Calendar applications organize meetings chronologically.

Notion and similar tools organize durable knowledge into pages and databases.

AI assistants organize interaction into chat conversations.

Each of these applications has a reasonable internal model, but together they create a poor model of the user's actual work.

The user's natural mental model is more often:

> **I am working on Project Acme. What is happening with Project Acme?**

The product should make the **project**, rather than the application, inbox, channel, file system, or AI conversation, the primary unit of knowledge work.

The long-term vision is a workspace where communication, meetings, files, decisions, notes, tasks, external systems, and AI are all organized around persistent project context.

---

# 2. The core problem

Knowledge workers continually reconstruct project context manually.

To understand the current state of a project, a person may need to:

- review unread Slack or Teams conversations;
- inspect email threads;
- check GitHub issues and pull requests;
- review calendar meetings;
- find notes or documents;
- inspect project-management tools;
- remember decisions made verbally;
- search prior AI conversations;
- mentally reconcile contradictions between all of these sources.

The applications expose activity, but the human must synthesize the state of the work.

This leads to several recurring problems.

## 2.1 Application-centric organization

Information is grouped by where it originated rather than what it relates to.

A customer email, internal discussion, meeting transcript, GitHub issue, and decision document may all concern the exact same problem while living in five separate systems.

## 2.2 Chronology is overused as information architecture

Inbox order, unread messages, channel histories, notifications, and chat histories are primarily chronological.

Chronology is useful metadata, but it is usually not the most useful organizing principle for knowledge work.

A person returning to a project does not fundamentally want to know:

> What messages happened since Friday?

They want to know:

> What changed since Friday?

## 2.3 Important knowledge decays into communication history

Messages are frequently forced to serve as:

- decisions;
- tasks;
- requirements;
- commitments;
- status updates;
- documentation;
- project history.

A message is a poor durable representation of most of these things.

The result is organizational memory buried inside transcripts.

## 2.4 AI assistants are isolated from the work

Current AI assistants commonly operate as separate chat applications with connectors.

This creates several weaknesses:

- integrations may be unreliable or inaccessible at the moment they are needed;
- AI may not understand which project a request concerns;
- relevant communication in email or Teams may be unavailable;
- context must repeatedly be reconstructed;
- useful output often remains trapped inside an AI chat;
- AI chat history itself becomes another information silo.

## 2.5 Project state must be inferred repeatedly

Even when all source information is technically available, users repeatedly reconstruct what is currently true.

Examples:

- What is the current launch date?
- What is blocking release?
- Which decision did the team finally make?
- What does the customer currently expect?
- Which issues actually require attention?
- Who owns the next step?

The product should help maintain and expose the current state of the project rather than merely aggregating activity.

---

# 3. The product's fundamental inversion

Traditional collaboration products begin with the communication medium and then add organization.

This product begins with **context**.

The organizing principle is:

> **Projects organize work. Applications and communication methods are sources of project activity.**

Instead of:

```text
Email
  -> threads

Slack
  -> channels

GitHub
  -> repositories

Notion
  -> pages

AI
  -> chats
```

the product should conceptually present:

```text
Project Acme
  -> conversations
  -> emails
  -> meetings
  -> files
  -> notes
  -> decisions
  -> tasks
  -> GitHub activity
  -> people
  -> project AI
```

The project becomes the stable context boundary.

---

# 4. Projects as the primary workspace

A project is more than a folder.

It is the primary container for:

- people;
- communication;
- external activity;
- durable artifacts;
- knowledge;
- work state;
- project history;
- AI context;
- permissions.

A conceptual project might contain:

```text
Project Acme

Overview
Activity
Conversations
External Communication
Meetings
Knowledge
Files
Tasks
Decisions
People
AI
```

These do not necessarily need to exist as separate UI sections. They represent different views over the same project context.

The project should feel like entering a complete working environment rather than opening one communication channel.

---

# 5. Project context versus project state

A key conceptual distinction is between **context** and **state**.

## Project context

Project context is everything the system can know about the project.

Examples:

- emails;
- messages;
- meeting transcripts;
- GitHub issues;
- documents;
- prior decisions;
- comments;
- customer requests;
- files;
- calendar events.

## Project state

Project state represents what is currently considered true or actionable.

Examples:

- current target launch date;
- current blockers;
- current project owner;
- active risks;
- unresolved decisions;
- open commitments;
- current customer expectation;
- active tasks.

This distinction matters because raw activity may contain contradictions or obsolete information.

For example:

```text
Context:
- Sarah mentioned September 10 in chat.
- The customer asked about September 15 by email.
- The team discussed September 22 during a meeting.

State:
- Current target launch date: September 22.
```

The application should increasingly help users understand and maintain **current project state**, while retaining the underlying evidence.

---

# 6. Evidence and durable knowledge

The product should distinguish between things that happened and things the organization now knows.

A useful conceptual split is:

## Evidence / activity

These are source events.

Examples:

- email;
- chat message;
- meeting;
- transcript;
- GitHub issue;
- pull request;
- commit;
- external notification;
- file update;
- comment.

These answer:

> What happened?

## Durable project objects

These represent structured project knowledge or work.

Examples:

- goal;
- task;
- decision;
- requirement;
- risk;
- milestone;
- note;
- plan;
- summary;
- artifact;
- open question;
- commitment.

These answer:

> What do we know, believe, need, or intend to do?

Durable objects should retain links to their supporting evidence whenever appropriate.

For example:

```text
Decision
Use Auth0 for enterprise authentication

Evidence:
- Architecture meeting
- GitHub issue #412
- Customer email

Related:
- Requirement: Enterprise SSO
- Task: Implement SAML configuration
```

This gives the system both a durable knowledge layer and traceability back to source material.

---

# 7. AI is an interaction mechanism, not a storage mechanism

One of the strongest defining principles is that AI conversations should not become the default durable unit of work.

Current AI products encourage users to treat chat history as storage.

That produces poor long-term context because a conversation often contains:

- abandoned ideas;
- incorrect assumptions;
- corrections;
- exploratory reasoning;
- drafts;
- alternatives;
- the final useful result.

Preserving the entire conversation as project knowledge introduces noise.

The preferred lifecycle is:

```text
Ephemeral AI session
    ->
exploration / analysis / iteration
    ->
promotion
    ->
durable project object or action
```

The AI interaction is temporary.

The outcome is durable.

---

# 8. Ephemeral AI conversations

AI conversations should disappear from the primary workspace by default.

They exist to help the user think, investigate, transform, create, or act.

Examples:

> Summarize the open GitHub issues.

> Compare the two architecture proposals.

> Find the discussion where the customer changed the requirement.

> Draft a response to this email.

> Identify the biggest project risks.

The answer itself does not necessarily need to become project knowledge.

If the interaction produces something important, the useful result should be promoted into an appropriate project object.

Examples:

- create note;
- create task;
- record decision;
- send message;
- send email;
- create document;
- update project brief;
- create risk;
- create plan;
- schedule meeting.

A generic **Save Chat** action should not be the primary persistence mechanism.

If a user wants to retain a working session, the system should favor:

> What should be retained from this session?

and convert useful information into a durable form.

Short-term recovery of recent AI sessions may still be useful, but those sessions should not automatically become project knowledge.

---

# 9. Verbs versus nouns

A useful internal product principle is:

> **AI performs verbs. Projects contain nouns.**

AI interactions commonly perform verbs:

- investigate;
- summarize;
- compare;
- analyze;
- brainstorm;
- rewrite;
- find;
- classify;
- decide;
- create;
- update.

Projects contain durable nouns:

- goal;
- message;
- task;
- decision;
- note;
- risk;
- requirement;
- file;
- plan;
- milestone;
- meeting;
- artifact.

This separation helps maintain a clean information model.

The AI helps users perform work against project context.

The resulting durable objects represent the work.

---

# 10. Communication should not equal knowledge

Human communication should also be treated as evidence rather than automatically becoming authoritative project state.

For example, someone may write:

> We're definitely moving the beta to September 22.

The message remains part of project history.

But if this becomes an actual project decision, the system should encourage creation of a durable decision object:

```text
Decision
Move beta launch to September 22

Source:
#launch discussion, August 15
```

This prevents chat history from becoming the accidental system of record.

It also creates a clearer distinction between:

- discussion;
- proposal;
- decision;
- current truth.

---

# 11. Meetings should produce durable outcomes

Meeting transcripts are source material, not the ideal final artifact.

After a meeting, the important results may include:

- decisions;
- tasks;
- open questions;
- risks;
- commitments;
- meeting summary.

The system should help transform raw meeting activity into these durable objects.

For example:

```text
Architecture Review

Extracted outcomes:
- 3 decisions
- 4 tasks
- 1 open question
- meeting summary
```

The raw transcript can remain available for search and evidence.

The durable outcomes become the useful project knowledge.

---

# 12. Email is a transport, not a separate world

Email remains necessary because external participants, new contacts, alerts, vendors, customers, and other systems will continue to use it.

The objective is therefore not necessarily to eliminate email transport.

The objective is to eliminate the cognitive separation between email and project work.

An email should be able to appear naturally as project activity.

Its relationship to the project may be established through:

- sender;
- domain;
- recipients;
- subject;
- previous associations;
- explicit rules;
- AI classification;
- manual assignment.

Email relationships should behave more like associations or labels than rigid folders.

An email may relate to one or more project contexts without needing to be copied or moved.

The product should avoid becoming merely:

> Slack plus an embedded email client.

Instead:

> Email is one source of project communication.

---

# 13. Internal and external communication can share context

A potentially important advantage over Slack-style collaboration is reducing the hard distinction between internal communication and external communication.

A project may include:

```text
Internal participants
- engineering
- product
- design

External participants
- customer
- vendor
- agency
```

External participants may continue using email without needing an account.

Their emails become part of project context.

Internal users may be able to communicate from inside the project while choosing the appropriate visibility or external recipients.

This could reduce the common pattern:

1. discuss something internally;
2. switch applications;
3. reconstruct the discussion;
4. send an email externally;
5. wait for a response;
6. manually bring the response back into the internal conversation.

Permissions and visibility must remain extremely clear. Accidental exposure of internal communication would be unacceptable.

---

# 14. The project agent

Each project should have its own persistent AI configuration and context.

The project agent may have:

- project-specific instructions;
- access to project knowledge;
- access to project activity;
- configured models;
- organization or user-provided API credentials;
- permissions;
- connected systems;
- permitted actions.

Conceptually:

```text
Project Agent

Instructions:
"You are the technical project assistant for Acme."

Context:
- project messages
- project email
- meetings
- project files
- notes
- decisions
- GitHub activity

Model:
- organization default
- user-selected model
- BYOK option

Permissions:
- read project
- draft email
- create note
- create task
- inspect GitHub
```

The important point is that the AI and the human workspace should operate against the same project context.

If the human can see a project object, the project AI should not behave as though the information lives in a mysterious disconnected integration.

---

# 15. Durable artifacts should exist independently of AI

A core requirement is that AI-generated artifacts are not trapped inside the AI interface.

If a user asks:

> Create a launch checklist.

the durable result should be a project object such as:

```text
Project Acme
  -> Knowledge
     -> Launch Checklist
```

The artifact should then be independently usable.

It should be possible to:

- open it without entering an AI conversation;
- edit it manually;
- share it;
- access it from another device;
- comment on it;
- update it through AI;
- reference it from meetings;
- link it to tasks;
- display it on dashboards.

The AI conversation is merely one mechanism for creating or modifying the artifact.

This principle is informed by the usefulness of external tools such as Notion: cloud-based durable artifacts remain valuable outside the AI interaction that created them.

---

# 16. Project overview instead of unread-count management

The home screen of a project should answer:

> What is happening with this work?

not merely:

> What has not been read?

A project overview may surface:

- current project status;
- active goals and their evidence-backed state;
- target dates;
- blockers;
- risks;
- unresolved decisions;
- recent state changes;
- open commitments;
- pending responses;
- work requiring the user's attention;
- major recent activity.

The emphasis should be on **meaning and state**, not volume.

For example:

```text
Project Acme

Status: At risk
Target: September 15

Authentication migration is the primary blocker.
The customer is waiting for revised implementation dates.

3 open decisions
7 tasks
2 blockers

Since your last visit:
- Customer replied regarding SSO requirements.
- PR #1842 was opened.
- Launch-date discussion changed the target.
- Two decisions were recorded from yesterday's meeting.

Needs your attention:
- Customer launch-date question has no response.
```

---

# 17. "Catch me up" as a primary workflow

A defining interaction should be the ability to re-enter a project and understand how its state changed.

The user should be able to ask:

> Catch me up since Friday.

The response should not merely summarize unread messages.

It should synthesize state changes across sources.

Example:

```text
What changed
Authentication migration is now the primary launch risk.

Decisions
Engineering agreed to keep Auth0.

Customer
John asked whether the issue affects the launch date.

Engineering
PR #1842 was opened and awaits review.

Tasks
3 completed
2 added
1 overdue

You may need to act
No one has responded to John's launch-date question.
```

This is a critical expression of the product thesis.

The system should optimize for understanding **changes in work**, not consuming feeds.

---

# 18. Aggregation is a major source of value

Centralized project context enables aggregation that individual applications cannot easily provide.

Traditional tools understand their own data:

- Jira understands Jira tickets;
- GitHub understands GitHub activity;
- email understands email;
- Teams understands Teams messages;
- Calendar understands meetings.

A project-centric system may understand all of these together.

This creates opportunities for:

- project health;
- blockers;
- risk detection;
- outstanding decisions;
- overdue commitments;
- customer sentiment or pressure;
- meeting frequency changes;
- engineering activity;
- unresolved communication;
- project momentum;
- attention requirements.

The goal should not be dashboard generation for its own sake.

The goal is to turn distributed activity into an understandable representation of project state.

---

# 19. Activity is secondary but still important

Chronological activity should remain available.

Users may still need:

- full history;
- exact source events;
- audit trails;
- recent messages;
- email threads;
- meeting chronology.

But chronological activity should be a secondary view rather than the primary organization of the application.

The product philosophy is not:

> Time does not matter.

It is:

> Time should not be the primary model for understanding work.

---

# 20. The application may begin as an integration layer

The long-term product could eventually replace portions of Slack, Teams, email clients, AI desktop applications, knowledge tools, or project-management tools.

It does not need to replace them all initially.

A strong adoption path may be to integrate existing systems first.

Potential sources include:

- Gmail;
- Outlook;
- Slack;
- Teams;
- Google Calendar;
- Microsoft Calendar;
- GitHub;
- Jira;
- Linear;
- Notion;
- Google Drive;
- OneDrive;
- Zoom;
- Meet.

The initial value proposition can be:

> **One project-oriented workspace across the systems where work already happens.**

Native communication and artifact features can expand over time where they materially improve the experience.

This approach reduces the need for an organization to immediately abandon its existing communication systems.

---

# 21. Product scope philosophy

The product should avoid trying to become a mediocre replacement for every specialized application.

The preferred boundary is:

> **Own the context and knowledge layer. Integrate specialized systems where replacement adds little value.**

Likely areas the product should eventually own:

- project organization;
- project context;
- project overview;
- project activity;
- native communication;
- email interaction;
- project knowledge;
- decisions;
- notes;
- AI interaction;
- AI-generated artifacts;
- search;
- project state;
- attention management.

Likely areas that may remain integrations:

- source code hosting;
- advanced issue tracking;
- video conferencing;
- specialized document editing;
- large file storage;
- highly specialized operational systems.

This boundary can evolve, but integration should not be considered a weakness when the external system already performs its specialized role well.

---

# 22. Projects may eventually generalize into contexts

"Project" is a useful initial abstraction because it is understandable and opinionated.

Longer term, the same architecture may support other types of contexts:

- software project;
- customer account;
- product;
- team;
- sales opportunity;
- incident;
- research effort;
- hiring process;
- personal project.

The underlying object could eventually resemble a space or context with different templates.

However, the product should resist becoming infinitely configurable too early.

The initial experience should remain opinionated.

---

# 23. Opinionated UX is part of the product

The desired behavior will not emerge from features alone.

The application should intentionally encourage better knowledge-work practices.

Examples of opinionated patterns:

- AI sessions are ephemeral by default.
- Important outcomes are promoted into durable objects.
- Messages are not automatically treated as decisions.
- Meeting transcripts produce extracted outcomes.
- The project overview emphasizes state rather than unread counts.
- AI prefers creating or modifying project objects when the user's intent implies a durable result.
- Chronological feeds exist but are not the dominant home experience.
- Project context is automatically available when the user works inside a project.
- Durable artifacts exist outside AI conversations.
- Important knowledge retains evidence and provenance.

The UX should teach the product's philosophy through repeated use.

---

# 24. Defining product axioms

These principles should guide future product decisions.

## Axiom 1: Projects organize work

The project, not the application or communication medium, is the primary unit of organization.

## Axiom 2: Activity is evidence

Emails, messages, meetings, GitHub activity, and notifications describe what happened.

They are not automatically authoritative project knowledge.

## Axiom 3: Durable objects contain knowledge

Decisions, tasks, risks, notes, requirements, plans, and other project objects represent durable understanding and work.

## Axiom 4: Project state represents what is currently true

The system should help users understand the current state of the project, not merely its history.

## Axiom 5: AI sessions are ephemeral

AI conversations are working sessions, not the default storage model.

## Axiom 6: AI output should become durable when appropriate

Useful outcomes should become messages, tasks, notes, decisions, documents, plans, or other project objects.

## Axiom 7: AI acts on project context

The project is the default context boundary for AI interaction.

## Axiom 8: Durable artifacts outlive the AI interaction

Artifacts should remain accessible, editable, shareable, and useful without reopening the AI session that created them.

## Axiom 9: Communication should not be forced to serve as documentation

Messages remain communication and evidence. Important knowledge should be promoted into better representations.

## Axiom 10: Chronology is metadata, not the primary information architecture

Users should understand work through project state and relationships rather than only through feeds and unread items.

## Axiom 11: The system should optimize for re-entry

A user returning to a project should quickly understand what changed, what matters, and what requires attention.

## Axiom 12: The product should be opinionated

UX rules should encourage intentional knowledge capture, durable outcomes, and cleaner project state.

## Axiom 13: Goals are durable outcome contracts

A goal should define the observable project state to be achieved, its boundaries, completion conditions, evidence requirements, authority, and Landing policy. It should not be reduced to a prompt, plan, task list, or chat thread.

## Axiom 14: Autonomous completion is governed by evidence

Agents may pursue goals and establish candidate completion. A goal becomes landed only when its governing policy accepts the evidence. The system pursuing the goal must not silently rewrite the goal or protected measures that judge it.

---

# 25. Core conceptual architecture

Without prescribing technical implementation, the product can be thought of as four conceptual layers.

## Context

Defines what the work belongs to.

Examples:

- projects;
- people;
- organizations;
- topics;
- memberships;
- permissions.

## Events

Represents what happened.

Examples:

- messages;
- email;
- meetings;
- GitHub activity;
- file changes;
- calendar events;
- notifications.

## Knowledge and work

Represents durable project understanding and action.

Examples:

- goals;
- tasks;
- decisions;
- notes;
- risks;
- requirements;
- milestones;
- plans;
- artifacts.

## Intelligence

Helps interpret and act upon the other layers.

Examples:

- project agents;
- search;
- summarization;
- classification;
- extraction;
- catch-up;
- state synthesis;
- automation;
- cross-project reasoning.

The product's defining difference is that **context is the organizing principle connecting everything else**.

## Goals and autonomous work

Flight Deck should represent goals as first-class project objects shared by humans, internal agents, and external agents operating through integrations or MCP access.

A **Goal Contract** is the stable, versioned object that defines:

- the desired project or product state;
- scope and explicit exclusions;
- completion conditions and observable effects;
- required evidence and reliability thresholds;
- authority boundaries and protected evaluation surfaces;
- budget, stop, escalation, and Landing policy;
- provenance and approved revisions.

**Goal State** is the mutable companion object. It records the current gap, active round, accumulated evidence, failures, blockers, and next action. It represents goal lifecycle, round, delivery, evidence, decision, and exposure state as separate dimensions when they matter. A change can therefore be merged but inactive, deployed but insufficiently evidenced, or candidate-complete while Landing remains pending.

Plans and tasks describe a revisable route. The Goal Contract describes the outcome. This separation lets an agent discover a better path without gaining permission to redefine success.

The Flight Deck should expose at least:

- which goals are active and why;
- what changed since the previous round;
- which deterministic protections remain green;
- what evidence supports the current direction;
- which causal gap is being closed next;
- what requires human judgment, approval, or Landing authority;
- whether a run was valid, invalid, or blocked by its environment;
- complete provenance from goal state back to round evidence;
- the accountable owner, active claim, pending recipient, and required handoff response;
- delivery, activation, rollback, and observation state without treating any of them as Landing.

External agents should be able to retrieve the same Goal Contract, Goal State, evidence, and authority boundaries visible in Flight Deck. They should not need privileged access to an internal chat history in order to continue the work safely.

Flight Deck should also expose compact goal and outstanding-work registries as projections of canonical contracts and state. People and agents can claim work, see delegation scope and expiry, and accept, return, reject, or route handoffs. These controls support coordination and accountability; they should not become a hidden employee-ranking system.

Repository-native Markdown and Git records are a valid first control plane. Flight Deck should integrate with those objects and their receipts rather than requiring teams to abandon them or maintain a second source of truth.

---

## Change Health and knowledge observability

Flight Deck exposes immediate-change assessments and cumulative System Health findings as distinct, linked evidence. A healthy individual change does not prove long-term coherence; an old cumulative review does not establish the health of the current change.

For a change, show the affected apps and capabilities; documentation-impact outcome; updated knowledge or no-impact rationale; deterministic check results separately from semantic review; reviewer identity and authority; reviewed base and candidate revisions or tree identity; governing-document versions; unresolved findings; proposed decisions; exceptions with owners and revisit triggers; and links to source diffs and checks. Represent lifecycle as not assessed, pending, current, stale, or blocked. Keep assessment disposition (satisfied, correction required, decision required, or authorized exception) separate from lifecycle. Relevant new edits make evidence stale rather than leaving a misleading green indicator.

Users should be able to trace a request through the system map to app, route or capability, local context, governing decisions, implementation, and acceptance evidence. Expose whether a map describes implemented or planned structure. Missing or contradictory context remains visible; do not imply freshness from an edit timestamp alone.

Exceptions, failed discovery, superseded decisions, and repeated findings can feed System Health and new goals. Use measures such as stale-map failures, missed documentation impacts, recurrence, and review effort; do not reward document count or forced updates. Observations retain scope and provenance rather than becoming speculative project-wide health scores.

Humans and external agents access the same governed records subject to permissions. Views can initially be PR summaries and repository artifacts. A new dashboard, database, or autonomous decision service is not a prerequisite. Public website content and internal engineering evidence have explicit publication boundaries.

See [Change Health and Knowledge Maintenance](09_Change_Health_and_Knowledge_Maintenance.md) for shared evidence semantics.

---

# 26. A possible concise product statement

> **A workspace where projects—not apps, inboxes, channels, or AI chats—are the primary unit of knowledge work.**

A longer version:

> A project-centric workspace that brings communication, meetings, files, external systems, durable knowledge, and AI into a shared context. Activity becomes evidence, important outcomes become durable project objects, and AI helps users understand and modify project state rather than creating another silo of chat history.

---

# 27. What this product is not

The concept should not be reduced to:

- Slack with email;
- Teams with better folders;
- an AI wrapper around SaaS integrations;
- another unified inbox;
- a Notion clone;
- a ChatGPT desktop clone;
- a project-management dashboard;
- a universal replacement for every enterprise application.

Any of those descriptions miss the central product thesis.

The differentiator is the **project-centric information model** and the behavior it enables.

---

# 28. Major open product questions

These questions should be addressed during future planning and scoping.

## Project boundaries

- What exactly qualifies as a project?
- Can objects belong to multiple projects?
- How are cross-project conversations represented?
- When should a new project be created rather than a sub-area of an existing project?

## Durable object model

- Which durable object types are essential?
- Which should be structured versus free-form?
- How much schema should be imposed?
- Can users create new object types?

## Project state

- Which parts of state are explicitly maintained by users?
- Which can AI infer?
- How are conflicting claims handled?
- How does a user confirm or correct inferred state?
- How is historical state preserved?

## AI persistence

- How long should ephemeral AI sessions remain recoverable?
- Should organizations control retention?
- Which information from a session may automatically influence project context?
- What requires explicit promotion?

## AI authority

- What can AI do automatically?
- What requires confirmation?
- How are AI-created decisions distinguished from human decisions?
- How should provenance and confidence be represented?
- Which goal surfaces are free, propose-only, or frozen?
- Who may revise a Goal Contract or authorize Landing?

## Goals and autonomous execution

- At what level should goals exist: project, mission, milestone, or capability?
- Can a goal belong to more than one project or mission?
- Which completion conditions can be evaluated deterministically?
- How should noisy, learned, visual, or human judgments contribute to evidence?
- How should Flight Deck distinguish an invalid run from a valid product failure?
- What batch size and autonomy budget should be the default for each goal class?
- How should goal revisions preserve prior versions and explain the governing decision?

## Communication

- How much native chat is necessary initially?
- How should internal versus external visibility work?
- Can project messages be delivered externally through email?
- How should private and group conversations relate to project context?

## Email

- How much of a traditional email client should exist?
- How are project associations established?
- How are ambiguous messages handled?
- How are personal or unrelated emails kept outside project context?

## Meetings

- How are meetings associated with projects?
- What becomes durable automatically?
- Which extracted outcomes require human confirmation?

## Attention

- What qualifies as something that "needs attention"?
- How should urgency differ from unread status?
- How should the system avoid becoming another notification surface?

## Dashboards

- Which project state belongs on the default overview?
- What should be generated dynamically?
- What should be manually curated?
- How can dashboards remain trustworthy rather than becoming speculative AI summaries?

## Integrations versus native features

- Which systems are essential initial integrations?
- Which functions should eventually become native?
- Where does native functionality materially improve project context?

## Adoption

- Is the initial user an individual, a team, or an organization?
- Can the product provide significant value before the entire team adopts it?
- What is the strongest wedge into existing Slack/Teams/email workflows?

---

# 29. Criteria for future scope decisions

When evaluating potential features, ask:

1. Does this strengthen the project as the primary unit of work?
2. Does it reduce the need to reconstruct context manually?
3. Does it turn raw activity into clearer project knowledge or state?
4. Does it help users re-enter a project and understand what changed?
5. Does it encourage durable outcomes rather than information trapped in chat?
6. Does it reduce application switching without merely embedding another application?
7. Does it preserve provenance and evidence?
8. Does it improve the quality of AI context?
9. Does it reinforce the product's opinionated knowledge-work model?
10. Does it make goals, evidence, authority, and current execution state clearer to humans and agents?
11. Is this something the product should own, or is integration with a specialized system better?

Features that do not meaningfully advance these goals should be treated skeptically.

---

# 30. North star

The long-term experience should feel like entering the complete state of a project.

A user opens a project and can quickly understand:

- what the project is;
- which outcomes are currently being pursued and how completion will be judged;
- what is currently true;
- what changed;
- what matters;
- what is blocked;
- what decisions have been made;
- what remains unresolved;
- what external parties are saying;
- what work is occurring elsewhere;
- what requires the user's attention.

The user can then ask the project AI to investigate, synthesize, create, or act.

The useful results become durable project assets.

The temporary reasoning that produced them does not become another knowledge silo.

The product ultimately shifts the user's experience from:

> **Which apps and messages do I need to check?**

to:

> **What is happening with this project, and what should happen next?**
