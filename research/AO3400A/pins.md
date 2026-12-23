# AO3400A — pins

Source: `datasheets/extracted/AO3400A/tables/page-01-table-1.yaml` (only the labels G, D, S survived; no pin numbers). Three pins.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| — | G (gate) | digital in | Switch control | 100 Ω series, 10 kΩ pulldown | **Must not float** |
| — | D (drain) | power | Connects to the fan return | flyback Schottky, fan | — |
| — | S (source) | power | Connects to GND | — | — |

Pin numbers: **TBD**, see the open item in `overview.md`. Draw from the symbol's pin names.

## Groups

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| G | Low while the host GPIO is high-Z or in reset | 10 kΩ pulldown | Floating gate → fan may run at boot, may buzz or run half-on |

### Power path

Fan current flows V5V → fan → drain → source → GND. At the planned 0.25 A per fan the MOSFET dissipates 0.25² × 0.048 = 3 mW, so no heat issue. VDS max 30 V and ID 5.7 A give a large margin against a 5 V rail.

## Application circuit decoded

From `blocks/cooling.yaml` (no datasheet figure):

| Component | Pin | Why |
|-----------|-----|-----|
| 100 Ω series (`R_GATE`, one for the fan pair; also per noodle channel) | G | Limits GPIO peak charge current, damps ringing against Ciss 630 pF |
| 10 kΩ pulldown (`R_PD`) | G | Fan off at reset / while the pin floats |
| Schottky flyback (`D_FLY`, ≥ 1 A, one across both fans in parallel) | D to V5V (across the fan pair) | A fan winding is inductive: turn-off drives the drain above 5 V. The diode clamps it so the drain does not exceed the 30 V rating, and keeps current circulating |

## Path to the next IC

- **In:** one `FAN_PWM` (GPIO39, VO4 domain, since 2026-12-20: both fans share one FET and one signal). The three noodle gates take `NOODLE_PWM1/2/3` (GPIO40/41/42) on the noodles board (12 V rail, ≈ 0.10 A each); AO3400A stays the fan FET. Firmware must set LDO4 to 3.3 V before PWM starts. Pin map: `research/ESP32-P4-Module/pins.md`.
- **Out:** the fan return wire, hard-wired to the shield. No tach.
- **Power:** the fan's positive wire is on the V5V star after the PPTC, so a tripped PPTC stops the fans.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
