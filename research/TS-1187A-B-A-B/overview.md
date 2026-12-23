> 2026-12-19: the screen-control satellite is merged into **display-board** (block `display-board.ui`). "screen-control satellite" below means that board.

# TS-1187A-B-A-B — overview

- **Role in this design:** `screen-control-io` — two tactile pushbuttons (BTN1, BTN2) on the screen-control satellite
- **Package:** 5.1 × 5.1 mm SMD, 4 terminals (A, B, C, D), SPST momentary
- **Datasheet:** `datasheets/TS-1187A-B-A-B.pdf` → `datasheets/extracted/TS-1187A-B-A-B/` (one-page drawing, image-only: the extraction has **no text and no tables**, so the values below were read from the PDF drawing directly)
- **Locked in:** `design-log/ic-selection.md` 2026-12-15 (symbol `global:TS-1187A-B-A-B`, footprint `global:SW-SMD_4P-L5.1-W5.1-P3.70-LS6.5-TL_H1.5`)

## What it does

A small tactile switch. Pressing the cap closes a contact between the two terminal pairs. There is nothing active inside; the shield provides the pull-up and the MCU debounces.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Contact rating | 50 mA, 12 V DC | PDF drawing, "SPECIFICATION" block |
| Contact resistance | 100 mΩ max | same |
| Insulation resistance | 100 MΩ min at 500 V DC (the drawing prints "100mΩ", read as MΩ) | same |
| Dielectric strength | 250 V AC for 1 minute | same |
| Travel | 0.25 mm in the spec block; 0.2 ± 0.1 mm on the side view | same |
| Operating force | code B = 160 gf (about 1.6 N) | part-number key, "Operating Force" row |
| Height | code A = 1.5 mm | height table |
| Keystake material | code B = brass | part-number key |
| Operating / storage temperature | −30 to +85 °C / −30 to +80 °C | spec block |
| Minimum load, bounce time, life | TBD (not in the drawing). `bom-targets.yaml` quotes 100k cycles; the drawing does not state a life | — |

Decoding `TS-1187A-B-A-B` against the key: `A` = series variant, then force `B`, height `A`, keystake `B`. This matches the 1.6 N and 1.5 mm already in `bom-targets.yaml`.

## Where it sits

```text
screen-control satellite                      shield
button ── BTNx ── JST PH 7P ───> 100 Ω series ──┬──> P4 GPIO (BTN1 / BTN2)
   other side ── GND ─────────────────── GND      └── 4.7 kΩ pull-up to V3V3
```

- **Rails in:** V3V3 (pull-up, on the shield) and GND.
- **Rails out:** none.
- **Control signals:** BTN1, BTN2, active-low.

## Reference design

- **Figure:** the schematic symbol on the PDF drawing: A joined to B and C joined to D, with a switch contact between the two pairs.
- **Deviations:** none. The datasheet has no application circuit.

## Open items

- [ ] Confirm in the KiCad footprint which pads are the A–B pair and which are the C–D pair. The drawing's pad layout (7.0 × 4.5 mm grid, 5.0 × 3.0 mm inner) must match footprint `SW-SMD_4P-L5.1-W5.1-P3.70-LS6.5-TL_H1.5` (the name implies 5.1 square, 3.7 mm pitch, 6.5 mm lead span). The drawing's 7.0 / 5.0 / 3.0 / 4.5 PCB-layout dimensions have not been compared with it.
- [ ] Bounce time is not published; tune firmware debounce by measurement.
- [ ] Mechanical: actuator height against the enclosure (`ic-selection.md`).
