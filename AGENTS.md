# Repository instructions

This repository is the durable source for the Mission Control methodology.

## Working rules

- Read `README.md`, the affected document, and `docs/07-03_Document_Suite_Alignment.md` before changing methodology.
- Preserve the distinction among Mission, Goal Contract, Loop, Round, Evidence, and Landing.
- Preserve the distinction among Problem, Success, and Solution. Do not hide a proposed solution inside problem or outcome language.
- Treat plans and tasks as revisable routes rather than protected outcome definitions.
- Treat AI-generated text as a draft, not evidence or authority.
- Label consequential claims as observed, reported, inferred, assumed, or unknown when their provenance affects a decision.
- Do not turn examples, hypotheses, research notes, or implementation-specific adaptations into universal requirements without an explicit methodology decision.
- Keep canonical documents readable by humans. Link supporting evidence instead of copying large source materials into them.
- Update affected links, alignment statements, and `CHANGELOG.md` with material changes.
- Update `docs/INDEX.md` when a maintained file is added, removed, renamed, or changes role.
- Keep supporting research in `research/` and portable or organization-specific application guidance in `guides/`.

## Change Health

Before completing a documentation change:

1. inspect the full diff;
2. check local Markdown links and referenced filenames;
3. review semantic agreement with the Operating Model, Autonomous Flight, and Document Suite Alignment where applicable;
4. identify any unresolved contradiction, proposed governing decision, or intentional exception;
5. avoid claiming implementation, adoption, or evidence that the repository does not establish.

Structural checks cannot establish semantic accuracy. A passing link check does not prove that the methodology still says the intended thing.
