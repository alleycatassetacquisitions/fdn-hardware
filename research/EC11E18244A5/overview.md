> 2026-12-19: the screen-control satellite is merged into **display-board** (block `display-board.ui`). "screen-control satellite" below means that board.

# EC11E18244A5 — overview

- **Role in this design:** `screen-control-io` — the rotary encoder with push switch (ENC_A, ENC_B, ENC_SW) on the screen-control satellite
- **Package:** vertical through-hole, 5 signal pins (A, C, B on one row; D, E for the switch) plus 2 mounting tabs (6, 7)
- **Datasheet:** `datasheets/EC11E18244A5.pdf` → `datasheets/extracted/EC11E18244A5/` (Alps Alpine EC11 series catalogue, 13 pages)
- **Locked in:** `design-log/ic-selection.md` 2026-12-15 (symbol `global:EC11E18244A5`, footprint `global:SW-TH_EC11E18244A5`)

## What it does

A mechanical incremental encoder. Turning the shaft closes two contacts (A and B) to a common terminal (C) in a quadrature sequence, so the MCU can tell direction and step count. A separate, electrically isolated momentary switch (D, E) closes when the knob is pushed. There is no electronics inside: every terminal is a bare contact, so the shield must supply the pull-ups and the MCU does the decoding and debouncing.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Output signal | two-phase A, B | `tables/page-01-typical-specifications.yaml` |
| Encoder rating | 10 mA, 5 V DC | same |
| Detents / pulses per turn | 18 / 9, push switch with 0.5 mm travel (EC11E18244A5 appears in this row's product list) | `tables/page-01-product-linelength-of.yaml` |
| Push switch rating | 0.1 A 5 V DC; 500 µA 5 V DC minimum | `tables/page-10-voltage-proof300v-ac-for-1-minute-or-360v-ac-for-2-second2-ec11e-ec111-series.yaml` |
| Push switch contact resistance | 100 mΩ max initial, 200 mΩ max after life | same |
| Push switch force / life | 6 N (+2.5/−2) for the 0.5 mm type, 20,000 operations | same (merged cells: read with care) |
| Rotary life | 15,000 cycles | `tables/page-01-typical-specifications.yaml` |
| Rotation torque | 10 ± 7 mN·m | `tables/page-01-product-linelength-of.yaml` |
| Chatter / bounce (A, B) | chatter 3 ms max, bounce 2 ms max, at 5 kΩ pull-up, 5 V, 360°/s | `pages/page-07.md` ("Sliding Noise") |
| Operating temperature | −40 °C to +85 °C | `tables/page-01-typical-specifications.yaml` |
| Push switch bounce time | TBD (not in the extracted pages) | — |
| Shaft length / style | TBD (MPN suffix not decoded in the catalogue) | open item |

This closes the open point in `bom-targets.yaml` about detent/pulse count and push travel for this MPN: both are now read from the product-line table (18 detents, 9 pulses, 0.5 mm).

## Where it sits

```text
screen-control satellite                      shield
EC11E18244A5 ── A / B / D ── JST PH 7P ───> 100 Ω series ──┬──> P4 GPIO (ENC_A / ENC_B / ENC_SW)
   C, E (and tabs?) ── GND ─────────────────── GND           └── 4.7 kΩ pull-up to V3V3
```

- **Rails in:** V3V3 (pull-up source, on the shield) and GND. The encoder needs no supply.
- **Rails out:** none.
- **Control signals:** ENC_A, ENC_B, ENC_SW, all active-low.

## Reference design

- **Figure:** `images/EC11E18244A5.pdf-0007-12.png` (circuit diagram: A and B each switch to C) and `images/EC11E18244A5.pdf-0007-09.png` (sliding-noise test circuit: 5 V through R = 5 kΩ to A and B, C to ground).
- **Deviations:** 3.3 V instead of 5 V, and a 100 Ω series resistor on the shield for cable damping. The test circuit has no series resistor.

## Open items

- [ ] **Shaft length and style, knob.** Not schematic work, but it blocks ordering.
- [ ] **Push switch bounce time** is not in the extracted pages. Tune firmware debounce by measurement.
- [ ] **Mounting tabs 6, 7:** drawn as mounting terminals only. Whether to tie them to GND is a user decision (see `pins.md`).
