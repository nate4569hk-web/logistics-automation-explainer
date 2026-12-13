# logistics-automation-explainer

Animated explainer videos on warehouse robotics and humanoid robots — built in public with AI.

![Episode 1 storyboard — the blocked-aisle hook](episodes/ep01-assets/frame-01-hook.webp)
*Episode 1 storyboard frame (draft) — same aisle, one fallen pallet: the AGV waits, the AMR re-routes.*
▶ [Watch the 29-second Episode 1 teaser](episodes/ep01-assets/ep01-teaser.mp4) — animated storyboard sample (draft, no narration yet).
**Quick links:** [Ep. 1 script — 中文](episodes/ep01-amr-vs-agv-script-zh.md) · [EN](episodes/ep01-amr-vs-agv-script-en.md) · [FR](episodes/ep01-amr-vs-agv-script-fr.md) · [Ep. 1 teaser ▶](episodes/ep01-assets/ep01-teaser.mp4) · [Humanoid picking teaser ▶](episodes/ep05-assets/ep05-teaser.mp4)

**Production stills (EP01, rendered 2026-12-10):** [Shot 1 — FMR stops, AMR reroutes](episodes/ep01-assets/still-shot1-hook.jpg) · [Shot 3d — LiDAR SLAM scan](episodes/ep01-assets/still-shot3d-lidar.jpg) · [Production log](docs/production-log.md)

   ![EP01 shot 1 still](episodes/ep01-assets/still-shot1-hook.jpg)

## What this is
A trilingual (ZH / EN / FR) educational video project explaining logistics automation for warehouse operators, integrators and vendors: AMR vs AGV, goods-to-person systems, climbing robots (HaiPick-style), humanoid robots in logistics, sortation and fleet sizing — with fully self-made animation, no copyrighted footage.

Channels (launching): Bilibili (primary) + YouTube (sync), short cuts for Douyin.

## Why this niche

Warehouse robotics is a small audience with outsized value:

- **The viewers are decision-makers.** Warehouse operators, system integrators and vendors — the people who spec, buy and integrate robots. One integrator viewer is worth more than a thousand casual clicks.
- **The content gap is real.** High-quality animated explainers on AMR/AGV barely exist in Chinese, and almost none are trilingual (ZH/EN/FR) for the European market this channel also serves.
- **The technology wave is widening.** AMR fleets are maturing, and humanoid robots are moving from stage demos to warehouse pilots. Both need exactly what this channel does: neutral, technically-checked explanations of what the machines can and cannot do today.

## Production pipeline (AI-assisted, human-verified)
1. Research — product manuals & standards first, web sources marked "to verify"
2. Script — drafted with LLMs (Grok / Gemini), checked by a practising AMR/AGV pre-sales solution engineer
3. Storyboard & animation prototypes — Grok Imagine / video, Flow
4. Narration draft — AI voice first, final human review
5. Edit & publish — subtitles in ZH/EN/FR, build-in-public notes on X

## Episode backlog
1. AMR vs AGV — what's actually different? (prototype #1)
2. How many robots does a warehouse need? Takt & fleet-size maths, with formulas
3. Goods-to-person vs person-to-goods
4. Climbing robots explained
5. Humanoid robots in the warehouse — hype vs reality check — teaser sample: [▶ watch (29s)](episodes/ep05-assets/ep05-teaser.mp4)

## Status & roadmap

| Date | Item | Status |
| --- | --- | --- |
| 2026-12-08 | Repo, workflow & Ep. 1 outline | Done |
| 2026-12-08 | AGENTS.md + Grok workflow + glossary | Done |
| Dec 2026 | Ep. 1 script (ZH master, then EN/FR) | Done — 2026-12-08 |
| Dec 2026 | Ep. 1 storyboard frames | Done — 2026-12-08 (storyboard draft; Episode 1 video in production) |
| 2026-12-10 | EP01 production shots 1–3 rendered and morphology-checked | In progress — shots 1–3 done |
| 2026-12-11 | AMR redesigned to real latent-AMR form; shots 1–3 re-rendered; FMR structure under re-verification | In progress — scale and fork placement still being corrected |
| 2026-12-13 | EP01 pivoted to AMR shorts; first 13 s QR + LiDAR navigation short released | In progress — full EP01 paused pending FMR reference rebuild |
| Jan 2027 | Ep. 1 teaser/full video on Bilibili + YouTube | Planned |

Pre-launch. Workflow documented here so other domain experts (non-coders) can replicate an AI-assisted explainer pipeline for their own industry.

## Author
Nate — pre-sales solution engineer, mobile robotics (AMR/AGV), working with European integrators and end customers.
