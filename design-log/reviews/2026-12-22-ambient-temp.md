# Schematic review — 2026-12-22 (ambient-temp)

- **Scope:** board ambient-temp, layout kikit (sheet `temperature_sensor.kicad_sch`, instance `/ambient-temp/`). Dump generatedAt 2026-12-22T08:42:07Z, newer than every .kicad_sch (mtime 02:41 local).

## ERC (ambient-temp sheet)
| Severity | Rule | Ref | Verdict |
|----------|------|-----|---------|
| error ×4 | hier_label_mismatch (V3V3, GND, I2C_SDA, I2C_SCL) | root sheet symbol has no pins | deferred: add sheet pins and join to central J_AMBIENT when central is drawn |
| warning | pin_to_pin, lib_symbol_mismatch, footprint_link_issues | J_AMB_IN, U_AMB_TEMP, #PWR, #FLG | waived (unspecified pin types, library config) |

No power_pin_not_driven or unconnected-pin findings on this sheet.

## Intent diff
| Item | Expected | As-built | Verdict |
|------|----------|----------|---------|
| J_AMB_IN | 1 V3V3, 2 GND, 3 SDA, 4 SCL | matches | ok |
| U_AMB_TEMP ADD0 (4) | GND (0x48) | GND | ok |
| U_AMB_TEMP V+ (5) | V3V3 + 100 nF to GND | V3V3, **no bypass cap on the node** | **blocker** |
| U_AMB_TEMP SCL/SDA | I2C_SCL / I2C_SDA | ok | ok |
| ALERT (3) | open / NC | no_connect, no ERC finding | ok |
| C62 | 100 nF, V+(5)–GND | value 100n, but pin 1 is on **I2C_SCL**, pin 2 on GND | **blocker** |
| Pull-ups / series R / ESD | on central, not here | none here | ok |

C62 is across SCL to GND. This loads the clock line with 100 nF (about 0.5 µs with 4.7 kΩ, beyond the 300 ns rise-time limit at 400 kHz) and leaves V+ unbypassed.

## BOM coverage
No rows for ambient-temp: J_AMB_IN (C157926) and U_AMB_TEMP (C99269) match locked entries. C62 has an empty footprint (assign at passive finalize or in KiCad).

## Interconnects
ic-ambient: J_AMB_IN found with the right pins; central J_AMBIENT is not drawn yet, so the pin check cannot complete (tracked under central).

## Verdict
ambient-temp: **blocked** — C62 must move from I2C_SCL to V3V3 (pin 1 → V3V3). Everything else passes.
