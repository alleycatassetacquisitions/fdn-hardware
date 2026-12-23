# AO3400A — overview

- **Role in this design:** `cooling` ×1 — low-side PWM switch for the fan pair on one signal (`Q_FAN`; was `Q_FAN1`/`Q_FAN2` before 2026-12-20); plus the three noodle channels
- **Package:** SOT-23 (3 pins)
- **Datasheet:** `datasheets/AO3400A.pdf` → `datasheets/extracted/AO3400A/`
- **Locked in:** `design-log/ic-selection.md` 2026-11-24

## What it does

An N-channel logic-level MOSFET. The source goes to ground, the drain goes to the fan's return wire, and the fan's other wire goes to V5V. A 3.3 V GPIO on the gate turns the fan on, and PWM on the gate sets its speed. A pulldown on the gate keeps the fan off while the host is in reset, and a flyback diode across the fan clamps the inductive kick at turn-off.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VDS max | 30 V | `tables/page-01-table-1.yaml` |
| VGS max | ±12 V | same |
| ID continuous | 5.7 A (25 °C), 4.7 A (70 °C) | same |
| ID pulsed | 30 A | same |
| PD | 1.4 W (25 °C) | same |
| VGS(th) | 0.65 / 1.05 / 1.45 V (min/typ/max) at 250 µA | `tables/page-02-electrical-characteristics…yaml` |
| RDS(on) | < 26.5 mΩ at 10 V; < 32 mΩ at 4.5 V; < 48 mΩ at 2.5 V (max) | `tables/page-01-table-1.yaml` |
| Ciss / Coss / Crss | 630 / 75 / 50 pF | page-02 electrical |
| Gate resistance | 1.5 / 3 / 4.5 Ω | same |
| Qg (4.5 V) | 6 / 7 nC | same |
| Body diode | 0.7 V typ, 1 V max at 1 A; 2 A continuous | same |
| Leakage IDSS | ≤ 1 µA at 30 V | same |
| Junction temp | −55 to 150 °C | `tables/page-01-table-1.yaml` |

## Where it sits

```text
V5V ──> fan (+) … fan (−) ──> drain  AO3400A  source ──> GND
                              gate <── 100 Ω <── FAN_PWM (3.3 V GPIO)
                              gate ──10 kΩ── GND
Schottky across the fan: anode at drain, cathode at V5V
```

- **Rails in:** V5V (fan supply), 3.3 V GPIO signal on the gate
- **Rails out:** none
- **Control signals:** `FAN_PWM` (GPIO39); fan current plan 0.5 A total on the one FET (`blocks/central.cooling.yaml`)

## Reference design

- **Figure:** none; this is a discrete MOSFET. The circuit follows `blocks/cooling.yaml`.
- **Deviations:** none.

## Open items

- [ ] **Pin numbering of the SOT-23.** The extracted pinout figure is text-only (`D G S` labels without numbers). Use the pin names of the `global:AO3400A` symbol and check the symbol against the footprint pads before sending to layout.
- [ ] **RDS(on) at VGS = 3.3 V is not specified.** It lies between the 2.5 V row (48 mΩ max) and the 4.5 V row (32 mΩ max). Treat 48 mΩ as the bound.
- [ ] **Fan type and PWM frequency.** `q-fan-mpn` is open. A brushless fan with built-in electronics may need a slow PWM (tens of Hz up to ~1 kHz) or may misbehave with low-side PWM. Check the fan datasheet before firmware picks a frequency.
