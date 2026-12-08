# Working with Grok — plan and feedback log

How Grok is used in this project — what is planned, what was actually tried, and honest feedback on each model. AI-assisted, human-verified: nothing Grok produces goes on screen without a check against a primary source.

## Status — 2026-12-08

- Grok account: active
- Grok for Builders application: submitted 2026-12-08, result pending
- No Grok API credits spent yet; no Grok Bot deployed.

## Product fit

| Grok product | Plan |
| --- | --- |
| Grok Chat | Planned for Ep. 1 — script drafting, research questions, fact-checking prompts |
| Grok Imagine | Planned for Ep. 1 — storyboard and concept frames |
| Grok Voice | Planned for Ep. 1 — AI voice draft for timing, human review after |
| Grok Build | Planned for Ep. 1 — animation prototypes and workflow tooling |
| Grok API | Only if genuinely needed — no API use planned for Ep. 1 |
| Grok Bot | Roadmap — not for Ep. 1 |

## Why Grok is load-bearing in this workflow

This is not "AI tools" in the abstract — specific Grok products sit on the critical path of every episode:

- **Imagine** — an animated channel is image-hungry: storyboard frames and background plates for every segment, every episode. Iteration volume is exactly what a subscription usage pool is for.
- **Chat + API** — three language versions of every script. Terminology consistency across ZH/EN/FR (see the glossary) is a repeatable, checkable workload, not a one-off chat.
- **Voice** — narration drafts in three languages for timing, before final recording.
- **Build** — scripts and subtitles live in this repo as Markdown/.srt; diff-reviewed editing against `AGENTS.md` rules is the daily workflow.
- **Bot (roadmap)** — a persistent agent fits the weekly standards-and-product radar (ISO / VDA 5050 updates, new robot launches) that feeds topic selection.

## Prompt templates

### 1. Script drafting

> You are helping draft an animated explainer script about [TOPIC] for warehouse operators, integrators and vendors. Audience: non-specialists who work with warehouse robots. Tone: neutral explainer — how it works, where it fits, where it doesn't. Structure: hook, definitions, core difference, worked example with formula, recap. Length: ~6–8 minutes spoken. Chinese master script.
>
> Rules: base every technical claim on the sources I paste below; if a claim is not supported by them, mark it `[TO VERIFY]` instead of inventing it. Never invent figures, standards numbers or vendor specs. Show calculations with formula + worked example.

### 2. French localisation check

> Check this French version of a warehouse-robotics explainer script against the Chinese master and the glossary in docs/trilingual-glossary.md. Flag any term that differs from the glossary. Terms marked ⚠️ in the glossary need a client-usage check — do not guess; flag them for review. Keep the tone neutral and technical, matching European integrator usage.

### 3. Grok Imagine — storyboard frame

> Storyboard frame for an animated explainer on warehouse robotics: [SCENE DESCRIPTION, e.g. an AMR carrying a shelf past a racking aisle, top-down view, clean flat vector style, labelled parts]. Simple, readable composition; no text in the image; consistent colours across frames.
>
> Geometry-risk note: check the generated frame for wrong robot geometry — wheel placement, LiDAR position, racking proportions, shelf height — before using it. Regenerate or redraw any frame with incorrect geometry; never publish a frame with a physically wrong robot.

## Editorial guardrails

- Primary sources first; Grok output is a draft, never a source.
- No over-claiming on behalf of any vendor.
- No confidential information in any prompt: no customer names, project details, prices or internal documents.
- Calculations show their work: formula + worked example.
- Honesty about status: a Grok test is a test — log it as such until it ships.

## Feedback log (real sessions only)

Only real sessions with Grok go here — no planned or imagined entries.

| Date | Product | Task | What worked | What didn't | Verdict |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
