# Production log

Dated notes on making the episodes — what worked, what didn't, and how each shot is checked. Editorial rule: every robot on screen must match how the real machine looks and moves. Shots that fail the morphology check are re-rendered or dropped, never published as-is.

## 2026-12-13 — Pivot to shorts; single-robot shots hold up better

- **Pivot:** the full EP01 cut is deprioritised while the FMR reference is
  rebuilt (see 2026-12-11). Instead we are cutting short single-robot AMR
  clips from verified shots.
- **First short released:** a 13 s bilingual (ZH/EN subtitles) navigation
  short — floor QR codes, then LiDAR SLAM
  ([video](../episodes/ep01-assets/ep01-short-qr-lidar-2026-12-13.mp4),
  [still](../episodes/ep01-assets/still-short-lidar-2026-12-13.jpg)).
  Two frame-review catches were fixed before release: the LiDAR scan fan
  originally emanated from under the top plate — the real sensor is the
  black window at the centre of the front face, low on the body, so that
  segment was re-rendered; and the floor QR stickers were drawn oversized —
  real navigation codes are small stickers, roughly 12 cm square, so that
  segment was re-rendered too.
- **New single-robot takes:** a pallet-lift take (slides under the pallet,
  top plate rises, load carried on its back) passed; an in-place-turn take
  failed — the AMR drove straight instead of rotating — and was not
  re-rendered. A separate turn test rotated in place with the centre held
  and no sideways slide, but overshot to ~180°, so only the first ~90° is
  usable in the edit.
- **Scale lesson reinforced:** a still that looked right in isolation had
  the AMR nearly as tall as the racking. Every frame now gets checked
  against a rack beam / pallet anchor: a latent AMR is ~0.27 m tall, well
  below the first beam level.

**Lesson:** single-robot shots hold morphology, motion axis and scale far
better than two-robot scenes. When a reference is under dispute, cut shorts
from verified material instead of burning renders on the contested machine.

## 2026-12-11 — AMR redesign, motion physics, and a structure catch

- **AMR redesign:** the white domed AMR was wrong — real latent AMRs are low,
  rounded slabs with nothing on top. Ours is now a debranded dark-graphite body
  modelled on real machines in that class: ~0.27 m tall, black split top plate,
  one large side drive wheel, LiDAR in the black sensor window at the centre
  of the front face, e-stops either side. No dome, no tower, nothing on top.
- **Motion physics written into the form cards:** a differential-drive AMR can
  only travel along its long axis or rotate in place — it never slides sideways.
  Obstacle avoidance is turn → drive → turn back. Relative scale is also locked:
  the AMR is ~1.0 m long and ~0.27 m tall next to a ~2.0 m FMR, roughly a
  seventh of its height.
- **Re-renders:** shots 1, 2, 3b and 3d were re-rendered in two rounds with the
  new AMR. Differential-drive motion now reads correctly. Scale is still not
  honest enough — the AMR renders at about 1/4–1/3 of the FMR's height instead
  of ~1/7; the generator only half-obeys the ratio in the prompt.
- **Structure catch:** frame review flagged that our FMR reference mixed two
  different real machine layouts — a mast-and-carriage forklift robot and an
  integrated tower-body design. Fork placement came out wrong as a result.
  Those shots are held from adoption until the reference is rebuilt against
  photos of one specific machine and re-verified shot by shot.

**Lesson:** morphology is not enough — orientation, motion axis and relative
scale each need their own explicit lock in the prompt, and reference images
must come from a single machine type. Mixing two layouts in the references
produces a hybrid that looks plausible and is mechanically wrong.

## 2026-12-10 — EP01 shots 1–3 rendered

- **Shot 1 (hook, 15 s):** tower FMR drives the aisle and stops before a broken pallet; the low-profile AMR arcs around it and carries on. Both candidate renders passed the morphology check.
- **Shot 2 (definitions):** FMR and AMR side by side, slow push-in. One candidate adopted; the other was dropped — mast and forks rendered oversized, drifting toward manned-forklift proportions.
- **Shots 3a–3d (navigation):** magnetic tape, QR floor markers, reflector guidance, LiDAR SLAM scan. The first 3d renders came back with the AMR as a generic white box and a stray "forklift" in the middle of the warehouse; both were caught in frame review and re-rendered. A clean 3d is adopted.
- **Adopted files** are listed in `assets/adopted/INDEX.md` with the reasoning for each keep/drop decision.

## 2026-12-08 — Topic locked, EP01 script drafted

- **Topic:** warehouse automation robots — FMR (forklift mobile robot) vs AMR, explained for people who have only seen the marketing clips.
- **EP01 script:** hook → definitions ("AMR vs AGV") → four navigation methods → FMR deep dive → pick the right robot → closing. Narration drafted in full; shot list has 8 shots, each with a morphology checklist derived from real product photos.
- **Style rule:** every robot on screen must match the real machine's shape and motion; anything that fails is re-rendered, not shipped.
