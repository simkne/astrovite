---
title: "solar sys"
description: "800w solar system"
duration: "2 mins"
date: 2026-11-28
draft: true
private: false
---
## all things matter
## 800 W system 24 V:

# Load: ~840 Wh/day (35 W × 24 h).

**Solar (800 W):** 
Worst case at 2 sun-hours/ay: 800 × 2 × 0.75 ≈ **1200 Wh/day** — that's ~40% surplus even in bad months. At 3 hours: ~1800 Wh. You're covered; no further upsizing needed.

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




Nice finds — those are aggressive prices. Quick sanity check, then the cable list.

**System reality check (now 12 V, since that's your battery):**
- 860 W array on a 12 V bank: the Victron 100/50 will clip slightly at peak noon (~50 A ≈ 700 W max charge), but that headroom is exactly what keeps winter production decent. Not a problem, just don't add more panels.
- Wire the two panels in **series** (if both 430 W are same model, Voc ~38–40 V each → ~78 V series; stays under the 100 V limit, but check the datasheet at cold temps — Voc rises ~10% below 0 °C). Series = ~13 A on the PV cable, cheaper wiring, less loss.
- Battery: 12 V 100 Ah = 1280 Wh. Your daily 840 Wh is ~66% daily cycling — LiFePO4 handles it, but autonomy is barely 1 day. I'd plan to add a second identical 100 Ah in **parallel** later (+270 €) for two-day buffer. Optional, not blocking.

**Cable & protection advice:**

| Connection | Recommendation | Why |
|---|---|---|
| Panels → MPPT | 2× **6 mm² solar cable with MC4 plugs**, cut to your run length | Series wiring → only ~13 A; 6 mm² is fine up to ~20 m with negligible loss |
| MPPT → battery | **16 mm²** up to 1.5 m, **25 mm²** if 2–3 m | 50 A max charge; short thick runs, this is the high-current path |
| Battery → fuse → loads | 10 mm² + **MIDI/MEGA fuse 60 A** close to the battery + terminal | Protects against short; battery-side fuse is non-negotiable |
| Battery → MPPT | Fuse **60 A** between battery and controller too (or one fused battery terminal feeding both) | Same reason |
| MPPT → DC loads | **2.5 mm²** + 10 A blade fuse on positive wire | Your 35 W load pulls ~3 A at 12 V |

Also grab: **Victron SmartSolar needs no VE.Direct cable unless you want Bluetooth bypass** — the Smart model has Bluetooth built in. Add a cheap **battery temperature sensor** (~15 €) — Victron supports it and it improves charging accuracy outdoors.

**Updated order list:**

| # | Item | Price | Link |
|---|------|-------|------|
| 1 | Victron SmartSolar MPPT 100/50 | 130 € | ✅ yours |
| 2 | 2× 430 W panels | 130 € | ✅ yours |
| 3 | LiFePO4 12 V 100 Ah | 270 € | ✅ yours |
| 4 | 6 mm² PV cable (2 colors, with MC4, ~20 m) | ~35 € | — |
| 5 | 16 mm² battery cable (~3 m) + lugs | ~20 € | — |
| 6 | 2.5 mm² load cable + 10 A fuse holder | ~10 € | — |
| 7 | 60 A MEGA fuse + holder (×1), MIDI fuse holder (×1) | ~20 € | — |
| 8 | Panel mounting brackets/rails | ~40 € | — |
| 9 | Battery temp sensor (Victron) | ~15 € | — |

**Total: ~530 € core + ~140 € accessories ≈ 670 €** (745 € if you later add the second battery).

Tell me your panel-to-controller distance and I'll confirm the 6 mm² is right or bump you to 10 mm².
