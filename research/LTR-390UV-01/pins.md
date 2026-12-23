# LTR-390UV-01 — pins

Source: I/O pin table, `pages/page-04.md`; pin numbering and land pattern, `images/LTR-390UV-01.pdf-0002-03.png`. Six pins, so every pin gets a row. The part carries a "Preliminary" watermark; confirm the pin 1 orientation against the footprint `global:SENSOR-SMD_LTR-390UV-01` before layout.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | VDD | power in | 1.7–3.6 V supply | 0.1 µF + 4.7 µF bypass | — |
| 2 | NC | — | No connection | none | **Leave unconnected.** Do not tie to GND or VDD |
| 3 | GND | ground | Ground | — | — |
| 4 | SCL | digital in (open drain bus) | I²C clock | bus pull-up (shield side), optional 10 pF | — |
| 5 | INT | open drain out | Light-sensor interrupt | pull-up only if used | **Unused here.** Leave open. Power-up INT is disabled (INT_CFG bit 2 = 0, `tables/page-21-table-2.yaml`) |
| 6 | SDA | open drain bidirectional | I²C data | bus pull-up (shield side), optional 10 pF | — |

## Groups

### Power pins

VDD (1) from V3V3, GND (3). The application table gives C1 = 0.1 µF and C2 = 4.7 µF in parallel across VDD and GND (`pages/page-04.md`). Place both at the pins. VDD must stay below 3.6 V in operation and 4.0 V absolute. A mistaken 5 V connection to this satellite would destroy the part (the 4-pin JST carries V3V3 only, by design).

### Control / strapping pins

None. The address is fixed at 0x53 (no address pin, `tables/page-11-…0x53….yaml`). Nothing on this chip needs a strap, and no pin needs to be tied to set a mode. Mode is set only through registers after power-up.

### I²C pins

SCL and SDA are open drain, so each needs a pull-up to V3V3. The datasheet's range is 1–10 kΩ, chosen by bus capacitance (`pages/page-04.md`, note 1). The pins tolerate 4.0 V absolute, so V3V3 is a safe pull-up supply. Only one set of pull-ups per bus: on the shield, not on this board.

### INT

Open-drain output that asserts on the ALS or UVS threshold or variance condition (`pages/page-26.md`). It is deferred (`q-uv-location`), so it is not on the 4-pin connector. INT is an output, so leaving it open is harmless: no input is floating. That conclusion is an inference; the datasheet does not discuss an unused INT. If INT is added later it needs a pull-up to V3V3 (datasheet Rp3, 1–10 kΩ) and a fifth connector pin, which means a 5P JST. Not planned.

## Application circuit decoded

Section 3 figure (`images/LTR-390UV-01.pdf-0004-03.png`, page 4):

| Component in figure | Pin | Why |
|---------------------|-----|-----|
| C1 0.1 µF | VDD (1) | High-frequency supply bypass |
| C2 4.7 µF | VDD (1) | Bulk bypass for the ADC and oscillator current steps |
| NC | NC (2) | Not connected, no external part |
| Rp1 1–10 kΩ | SDA (6) | Open-drain data pull-up |
| Rp2 1–10 kΩ | SCL (4) | Open-drain clock pull-up |
| Rp3 1–10 kΩ | INT (5) | Open-drain interrupt pull-up. Not used here |
| 10 pF to GND (table note) | SCL, SDA, INT | Optional noise filter, noisy environments only |

## Path to the next IC

- **I²C (SDA, SCL):** the 4-pin JST carries V3V3, GND, SDA, SCL to the shield, which joins them to host GPIO7 / GPIO8. The TMP102 (0x48) and the host ES8311 (0x18) share these nets. 0x53 collides with neither (`design-log/architecture.md`).
- **Pull-ups and series R:** one set of pull-ups on the shield (`q-i2c-pullups`). About 100 Ω in series on SDA/SCL plus ESD at the connector, since the cable leaves the board (`q-protection-scope`).
- **INT:** not routed. Nothing receives it.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
