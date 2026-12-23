# AP2112K-1.8TRG1 — overview

- **Role in this design:** `display-board` / `display-board.power` — fixed 1.8 V LDO off the display-board's local 3.3 V (third TPS62933DRLR). Its only load is the SN65DSI83ZXHR VCC rail (`display-board.bridge`).
- **Package:** SOT25 (= SOT-23-5), 5 pins, no exposed pad. Footprint `global:SOT-25_L3.0-W1.6-P0.95-LS2.8-BL` (`bom-targets.yaml`). Marking `G3M` (`tables/page-12-2-6-2-6v3-3-3-3v.yaml`).
- **Datasheet:** `datasheets/AP2112K-1.8TRG1.pdf` → `datasheets/extracted/AP2112K-1.8TRG1/`
- **Locked in:** `design-log/ic-selection.md` 2026-12-20 (LCSC C176944, `status: ic-locked` in `bom-targets.yaml`)

## What it does

A CMOS linear regulator with a fixed 1.8 V output (±1.5 %), rated 600 mA minimum. It takes the display-board 3.3 V rail and makes the 1.8 V supply for the DSI→LVDS bridge. It has an active-high EN pin with an internal 3 MΩ pull-down, so an unconnected EN means the output stays off. When EN is low, a 60 Ω switch discharges VOUT to GND. Protection is a foldback current limit (50 mA into a short) and thermal shutdown at 160 °C. The datasheet says it is stable with a 1 µF output cap of any type (ceramic, tantalum or aluminium electrolytic). It needs only two capacitors and an EN connection.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VIN recommended | 2.5–6.0 V | `tables/page-03-recommended-operating-conditions.yaml` |
| VIN absolute max | 6.5 V | `tables/page-03-absolute-maximum-ratings-note-5.yaml` |
| VOUT | 1.8 V, ±1.5 % → 1.773–1.827 V (VIN 2.8 V, 1–30 mA) | `tables/page-05-ap2112-1-8-…yaml` |
| IOUT max | 600 mA min (VIN 2.8 V, VOUT inside 1.773–1.827 V) | `page-05-…yaml` |
| Dropout (1.8 V variant) | 500 typ / 700 max mV at 10, 300 and 600 mA. The value does not change with load, so the real limit for this variant is the 2.5 V VIN minimum, not the pass FET | `page-05-…yaml` |
| Load regulation | ±1 %/A max (0.2 typ), 1–600 mA | `page-05-…yaml` |
| Line regulation | ±0.1 %/V max (0.02 typ), 2.8–6 V | `page-05-…yaml` |
| Quiescent current | 55 typ / 80 max µA; standby (EN low) 0.01 / 1.0 µA | `page-05-…yaml` |
| PSRR | 65 dB typ at 100 Hz and 1 kHz (100 mA). Not specified at the 500 kHz buck frequency; curve stops at 100 kHz | `page-05-…yaml`, `images/AP2112K-1.8TRG1.pdf-0011-04.png` |
| Output noise | 50 µVRMS typ, 10 Hz–100 kHz | `page-05-…yaml` |
| EN thresholds | VIH 1.5–6.0 V (on), VIL 0–0.4 V (off); internal pull-down 3.0 MΩ typ | `page-05-…yaml` |
| Start-up time | 20 µs typ, no load | `page-05-…yaml` |
| Output discharge | 60 Ω typ when EN is low | `page-05-…yaml`, `pages/page-01.md` |
| Short-circuit current | 50 mA typ (foldback, VOUT = 0 V) | `page-05-…yaml` |
| Thermal shutdown | 160 °C typ, 25 °C hysteresis | `page-05-…yaml` |
| θJA (SOT25, no heatsink) | 184 °C/W | `tables/page-03-absolute-maximum-ratings-note-5.yaml` |
| θJC (SOT25) | 96 °C/W | `page-05-…yaml` |
| TJ max / TA range | +150 °C abs max / −40 to +85 °C | `page-03-…yaml` (both tables) |
| ESD | HBM 4 kV, MM 400 V | `page-03-absolute-maximum-ratings-note-5.yaml` |

## Where it sits

```text
central V5V ─(ic-display-power, PH 2P)─> display-board V5V ─> TPS62933DRLR (3rd) ─> V3V3 (display-board local)
                                                                                        │
                                                                                        ├─> panel VCC 3.3 V
                                                                                        └─> AP2112K-1.8TRG1 ─> 1.8 V (net name TBD) ─> SN65DSI83ZXHR VCC ×7 balls (+ ADDR strap if high)
```

- **Rails in:** `V3V3` on display-board (local buck output, `design.yaml` display-board `rails: [V5V, V3V3, GND]`)
- **Rails out:** 1.8 V bridge supply. **There is no 1.8 V rail in `design.yaml` yet.** Proposed net name `V1V8` (open question below).
- **Control signals:** EN only. Recommended: tie EN to VIN (`V3V3`) so the LDO follows the 3.3 V buck's soft-start. The display cables carry no spare control line, and the bridge's own EN handles reset sequencing.

## Load, dropout and thermal summary

Full derivations in `passives-required.md` → Calculated values.

| Check | Result |
|-------|--------|
| Load | SN65DSI83 ICC 77 mA typ / 112 mA max at 1280×800, single LVDS channel (`datasheets/extracted/SN65DSI83ZXHR/tables/page-07-6-5-…yaml`, Figure in `pages/page-36.md`) |
| VOUT vs. bridge window | 1.773–1.827 V (plus load/line regulation of a few mV) sits well inside the SN65DSI83 1.65–1.95 V recommended range and below its 2.175 V abs max (`SN65DSI83ZXHR/tables/page-06-6-3-…yaml`, `page-06-6-1-…yaml`) |
| Dropout margin | VIN needed ≥ 2.53 V; VIN worst-case low ≈ 3.2 V → **≈ 0.67 V margin** |
| Dissipation | 0.12 W typ, 0.18 W worst case → TJ ≈ 119 °C at TA = 85 °C. Inside 150 °C abs max and below 160 °C shutdown |
| Thermal limit | At TA 85 °C and TJ 125 °C the SOT25 can only pass **≈ 134 mA** from 3.3 V. The "600 mA" rating is not usable here; do not hang other loads on this 1.8 V rail |

## Reference design

- **Figure:** "Typical Applications Circuit" on page 2 (`images/AP2112K-1.8TRG1.pdf-0002-03.png`): VIN with CIN 1 µF, VOUT with COUT 1 µF, EN driven ON/OFF. Note 4: use X7R or X5R if the 1 µF caps are ceramic.
- **Deviations:**
  - EN is tied to VIN instead of a switched VEN signal (no control line on the display cables; always-on with the 3.3 V rail).
  - The LDO output also carries the SN65DSI83 decoupling (7 VCC balls × 100 nF, 1–10 µF bulk, 0.01 µF per TI layout guidance), so total output capacitance is about 10–12 µF ceramic, not 1 µF. The datasheet gives no upper limit on COUT (see Open items).

## Open items

- [ ] **[display-board] 1.8 V net name and rail entry.** `design.yaml` display-board `rails:` lists `V5V, V3V3, GND` only. Add the bridge 1.8 V rail (proposed `V1V8`) so ERC and the review can find it. Owner: `/design-consultant` / user.
- [ ] **[display-board] Max output capacitance / ESR window not stated.** The datasheet only says "stable with 1.0 µF flexible cap: ceramic, tantalum and aluminium electrolytic" (`pages/page-01.md`). It gives no ESR range and no COUT maximum. The bridge decoupling puts ~10–12 µF of low-ESR ceramic on the output. CMOS LDOs of this class are usually fine with that, but it is not confirmed by the datasheet. Check on the first board (load-step on the 1.8 V rail) or ask Diodes.
