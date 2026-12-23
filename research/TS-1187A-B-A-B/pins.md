# TS-1187A-B-A-B — pins

Source: `datasheets/TS-1187A-B-A-B.pdf` (one drawing; extracted pages and tables are empty). Symbol `global:TS-1187A-B-A-B` names pins A, B, C, D and numbers them 1, 2, 3, 4 (A=1, B=2, C=3, D=4).

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | A | passive | Terminal pair 1, joined to B inside the part | wire to `BTNx` at the JST (either of A/B) | MCU side must not float |
| 2 | B | passive | Joined to A | same net as A | same |
| 3 | C | passive | Terminal pair 2, joined to D inside the part | wire to GND | none |
| 4 | D | passive | Joined to C | same net as C | none |

The drawing's schematic shows a line joining A to B and another joining C to D, with the switch contact between them. Pressing connects pair AB to pair CD.

## Groups

### Paired terminals (A–B, C–D)

A and B are the same node; C and D are the same node. Wire **one side of each pair, or both**, as the footprint allows; connecting both pads of a pair adds mechanical strength and costs nothing. Use one pair for the signal and the other for GND. Do not connect AB to CD in the schematic: that would short the switch.

Note: the symbol draws four independent pins, so KiCad does not know A–B and C–D are joined inside the part. An unconnected pin of a pair may show up in ERC as unconnected; put a no-connect flag on it, or wire both pads of the pair.

## Application circuit decoded

None in the datasheet. The single-contact schematic on the drawing is the only reference.

| Component in the figure | Pin | Why |
|-------------------------|-----|-----|
| Contact between A–B and C–D | A, B, C, D | Closes when the cap is pressed (travel 0.25 mm) |

## Path to the next block

- Per button: one pair → JST pin (BTN1 or BTN2); other pair → GND (the single GND pin on the 7-pin JST).
- On the shield: JST pin → 100 Ω series → node with 4.7 kΩ pull-up to V3V3 → GPIO. See `research/EC11E18244A5/passives-required.md` for the per-line network.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
