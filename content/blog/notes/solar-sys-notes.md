---
title: "solar sys"
description: "800w solar system"
duration: "2 mins"
date: 2026-11-28
draft: true
private: false
---


## all things matter
Good call — 800 W covers you comfortably even in winter. Recalculating for 24 V:

# Load: unchanged at ~840 Wh/day (35 W × 24 h).

**Solar (800 W):** Worst case at 2 sun-hours/day: 800 × 2 × 0.75 ≈ **1200 Wh/day** — that's ~40% surplus even in bad months. At 3 hours: ~1800 Wh. You're covered; no further upsizing needed.

**Battery (24 V):**
- 840 Wh ÷ 24 V = 35 Ah/day.
- Minimal 1-day buffer: 24 V 50 Ah (1200 Wh).
- Recommended 2+ day buffer: **24 V 100 Ah LiFePO4 (2560 Wh)** → ~2.5–3 days autonomy, and the 800 W array can refill it from near-empty in one decent day.

**Charge controller:** 800 W ÷ 24 V ≈ 33 A max charge current → **40 A MPPT** (e.g. 150/40 class; input range fine for 2S2P panel wiring, Voc ~44–50 V). At 24 V the current halves vs. 12 V, so thinner cable is fine — that's the main gain of going 24 V.

**Order list** (prices are rough estimates — paste your own links):

| # | Item | Spec | Qty | Est. price | Link |
|---|------|-------|-----|-----------|------|
| 1 | Solar panel | 200 W monocrystalline, ~Voc 21 V | 4 (2S2P) | ~$300–360 | — |
| 2 | Battery | 24 V 100 Ah LiFePO4 (or 2× 12 V 100 Ah in series) | 1 | ~$350–500 | — |
| 3 | Charge controller | 40 A MPPT, 150 V max input | 1 | ~$110–200 | — |
| 4 | DC breaker/fuse pair | PV disconnect + battery fuse | 1 set | ~$25–40 | — |
| 5 | Cable + MC4 connectors | 6 mm² PV wire, 24 V battery cable 10 mm² | misc. | ~$40–60 | — |
| 6 | Mounting rails/brackets | roof or ground mount for 4 panels | 1 set | ~$50–80 | — |
| 7 | *(optional)* Inverter | 300 W pure sine, 24 V input | 1 | ~$80–150 | — |

**Total: roughly $955–1390** ($875–1240 if you skip the inverter, i.e. your loads run directly on 24 V DC).

Notes: if you buy two 12 V batteries instead of a 24 V unit, put them in **series**, never parallel. And keep the DC breaker between panels and controller, plus a fuse on the battery line — the battery is the fire-risk point, not the panels.

Send me your region/country and I'll adjust the sun-hour assumption, or drop in your actual product links and I'll redo the exact total.
