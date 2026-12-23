# TMP102AIDRLR — pins

Source: `datasheets/extracted/TMP102AIDRLR/tables/page-03-pin-functions.yaml`. Six pins, so every pin gets a row.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | SCL | digital in (open drain bus) | I²C clock | bus pull-up (shield side) | — |
| 2 | GND | ground | Ground | — | — |
| 3 | ALERT | open drain out | Over-temperature alert | pull-up if used | **Unused here.** Leave open |
| 4 | ADD0 | digital in | Address select | tie to GND (or V+, SDA, SCL) | **Must not float.** GND → 0x48 |
| 5 | V+ | power in | 1.4–3.6 V supply | 100 nF bypass | — |
| 6 | SDA | open drain bidirectional | I²C data | bus pull-up (shield side) | — |

## Groups

### Power pins

V+ (5) from V3V3, GND (2). 100 nF directly across pins 5 and 2. The datasheet asks for "0.01 µF typical" (§8.2.1) and allows more for a noisy supply; a longer cable adds noise, so 100 nF is the better pick. Optional RC (R ≤ 5 kΩ in series, C ≥ 10 nF) is allowed to keep the sensor's switching noise off the supply (Figure 15), but is not needed.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| ADD0 (4) | GND | direct tie | Floating → the address is undefined (pin samples as an input). V+ gives 0x49, SDA 0x4A, SCL 0x4B |

Address plan: 0x48 does not collide with the host ES8311 (0x18) or the UV sensor LTR-390UV (0x53) (`design-log/architecture.md`).

### I²C pins

SDA and SCL are open drain, so each needs a pull-up to V3V3. Datasheet: 5 kΩ typical, any value as long as the sink current stays ≤ 3 mA on the pin. The pins are rated to 3.6 V, so they may only be pulled up to a supply ≥ V+ and ≤ 3.6 V: V3V3 is fine.

## Application circuit decoded

Figure 14 (`images/TMP102AIDRLR.pdf-0020-08.png`):

| Component in figure | Pin | Why |
|---------------------|-----|-----|
| 5 kΩ pull-up | SCL (1) | Open-drain clock needs a pull-up |
| 5 kΩ pull-up | SDA (6) | Open-drain data needs a pull-up |
| 5 kΩ pull-up | ALERT (3) | Open-drain alert needs a pull-up if it is read. We do not use it |
| 0.01 µF | V+ (5) | Supply bypass |
| ADD0 to GND | ADD0 (4) | Selects 0x48 |

## Path to the next IC

- **I²C (SDA, SCL):** the 4-pin JST (`S4B-PH-K-S`, `J_AMBIENT`) carries V3V3, GND, SDA, SCL. SDA/SCL come from host 40-pin GPIO7 / GPIO8, which are shared with the host DSI/CSI path and the ES8311 codec (`constraints.md`). The UV sensor connector shares the same two nets.
- **Pull-ups and series R:** one set of pull-ups per bus, on the shield (`design.yaml` uv-sensor-io). ~100 Ω in series on SDA/SCL plus ESD at the connector, since the cable leaves the board.
- **ALERT:** not on the connector. Nothing receives it.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
