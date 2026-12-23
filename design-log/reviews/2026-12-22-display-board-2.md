# Schematic review — 2026-12-22 (display-board, second pass)

- **Schematic:** saved 2026-12-22 04:04:35
- **Context dump:** generatedAt 2026-12-22T10:04Z
- **Scope:** board display-board (ERC whole project, 599 violations; design-context/erc.rpt)
- **Layout:** kikit

## ERC (display-board errors: 3, was 9)

| Severity | Rule | Ref / net | Verdict |
|----------|------|-----------|---------|
| error | power_pin_not_driven | #PWR050 (GND_LOCAL) | still open: add PWR_FLAG on display-board GND |
| error | pin_not_connected | SW1.10, SW1.11 | still open: tabs 6–9 now on GND, 10 and 11 not; tie to GND too (or no-connect flags) |

## Resolved since the first pass

| Item | Result |
|------|--------|
| R53 | now 4.7k: ok |
| C71 | now 220n, matches passives-required.md: ok |
| J_DSP_DSI.16, .17 | tied to GND: ok (shield pads) |
| SW1.6–9 | tied to GND (answers q-enc-shaft for the tabs; complete with 10, 11) |

## Unchanged

- Intent diff, connectors, U9/U11 pins and decoupling: ok as in the first pass.
- Deferred: LVDS panel connector, backlight driver, I2C translator (V5V consumer, BL_PWM, I2C_SCL/SDA, LVDS stubs).
- BOM coverage: board-mismatch Q5 AO3400A (bom-targets boards: central, noodles) still a warning.
- Interconnects: ic-dsi names match but are not joined at the root; central J_SCREEN and J_DISP not drawn.

**Verdict:** display-board: blocked: PWR_FLAG on GND, SW1.10/11, root wiring and central ends, deferred parts
**Overall:** blocked
