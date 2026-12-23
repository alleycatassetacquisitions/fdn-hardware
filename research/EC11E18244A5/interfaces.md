# EC11E18244A5 — interfaces

Three active-low digital lines to the P4. No bus, no addresses, no sequencing.

## Bus

| Property | Value | Source |
|----------|-------|--------|
| Interface | quadrature A/B plus one push switch, plain GPIO | `pages/page-07.md` |
| Address | n/a | — |
| Max clock | none; edge spacing is set by the hand (see Timing) | — |
| Logic levels (VIH / VIL) | TBD (P4 pin spec not extracted) | — |
| Internal pull-ups? | none in the part; 4.7 kΩ board pull-ups on the shield | `passives-required.md` |

GPIO numbers are not assigned (`q-gpio-margin`). Pin map: `research/ESP32-P4-Module-DEV-KIT/pins.md`. Pick pins that are not boot-strapping pins (that file flags GPIO 36 as strapping-class). A pull-up that the satellite can pull low while the board boots would change the boot mode.

## Power sequencing

None. The lines are passive contacts and idle high through the pull-ups as soon as V3V3 is up.

## Timing

| Parameter | Min | Typ | Max | Source |
|-----------|-----|-----|-----|--------|
| A/B contact chatter | | | 3 ms | `pages/page-07.md` (R = 5 kΩ, 360°/s) |
| A/B contact bounce | | | 2 ms | same |
| Push switch bounce | TBD | TBD | TBD | not in the extracted pages |
| Edges per turn (A + B) | | 36 | | 9 pulses × 4 edges, `tables/page-01-product-linelength-of.yaml` |
| Edges per detent | | 2 | | 36 edges ÷ 18 detents |

Derived edge spacing: at 1 turn/s (the 360°/s test speed) an edge arrives every 1 s / 36 = 27.8 ms; at 5 turns/s every 5.6 ms. A fixed time debounce of 5 ms would start swallowing real edges at fast spins.

## Interrupts and status pins

| Pin | Direction | Idle state | Needs pull-up? | Consumer |
|-----|-----------|-----------|----------------|----------|
| ENC_A | in | high | yes, on the shield | quadrature decoder |
| ENC_B | in | high | yes | quadrature decoder |
| ENC_SW | in | high | yes | push handler |

## Firmware notes

- Use both-edge interrupts or a fast poll (≤ 1 ms) on A and B, with a Gray-code state table that rejects invalid transitions. That handles chatter without a time debounce.
- Emit one UI step per 2 table counts. The detent rest state for B is unspecified on this type, so accumulate counts and resynchronise rather than assuming "00 at rest".
- Push switch: time-debounce in firmware and tune by measurement; there is no datasheet figure.
- Idle high on all three lines also means "cable unplugged" looks the same as "nothing pressed". That is intended.
