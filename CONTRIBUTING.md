# Contributing

This repository is a practical reference on AI workflow/orchestration patterns. Contributions should make the guidance **more accurate, more decision-useful, or easier to validate** rather than simply adding more framework names.

## What belongs here

Useful contributions include:

- a new workflow/design pattern with a clear use case and trade-offs;
- material changes to orchestration frameworks or capabilities;
- evaluation patterns that improve reliability/decision-making;
- corrections to obsolete or overstated guidance;
- concrete examples that clarify when *not* to use a pattern.

Avoid:

- vendor marketing copy;
- unverified performance claims;
- framework lists with no decision criteria;
- model/provider facts that are likely to age quickly without a source/date;
- complexity that does not map to a real workflow problem.

## Writing standard

Each substantial section should answer some combination of:

1. What problem does this solve?
2. When is it appropriate?
3. When is it overkill or harmful?
4. What are the implementation/operational trade-offs?
5. How should it be evaluated?
6. What evidence/source supports time-sensitive claims?

Prefer comparative tables, decision rules, and failure modes over generic descriptions.

## Source discipline

For current framework/API/product behavior:

- prefer official documentation or primary sources;
- record dates for fast-changing claims when useful;
- separate documented capability from personal judgment/recommendation;
- do not copy large portions of external documentation;
- revisit links/claims when the underlying framework releases materially change.

For general design principles, cite sources where a claim depends on research rather than common engineering practice.

## Repository organization

- Keep `README.md` as the orientation layer.
- Keep `INDEX.md` scannable.
- Put depth in focused topic documents.
- Avoid duplicating the same guidance across several files; link to the source-of-truth section.

## Review checklist

- [ ] The contribution solves a specific reader decision/problem.
- [ ] Time-sensitive claims are sourced or clearly qualified.
- [ ] Trade-offs and failure modes are included.
- [ ] The guidance distinguishes simple workflows from cases that justify agents/orchestration.
- [ ] Evaluation implications are addressed where relevant.
- [ ] Existing docs/INDEX links remain coherent.
- [ ] Hype/marketing language has been removed.

## Core editorial principle

Do not recommend agents because the task *can* be agentic. Recommend them only when iterative tool use, planning, delegation, or adaptive control provides measurable value over a simpler deterministic or single-model workflow.
