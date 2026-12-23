# PCB / schematic constraints — fdn-core-hardware

Rules for every board in this project. Agents read this file before advising, reviewing, or selecting parts.

Imported 2026-12-18 from fdn-v2-hardware (`~/Development/alleycat/fdn-v2-hardware/constraints.md`). PoE-era rules and the POE-ETH host pin map were dropped as superseded. Board-specific rules carry a `[board-id]` tag. Anything marked *(carried over)* is the last state of the old project and stands until `/design-consultant` changes it.

## Project and boards

- Multi-board project, `layout: kikit` (one KiCad project, one hierarchical sheet per board, every outline in one `.kicad_pcb`; split with `kikit-separate`). Confirmed 2026-12-19.
- Boards (see `design.yaml`): **central** (main, with the ESP32-P4-Module), **power-jack**, **pdn-interface ×2**, **jack-breakout ×2**, **fin-leds**, **noodles** (3 channels), **uv-sensor**, **ambient-temp**, **display-board** (MIPI→LVDS + screen controls). Off-board: fans ×2, the three LED noodles and the display panel.
- **KiKit label rules:** on board sheets use local labels only, with no global labels and no global power symbols, so each board keeps its own nets. Bring each interconnect connector's pins out as hierarchical pins and join the two ends on the root sheet. For the second PDN port (`ic-pdn-2`, `wiredAtRoot: false`) the nets are checked by name.
- A board drawn once and built several times (pdn-interface, jack-breakout) is one sheet; order quantity is `boards[].qty`.
- Default 2-layer. Mounting holes ≥ 3.2 mm drill unless specified.

## Module and central board [central]

- The central board carries the Waveshare **ESP32-P4-Module-32MB-U** (castellated, 88 pads, 1 mm pitch, 25 × 25 mm, 3.3 V only) soldered on. It replaces the ESP32-P4-Module-DEV-KIT and the stack-on shield (2026-12-20). Agents never edit the module.
- **Pin map and GPIO assignment: `research/ESP32-P4-Module/pins.md`.** Module power: `research/ESP32-P4-Module/power.md`. Footprint: Waveshare's land-pattern zip, fetched at `/component-select`.
- The module has **no** 3.3 V regulator, USB connector, USB-UART, Ethernet PHY, boot/reset buttons or DSI/CSI connectors. The central board supplies them: 12→3.3 V buck, USB-C (data only, GPIO24/25) with USBLC6-2SC6 ESD, EN and BOOT buttons, C6 download pads, IP101GRI + RJ45, DSI FPC.
- GPIO rules: never 0/1 (32.768 kHz crystal on the module), 6 and 54 (tied to the C6 on the module, q-c6-tie), 24/25 (USB), the RMII pins, 35/36 (BOOT strap), 37/38 (UART0 console). 7–11 are SPI2 (the NFC bus, below) and 12/13 are the shared I²C bus with the only pull-ups, on this board (the module and the dev-kit codec are gone: `q-i2c-pullups` closed).
- **GPIO39–48 are in the ESP_LDO_VO4 domain (1.8 V until firmware raises it):** outputs only, pull-down at the load, no pull-up to 3.3 V. Encoders, buttons, UARTs and the jack GPIOs stay on the clean pins (`q-vo4-domain`).
- **NFC over SPI (2026-12-20):** both MFRC522B share SPI_SCK/MOSI/MISO (module GPIO9/8/10, SPI2 IO MUX) with one NFC_CS per port (GPIO7 and 11). ≤ 5 MHz, 100 Ω series on SCK/MOSI/CS at the central connector and on MISO at each satellite (MISO must be high-Z while CS is high: `q-nfc-spi`). No IRQ or reset line crosses the cable: firmware polls, reset is an RC at the reader. Keep SPI wires paired with the GND on cable pin 8.
- Jack GPIOs: each PDN port has 2 (JACK_GPIO1/2), all four wired to module GPIOs (function undecided, `q-link-protocol`). `q-gpio-margin` is closed: Ethernet took ten pins and the budget still fits (`pins.md`).
- Ethernet: IP101GRI over RMII as on the dev kit, no PoE magjack. TXD1 shares GPIO35 with the BOOT strap and button: do not drive the PHY TXD1 during reset.
- Antenna: module's IPEX connector + an external 2.4 GHz antenna away from the NFC loops and metal (`q-antenna-part`). No RF layout on the central board.
- Outline: size and mounting from the enclosure (`q-central-outline`); RJ45 and USB-C at one edge, the module away from the buck inductors and the 12 V copper.

## Power

- **12 V is the only system input** (user, 2026-12-20; back to 12 V after a short 24 V episode). Brick: regulated 12 V, never above 13.2 V (SMBJ15A standoff 15 V), ≥ 2.5 A (30 W). Max-capacity peak ≈ 19 W / 1.6 A (1.85 A if the LED cap fails). The three 600 mm 12 V noodles run straight from V12V_OUT; there is no noodle converter.
- [power-jack] Barrel jack + keyed 2-pin output only. **No protection on this board.** Jack, copper and connector rated ≥ 3 A (`q-barrel-spec`).
- [central] Order at the cable entry, next to J1: **J1 → Q1 reverse-polarity P-FET (AO4407A) → D1 TVS (SMBJ15A) → F1 → bulk → V12V**. V12V feeds the 12→5 V buck, the 12→3.3 V buck and the V12V_OUT noodle branch.
- **12 V connectors (J1, V12V_OUT) are not JST PH**: keyed, not mateable with a 5 V JST PH port, and J1 and V12V_OUT in **different families** so the cables cannot be swapped (`q-v12-connector`). J1 ≥ 3 A/pin; V12V_OUT carries ≈ 0.31 A total (≥ 1 A/pin is plenty).
- **F1 and the V12V_OUT PPTC must be rated ≥ 16 V.** F1 hold ≥ 2.5 A at 23 °C for the ≤ 1.85 A peak, trip below Q1's 9.2 A and the J1/jack ratings; V12V_OUT PPTC hold ≥ 0.5 A for ≈ 0.31 A, trips before F1. MF-MSMF200L-2 (8 V) is the V5V star fuse only; never on 12 V (`q-fuse-ratings`).
- V12V_OUT: tapped after F1 and the bulk, own PPTC, keyed 7-pin cable (V12V_OUT×2, GND×2, NOODLE_PWM1/2/3) to board `noodles`, cable < 30 cm, ~10 µF ≥ 25 V bulk at the connector, no extra TVS unless the cable exceeds 30 cm or the load is inductive.
- Keep 12 V copper and both 12 V connectors away from the module and every signal/JST PH connector.
- [central] 5 V buck: TPS62933DRLR, 5.0 V / 3 A (design in `research/TPS62933DRLR/`). V5V feeds only the satellites, through the **star PPTC**; the module is not on it. No 5 V TVS limit applies any more (that was the dev kit's `VCC_5V`).
- [central] 3.3 V buck: a **second TPS62933DRLR** from V12V (not from V5V), FB divider for 3.3 V, V3V3 max-capacity budget 1.9 A. Same layout rules as the 5 V buck. V3V3 feeds the module, PHY, USB/boot logic, I²C pull-ups, sensors, the IS31FL3236A VCC and the PDN NFC logic. USB-C VBUS must never connect to V3V3 or V5V.
- Budget at max capacity (`architecture.md`): V5V ≈ **7.5 W / 1.5 A** (display 5, fans 2.5) on the 15 W buck, V3V3 ≈ 2.4 A incl. display-board (3 A buck; 3.1 A if the LED cap fails, `q-v3v3-margin`), V12V_OUT ≈ 0.31 A (three noodles, estimated), **12 V input ≈ 1.6 A / 19 W**. Firmware power governor required. Open: `q-pptc-hold`, `q-buck-cout-max`, `q-noodle-load`.
- LED current: pour V5V to LED connectors with bulk at each connector; never route LED supply/return on GPIO-width traces.

## Interconnects

- **JST PH (2.0 mm) right-angle through-hole** (`SnB-PH-K-S`) for every 5 V / signal satellite cable *(carried over)*. Pin counts: display 4P (V5V, V3V3, GND×2), fin-leds 6P, ambient 4P, UV 4P, screen controls 7P (to display-board), PDN **14P** (12P on 2026-12-19, 14P on 2026-12-20 when the NFC reader moved to SPI). The noodle cable (24 V + 3 PWM) is a keyed 7-pin connector, not JST PH. Pinouts live in `design.yaml` `interconnects`; keep the schematic in sync.
- Fans are hard-wired to the central board (no connector chosen yet).
- Choose each interconnect as a mating set (both headers, housings, crimps) at `/component-select`.
- MIPI DSI never passes through the central board: a short flex (≤ 100 mm) from the central board's DSI connector (`ic-dsi`) to the display-board; 100 Ω differential, length-matched, unbroken ground reference.

## Shared parts with PDN

The PDN handheld (`~/Development/alleycat/hardware/pdn-core-hardware`, `pdn-interface-hardware`) is ordered from the same manufacturer.

- **When a need on any board matches a part already used in a PDN project, use that exact MPN / LCSC** instead of picking a new one. This covers ICs, connectors, protection parts and passives.
- PDN parts are not yet in this machine's global library: `/component-select` runs `fetch-part` for them. Watch for PDN-specific footprint fixes (the DF40 footprints were hand-corrected; not used here).
- Passive value groups: reuse the PDN's locked LCSC per value/package at passive finalize (catalogue in `design-log/passive-bom.md`).
- If an old FDN choice conflicts with a PDN part for the same job, prefer the PDN part and log it in `decisions.md`.

## Handheld link [pdn-interface, jack-breakout]

- Handheld side (as-built in pdn-interface-hardware, see `research/PDN-handheld/interfaces.md`): **5-pole 3.5 mm jack** — T = UART TX (ESP32-S3 U0TXD), R1 = UART RX (U0RXD), R2 / R3 = GPIOs, S = GND. 470 Ω series and SRV05-4 ESD on the handheld. Link ≤ 2 Mbaud, 3.3 V.
- **Kiosk side (decided 2026-12-19): a 5-pole 3.5 mm jack on jack-breakout carrying TX, RX, GND and 2 GPIO**, joined to the handheld by a straight-through 5-pole cable. Pole map: **T = JACK_RX, R1 = JACK_TX, R2 = JACK_GPIO1, R3 = JACK_GPIO2, S = GND** (the crossover is in the pole map, not the cable). Use the same jack part as the handheld once one is locked.
- JACK_DETECT is retired. Presence detect, if wanted, uses one of the GPIOs by protocol agreement with the PDN firmware. Former spec, kept for reference: JACK_DETECT was specified (2026-12-14) as active-low with ~10 k pull-up to V3V3, ~1 k series R and ESD; no longer wired as such. Do not use host GPIO37/38 for PDN UARTs.
- Exposed lines (jack, NFC UART, DIN) get ESD at whichever board the cable leaves (`q-protection-scope`); PDN standard part SRV05-4-P-T7 is the candidate.
- [pdn-interface] NFC: MFRC522B in UART mode, DIY 13.56 MHz loop antenna + matching on this board. Keep the antenna clear of copper pours and the backlight LEDs.
- [pdn-interface, fin-leds] **LEDs use the PDN's IS31FL3236A-QFLS2-TR (C246443) over I²C, no NeoPixels** (2026-12-19). RGB common-anode LEDs, REXT 3.3 kΩ (IMAX 23 mA) as on the handheld; **firmware caps each channel at ~10 mA average and writes SL and PWM before releasing shutdown** (see `pdn-interface-hardware/constraints.md`). VCC from V3V3 (matches the 3.3 V I²C), LED anodes from V5V: verify OUTx abs-max and VIH in the datasheet at `/datasheet-research`. Three drivers share one bus (fin-leds, pdn-interface ×2) so each needs a distinct AD strap (`q-led-address`).

## Other satellites

- [display-board] Screen controls: encoder + 2 buttons, active-low to GND. Pull-ups (4.7 kΩ) and 100 Ω series live on the central board; no debounce caps.
- [fin-leds] 11 RGB common-anode LEDs on one IS31FL3236A (33 of 36 channels), bulk at the input connector, 100 nF at the driver supply pins. AD tied to SCL (0x3D).
- **IS31FL3236A, PDN practice (all three drivers):** REXT 3.3 kΩ (IMAX 23 mA), firmware caps ~10 mA/channel (SL = IMAX/2 with PWM ≤ 87 %, or SL = IMAX/3). VCC decoupling as on the PDN: 2 × 10 µF, 2 × 100 nF, 1 µF. No I²C pull-ups on the driver boards (they are on the central board). PDN holds SDB low with a 100 kΩ pull-down and a test point; the FDN cable has no spare pin, so SDB is tied to V3V3 through 10 kΩ and the driver stays off from its power-up registers until firmware writes SL and PWM (`q-led-sdb`). Address straps: pdn-interface solder jumper AD = GND (0x3C, PDN1) or VCC (0x3F, PDN2); fin-leds AD = SCL (0x3D) (`q-led-address`).
- [noodles] Three low-side AO3400A (30 V, 12 V rail), one per noodle, 100 Ω gate series, 10 kΩ gate pull-down so the noodle is off while the module boots. PWM ≥ 1 kHz from the module's LEDC (no visible or camera flicker). **Three 600 mm 12 V noodles, ≈ 0.10 A / 1.2 W each** (estimated from the user's bench test of a 1200 mm noodle at 21 V / 0.116 A = 2.03 W/m taken as the maximum brightness: `q-noodle-load`). If a noodle is rated above ≈ 1.2 W at 12 V, firmware caps the duty to match. 12 V connector must not mate with a JST PH port. Keep 12 V copper away from the PWM and I²C lines on the noodles board.
- [uv-sensor] LTR-390UV-01 (I²C 0x53, 1.7–3.6 V). Bypass 0.1 µF + 4.7 µF. INT/NC open. Pull-ups on the central board.
- [ambient-temp] TMP102 (I²C 0x48). Placed in enclosure air, not near the P4 or the buck. Do not use the P4 die temp as ambient.
- I²C: one bus (module GPIO12/13), one set of pull-ups on the central board for the whole bus (the module has none), ~100 Ω series + ESD at each I²C connector (2 sensors, fin-leds, 2 PDN). Six cables of 20–30 cm: check capacitance and run at ≤ 400 kHz (`q-i2c-bus-load`). Address check is now only among our devices (TMP102 0x48, LTR-390 0x53, three IS31FL3236A at 0x3C / 0x3D / 0x3F: `q-i2c-addresses`, `q-led-address`).
- [display-board] Display only: **no touch**, do not route PCAP I²C/INT/RESET. Panel 3.3 V logic and the bridge run from central V3V3 on the 4P power cable (no local buck, 2026-12-22); LED-driver input from V5V. Planning 3–5 W.
- Fans: 5 V, **one FAN_PWM signal and one N-MOSFET (AO3400A) for both fans in parallel** (2026-12-20), 100 Ω gate series, 10 kΩ gate pull-down, one flyback Schottky ≥ 1 A across the pair. Plan ≤ 0.25 A/fan (0.5 A total) until nameplate (`q-fan-mpn`). The signal sits in the VO4 group: firmware sets LDO4 to 3.3 V before starting PWM.

## Who does what

- **The user draws the schematic.** Agents never edit `.kicad_sch`.
- Agents supply intent (`design.yaml`), research (`research/<mpn>/`), part identity (`bom-targets.yaml`), and reviews.
- Save in KiCad (Ctrl+S) before asking for a review: context dumps and ERC read the file on disk.

## Schematic

- Use `global:` library symbols for ICs and LCSC parts.
- Net names: uppercase with underscores (`V5V`, `V3V3`, `I2C_SDA`); rail names match `design.yaml`. Per-port central nets carry a port prefix (`PDN1_JACK_TX`).
- One GND symbol style per sheet. In KiKit layout, power nets on board sheets are local labels, not global power symbols.
- `PWR_FLAG` on every power source net.
- One functional block per hierarchical sheet where practical, nested under its board's sheet.
- Decoupling: 100 nF per IC power pin, within 3 mm on the PCB (0402 default). Bulk 4.7–10 µF per rail near a regulator output; extra bulk at each NeoPixel connector.
- Reference designators: `U` ICs, `R` resistors, `C` capacitors, `L` inductors, `D` diodes, `Q` transistors, `J` connectors, `F` fuses.
- **Reference designators are unique across the whole project, every sheet and every board** (decided 2026-12-21). No two parts may share a ref, even on different sheets or boards.
  - Passives and generic parts take the auto-annotated number (`R101`, `C204`): in KiCad, Tools → Annotate Schematic, scope **Entire schematic**, "Reset existing annotations", numbering **Use first free number after sheet number × 100**. Rerun after adding a sheet, and save before ERC.
  - Named parts (ICs, connectors, fuses) keep a descriptive suffix that includes the function or board, and may not be reused: `J_12V_IN`, `J_PDN_HOST`, `U_MOD`. Never leave a bare `J1`, `J2`, `U1` on a sheet.
  - Both ends of a cable carry different refs (central `J_PDN1` ↔ pdn-interface `J_PDN_HOST`). The ends are listed in `design.yaml` `interconnects:`.
  - Copies of a board (`qty` > 1) share one schematic, so they share refs. That is intended.

## Value fields (required before review)

- **Every passive on the sheet has a value field** — `100nF`, `10k`, `0.01Ω`. No empty values.
- `TBD` is tolerated only on non-critical nets and is reported as a warning.
- **Critical passives may not be `TBD`:** anything setting a voltage, current limit, timing, or strapping state.
- Critical values must match `research/<mpn>/passives-required.md`, including tolerance.
- Passive **LCSC numbers are not required while drawing**; they are assigned after review.

## Part selection order

1. `/design-consultant` locks architecture and IC intent on every board
2. `/component-select` IC mode: LCSC + `fetch-part` for ICs and connectors → `status: ic-locked`
3. `/datasheet-research`: `research/<mpn>/` with passive roles and values
4. User draws the schematic with value fields → `status: value-only`
5. `/schematic-review` signs off
6. `/component-select` passive mode: LCSC for passives → `status: passive-locked` (PDN groups first)

## Footprints

- Footprint field format: `global:<footprint_name>`.
- After `fetch-part`, verify the symbol library file is valid (`fix-symbol-lib` step).

## Review gate

A schematic review is complete only when all of these hold:

- [ ] Blocking `openQuestions` in `design.yaml` / `design-log/open-questions.md` resolved or explicitly deferred
- [ ] All ICs on the sheet match `bom-targets.yaml` and `design-log/ic-selection.md`
- [ ] `dump-design-context` run against the **saved** schematic; timestamp logged in `design-log/context-snapshots.md`
- [ ] ERC run; errors fixed or waived with written rationale
- [ ] Every passive ref has a value field
- [ ] Critical passives match `research/*/passives-required.md`
- [ ] Interconnect pin check (`design-context/interconnects.md`) clean on every board pair

ERC is mandatory in a formal review. DRC is optional during the schematic phase.
