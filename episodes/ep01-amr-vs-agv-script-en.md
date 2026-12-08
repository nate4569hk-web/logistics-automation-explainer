# EP01 — AMR vs AGV: what's actually different? (EN script)

Status: draft v1, 2026-12-08 · Derived from the ZH master (`ep01-amr-vs-agv-script-zh.md`) · Target length 6–7 min
Stance: neutral explainer, no vendor endorsement; technical claims trace to manuals and standards.

---

## 0:00–0:30 Hook
[Visual: one aisle, a fallen pallet. The robot on the left stops and waits; the one on the right drives around it.]
Narration: Same warehouse, same aisle, one fallen pallet. One robot stops and waits. The other drives around it. This is not about which one is smarter — it is two completely different navigation philosophies. In this episode, we settle the AGV vs AMR question, properly.

## 0:30–1:15 Definitions
[Visual: both vehicles side by side, full names on screen.]
An AGV — Automated Guided Vehicle. The key word is "guided": its road is built in advance, and it simply follows it.
An AMR — Autonomous Mobile Robot. The key word is "autonomous": it perceives, localises itself and plans its own route.
One line: an AGV runs on invisible rails; an AMR runs on a map.

## 1:15–2:30 Navigation — the core difference
[Visual: magnetic tape, QR floor codes, reflectors; then a LiDAR sweep and a live map being built.]
How does an AGV know the way? Infrastructure tells it. Magnetic tape on the floor, sensors underneath follow the strip. QR-code grids: a code every step tells the vehicle where it is. Reflector-based laser guidance triangulates off wall-mounted reflectors. In every case, humans build the road first; the vehicle executes.
How does an AMR know the way? It perceives. Mainstream systems use LiDAR SLAM: a spinning laser scans racks, pillars and walls, builds a map in real time, localises the robot on that map and plans a path. Vision SLAM does the same with cameras. The environment itself is the landmark — no road to build.

## 2:30–3:45 When the world changes
[Visual: blocked aisle — the AGV stops and signals; the AMR's route redraws on the map.]
The real gap shows when the world changes.
Blocked path: an AGV stops, waits, raises an alert — it has no second route. An AMR first judges the blockage, re-plans around it if it can, and only escalates if it cannot.
Layout change: for an AGV that is construction work — tear up tape, re-lay codes, re-survey reflectors, production stopped. For an AMR it is software work — re-scan the map or edit stations on it, usually with production running.
New pick point: extend the infrastructure, versus add a point on the map.
Note: this is the typical logic. Any given AMR is not automatically more flexible than any given AGV — vendor implementation and on-site tuning matter.

## 3:45–4:45 Flexibility & scaling
[Visual: peak season — a new AMR joins the fleet; the fleet-management screen shows interleaved, yielding paths.]
Adding vehicles widens the gap. A new AMR typically joins by entering the site, connecting to the fleet manager and syncing the map. A new AGV first needs its "rails" to exist.
Once fleets grow, both sides need fleet management — right of way, intersection control, charging schedules. Neither side gets to skip that homework.
So the flexibility gap is mostly about whether routes and stations can change in software — not about the vehicle itself.

## 4:45–5:45 Cost — not just the robot price
[Visual: cost breakdown diagram, no figures: vehicle, infrastructure, installation downtime, layout changes over 5 years.]
Do not compare sticker prices.
An AGV's hidden cost is infrastructure: tape, QR codes, reflectors, installation labour, and downtime at every re-layout. The vehicle is often cheap; the "road" is not.
An AMR's hidden cost is software and services: mapping, fleet software, Wi-Fi coverage, commissioning and tuning. Its road is virtual — and virtual is not free.
Do the five-year maths: vehicle price + infrastructure + cost per layout change × number of changes. How often your warehouse changes decides the winner.

## 5:45–6:30 Safety & standards
[Visual: safety laser field, e-stop close-up; on screen: ISO 3691-4.]
"But is a robot that drives itself safe?" Both families use the same safety logic: a safety laser scanner defines protective fields — enter one and the vehicle slows or stops; plus e-stops and bumpers.
And the same standard: ISO 3691-4, the safety standard for driverless industrial trucks. Read the title again — "driverless industrial trucks". In the standard's eyes, AGVs and AMRs are the same category and are certified against the same safety requirements. Autonomous does not mean unsupervised, and it does not mean unstandardised.

## 6:30–7:15 Decision matrix
[Visual: the decision table lights up row by row.]
Fixed routes, stable takt, high-volume loops that will not change for years — the AGV still wins: proven, simple, enough.
Changing layouts, mixed human traffic, phased rollouts — that is where the AMR premium actually pays.
And the case that keeps growing: hybrid fleets. AGVs on the fixed trunk routes, AMRs in the flexible zones, each doing what it is good at. In real projects, hybrids are more common than purists.

## 7:15–7:45 Recap
[Visual: back to the opening aisle; the pallet is cleared, both robots pass.]
So AMR vs AGV is not new vs old, and it is not smart vs dumb. It is fixed path vs free navigation.
The more often your warehouse changes, the more free navigation is worth. The less it changes, the better fixed paths pay.
Next episode: the AMR's "eyes" — how LiDAR SLAM actually finds its way.

---

## Pre-recording checks (AGENTS.md checklist)
- [x] No market-size or share figures used anywhere in this script
- [x] Standard cited by exact number and scope (ISO 3691-4, driverless industrial trucks)
- [ ] Navigation/safety wording re-checked against current vendor manuals (author, before recording)
