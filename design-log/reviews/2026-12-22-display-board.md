# Schematic review — 2026-12-22 (display-board)

- **Schematic:** fdn-core-hardware.kicad_sch + display_controller.kicad_sch, saved 2026-12-22 03:59
- **Context dump:** design-context/manifest.yaml generatedAt 2026-12-22T09:59:47Z
- **Scope:** board display-board (ERC covers the whole project; intent diff and verdict are display-board only)
- **Layout:** kikit

## ERC (whole project: 599 violations; ERC report: design-context/erc.rpt)

Display-board sheet, 68 items: 9 errors, 59 warnings (mostly pin_to_pin / lib_symbol_mismatch / footprint_link_issues, same classes as other boards).

| Severity | Rule | Ref / net | Verdict |
|----------|------|-----------|---------|
| error | power_pin_not_driven | #PWR050 (GND_LOCAL) | fix: add PWR_FLAG on display-board GND (check V5V and V3V3 too) |
| error | pin_not_connected | J_DSP_DSI.16, .17 | fix: shield/mount pads; no-connect flag, or GND |
| error | pin_not_connected | SW1.6–11 | decide with q-enc-shaft: GND (recommended, ESD on metal shaft) or no-connect flags |
| warning | lib_symbol_mismatch | GND_LOCAL (#PWR050, #PWR052) | expected: local power symbol differs from the library copy |
| warning | pin_to_pin / footprint_link / isolated_pin_label | various | not blocking; isolated labels I2C_SCL / I2C_SDA are the translator stubs (expected until the translator exists) |

## Intent diff

| Expected (source) | As-built | Verdict |
|-------------------|----------|---------|
| J_DSP_PWR 1 V5V, 2 V3V3, 3/4 GND (ic-display-power) | matches | ok |
| J_DSP_CTRL 1–5 ENC_A, ENC_B, ENC_SW, BTN1, BTN2; 6 V3V3; 7 GND | matches | ok |
| J_DSP_DSI 15 pins per ic-dsi | all nets match | ok |
| U11 EN tied to V3V3, NC pin 4 open, 1 µF in / 1 µF out (AP2112K pack) | matches | ok |
| U9 VCC ×7 on V1V8, GND ×8, ADDR to GND, REFCLK 10k to GND, VCORE 1 µF + 100 nF, 20 NC + RSVD + IRQ + DA2/DA3 open | matches | ok |
| U9 EN: Q5 drain + 220 nF; Q5 gate R51 100k pulldown, source GND | EN cap is 200n | blocker until explained (see audit) |
| U9 DSI pairs P to P on H3/J3, H4/J4, H5/J5 | matches | ok |
| I2C 3V3 side to translator, 1V8 side pull-ups to V1V8 | translator not drawn: I2C_SCL/SDA only on J_DSP_DSI; pull-ups to V1V8 present | deferred (translator not chosen) |
| LVDS pairs to 40-pin panel connector | stubs on U9 only | deferred (q-panel-datasheet) |
| BL_PWM to backlight driver | J_DSP_DSI.15 only | deferred (no backlight driver chosen) |
| V5V consumer | decoupling only | deferred with the backlight driver |
| 7× 100 nF + 2× 10 nF + 10 µF on V1V8; 10 µF + 100 nF on V5V and V3V3 | C72–C78, C79–C80, C81; C63–C64; C65–C66 | ok |

## Passive value audit

| Ref | Value | Critical? | Verdict |
|-----|-------|-----------|---------|
| R53 | `4,7k` (comma) | rail critical, value no | blocker: invalid value, use 4.7k |
| C71 | 200n | yes (EN delay) | blocker until explained: pack says 220 nF (about 53 ms); 200 nF gives about 48 ms and still passes the datasheet's "about 200 nF". Either set 220n or log the deviation |
| all other passives | match passives-required.md | | ok |

## Interconnects (multi-board)

| Interconnect | Verdict |
|--------------|---------|
| ic-dsi (15 pins) | warning per pin: names match, not joined at the root sheet |
| ic-screen, ic-display-power | central end (J_SCREEN, J_DISP) not drawn: blocker for the pair; display-board ends correct |
| Board-sheet power symbols | nets are sheet-scoped (/display-board/GND, V3V3, V5V), no cross-board net from this board: ok |

## BOM coverage

| Finding | Verdict |
|---------|---------|
| board-mismatch Q5 AO3400A on display-board | warning: add display-board to bom-targets boards for AO3400A |
| never-selected / not-locked on display-board | none |
| not yet chosen: 40-pin LVDS connector, backlight driver, 1.8 V/3.3 V I2C translator | deferred, tracked in q-panel-datasheet / q-bridge-i2c |

## Gate

- [ ] Blocking open questions resolved or deferred: deferred (panel datasheet, translator, backlight)
- [x] ICs match bom-targets
- [x] dump-design-context run on saved schematic
- [x] ERC run
- [ ] ERC errors fixed or waived: display-board has 9 open
- [x] bom-coverage run: no never-selected or not-locked on this board
- [ ] Every passive has a value: R53 invalid
- [ ] Critical passives match research: C71
- [ ] Interconnects: root wiring and central connectors missing

**Verdict:** display-board: blocked: R53 value, C71 vs 220n, PWR_FLAG, J_DSP_DSI.16/17, SW1.6–11, root wiring, deferred parts
**Overall:** blocked
