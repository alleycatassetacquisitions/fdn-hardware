# MF-MSMF200L-2 — overview

- **Role in this design:** `display-power` / V5V star — resettable fuse in front of the satellite loads (display, NeoPixels, fans, PDN). It does not protect the host feed.
- **Package:** 1812 (4.5 × 3.2 mm), 2 terminals, not polarized
- **Datasheet:** `datasheets/MF-MSMF200L-2.pdf` → `datasheets/extracted/MF-MSMF200L-2/`
- **Locked in:** `design-log/ic-selection.md` 2026-11-24

## What it does

A polymer PTC resettable fuse. It passes up to its hold current without tripping. When the current stays above the trip current, the polymer heats and its resistance rises sharply, cutting the current to a small leakage until the fault clears and the part cools. It is a short-circuit and gross-overload guard, not a precise limit.

## Key specs

The part is MF-MSMF**200L** (the `-2` is the tape-and-reel suffix, `pages/page-03.md`).

| Spec | Value | Source |
|------|-------|--------|
| Max voltage | 8.0 V | `tables/page-01-electrical-characteristics.yaml` |
| Max fault current | 40 A | same |
| Hold current (23 °C) | 2.00 A | same |
| Trip current (23 °C) | 4.00 A | same |
| Resistance, as shipped | 0.020 Ω min, 0.080 Ω max (R1max after reflow) | same |
| Max time to trip | 3.0 s at 8 A | same |
| Tripped power dissipation | 0.8 W typ | same |
| Hold current vs temperature | −40 °C 3.08 A; 0 °C 2.35 A; 23 °C 2.00 A; 40 °C 1.80 A; 50 °C 1.60 A; 60 °C 1.50 A; 70 °C 1.40 A; 85 °C 1.25 A | `tables/page-03-thermal-derating-chart-ihold-amps.yaml` |
| Operating temperature | −40 to 85 °C | `pages/page-01.md` |
| Footprint | 1812; pads per `pages/page-02.md` drawing | same |

## Where it sits

```text
V5V (buck output, after host feed branch) ──> MF-MSMF200L ──> V5V star ──> display / NeoPixel / fans / PDN
```

- **Rails in:** V5V (from the buck and the 40-pin branch)
- **Rails out:** V5V_SAT (net name TBD) to satellite connectors
- **Control signals:** none

## Reference design

- **Figure:** none; a series element.
- **Deviations:** none.

## Open items

- [ ] **Hold current is below the satellite peak load.** See `q-pptc-hold` in `design-log/open-questions.md` and the calculation in `passives-required.md`.
- [ ] **Fan power in the budget.** `blocks/power-input.yaml` lists fans at 0.5 W, but `blocks/cooling.yaml` plans 0.25 A × 5 V × 2 = 2.5 W.
