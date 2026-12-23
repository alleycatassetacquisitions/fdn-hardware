# EC11E18244A5 — pins

Source: `datasheets/extracted/EC11E18244A5/pages/page-03.md` (PC-board hole pattern, terminal letters A C B and D E), `images/EC11E18244A5.pdf-0007-12.png` (circuit diagram), and the symbol `global:EC11E18244A5` (pins A, B, C, D, E, 6, 7).

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| A | Phase A | passive (contact to C) | Closes to C in quadrature with B | wire to `ENC_A` at the JST; 100 Ω series + 4.7 kΩ pull-up on the shield | MCU side must not float |
| B | Phase B | passive (contact to C) | Closes to C in quadrature with A | wire to `ENC_B`; same shield parts | same |
| C | Common | passive | Common of A and B | to GND | must be at GND, otherwise A and B never pull low |
| D | Switch terminal | passive | One side of the push switch | wire to `ENC_SW`; shield parts as above | MCU side must not float |
| E | Switch terminal | passive | Other side of the push switch | to GND | the switch is isolated from C, so E needs its own GND connection |
| 6, 7 | Mounting tabs | mechanical | Mounting terminals (dummy), `page-03.md` | optional GND | user choice |

D and E are interchangeable (a plain SPST). Which one goes to GND is arbitrary.

## Groups

### Quadrature outputs (A, B)

Both behave identically: open at idle, short to C when the contact is made. With C at GND and a pull-up on the far end, each reads high when open and low when closed.

Behaviour for the 18-detent, 9-pulse type (`pages/page-07.md`, "Output Wave"):

- 9 pulses per turn means 36 A+B edges per turn.
- 18 detents per turn means 2 edges per detent.
- The datasheet says the detent stability position **cannot be specified for the B signal** on the 18-detent type. The idle (A, B) state at a detent is therefore not fixed; do not assume the detent rests at 00 or 11.
- Firmware consequence: decode all four states with a Gray-code table and emit one step per 2 counts. See `interfaces.md`.

### Push switch (D, E)

A separate SPST contact, closed when the knob is pressed (0.5 mm travel). Rated 0.1 A at 5 V DC and **500 µA minimum** at 5 V DC (`tables/page-10-…2-second2-ec11e-ec111-series.yaml`). The pull-up current must stay above that minimum, which sets the pull-up value (`passives-required.md`).

### Mounting tabs (6, 7)

They anchor the part to the satellite board. The drawing labels them mounting terminals and does not say whether they are bonded to the frame or shaft. Tie them to GND only if the footprint has plated holes and the user wants that; otherwise leave them unconnected. Not a design requirement.

## Application circuit decoded

The datasheet has no application circuit. The sliding-noise test circuit (`images/EC11E18244A5.pdf-0007-09.png`) is the reference.

| Component in the figure | Pin | Why |
|-------------------------|-----|-----|
| 5 V supply through R = 5 kΩ (one per output) | A and B | Pull-up: a defined high when the contact is open, a measurable low when closed |
| Return to ground | C | Common terminal |

This design repeats that structure with the pull-ups on the shield at 3.3 V.

## Path to the next block

- The satellite exposes the encoder on one 7-pin JST: ENC_A, ENC_B, ENC_SW, BTN1, BTN2, V3V3, GND (`blocks/screen-control-io.yaml`).
- Encoder C and E, and the common side of both buttons, return on the single GND pin. With about 0.7 mA per active line that is fine.
- V3V3 on the connector is spare: nothing on the satellite uses it because the pull-ups are on the shield.
- On the shield: JST pin → 100 Ω series → node with 4.7 kΩ pull-up to V3V3 → GPIO. GPIO numbers are not assigned yet (`q-gpio-margin`).

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
