# AGENTS.md

Instructions for AI agents (and human collaborators) working in this repository. This repo documents a trilingual (ZH / EN / FR) animated explainer channel on warehouse logistics automation — built in public, AI-assisted, human-verified.

## Editorial guardrails (non-negotiable)

- Primary sources first: product manuals, standards, certifications and drawings outrank web articles, marketing pages and LLM output. Web material is marked "to verify" until it has been checked against a primary source.
- No over-claiming: never state a capability, figure or comparison on behalf of any vendor that the primary source does not support. Say what is known — and say what is not.
- No confidential information: never publish customer names, project details, prices, quotes, internal documents or anything under NDA. All examples are generic or drawn from public sources.
- Calculations show their work: takt, fleet size and any other maths are always shown with the formula and a worked example — never a bare result.
- Honesty about status: mark work clearly as outline / script in preparation / storyboard / recorded / published. Never present a plan as finished work.

## Language workflow

- Chinese master: the Chinese (ZH) script is written first and is the source of truth.
- EN / FR derived: English and French versions are derived from the Chinese master, not written independently.
- Terminology follows docs/trilingual-glossary.md: use the glossary's ZH / EN / FR terms consistently across scripts, subtitles and docs.
- ⚠️ French terms double-checked: terms marked ⚠️ in the glossary need a client-usage check before use — do not guess a French rendering.

## Fact-check checklist

Before any episode is recorded, verify every technical claim:

- [ ] Against the current vendor manuals (navigation, payload, safety specs)
- [ ] Standards cited by exact number, e.g. ISO 3691-4 for driverless industrial trucks — check the scope wording, not just the title
- [ ] Market-size and industry figures carry a source and a date, shown on screen
- [ ] No un-sourced vendor claims: marketing statements are never taken at face value
- [ ] Calculations (takt, fleet size) re-checked with formula + worked example

## Repo conventions

- Episodes live in `episodes/`, named `epNN-slug` (e.g. `episodes/ep01-amr-vs-agv-outline.md`).
- Process and workflow docs live in `docs/` (e.g. `docs/workflow.md`, `docs/trilingual-glossary.md`).
- One change per commit: each commit does one thing, with a clear message.
- Update the README status table when a status changes: the table in `README.md` under "Status & roadmap" is the project's source of truth for what is Done, In progress or Planned.
