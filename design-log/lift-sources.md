# Schematic lift sources (2026-12-20)

Circuits to reuse instead of designing from scratch. The user draws the schematics; this lists where to copy from. Nothing here edits a `.kicad_sch`.

## Source 1: ESP32-P4-Module-DEV-KIT schematic

`datasheets/ESP32-P4-Module-DEV-KIT-Schematic.pdf` (one sheet, 3 pages; page 1 is the schematic, pages 2 and 3 are board layout). The user supplied the same file again on 2026-12-20. Plan: lift circuits from it onto the **central** board, since the module has none of them.

| Dev-kit section | Lift to | Notes |
|-----------------|---------|-------|
| ESP32-P4 (module symbol and its decoupling at the module pads) | `central.module` | Pad map in `research/ESP32-P4-Module/pins.md`. Module power: `power.md` |
| BOOT / RESET | `central.mcu-support` | BOOT on GPIO35 + pull-up on GPIO36, EN reset with RC (datasheet: CHIP_PU must never float) |
| USB (Type-C, ESD) | `central.mcu-support` | Data only; ESD part is the PDN's USBLC6-2SC6; CC resistors; no VBUS onto a rail |
| C6_UART header (IO9, GND, RXD, TXD) | `central.mcu-support` | C6 flashing pads |
| Ethernet (IP101GRI, 25 MHz crystal, RJ45 magnetics, ESD) | `central.ethernet` | RMII pin map already read from the 7× zoom render. Dev kit has a PoE magjack; ours is no-PoE |
| DSI connector | `central.display-dsi` | FPC 15-pin 1.0 mm (`q-dsi-connector`) |
| ANT | none | Module's own IPEX connector (-U variant) |

**Not lifted:** the 5 V buck (our 12 V input needs different stages), CH343 USB-UART (native USB Serial/JTAG replaces it), codec/PA/speaker/mic, microSD, CSI, the 40-pin interface header (the shield it fed is gone), PoE.

**Open:** the dev kit has an RTC battery section. We keep VBAT on V3V3 (no RTC battery) unless you want timekeeping across power loss: say so and a coin cell + diode block joins `central.power-3v3` (`q-rtc-battery`, new).

## Source 2: PDN projects

- `~/Development/alleycat/hardware/pdn-interface-hardware/` (freshly cloned): IS31FL3236A LED drivers U5/U7 (AD, SDB, REXT, decoupling, no I²C pull-ups), SRV05-4-P-T7 jack ESD (TV2/TV3), 470 Ω jack series resistors, LED parts NH-Z1921RGBA-SG and FM-3510RGBA-SG, 5-pole jack symbols J1/J2. Its `bom-targets.yaml` has locked LCSC numbers for the 0402 resistor and capacitor groups.
- `~/Development/alleycat/hardware/pdn-core-hardware/`: USB-C receptacle TYPEC-304-ACP16, USBLC6-2SC6, JK-MSMD500L-6 PPTC, PH-2AW, LBAT54HT1G. Full table in `ic-selection.md` ("Shared parts with PDN").
- Rule (project memory): where a need matches a PDN part, use that exact MPN/LCSC.
- Caution: the PDN `bom-targets.yaml` has `library.path: /home/cyonic/...`, a path on another machine, so parts must be fetched here with `fetch-part`, not copied from a library.

## How to use this in the session flow

1. `/component-select` IC mode: lock LCSC numbers for the 7 pending parts, preferring PDN parts.
2. `/datasheet-research`: IP101GRI and the module rails, from the dev-kit pages already extracted.
3. You draw each block, copying the dev-kit or PDN circuit; `/schematic-review` checks against `design.yaml`.
