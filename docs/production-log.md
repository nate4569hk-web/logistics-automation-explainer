# Production log

Dated notes on making the episodes — what worked, what didn't, and how each shot is checked. Editorial rule: every robot on screen must match how the real machine looks and moves. Shots that fail the morphology check are re-rendered or dropped, never published as-is.

## 2026-12-10 — EP01 shots 1–3 rendered

- **Shot 1 (hook, 15 s):** tower FMR drives the aisle and stops before a broken pallet; the low-profile AMR arcs around it and carries on. Both candidate renders passed the morphology check.
- **Shot 2 (definitions):** FMR and AMR side by side, slow push-in. One candidate adopted; the other was dropped — mast and forks rendered oversized, drifting toward manned-forklift proportions.
- **Shots 3a–3d (navigation):** magnetic tape, QR floor markers, reflector guidance, LiDAR SLAM scan. The first 3d renders picked up a stray second robot carried over from a reference image; re-rendered clean with a single scene reference.

**Lesson of the day:** text-to-video has a strong "forklift = manned vehicle" prior. Text-only and first-frame-anchored renders alike kept rebuilding our driverless tower FMR into a manned forklift — cab, seat, steering wheel, overhead guard. What fixed it: multi-view reference images of the actual machine (front/back + scene), prompts that never say "forklift" or "vehicle", and frame-by-frame morphology checks before adopting any take.

## 2026-12-08 — Storyboards and teasers

- **EP01 "AMR vs AGV":** trilingual scripts (ZH master, EN/FR derived), 3 storyboard frames, 29 s animated teaser.
- **EP05 humanoid warehouse picking:** 3 storyboard frames, 29 s teaser. Humanoids on this channel are wheeled AMR-base machines — upper-body humanoid on a mobile base, matching what is actually being piloted in warehouses — not bipedal walkers.
- Storyboard frames went through an independent art-direction review before rendering. First drafts had real engineering errors (a route drawn through boxes, a LiDAR drawn as a camera turret, three different robot designs across frames) and were redrawn.
