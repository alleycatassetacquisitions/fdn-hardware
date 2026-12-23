# Schematic review — 2026-12-22 pass 2 (ambient-temp)

- **Scope:** board ambient-temp. Dump generatedAt 2026-12-22T08:44:05Z, after the user's save (temperature_sensor.kicad_sch mtime 02:43 local).

## Fixed since pass 1
C62 now has pin 1 on V3V3 (with J_AMB_IN.1 and U_AMB_TEMP.5) and pin 2 on GND. I2C_SCL has only J_AMB_IN.4 and U_AMB_TEMP.1.

## ERC (ambient-temp sheet)
- error ×4 hier_label_mismatch (V3V3, GND, I2C_SDA, I2C_SCL): deferred, root sheet pins and wiring to central J_AMBIENT.
- warnings (pin_to_pin, lib_symbol_mismatch, footprint_link_issues): waived.
- No power_pin_not_driven or unconnected-pin findings.

## Intent diff / values / BOM
All ok: J_AMB_IN pins 1 V3V3, 2 GND, 3 SDA, 4 SCL; ADD0 on GND (0x48); ALERT no-connect; C62 100n across V+ and GND, matches passives-required.md. No never-selected / not-locked / not-drawn rows for ambient-temp.

## Interconnects
ic-ambient: J_AMB_IN is correct; central J_AMBIENT is not drawn yet, so the check cannot complete (tracked under central).

## Verdict
ambient-temp: **pass** for this board's own drawing. Remaining: root-sheet pins and wiring to central J_AMBIENT.
